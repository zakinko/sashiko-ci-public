+++
title = "Userland"
paths = ["bin/", "sbin/", "usr.bin/", "usr.sbin/", "lib/", "libexec/", "games/", "common/lib/", "include/", "share/mk/"]
+++
# Userland: maintainer notes

- share/misc/style: setprogname() at the start of main(), getopt(3) with sorted
  options, err(3) and warn(3), getprogname() in usage, EXIT_SUCCESS and
  EXIT_FAILURE. Options are also in usage() and the manual page.
- Libraries check arguments that are plainly invalid with _DIAGASSERT(3). It may
  only log, so the code after it still runs.
- libc must not pull a public non-standard name into a standard program.
  lib/libc/include/namespace.h maps such names to an underscore form, with
  __weak_alias for the public one.
- A new symbol raises the minor number in lib/<name>/shlib_version, and the set
  lists follow (comment at the top of lib/libc/shlib_version). Removing or
  changing one needs the major number, which libc avoids: the old version stays
  in lib/libc/compat and the new one is renamed (versioningsyscalls(9)).
- reallocarr(3) returns an error number and leaves the pointer alone on
  failure; it is not realloc(3).
- Tools built on the host (src/tools) have to compile on other systems; look
  for HAVE_NBTOOL_CONFIG_H.
- Set-id programs and daemons: file names, environment and network data are
  not trusted.
