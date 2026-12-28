+++
title = "General"
paths = ["*"]
+++
# General: maintainer notes

- The style guide is share/misc/style. It is descriptive for old code and
  applies to new files. Its points that touch correctness: check system calls
  against -1, cast to intmax_t and use %jd for sizes that may exceed long, use
  snprintf(3) or strlcpy(3) and not sprintf(3), parse numbers with an error
  check, no extern declarations in .c files.
- A change of behaviour, of an option or of an interface changes its manual
  page too.
- Files installed by the build are listed in distrib/sets/lists. A new file
  needs an entry; a file that goes away has its entry marked "obsolete", not
  deleted (comment at the top of distrib/sets/lists/tests/mi). The build
  compares the lists with DESTDIR (checkflist, distrib/sets/README).
- One change per commit. An unrelated clean-up in a bug fix is worth a remark
  of Low severity at most.
