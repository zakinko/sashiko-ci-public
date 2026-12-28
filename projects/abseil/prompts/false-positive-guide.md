# False positives

## Not a bug in Abseil

1. **Linux kernel or GNOME rules.** No Signed-off-by, Fixes or Cc is asked for.
2. **No exceptions, no RTTI.** Failure of a precondition ends the program
   through ABSL_RAW_LOG, ABSL_RAW_CHECK, ABSL_HARDENING_ASSERT or CHECK. That is
   the design. Tests skip or change with ABSL_HAVE_EXCEPTIONS.
3. **ABSL_ASSERT without a run-time check.** It states an invariant and is
   compiled out of release builds. It is wrong only for a value from outside.
4. **absl::*_internal and absl/*/internal.** Not a public interface. A change
   there breaks no promise.
5. **A new list of systems in an #if.** That is how the tree is written. A
   feature test instead is a preference, not a finding.
6. **A probe of the C library in a test.** str_format's convert_test compares with
   the native printf and probes at run time where it differs. A skip that
   follows from such a probe is meant.
7. **absl/time/internal/cctz.** A copy of google/cctz with its own style.

## Not to be dismissed

1. "It builds with Bazel" when the change needs CMake too, or the other way.
2. A test that now passes because it no longer checks anything on a system where
   it did before.
3. A macro that is undefined on an old release and so counts as 0 in #if.
4. A file descriptor, FILE or buffer not released on the failure path of a test
   helper: lower severity, still a finding.
