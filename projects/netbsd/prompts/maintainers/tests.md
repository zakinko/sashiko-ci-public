+++
title = "Tests"
paths = ["tests/"]
symbols = ["ATF_*", "atf_*"]
+++
# Tests: maintainer notes

- Tests are ATF programs in tests/, at the place that mirrors the source tree
  (tests/README). Names begin with t_, helpers with h_.
- C: ATF_TC with head and body, registered with ATF_TP_ADD_TC. A case that is
  not registered never runs (atf-c-api(3)).
- A known bug is marked with atf_tc_expect_fail() or atf_expect_fail and the PR
  number. The case fails once the bug is fixed, so the fix removes the mark
  in the same change (atf-c-api(3)).
- Kernel code is often tested in a rump kernel, without root. A test that needs
  root, a program or a device says so with require.user, require.progs or a skip
  (atf-test-case(4)).
- The default timeout is 300 seconds. A race test needs a bound of its own.
- A new test needs its Makefile entry and lines in distrib/sets/lists/tests/mi,
  with those for the debug files in distrib/sets/lists/debug/mi.
- The absence of a test in a driver fix is not a finding.
