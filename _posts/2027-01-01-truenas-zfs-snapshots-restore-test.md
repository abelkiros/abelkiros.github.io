---
title: "TrueNAS on Proxmox, Part 3: ZFS Snapshots and Proving a Restore Works"
date: 2027-01-01 18:00:00 -0500
categories: [Homelab, Storage]
tags: [proxmox, truenas, zfs, snapshots, backup, storage]
description: I scheduled daily ZFS snapshots on my TrueNAS pool, took a manual snapshot, and used a clone to prove a deleted file really comes back.
---

In [Part 2](/posts/truenas-on-proxmox-fixed/), I built the `Lion` pool and shared `Lion/backups` over SMB. At the end of that post I left myself a to-do: set up periodic snapshots. Today I did that, and then I went one step further and tested a restore. A snapshot you haven't restored from is a hope, not a plan.

My setup is the same as before: TrueNAS SCALE 25.10 running as a VM on Proxmox, with `Lion` on a single 1 TB USB hard drive. It's the only drive in the pool, so keep that in mind when I talk about what snapshots can and can't protect.

> **Summary**
>
> - **What I set up:** a daily periodic snapshot task on `Lion`, recursive, keeping snapshots for 2 weeks.
> - **What I tested:** I took a manual snapshot, deleted a test file, and cloned the snapshot to get the file back with `hello world` intact.
> - **The catch:** snapshots live on the same disk as the data. They undo mistakes, but they aren't a backup until there's a copy somewhere else.
{: .prompt-info }

> **Skills demonstrated in this homelab**
>
> - **ZFS snapshot scheduling and retention:** created a recursive daily snapshot task on `Lion` with a 2-week retention.
> - **Manual snapshots:** took a named recursive snapshot as a known restore point, since periodic tasks have no "run now."
> - **ZFS clones and copy-on-write:** cloned snapshots into writable datasets and saw why a fresh clone uses 0 B.
> - **Restore testing:** deleted a test file, confirmed it was gone, restored it from a clone, and checked the contents.
> - **Linux shell basics:** used `sudo`, `tee` with a pipe, `rm`, `ls`, `cat`, and the `zfs` command-line tools in the TrueNAS Shell.
> - **Troubleshooting:** worked through a "dataset already exists" error, a clone that didn't show where I expected, an empty-looking clone, and a paste that came out garbled.
{: .prompt-tip }

## Key concepts

### What a snapshot is

A **snapshot** is a read-only picture of a dataset at one moment in time. Its name is the dataset, an `@`, and the snapshot name, like `Lion@after-file`. You can't edit a snapshot. You can look at it, clone it, roll back to it, or delete it.

Snapshots are cheap to take because ZFS doesn't copy the data when you take one. It just remembers which blocks belonged to the dataset at that moment.

### Copy-on-write, with a tiny example

ZFS is a **copy-on-write** file system. When a file changes, ZFS doesn't overwrite the old blocks in place. It writes the new version to new blocks and points the dataset at those.

Say `restore-test.txt` lives in blocks A and B:

1. I take a snapshot. The snapshot records "this dataset uses A and B." No data is copied.
2. I delete the file. The live dataset stops pointing at A and B. Normally those blocks would be freed, but the snapshot still needs them, so ZFS keeps them.
3. The live dataset no longer has the file, but the snapshot still does.

That's also why a fresh snapshot takes almost no space. It only starts costing space as the live data changes and old blocks have to be kept around for it.

### Snapshot vs. clone vs. rollback

These three get mixed up a lot, so here's how I keep them straight:

- **Snapshot:** a read-only picture of a dataset at one moment. It doesn't change the live data.
- **Clone:** a new, writable dataset built from a snapshot. It doesn't change the live data either.
- **Rollback:** rewinds the live dataset back to a snapshot. This **does** change the live data, and changes made after the snapshot are lost.

I used clones for my restore test because a clone lets me open the past *next to* the live data without changing it. A rollback would have changed the live dataset, which is the opposite of what I wanted for a test.

### Why snapshots on the same disk aren't backups

