+++
title = "Kernel ABI, modules, compat and rump"
paths = ["sys/sys/", "sys/compat/", "sys/modules/", "sys/rump/", "sys/kern/syscalls.master", "sys/net/", "sys/netinet/", "sys/netinet6/"]
symbols = ["MODULE", "_IOR", "_IOW", "_IOWR", "SYSCTL_*", "sysctl_*", "compat_*", "netbsd32_*", "rump_*", "kauth_*"]
+++
# Kernel ABI, modules, compat and rump: maintainer notes

- **System calls** are versioned, not changed: the old one goes to sys/compat,
  the new one gets a new number and a renamed libc stub (versioningsyscalls(9)).
  The same care is due to structures used by ioctl and sysctl.
- **32-bit binaries on 64-bit kernels.** A new or changed system call or ioctl
  with a long, a pointer or a 64-bit member needs its part in
  sys/compat/netbsd32.
- **Version number.** A change of a kernel interface or structure that modules
  use raises __NetBSD_Version__ in sys/sys/param.h on -current. Commits say so,
  e.g. "Bump version to 11.99.12 because this changes some net80211 structs".
  Whether to do it is up to the committer; mention it at Low.
- **Modules.** modcmd implements INIT and FINI and returns ENOTTY for other
  commands. If FINI fails the module stays loaded, so it must not have undone half
  of it (module(9)).
- **Rump.** Kernel sources are also linked into rump kernels, from the source
  lists in sys/rump. A new file or a new dependency in a source used there needs a
  matching entry. Kernel symbols get the prefix rumpns_ there
  (sys/rump/README.compileopts).
- **Authorization** goes through kauth(9) with a specific action, not a check
  of uid 0. KAUTH_GENERIC_ISSUSER is discouraged. Listeners may sleep, so no lock
  is held in the call.
- **Copying structures out.** Clear them first; padding leaks kernel memory.
