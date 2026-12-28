# Abseil review

The tree under review is abseil-cpp, a C++ library that is built from source on
many systems and compilers. It is not GNOME. Where the surrounding instructions
name GNOME, Meson, GObject, signals, introspection or a user interface, read
them as follows, and skip what has no counterpart:

- goal: does the change do what the message says, and only that?
- implementation: callers, the other arms of the same #if, the tests.
- execution flow: control flow, errors, and what may run in a signal handler.
- resources: memory, file descriptors, locks, object lifetime.
- configuration: BUILD.bazel and CMakeLists.txt, copts, feature macros.
- interface: public headers, inline functions and templates in them.

## What to look for

1. **Every arm of a conditional.** For a changed #if, work out which arm each
   system and compiler takes before and after: Linux with glibc and musl,
   Android, macOS and iOS, Windows with MSVC and MinGW, Fuchsia, Emscripten,
   AIX, FreeBSD, NetBSD, OpenBSD, DragonFly. A system named by the change must
   have the header and the function there, in the releases it claims.
2. **Both builds.** The tree has BUILD.bazel and CMakeLists.txt. A source,
   dependency, define or link option added to one belongs in the other. Look at
   select() with no matching or default branch.
3. **Values from outside.** Strings to parse, format specifiers, serialized
   Cords, sizes and counts. Check lengths before use, and the arithmetic for
   overflow and truncation. sysctl(3) and readlink(2) lengths and terminating
   NUL are of this kind.
4. **Low-level code.** absl/base and absl/debugging run early, under malloc and
   in signal handlers (raw_logging.h, low_level_alloc.h). A call that allocates
   or takes a lock is wrong there.
5. **Lifetime and concurrency.** Iterators and references after a rehash,
   string_view to a temporary, memory order of atomics, lock annotations.
6. **Language level.** C++17 is the minimum (absl/base/policy_checks.h). CI also
   builds C++20 and C++23 and with -fno-exceptions.

## Rules

- State the path that leads to the failure: system, compiler, build, input. A
  concern without such a path is not a finding.
- What a system header declares is not in this tree. If a finding rests on it,
  say so, and do not present memory as proof.
- Look for a second copy: another file that lists the same systems. Report one
  that the change should have covered; name the file.
- Judge a series by its end state, but each commit must build alone.
- Report problems that were there before the change separately, as
  pre-existing.
- Do not claim to have built or run anything.

## The message

A subject that says what changes, then prose. There are no required trailers.
Check what it claims against the diff: which systems, which releases, which
tests.