A snapshot lives in the same pool as the data it protects, and my pool is one USB hard drive. If that drive dies, the snapshots die with it. Snapshots are great against mistakes: a deleted file, a bad edit, ransomware encrypting files. They do nothing against losing the disk itself.

A real backup is a copy on different hardware, ideally somewhere else. So this post is step one: snapshots and a proven restore. Getting a copy off this disk comes later.

## Set it up

### 1. Find the snapshot tools

Everything for this lives under **Data Protection** in the left menu. The card I needed was **Periodic Snapshot Tasks**.

![TrueNAS Data Protection page with the Add button for Periodic Snapshot Tasks boxed in red](/assets/img/posts/truenas-zfs-snapshots/01-data-protection.png)
_The starting point: Data Protection, before any snapshot tasks existed. The red box marks Add under Periodic Snapshot Tasks._

### 2. Create a periodic snapshot task

I clicked **Add** and filled in the form:

- **Dataset:** `Lion`, the top of my pool.
- **Recursive:** checked, so it also snapshots the datasets under `Lion`, like `Lion/backups`.
- **Snapshot Lifetime:** 2 weeks. Old snapshots get cleaned up automatically, so they don't fill the disk forever.
- **Naming Schema:** `auto-%Y-%m-%d_%H-%M`, which names each snapshot by date and time.
- **Schedule:** daily at 00:00 (12:00 AM), one snapshot a night.
- **Enabled:** checked, so the task actually runs.

![Add Periodic Snapshot Task form with Dataset Lion, Recursive checked, 2 week lifetime, and a daily midnight schedule, boxed in red](/assets/img/posts/truenas-zfs-snapshots/02-periodic-snapshot-task-form.png)
_The periodic snapshot task: `Lion`, recursive, kept for 2 weeks, daily at midnight._

**Why recursive matters:** `Lion/backups` is where my share lives. Without Recursive, the task would only snapshot `Lion` itself, and the files in the child dataset wouldn't be covered.

After saving, the task showed up in the list with the state **PENDING**. That's normal. It hasn't run yet, and it will run at its first scheduled time, midnight.

![Periodic Snapshot Tasks list showing the Lion task as recursive, daily, 2 weeks retention, with state PENDING boxed in red](/assets/img/posts/truenas-zfs-snapshots/03-task-list-pending.png)
_The new task, waiting for its first run at midnight._

![ZFS retention timeline: daily snapshots of Lion from January 2 to January 17, 2027, showing the 14-day window moving forward as expired snapshots are destroyed](/assets/img/posts/truenas-zfs-snapshots/concept-retention-window.png)

It's like a security camera that clears out its oldest recordings on its own, so I never have to set aside time to clean up after it.

### 3. Take a manual snapshot now

Periodic tasks have no "run now" button. I didn't want to wait until midnight to have a restore point, so I took a manual snapshot from **Data Protection > Snapshots > Add**:

- **Dataset:** `Lion`
- **Name:** `manual-2027-01-01_17-22-test`
- **Recursive:** checked

![Add Snapshot form with Dataset Lion, name manual-2027-01-01_17-22-test, and Recursive checked, boxed in red](/assets/img/posts/truenas-zfs-snapshots/04-add-manual-snapshot.png)
_Creating the manual snapshot, with Recursive checked._

> **Pro Tip:** Before any risky change, like an update, a permissions tweak or deleting a dataset, take a manual snapshot first and give it a name you'll recognize. Periodic tasks have no "run now" button, so a manual snapshot is how you get a known-good restore point right now instead of waiting for midnight.
{: .prompt-tip }

The snapshot list showed the manual snapshot on `Lion`, `Lion/backups`, and the `Lion/.system` datasets. That's Recursive doing its job: one snapshot name, taken across the parent and everything under it.

![Snapshots list showing manual-2027-01-01_17-22-test on Lion, Lion/backups and the Lion/.system datasets, boxed in red](/assets/img/posts/truenas-zfs-snapshots/05-recursive-snapshot-list.png)
_One recursive snapshot, one row per dataset. The `.system` IDs are redacted._

