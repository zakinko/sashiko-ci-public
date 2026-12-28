# False positives

## Not a bug in NetBSD

1. **Linux rules.** No Signed-off-by, Fixes, Cc: stable or Reviewed-by. No
   checkpatch, no kernel-doc, no Kconfig, no EXPORT_SYMBOL. There is no RCU;
   see pserialize(9) and psref(9). There is no GFP_KERNEL or GFP_ATOMIC.
   Kernel functions return a positive errno, not a negative one; the
   negative values are the internal ones of errno(9), such as EPASSTHROUGH and
   ERESTART.
2. **No NULL check after a sleeping allocation.** kmem_alloc(9) with KM_SLEEP
   cannot fail (kmem(9)). KM_NOSLEEP can, and needs the check.
3. **KM_NOSLEEP not used.** kmem(9) strongly discourages KM_NOSLEEP. Do not
   propose it as the way out of a sleep under a lock; the page asks for the
   allocation to be moved.
4. **kmem_intr_alloc(9) with KM_SLEEP.** The _intr_ functions differ from the
   plain ones in that they may be called from interrupt context. KM_SLEEP is
   valid with them in thread context, and it is the normal pairing when memory
   is allocated in a thread and freed by an interrupt handler with
   kmem_intr_free() (sys/kern/subr_kmem.c). pool_cache(9) is what kmem(9)
   prefers for frequent allocations; its absence is not a bug.
5. **Mutex type.** mutex_init(9) with MUTEX_DEFAULT gives an adaptive or a
   spin mutex according to the IPL. Read the IPL. An adaptive mutex may be
   taken in a soft interrupt, not in a hard one.
6. **No splx or spl calls.** A spin mutex raises the IPL by itself. New code
   uses mutex(9), not spl(9).
7. **KERNEL_LOCK.** Much code still runs under it, and code without an MPSAFE
   flag is called with it held (KERNEL_LOCK(9)). Do not report a race between
   two paths that both hold it, unless one sleeps in between.
8. **SET_ERROR().** It evaluates to its argument (sys/sys/sdt.h). A plain
   errno in older code, or in the file around the change, is not a finding.
9. **KASSERT without a run-time check.** An assertion states an invariant of
   the kernel. It is wrong only where the value comes from outside, or where the
   expression has a side effect (KASSERT(9)). `__diagused` marks a variable
   that is used only there.
10. **Style of the file.** share/misc/style asks for tabs, second level indents
    of four spaces, the return type on its own line, no parentheses around the
    return value and optional braces around a single statement. Old files
    differ. A patch follows the file it changes. A driver that lines up
    arguments with tabs is not to be reported.
11. **$NetBSD$.** The RCS line is expanded by CVS at commit. A patch neither has
    to update it nor may be faulted for leaving it. A new file has a bare
    `$NetBSD$`.
12. **Generated files.** syscalls.c, syscall.h, vnode_if.c, assym, pcidevs.h and
    the like are often regenerated in a separate commit.
13. **brelse after a failed bread.** bread() releases the buffer itself and
    sets the pointer to NULL when it fails (sys/kern/vfs_bio.c). The caller must
    not release it again.
14. **virtio_enqueue_reserve failure.** It gives the slot back itself; the
    comment above virtio_enqueue_prep() in sys/dev/pci/virtio.c says not to call
    virtio_enqueue_abort() then.

## Not to be dismissed

1. "It works on amd64": x86 has strong ordering, coherent DMA and unaligned
   access. Other ports do not.
2. "The assertion only fires with DIAGNOSTIC": the assertion says that the
   operation is wrong. Without it the mutex or the pool is used from the wrong
   context.
3. "Only root can do that": still a finding for a panic or corruption, with a
   lower severity.
4. "mkfs never writes that": a disk image can be made by hand.
5. An alloc and a free from different allocators (kmem, pool, malloc), or with
   different sizes. kmem_free(9) needs the size that was allocated, and panics
   on a mismatch with KMEM_SIZE.
6. A changed structure in sys/sys, sys/net or a driver's installed header with no
   thought for modules and old binaries.
