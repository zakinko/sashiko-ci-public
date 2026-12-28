+++
title = "File systems, vnodes and buffers"
paths = ["sys/ufs/", "sys/fs/", "sys/miscfs/", "sys/nfs/", "sys/kern/vfs_*", "sys/kern/vnode_if.src", "sbin/fsck*/", "sbin/newfs*/", "usr.sbin/makefs/"]
symbols = ["VOP_*", "VFS_*", "vn_lock", "vput", "vrele", "vref", "vcache_*", "bread", "breadn", "bwrite", "bdwrite", "bawrite", "brelse", "getblk", "wapbl_*", "WAPBL_*", "UFS_WAPBL_*", "fstrans_*", "namei", "NDINIT", "genfs_*"]
+++
# File systems, vnodes and buffers: maintainer notes

- **Lock protocol of a VOP.** The table is in the comments of
  sys/kern/vnode_if.src, with columns in, out and error. vnodeops(9) is older in
  places: for VOP_REMOVE it says that the directory is unlocked on return, the
  table says that it stays locked. Follow the table.
- VOP_RENAME releases all four vnodes, in success and in error. New callers
  should not call it directly (vnodeops(9)).
- Lock a parent directory before its child (vnodeops(9)). VOPs are not called
  from interrupt context.
- The first reference to a cached vnode comes from vcache_get(), not from vref()
  (vnode(9)). After vn_lock() following a sleep, the vnode may be dead.
- **Buffers.** bread() on success returns a busy buffer, which every path gives
  back once, with brelse() or a bwrite() variant. On failure it has released
  the buffer already. Pass B_MODIFY if the buffer will be changed, so that
  snapshots see the old content (fstrans(9)). For a device vnode blkno is in
  DEV_BSIZE units (buffercache(9)).
- A thread with v_numoutput raised must not take the vnode lock before it
  submits the I/O (bufferio(9)).
- **wapbl(9).** Metadata writes are between begin and end. The shared lock is
  not recursive. Blocks freed in a transaction are not reused before it is
  flushed; they go through wapbl_register_deallocation(). The log carries
  only buffer cache writes, not file data.
- **fstrans(9).** Each start has its done, also on error paths. Transactions of
  two mount points are not nested.
- **namei(9).** The caller owns the pathbuf and destroys it after the last use
  of the nameidata. LOCKPARENT returns ni_dvp locked.
- **On-disk data.** Every number read from the disk is checked before it is used
  as a size, index, shift or divisor, in the kernel and in fsck. A file system
  that can have either byte order swaps each field once (ufs_rw32() and the
  like, options FFS_EI). ffs is also read by other systems and by old
  releases: a new field or flag needs a story for them.
- Look for the same code in the relatives: ufs/ffs, ufs/lfs, ufs/ext2fs,
  ufs/chfs; and in fsck_ffs, newfs, makefs, dumpfs and the boot code for a
  change of format.
