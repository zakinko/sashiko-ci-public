+++
title = "Kernel memory and access to user memory"
paths = ["sys/vm/", "sys/kern/kern_malloc.c"]
symbols = ["M_*", "mallocarray", "contigmalloc*", "MALLOC_DEFINE", "uma_*", "copyin*", "copyout*", "uiomove*", "fuword*", "fueword*", "suword*", "casueword*", "fubyte", "subyte"]
+++
# Kernel memory and access to user memory: maintainer notes

This is about sys/. In userland malloc(3) applies.

- malloc(9) takes exactly one of M_WAITOK and M_NOWAIT; it is asserted in
  sys/kern/kern_malloc.c. M_WAITOK can sleep: not in an interrupt thread, a
  callout or an epoch section, and not under a mutex or rwlock.
- Neither malloc() nor free() is called in a filter, in a critical section or
  under a spin mutex. Neither is called with a vnode interlock held (malloc(9)).
- mallocarray() checks the product for overflow. With M_NOWAIT it then returns
  NULL, with M_WAITOK it panics, so a count from outside needs its own limit.
  M_WAITOK with an unlimited size from outside is a denial of service.
- malloc() does not clear memory. Memory that reaches userland or a disk has
  M_ZERO, or every byte is set, padding too. Secrets go away with zfree().
- When realloc() fails the old block stays; reallocf() frees it.
- uma(9): an item goes back to the zone it came from, and all of them before
  uma_zdestroy(). UMA_ZONE_ZINIT clears a new slab, not each allocation; use
  M_ZERO.
- copyin(9) and copyout(9) return 0 or EFAULT. copyinstr() returns
  ENAMETOOLONG when the string does not fit. The result is checked. They can
  sleep; the _nofault variants do not, and fail if the page is not resident.
- fueword(9), suword(9) and casueword(9) return -1 on a fault, not an errno; the
  caller turns it into EFAULT. casueword() returns 1 when the store did not
  happen, also without a mismatch, and a retry reads the value again. fuword()
  cannot tell a fault from the value -1.
- Data read twice from user memory can change between the two reads.
- uiomove(9) returns an errno and may have moved part of the data.