### 4. Clone the snapshot

To see what a clone looks like, I expanded the `Lion` row for the manual snapshot and clicked **Clone To New Dataset**. TrueNAS suggested the name `Lion/manual-2027-01-01_17-22-test-clone`, and it confirmed the clone was created.

![Clone to New Dataset dialog for the manual snapshot, with the clone name and the Go to Datasets button boxed in red](/assets/img/posts/truenas-zfs-snapshots/06-clone-created.png)
_"Dataset ... was created." The clone exists._

When I tried again, I got an error saying the dataset already exists. That's covered in [Troubleshooting](#troubleshooting).

The clone didn't show up on the Snapshots page, which confused me for a minute. A clone isn't a snapshot. It's a dataset, so it's on the **Datasets** page, in the tree under `Lion`. And it showed **0 B** used. That's copy-on-write: the clone doesn't copy anything, it just reads from the snapshot until something in it changes.

![Datasets page with the clone manual-2027-01-01_17-22-test-clone under Lion, showing 0 B used, boxed in red](/assets/img/posts/truenas-zfs-snapshots/07-datasets-with-clone.png)
_The clone lives in the Datasets tree under `Lion`, and uses 0 B._

### 5. Look inside the clone

I opened the TrueNAS Shell (**System > Shell**) and listed the clone:

```bash
ls -la /mnt/Lion/manual-2027-01-01_17-22-test-clone
```

![TrueNAS Shell output of ls -la on the clone, showing only an empty backups folder, boxed in red](/assets/img/posts/truenas-zfs-snapshots/08-ls-clone-empty-backups.png)
_The clone only contains an empty `backups` folder._

There was nothing in it except an empty `backups` folder. Two reasons, and both are normal:

- `Lion` itself didn't have many files when I took the snapshot.
- **Cloning a parent snapshot doesn't include the contents of its child datasets**, even when the snapshot was recursive. The empty `backups` folder is just the spot where the child dataset mounts. To get files from the share back, I'd use the `Lion/backups` snapshot.

*Heads up: a clone of an early snapshot can look empty if the dataset had few files when the snapshot was taken. That's expected, not a failure.*

![ZFS hierarchy of the Lion pool with Lion/backups and Lion/.system, their recursive snapshots, and a clone of the parent snapshot](/assets/img/posts/truenas-zfs-snapshots/concept-dataset-tree.png)

Keeping different kinds of files in separate sections means I can restore or change one section without disturbing the others.

### 6. Run a real restore test

An empty clone doesn't prove much, so I ran a proper test in the Shell: create a file, snapshot, delete the file, and bring it back from a clone.

```bash
echo "hello world" | sudo tee /mnt/Lion/restore-test.txt
```

`echo` prints text, and the pipe `|` hands that text to the next command. `tee` writes it into a file and also shows it on screen. Why not `sudo echo "hello world" > file`? The `>` redirect is handled by my shell as *me*, not as root, so it gets "Permission denied." `sudo tee` does the writing as root instead. `sudo` means "superuser do": it runs one command as admin, and the pool belongs to root. The point of this step is to have a known file to lose and get back.

```bash
sudo zfs snapshot Lion@after-file
```

This freezes `Lion` at this exact moment. The `@` separates the dataset from the snapshot name. This is the restore point that still has the file.

```bash
sudo rm /mnt/Lion/restore-test.txt
```

`rm` means remove. There's no recycle bin in Linux, so the file is gone. This simulates the mistake.

```bash
ls /mnt/Lion/restore-test.txt
```

`ls` means list. It answered `No such file or directory`, which proves the delete really happened. Never assume; verify.

```bash
sudo zfs clone Lion@after-file Lion/restore-clone
```

Snapshots are read-only. A clone is a new, writable dataset built from a snapshot, created instantly and using about 0 space. This lets me open the past without touching the live data, unlike a rollback.

```bash
ls /mnt/Lion/restore-clone
```

This lists what's in the clone. `restore-test.txt` was back.

```bash
cat /mnt/Lion/restore-clone/restore-test.txt
```

