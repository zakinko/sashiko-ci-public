+++
title = "File systems, vnodes and buffers"
paths = ["sys/ufs/", "sys/fs/", "sys/kern/vfs_*", "sys/kern/vnode_if.src", "sbin/fsck*/", "sbin/newfs*/", "sbin/tunefs/", "sbin/growfs/", "usr.sbin/makefs/", "stand/libsa/"]
symbols = ["VOP_*", "VFS_*", "vn_lock", "vn_start_write", "vput", "vrele", "vref", "vunref", "vget", "vgone", "insmntque", "bread", "breadn*", "bwrite", "bdwrite", "bawrite", "brelse", "bqrelse", "getblk*", "softdep_*", "namei", "NDINIT*", "NDFREE_PNBUF"]
+++
# File systems, vnodes and buffers: maintainer notes

- **Lock protocol of a VOP.** The table is in the comments of
  sys/kern/vnode_if.src, with columns in, out and error. VOP_FSYNC(9) asks for an
  exclusive lock, the table for any lock. Follow the table.
- VOP_REMOVE and VOP_RMDIR leave both vnodes locked and referenced. VOP_RENAME
  releases all four vnodes, in success and in error; fdvp and fvp come in
  unlocked, tdvp and tvp locked.
- Lock a parent directory before its child. A lookup of ".." drops the lock of
  the directory, for which vn_vget_ino() exists; the directory may be dead after.
- **Dead vnodes.** vn_lock(9) without LK_RETRY fails for a doomed vnode. With
  LK_RETRY it succeeds, and the caller looks at VN_IS_DOOMED(). A forced unmount
  can do that whenever the lock was dropped.
- vrele() can take the vnode lock and sleep. vput() is unlock and vrele(). When
  insmntque(9) fails it has disposed of the vnode. VOP_INACTIVE(9) is not
  sure to be called; what has to happen is done in VOP_RECLAIM too.
- **vn_start_write()** comes before the vnode locks of a modification, and
  vn_finished_write() on every path after. Without it a snapshot or a remount
  to read-only races with the write. With V_NOWAIT it can fail.
- **namei(9).** NDFREE_PNBUF() is called once after each namei() that succeeded,
  not after one that failed. LOCKPARENT, WANTPARENT and LOCKLEAF say what is to
  be released. ni_dvp and ni_vp can be the same vnode.
- **Buffers.** bread() on success returns a locked buffer, which every path
  gives back once, with brelse(), bqrelse() or a bwrite() variant. After a
  failure there is nothing to release.
- **Soft updates, ffs(4).** There is no wapbl. A change of metadata tells
  softdep_setup_*() what it depends on, and an operation that fails after that
  calls the matching softdep_revert_*(). With SU+J, softdep_prelink() and
  softdep_prerename() come before anything is changed and may return ERELOOKUP.
  The journal records in sys/ufs/ffs/fs.h are read by fsck_ffs, so both change
  together. Replay repairs an unclean shutdown, not a media error.
- **gjournal(8)** is a journal of blocks in GEOM. It excludes soft updates.
  UFS_GJOURNAL code in sys/ufs only counts unreferenced inodes. A write with
  fsync(2) is in the journal, not yet on the data provider.
- **On-disk data.** Every number read from the disk is checked before it is used
  as a size, index, shift or divisor, in the kernel and in fsck. The checks of
  the superblock are in validate_sblock() in sys/ufs/ffs/ffs_subr.c.
- **Check hashes.** Each writer of a superblock, cylinder group or inode
  with a hash updates it: kernel, fsck_ffs, newfs, tunefs, growfs, libufs. An
  inode uses ffs_update_dinode_ckhash(). makefs makes images without hashes.
- A new flag in fs_flags or fs_metackhash belongs in FS_SUPPORTED or
  CK_SUPPORTED. The kernel clears flags it does not know at mount, so that a
  later kernel can see that an older one wrote. UFS has no support for the
  other byte order; its absence is not a finding.
- ffs is also read by the loader, by other systems and by old releases: a new
  field or flag needs a story for them.
