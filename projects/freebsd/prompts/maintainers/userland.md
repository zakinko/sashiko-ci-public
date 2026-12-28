+++
title = "Userland"
paths = ["bin/", "sbin/", "usr.bin/", "usr.sbin/", "lib/", "libexec/", "include/", "share/mk/", "stand/"]
+++
# Userland: maintainer notes

- style(9): getopt(3) with sorted options, err(3) and warn(3) and not a private
  copy, usage() that agrees with the manual page.
- Shell scripts of the base system are for sh(1), not bash.
- A new public symbol of libc goes in the Symbol.map of its directory, under the
  current version of lib/libc/Versions.def. A symbol of a version that was in a
  release is not removed or changed; the new one gets a new version and the old
  one stays as a compat symbol. System call stubs are in lib/libsys.
- Other libraries raise SHLIB_MAJOR for an incompatible change, and the old
  file gets its line in ObsoleteFiles.inc.
- What is optional is guarded by MK_ in the makefiles, with the option in
  share/mk/src.opts.mk and a description in tools/build/options.
- Programs built early in buildworld run on the build host, which may be an older
  release or another system (tools/build).
- A program that enters capability mode opens what it needs before
  cap_enter(2); libraries that open files later fail there.
- Set-id programs and daemons: file names, environment and network data are
  not trusted.