`cat` prints a file's contents, and it printed `hello world`. That proves the *content* survived, not just the filename.

![TrueNAS Shell showing the restore test: the file created, the snapshot, the delete, ls reporting No such file or directory, the clone, and the file listed in the clone](/assets/img/posts/truenas-zfs-snapshots/09-restore-test-shell.png)
_The restore test. The red boxes mark "No such file or directory" after the delete, and `restore-test.txt` back in the clone. The first paste attempt shows the `^[[200~]` junk described below._

> **Pro Tip:** In a Linux terminal, including the TrueNAS web Shell, plain Ctrl+V usually doesn't paste. Use **Ctrl+Shift+V** (or right-click and Paste). Same for copying out: **Ctrl+Shift+C**, because Ctrl+C in a terminal stops the running command.
{: .prompt-tip }

**Real-world parallel.** Why test with a junk file instead of anything real? In healthcare IT, you don't test a restore on the live patient database. You restore into a staging environment with fake patient records, prove it works, then trust it when it counts. Same principle here, smaller scale: `restore-test.txt` was my fake record, and the clone was my staging copy. The live data never got touched.

### 7. Clean up

Test clones are handy, but leaving them around clutters the pool, so I removed them.

First, `Lion/restore-clone`. On **Datasets**, I clicked the clone, then **Delete** in the Details panel. The dialog asks you to type the dataset name, tick **Confirm**, and then click **Delete Dataset**.

![Delete dataset dialog for Lion/restore-clone with the name typed in, Confirm ticked, and Delete Dataset boxed in red](/assets/img/posts/truenas-zfs-snapshots/10-delete-clone-dialog.png)
_The delete dialog wants the dataset name, not a password._

![Datasets page with Lion expanded, showing backups and the manual test clone, with restore-clone gone](/assets/img/posts/truenas-zfs-snapshots/11-restore-clone-deleted.png)
_`restore-clone` is gone. `backups` and the first test clone are still there._

Next, the `Lion@after-file` snapshot. On the Data Protection page, the task summary showed the task enabled, keeping snapshots for 2 weeks, with its next run in 9 hours.

![Data Protection page with the Lion periodic snapshot task showing 2 week retention, next run in 9 hours, enabled, and state PENDING](/assets/img/posts/truenas-zfs-snapshots/12-task-summary.png)
_The daily task is enabled and waiting for midnight._

On the Snapshots page, I ticked only `Lion` / `after-file` and used **Delete** under Batch Operations. Notice `after-file` has only one row, while the manual snapshot has a row for every dataset. That's because I created `after-file` with a plain `zfs snapshot`, which isn't recursive.

![Snapshots list with only Lion / after-file ticked and the Batch Operations Delete button boxed in red](/assets/img/posts/truenas-zfs-snapshots/13-select-after-file.png)
_Only `after-file` is selected. The manual snapshot rows are left alone._

![Delete dialog saying Deleted 1 snapshot](/assets/img/posts/truenas-zfs-snapshots/14-deleted-1-snapshot.png)
_"Deleted 1 snapshot."_

The clone had to go before this snapshot. Here's why.

**Why the clone has to go before the snapshot**

A clone isn't a full copy. It's more like a sheet of tracing paper laid over a photo. The photo is the snapshot. The tracing paper is the clone: it only holds whatever you change or add, and everything else you "see" in it is really the photo underneath showing through. That's why my clone showed 0 B used.

So you can't throw away the photo while the tracing paper is still on it, because the clone would lose most of what it shows. ZFS blocks it for you: delete the clone first, then the snapshot.

![Datasets page showing Lion with backups and the manual test clone, and Data Protection showing 1 snapshot and 1 snapshot task](/assets/img/posts/truenas-zfs-snapshots/15-after-snapshot-cleanup.png)
_After deleting `restore-clone` and `after-file`, the first test clone was still there._

Last, I deleted the first test clone, `Lion/manual-2027-01-01_17-22-test-clone`. Now `Lion` has just `backups`, one snapshot (the manual one), and one snapshot task.

