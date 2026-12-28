+++
title = "Kernel memory"
paths = ["sys/uvm/", "sys/kern/subr_kmem.c", "sys/kern/subr_pool.c"]
symbols = ["kmem_*", "pool_*", "uvm_km_*", "KM_SLEEP", "KM_NOSLEEP", "copyin", "copyout", "copyinstr", "copyoutstr", "uiomove", "ufetch_*", "ustore_*"]
+++
# Kernel memory: maintainer notes

- kmem_alloc(), kmem_zalloc() and kmem_free() must not be called from a hard
  interrupt, a soft interrupt or a callout (kmem(9), CAVEATS). All three assert
  !cpu_intr_p() and !cpu_softintr_p() in sys/kern/subr_kmem.c. This holds for
  the free as well: memory allocated in a thread and freed in a completion
  handler needs kmem_intr_alloc() and kmem_intr_free(), or a pool_cache(9).
- kmem_alloc() and kmem_free() are kmem_intr_alloc() and kmem_intr_free() with the
  context assertions in front (sys/kern/subr_kmem.c). Memory from one may be freed
  by the other without harm; using the same pair throughout is only clearer.
- kmem_free() takes the size that was allocated. kmem_alloc(0) and freeing NULL
  are illegal. An array size from outside needs an overflow check first.
- KM_SLEEP under a mutex or rwlock is discouraged; it is a real problem if a soft
  interrupt can take that lock, and a bug under a spin mutex (kmem(9), NOTES).
- kmem_alloc() does not clear memory. Memory that reaches userland or a disk
  comes from kmem_zalloc(), or every byte is set, padding too (kmem(9),
  SECURITY CONSIDERATIONS).
- pool_cache_init() takes the highest IPL that uses the pool. Objects of a
  PR_PSERIALIZE pool are not freed in interrupt context (pool_cache(9)).
- malloc(9) is deprecated (spl(9)). Old code may keep it; its use there is not
  a finding.
- copyin(9), copyout(9), ufetch(9) and uiomove(9) return an error that must be
  checked. They can fault and sleep, so not under a spin mutex and not in
  interrupt context. copyinstr() returns ENAMETOOLONG when the string does not
  fit. uiomove() copies the lesser of n and uio_resid.
