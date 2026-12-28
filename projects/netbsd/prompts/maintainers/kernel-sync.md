+++
title = "Kernel contexts and synchronization"
paths = ["sys/"]
+++
# Kernel contexts and synchronization: maintainer notes

What may be called where (locking(9)):

    interface     thread  softint  hard interrupt
    condvar       yes     partly   no
    mutex         yes     depends  depends
    rwlock        yes     yes      no
    pserialize    yes     yes      no
    psref         yes     yes      no
    localcount    yes     yes      no
    softint       yes     yes      yes
    workqueue     yes     yes      yes

- **mutex(9).** The IPL given to mutex_init() decides. IPL_NONE and IPL_SOFT*
  give an adaptive mutex, which a hard interrupt handler cannot take. IPL_VM,
  IPL_SCHED and IPL_HIGH give a spin mutex; its holder must not sleep and must
  not take an adaptive mutex or an rwlock. mutex_owned() is for assertions only,
  and must not be used to assert that a spin mutex is not held.
- **rwlock(9).** Taking a read lock twice in one thread can deadlock, because a
  waiting writer has priority.
- **condvar(9).** Wait in a loop that checks the condition: wakeups can be
  spurious. The interlock is held or was just released at cv_signal(). A timeout
  of 0 ticks in cv_timedwait() means no timeout. cv_wait_sig() and
  cv_timedwait_sig() return ERESTART or EINTR, which has to reach the caller.
  "partly" above: a soft interrupt may signal, but may not wait (softintr(9)).
- **softint.** May block briefly on an adaptive mutex or rwlock, not on a
  condition variable and not for memory. So no lock that a softint takes may be
  held for long by a thread (softintr(9)).
- **callout(9).** Runs at IPL_SOFTCLOCK. callout_stop() does not wait for a
  running handler; before freeing, use callout_halt() and then
  callout_destroy(). callout_halt() must not be called with a lock held that
  the handler takes, except the one given as interlock, and everything guarded by
  that lock may have changed when it returns.
- **workqueue(9).** A work must not be enqueued again before its function was
  called. The queue is empty before workqueue_destroy().
- **pserialize(9).** The read section must not sleep, and no pointer from it is
  used afterwards without another kind of reference. The writer unlinks, calls
  pserialize_perform() in thread context, then frees.
- **psref(9).** The LWP is bound to its CPU (curlwp_bind(9)) while it holds one.
  The target is unlinked and pserialize_perform() called before
  psref_target_destroy().
- **percpu(9).** No sleep between percpu_getref() and percpu_putref(), not even
  on an adaptive mutex.
- **xcall(9).** xc_broadcast() is not called from interrupt context.
- **Lockless access.** atomic_store_release() pairs with
  atomic_load_acquire() or atomic_load_consume() (atomic_loadstore(9)); a
  membar_ops(3) barrier needs its partner on the other side, and a comment that
  names it. 64-bit atomic loads need __HAVE_ATOMIC64_LOADSTORE.
- **KERNEL_LOCK(9).** Dropped whenever the thread sleeps, including in
  mutex_enter() of an adaptive mutex. New code should not use it. Setting an
  MPSAFE flag (CALLOUT_MPSAFE, SOFTINT_MPSAFE, WQ_MPSAFE, KTHREAD_MPSAFE,
  PCI_INTR_MPSAFE, D_MPSAFE) is right only if all that the handler touches has
  its own lock.
