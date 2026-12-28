+++
title = "Tests"
paths = ["tests/", "bin/*/tests/", "sbin/*/tests/", "usr.bin/*/tests/", "usr.sbin/*/tests/", "lib/*/tests/", "libexec/*/tests/"]
symbols = ["ATF_*", "atf_*"]
+++
# Tests: maintainer notes

- Tests are run by Kyua, mostly ATF programs. Those of one program or library are
  in tests/ next to its source, those of the kernel and of several parts in
  the top tests/ directory (tests/README). They are installed in /usr/tests.
- A case that is not registered never runs: ATF_TP_ADD_TC() in C,
  atf_add_test_case in sh.
- A test is listed in the Makefile of its directory. A new directory is also in
  etc/mtree/BSD.tests.dist and in the parent's TESTS_SUBDIRS.
- A known bug is marked with atf_tc_expect_fail() or atf_expect_fail. The case
  fails once the bug is fixed, so the fix removes the mark in the same change.
- A test that needs root, a program, a module or a disk says so with
  require.user, require.progs or a skip, and cleans up in a cleanup routine.
  Memory disks and jails left behind break the next run.
- The absence of a test in a driver fix is not a finding.
