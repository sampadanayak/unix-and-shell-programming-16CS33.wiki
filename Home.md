user command: 


1. ntfs-3g


2. ntfs-3g.probe


command description
1. ntfs-3g
ntfs-3g is an NTFS driver, which can create, remove, rename, move files, directories, hard links, and streams; it can read and write files, including streams and sparse files; it can handle special files like symbolic links, devices, and FIFOs; moreover it can also read and create transparently compressed files.

It comes in two variants ntfs-3g and lowntfs-3g with a few differences mentioned below in relevant options descriptions.

The volume to be mounted can be either a block device or an image file.

2. ntfs-3g.probe

The ntfs-3g.probe utility tests a volume if it's NTFS mountable read-only or read-write, and exits with a status value accordingly. The volume can be a block device or image file.

![](https://github.com/sampadanayak/unix-and-shell-programming-16CS33/blob/master/Screenshot%20(20).png)

output description:


ntfs-3g  can create, remove, rename, move files, directories, hard links, and streams; it can read and write files, including streams and sparse files; it can handle special files like symbolic links, devices, and FIFOs; moreover it can also read and create transparently compressed files.


ntfs-3g.probe blocks the volume of device or image file.