+++
title = "Kernel ABI, KBI, modules and privileges"
paths = ["sys/sys/", "sys/compat/", "sys/modules/", "sys/conf/", "sys/kern/syscalls.master", "sys/net/", "sys/netinet/", "sys/netinet6/", "lib/libsys/"]
symbols = ["DECLARE_MODULE", "MODULE_*", "DRIVER_MODULE", "_IOR", "_IOW", "_IOWR", "SYSCTL_*", "sysctl_*", "freebsd32_*", "priv_check*", "prison_*"]
+++
# Kernel ABI, KBI, modules and privileges: maintainer notes

- **System calls.** A new one goes to the end of sys/kern/syscalls.master. A
  changed one gets a new number and the old entry becomes COMPATn. An entry has
  CAPENABLED if it is allowed in capability mode, and _Contains_ annotations for
  types that differ in 32 bits (head of the file).
- **32-bit binaries on 64-bit kernels.** A system call or ioctl with a long, a
  pointer, a time_t or a 64-bit member needs its part in
  sys/compat/freebsd32 or a check of SV_ILP32. On i386 time_t has 32 bits and
  64-bit members are aligned to 4 bytes.
- **KBI.** On main a change that modules can see raises __FreeBSD_version in
  sys/sys/param.h. Whether to do it is up to the committer; mention it at Low. On
  a stable branch the KBI must stay: no member inserted, no signature changed.
- **module(9).** The handler gets MOD_LOAD, MOD_QUIESCE, MOD_UNLOAD and
  MOD_SHUTDOWN, and returns EOPNOTSUPP for others. MOD_QUIESCE refuses when busy.
  An unload that fails must not have undone half of it.
- A new kernel source is listed in sys/conf/files and in the Makefile of its
  module, if there is one.
- **sysctl(9).** A SYSCTL_PROC handler without CTLFLAG_MPSAFE runs under Giant.
  A handler uses sysctl_handle_int() or the like and checks req->newptr and the
  new value before it stores it.
- **Privileges** go through priv_check(9) with a specific PRIV_ constant, not a
  check of uid 0. A new constant is added; none is renumbered. A privilege is
  refused in a jail unless prison_priv_check() lists it.
- **Copying structures out.** Clear them first; padding leaks kernel memory.
