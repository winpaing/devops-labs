# Lab 07: LVM Extend Root Filesystem

## Goal
Grow root LV online from 31G to 41G using free VG space.

## Prerequisites
- LVM root, VFree > 0, ext4 filesystem

## Step 1: Inspect
```bash
lsblk
sudo pvs; sudo vgs; sudo lvs
df -h /
```

## Step 2: Extend LV + filesystem
```bash
sudo lvextend -L +10G /dev/ubuntu-vg/ubuntu-lv
sudo resize2fs /dev/ubuntu-vg/ubuntu-lv
df -h /
sudo lvs
```
XFS uses xfs_growfs instead of resize2fs.

## Expected result
- LV 31G to 41G, df shows 41G, no reboot

## Troubleshooting
- No free space: add disk, pvcreate, vgextend first
- Snapshot: lvcreate -s -L 5G -n snap /dev/ubuntu-vg/ubuntu-lv

## What I learned
- PV -> VG -> LV layers
- lvextend then resize filesystem, two steps
