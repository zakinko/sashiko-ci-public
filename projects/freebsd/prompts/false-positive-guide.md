# False positives

## Not a bug in FreeBSD

1. **Linux rules.** No Cc: stable, checkpatch, kernel-doc, Kconfig or
   EXPORT_SYMBOL. Signed-off-by is allowed and not required. There is no
   GFP_KERNEL or GFP_ATOMIC and no RCU outside the LinuxKPI; see epoch(9) and
   smr(9). Kernel functions return a positive errno, not a negative one; the
   negative values are the internal ones at the end of sys/sys/errno.h, such as
   ERESTART, ENOIOCTL and ERELOOKUP.
2. **NetBSD rules.** free(9) takes no size, accepts NULL, never sleeps, and may
   be called from an interrupt thread and with a mutex held. An interrupt
   thread may block on an MTX_DEF mutex. A thread may take the read side of an
   rwlock(9) again.
3. **No NULL check after M_WAITOK.** malloc(9), uma_zalloc(9) and the like cannot
   return NULL with M_WAITOK. With M_NOWAIT they can, and need the check.
4. **NULL passed to free, uma_zfree or m_freem.** All three accept it.
5. **EFAULT returned as it is.** copyin(9) and copyout(9) return 0 or EFAULT,
   so `return (copyout(...))` is right. fueword(9) and suword(9) return
   -1 and do not belong to this case.
6. **No mutex in a callout handler.** callout_init_mtx(9) and its relatives run the
   handler with the lock held. Look at how the callout was initialised.
7. **Giant.** Code that is not marked MPSAFE is called with it held. Do not report a
   race between two paths that both hold it, unless one sleeps in between.
8. **KASSERT without a run-time check.** An assertion states an invariant of
   the kernel. It is wrong only where the value comes from outside, or where the
   expression has a side effect. `__diagused` marks a variable used only there.
9. **bread after a failure.** On an error bread() and breadn() have released
   the buffer and set the pointer to NULL (breadn_flags() in
   sys/kern/vfs_bio.c). The caller must not release it again.
10. **bus_dma EINPROGRESS.** bus_dmamap_load(9) returns it when the callback
    will come later. It is not a failure.
11. **ERELOOKUP from a VOP.** The system call starts again from the lookup. UFS
    uses it when a vnode lock had to be dropped (sys/ufs/ffs/ffs_softdep.c).
12. **Style of the file.** style(9) asks for tabs, second level indents of
    four spaces, the return type on its own line and parentheses around the
    return value. Braces around a single statement, // comments and
    declarations inside a block are allowed. Old files differ, and a patch
    follows the file it changes.
13. **No $FreeBSD$ tag, no licence text.** The tree is in git and the tag is not
    used. An SPDX-License-Identifier line alone is enough for a new file.
14. **Generated files.** syscalls.c, syscall.h, init_sysent.c, sysproto.h and
    their freebsd32 copies come from syscalls.master, often in a separate
    commit.
15. **Date of a manual page** (.Dd) not raised. CONTRIBUTING.md leaves it to the
    commit.

## Not to be dismissed

1. "It works on amd64": x86 has strong ordering and coherent DMA. arm64 and
   others do not.
2. "It only fires with INVARIANTS" or "with WITNESS": the check says that the
   operation is wrong. A release kernel deadlocks or corrupts instead.
3. "Only root can do that": still a finding for a panic or corruption, with a
   lower severity. Root in a jail is not trusted by the host.
4. "newfs never writes that": a disk image can be made by hand.
5. Memory freed by the wrong interface or with another malloc type: malloc(9),
   uma(9), contigmalloc(9) and bus_dmamem_alloc(9) each have their own free.
6. An ignored error of M_NOWAIT, copyin(9), copyout(9) or a lock upgrade.
7. A changed structure in sys/sys, sys/net or an installed driver header with no
   thought for modules and old binaries.
