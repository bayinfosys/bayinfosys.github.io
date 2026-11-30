---
date: 2026-12-01
layout: article
title: "Content-Addressed Datasets for ML Projects"
seo_title: "How to Version ML Datasets with Content Hashing"
description: "A model's code and settings are versioned; its data is usually a
path that has changed since. A short pipeline of hashed files, manifests,
pointers and run records, starting from one CSV and md5sum, gives every model
an exact answer to what it was trained on."
keywords: ["dataset versioning", "data versioning", "ml reproducibility",
"data lineage", "content addressing", "md5sum", "ml pipeline",
"s3 conditional writes"]
topic: "Data Strategy"
cta: data-maturity
related:
  - 04-cost-of-ml
  - 17-data-maturity
  - 57-medallion
  - 121-git-deep-dive
  - 123-git-for-data
  - 124-what-is-an-object-store
---

# Content-Addressed Datasets for ML Projects

A trained model depends on three things: the code that trained it, the settings it ran with, and the data it saw.
Code lives in version control and settings in a config file committed alongside, so for any past run the first two elements can be recovered exactly.
The data is usually recorded as a path, such as `s3://ml-data/training/latest/` or a shared directory, with no guarantees on reproducability.

[The cost of ML](/library/04-cost-of-ml.html) lists reproducibility and lineage among the costs around a model, and puts most of that cost in discipline: keeping last month's data linked to last month's model is a habit someone has to own.
The advice we give clients on data science projects is to make the link mechanical, with a pipeline of four steps:
+ Files are stored under a hash of their contents and never overwritten.
+ A manifest lists the files that make up a dataset, and is stored the same way.
+ A named pointer says which manifest is current.
+ Every training run records the hashes it used.

This article describes the most basic implementation of this process using only a laptop, a CSV file and `md5sum`.

## Store files by hash

`md5sum` reads a file and prints a 32-character string computed from its bytes:

```
$ md5sum sales.csv
3b5d5c3712955042212316173ccf37be  sales.csv
```

The same bytes always give the same string. Any change to the bytes gives a different string.
Used as the file's name in a store, that string cannot drift from the contents.
A file at `store/objects/3b5d5c37...` holds the bytes with that hash, or it has been corrupted, and running `md5sum` on the file again allows us to verify the contents.

Two rules follow:
+ The store never overwrites, because a file arriving under an existing name already holds those bytes, and
+ identical files are stored once, whatever they were called and whoever uploaded them.

## Write a manifest

A dataset is a set of files at known paths.
The output of `md5sum` over those files, one line per file, is already a manifest: a hash and the path used in the training script.
The manifest is a file like any other, so it goes into the store under its own hash, and that hash names the whole dataset.
One script does both:

```sh
#!/bin/sh
# snapshot.sh DIR: store every file in DIR by hash, store the
# manifest the same way, and print the manifest's hash
set -eu
mkdir -p "${STORE:=store}/objects"
STORE=$(cd "$STORE" && pwd)
cd "$1"
find . -type f -print0 | LC_ALL=C sort -z | xargs -0 md5sum > "$STORE/manifest.tmp"
while read -r h path; do
  if [ ! -e "$STORE/objects/$h" ]; then
    cp "$path" "$STORE/objects/$h.tmp"
    mv "$STORE/objects/$h.tmp" "$STORE/objects/$h"
  fi
done < "$STORE/manifest.tmp"
m=$(md5sum < "$STORE/manifest.tmp" | cut -d' ' -f1)
mv "$STORE/manifest.tmp" "$STORE/objects/$m"
echo "$m"
```

