**Day 6: Amazon EBS**

**Elastic Block Store (EBS)**



**Persistent block storage for EC2 instances.**



**Create File System**



sudo mkfs.ext4 /dev/xvdf



**Mount**



sudo mkdir /data

sudo mount /dev/xvdf /data



**Verify**

df -h

lsblk

Snapshot



Create a snapshot from the EBS volume.



Restore by creating a new volume from the snapshot and attaching it to an EC2 instance.

