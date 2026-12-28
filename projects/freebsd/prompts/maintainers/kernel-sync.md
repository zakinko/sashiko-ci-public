+++
title = "Kernel contexts and synchronization"
paths = ["sys/"]
+++
# Kernel contexts and synchronization: maintainer notes

What may be taken or done where (locking(9)):

    context            spin mtx  mutex/rw  rmlock  sx/lockmgr  sleep
    interrupt filter   yes       no        no      no          no
    interrupt thread   yes       yes       yes     no          no
    callout            yes       yes       yes     no          no
    system call        yes       yes       yes     yes         yes

    while holding      spin mtx  mutex/rw  rmlock  sx/lockmgr  sleep
    spin mutex         yes       no        no      no          no
    mutex or rwlock    yes       yes       yes     no          no
    sx or lockmgr      yes       yes       yes     yes         yes

The lock that is passed to a sleep function is dropped by it. A try operation is
always allowed. A callout with C_DIRECT_EXEC runs like a filter.

- **mutex(9).** MTX_SPIN is only for data shared with a filter or the scheduler.
  Recursion needs MTX_RECURSE. No mutex except Giant is held over copyin(9),
  uiomove(9) or another access to user memory.
- **rwlock(9), sx(9).** RA_LOCKED and SA_LOCKED without WITNESS do not show that it
  is the current thread that holds the lock shared. sx_slock_sig() and
  sx_xlock_sig() can fail. An upgrade with rw_try_upgrade() or sx_try_upgrade()
  can fail.
- **rmlock(9).** The rm_priotracker lives until the unlock. With RM_SLEEPABLE the
  writer may sleep, readers still may not.
- **lock(9).** When LK_UPGRADE fails the shared lock is lost; LK_TRYUPGRADE
  keeps it. LK_INTERLOCK returns with the interlock released.
- **sleep(9), condvar(9).** Check the condition in a loop. PDROP leaves the lock
  released. PCATCH and the _sig variants return EINTR or ERESTART, a timeout
  EWOULDBLOCK, and these have to reach the caller. All waiters of a condvar use
  the same lock.
- **callout(9).** callout_stop() returns 0 when the handler is running and cannot
  be stopped. Before freeing, use callout_drain(), without a lock that the
  handler takes. With callout_init_mtx() the lock is held at callout_reset() and
  callout_stop().
- **taskqueue(9).** taskqueue_cancel() returns EBUSY for a running task;
  taskqueue_drain() does not stop the task from being queued again, so stop the
  source first. Tasks of taskqueue_thread may sleep; those of a queue made with
  taskqueue_create_fast() are queued from a filter.
- **epoch(9).** No sleep in a section, and only non-sleepable locks in a
  preemptible one. No epoch_wait() inside a section of the same epoch. The writer
  unlinks with the CK_ macros, then frees after epoch_wait_preempt() or in
  epoch_call(). An entry that readers can see is not changed in place.
  epoch_drain_callbacks() comes before the callbacks' data or code goes away.
- **smr(9).** No blocking lock in a read section. Memory comes from a zone with
  uma_zalloc_smr() and uma_zfree_smr().
- **atomic(9).** _acq is for loads, _rel for stores, and each needs its partner.
  A plain atomic_cmpset orders nothing on arm64.
- **refcount(9).** refcount_release() is true for the last reference.
  refcount_acquire() needs a reference that is already held; a lookup without
  one uses refcount_acquire_if_not_zero().
