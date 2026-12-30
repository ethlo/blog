---
date: 2026-10-29
categories:
  - Homelab
share: assets/social/661-backups-and-none-of-them-off-site.png
description: "I found 661 backups of Home Assistant on my server at home, and all of them were on the same disk as Home Assistant. At work I would never accept a system without a tested, off-site backup."
image: assets/thumbs/661-backups-and-none-of-them-off-site.jpg
---

# 661 backups and none of them off-site

I found 661 backups of Home Assistant on my server at home, and all of them were on the same disk as Home Assistant. At work I would never accept a system without a tested, off-site backup.

<!-- more -->

I wanted to set up the home server with Ansible, so I could rebuild it if it died. Before I changed anything I went through what was there, and that is how I found it.

The backups were 335 GB, on the same SSD as Home Assistant itself. So if that disk died I would lose the system and all the backups at the same time. The disk was also 97% full, mostly because of the backups.

I also had a backup script that I had written myself. It made zip files on the same SSD, and I never set it up to run on a timer. I ran it by hand now and then, and the last time was in January 2025.

Then there was rclone to Google Drive, with my own OAuth app. When the app is in "Testing" the token expires after 7 days. So it worked for a week, and after that it failed with `invalid_grant`, and I didn't notice.

So I had three different things that looked like a backup, but no real one.

<svg viewBox="0 0 680 102" role="img" aria-label="Backup data, GB" style="width:100%;max-width:680px;height:auto;font-family:inherit">
<text x="0" y="16" font-size="13" fill="currentColor" opacity="0.75">Backup data, GB</text>
<text x="180" y="49" font-size="13" text-anchor="end" fill="currentColor">Kept on the same SSD</text>
<rect x="190" y="34" width="380.0" height="20" rx="3" fill="currentColor" opacity="0.35"/>
<text x="578.0" y="49" font-size="13" fill="currentColor">335 GB, 661 files</text>
<text x="180" y="79" font-size="13" text-anchor="end" fill="currentColor">Off-site set now</text>
<rect x="190" y="64" width="17.0" height="20" rx="3" fill="#4f8cff"/>
<text x="215.0" y="79" font-size="13" fill="currentColor">15 GB</text>
</svg>

## Why it happened

This is not difficult, and I do it properly for other people's data every day. I think the difference is that at work somebody asks about it. There is a review or an audit, or a colleague who wants to see that a restore works. At home everything just kept running, so I didn't think about it.

But I can't get the data at home back from anyone else, so I should have been more careful with it.

## What I did about it

Home Assistant now keeps 3 backups, and restic sends a snapshot off-site every night at 03:30. I dump the databases first, with `sqlite3 .backup` for SQLite and `--single-transaction` for MySQL, since you can't trust a copy of a database file that is in use. I keep 14 daily, 8 weekly and 12 monthly snapshots, and every Sunday it reads back 5% of the data to check it.

All of this is about 15 GB, and I used to have 335.

The job also reports its status to Home Assistant, and I get a notification if it is anything but `ok`. I also get one if it has not run for 36 hours. That one is important, because my old script never failed, it was just never started.

I still made a mistake on the first try. One of the paths in the backup list didn't exist any more. restic then exits with code 3, and since my script had `set -e` it would have stopped there every night, before it removed the old snapshots. Luckily it was found in the review before the first run.

## What is missing

The recordings from the cameras are 1.2 TB, and they are only on the RAID, which is 83% full. I tell myself that it is too much to send anywhere, but I would not have accepted that answer at work.