(Sorting with a fixed locale keeps the manifest's bytes, and so its hash, the same for the same files on any machine. The copy goes through a temporary name so that an interrupted copy never leaves a partial file under a real hash. Paths containing newlines need more care than `read` gives them.)

Changing one row in `sales.csv` changes that file's hash, which changes one line of the manifest, which changes the manifest's hash.
Every other file is untouched and shared between the old dataset and the new one, so a new version costs the storage of what changed.

Rebuilding a dataset from its hash reverses the process, and `md5sum -c` checks the result against the manifest:

```sh
#!/bin/sh
# restore.sh MANIFEST_HASH DIR: rebuild a dataset and verify it
set -eu
STORE=$(cd "${STORE:-store}" && pwd)
while read -r h path; do
  mkdir -p "$2/$(dirname "$path")"
  cp "$STORE/objects/$h" "$2/$path"
done < "$STORE/objects/$1"
cd "$2" && md5sum -c --quiet "$STORE/objects/$1"
```

Training, validation and test sets get a manifest each, and two routine checks become one-line commands.
`diff` on two manifests lists exactly the files added, removed and changed between two versions of a dataset, which is the first thing to read when a model's score moves.
A hash present in both the training and test manifests is leakage, whatever the file was called in each:

```bash
comm -12 <(cut -d' ' -f1 store/objects/$TRAIN | sort) \
         <(cut -d' ' -f1 store/objects/$TEST | sort)
```

(Only byte-identical copies match; a re-encoded image or a resized scan has a different hash, and near-duplicates need a separate check such as perceptual hashing or embedding similarity.)

## Point at the current manifest

Hashes are exact and unreadable.
People and pipelines need names such as `train-current`, so the store keeps a small pointer file holding one manifest hash, and a log beside it recording each move:

```sh
NEW=$(./snapshot.sh data/train)
OLD=$(cat store/pointers/train-current)
echo "$NEW" > store/pointers/train-current
echo "$(date -u +%FT%TZ) $OLD $NEW removed duplicate rows" >> store/pointers/train-current.log
```

The pointers are the only things in the store that change, and the log is the dataset's history.
Raw data arriving from outside follows the same pattern as the append-only bronze layer of a [medallion architecture](/library/57-medallion.html): each delivery is snapshotted, and a `raw-current` pointer moves forward.

## Record the run

A training run reads a pointer once, at the start, and from then on uses the hash it read.
Its record holds that hash, never the pointer's name:

```sh
TRAIN=$(cat store/pointers/train-current)
./restore.sh "$TRAIN" work/train
python train.py work/train model.pt
printf 'code %s\ntrain %s\nmodel %s\n' \
  "$(git rev-parse HEAD)" "$TRAIN" "$(md5sum < model.pt | cut -d' ' -f1)" \
  > runs/$(date -u +%Y%m%dT%H%M%SZ).txt
```

Reproducing the run means checking out the code commit and running `restore.sh` with the recorded hash, which verifies every file on the way.
The question of what data trained a model has an exact answer for as long as the objects are kept.

A held-out test set is fixed by its manifest hash in the evaluation config.
Scores computed against one hash can be compared with each other.
A score from a different hash came from a different test set, and the records say so.
Labelled evaluation sets are the measurement instrument for a task ([task specification](/library/46-labels-are-the-task.html) makes that case), and the hash records which instrument took each measurement.

## Move to shared storage

Nothing in the layout depends on the laptop.
The same `objects/`, `pointers/` and `runs/` prefixes work in an S3 bucket, and moving there is a copy: every object keeps its name, nothing in the destination ever needs overwriting, and objects already present can be skipped.
From then on, the local store is a cache of the shared one.
(For a review of how a project's data is stored and versioned, [get in touch](/contact.html); the [data maturity checklist](/checklists/data-maturity.html) covers the wider ground.)

Sharing changes one thing.
Two jobs that each read `train-current`, snapshot a new dataset and write the pointer back will lose one job's work, unless the second write checks that the pointer still holds what its job read.
S3 has supported that check since 25 November 2024 through `If-Match`, which makes a write conditional on the object's current ETag:

```sh
ETAG=$(aws s3api get-object --bucket ml-data --key pointers/train-current \
  --query ETag --output text current.txt)
[ "$(cat current.txt)" = "$OLD" ] || { echo "pointer has moved" >&2; exit 1; }
echo "$NEW" > new.txt
aws s3api put-object --bucket ml-data --key pointers/train-current \
  --body new.txt --if-match "$ETAG"
```

A job that loses the race gets a 412 response, re-reads the pointer, and decides whether its change still applies on top of the new manifest.
No lock service is needed.
Since 20 August 2024, `--if-none-match '*'` has done the matching job for objects, refusing any write to a key that already exists, so the never-overwrite rule is enforced by the store.
(Support for conditional writes in other S3-compatible stores varies, and is worth testing before relying on it.)

## Deletion

Immutability is a default with exceptions.
Personal data may have to be erased on request under UK GDPR, licences on purchased data expire, and storage costs money.

Erasing a file deletes the object and leaves every manifest that names it intact.
Those manifests now name a hash with no content behind it, which is the correct record: the dataset did contain that file, and the file is gone.
A short list of erased hashes, each with a date and a reason, explains the gap to whoever finds it.
(Whether a model trained on erased data must itself be retrained is a legal question for the specific case.)

Removing files that nothing needs starts from every pointer and every run record worth keeping.
Each manifest they name, and each object those manifests list, is marked; anything unmarked can go, once it is older than a grace period long enough to protect files uploaded for a manifest not yet written.
The run records decide what is kept, which ties retention to the models a project still needs to reproduce.

Packaged versions of this pipeline exist (DVC, lakeFS, and Apache Iceberg for tables, compared in [Git for Data](/library/123-git-for-data.html)), and the storage design behind it is set out in the [git deep dive](/library/121-git-deep-dive.html) and [What Is an Object Store](/library/124-what-is-an-object-store.html).
Whichever runs it, a model's data ends up with the same standing as its code: a hash in a record, checkable against the bytes it names.