![Datasets page showing Lion with only backups under it, and Data Protection showing 1 snapshot and 1 snapshot task](/assets/img/posts/truenas-zfs-snapshots/16-final-clean.png)
_The clean finish: `Lion` and `backups`, 1 snapshot, 1 periodic task._

## How it works under the hood

![Diagram: on the left, a timeline where Lion has restore-test.txt, a snapshot Lion@after-file is taken, then the file is deleted but the snapshot keeps it. On the right, the snapshot shown as a photo with the clone Lion/restore-clone as tracing paper over it, noting the clone starts at 0 B and the clone must be deleted before the snapshot](/assets/img/posts/truenas-zfs-snapshots/diagram-snapshot-clone-cow.png)
_Left: the snapshot keeps the old blocks after the live dataset moves on. Right: the clone reads through to its snapshot._

When I ran `zfs snapshot Lion@after-file`, ZFS recorded which blocks `Lion` was using at that moment. When I deleted the file, the live dataset let go of those blocks, but the snapshot held on to them.

When I ran `zfs clone`, ZFS created a new dataset whose starting point is that snapshot. ZFS calls the snapshot the clone's **origin**, and you can check it with `zfs get origin Lion/restore-clone`. The clone starts out sharing every block with the snapshot, which is why it showed 0 B. Only new writes to the clone take new space.

That's the tracing-paper idea in technical terms: the clone is a thin layer of its own changes on top of the snapshot. It's also why the order matters when cleaning up. The snapshot is the clone's origin, so it can't be deleted while the clone depends on it.

## Troubleshooting

### "CallError: dataset already exists"

![CallError dialog: Failed to clone snapshot: cannot create the clone dataset: dataset already exists](/assets/img/posts/truenas-zfs-snapshots/17-clone-already-exists-error.png)
_The retry failed because the first clone had already been created._

I clicked clone again after the first clone was created, and TrueNAS refused because a dataset with that name already existed. The first clone was fine. The fix is to check the Datasets page before retrying.

### The clone wasn't on the Snapshots page

Clones are datasets, not snapshots, so look under **Datasets**, in the tree under the parent.

### The clone looked empty

See step 5. An early snapshot of a dataset with few files, plus child datasets not being included in a parent clone, explains it.

### My paste came out as `^[[200~]`

My first paste into the Shell started with `^[[200~]`. That's the terminal's paste marker showing up as text. I retyped the command, and the Ctrl+Shift+V tip above is how to avoid it. I also mistyped my `sudo` password once and got "Sorry, try again." Neither broke anything.

### The delete dialog wouldn't go

The delete dialog asks for the **dataset name**, like `Lion/restore-clone`, plus the **Confirm** checkbox. The Delete button stays disabled until both are done.

### Can't delete a snapshot

If a clone was made from a snapshot, delete the clone first. See the tracing-paper explanation in step 7.

## What's next

- **Off-disk copy:** snapshots are on the same drive as the data. A later step is replicating or copying to somewhere else, so a dead disk doesn't take everything with it.
- **Check the first scheduled run:** the daily task should stop showing Pending after midnight.
- **Wazuh:** next up is the Wazuh SIEM for the home SOC, part of [building my home SOC lab](/posts/building-my-home-soc/).

This continues [TrueNAS on Proxmox, Part 1](/posts/truenas-on-proxmox/) and [Part 2](/posts/truenas-on-proxmox-fixed/).

## Sources

- [Creating Snapshots](https://www.truenas.com/docs/scale/25.10/scaletutorials/datasets/creatingsnapshots/), TrueNAS 25.10 Documentation
- [Snapshots Screens](https://www.truenas.com/docs/scale/25.10/scaleuireference/datasets/snapshotsscreens/), TrueNAS 25.10 UI Reference
- [zfs-snapshot(8)](https://openzfs.github.io/openzfs-docs/man/master/8/zfs-snapshot.8.html), OpenZFS manual
- [zfs-clone(8)](https://openzfs.github.io/openzfs-docs/man/master/8/zfs-clone.8.html), OpenZFS manual
