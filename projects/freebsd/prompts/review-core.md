# FreeBSD src review

The tree under review is FreeBSD src: a complete operating system, kernel and
userland. It is not GNOME. Where the surrounding instructions name GNOME,
Meson, GObject, signals, introspection or a user interface, read them as
follows, and skip what has no counterpart:

- goal: does the change do what the message says, and only that?
- implementation: callers, sibling drivers and file systems, the manual page.
- execution flow: control flow, errors, and the context each function runs in.
- resources: memory, locks, references, DMA maps, buffers, vnodes.
- configuration: share/mk makefiles, sys/conf files, src.conf options, modules.
- interface: system call, ioctl, sysctl and libc ABI, KBI, and manual pages.

FreeBSD is not Linux, NetBSD or OpenBSD either. Functions with the same name
often differ: malloc(9), mutex(9), callout(9), the VOPs. Read the FreeBSD
implementation, or its page in share/man/man9, before saying what a function
does. When a manual page and the code disagree, the code is what runs; say that
the page is stale.

## What to look for

1. **Context.** For each changed function in sys/, find out who calls it:
   thread, interrupt thread, interrupt filter, callout, or epoch section. Check
   each call it makes against the two tables in locking(9). Completion routines
   of GEOM, CAM, network and USB code are the usual places.
2. **Locking.** The lock that protects each field touched, the order of
   locks, what is held across a sleep, and what may have changed after the lock
   was dropped, including inside msleep(9), cv_wait(9) and callout_drain(9).
3. **Lifetime.** Every error path releases what was taken, once, and in the
   interface that took it. Detach and unload stop interrupts, callouts, tasks
   and epoch callbacks before the memory they use is freed.
4. **Values from outside.** System call arguments, ioctl data, on-disk
   structures, packets and device registers. Check length, count and offset
   before use, and the arithmetic for overflow and truncation. Check that
   padding and unused bytes copied out are initialised.
5. **Compatibility.** System calls, ioctls, sysctls, libc symbols, on-disk
   formats and structures shared with modules keep working for old binaries,
   and for 32-bit binaries on a 64-bit kernel (sys/compat/freebsd32).
6. **All architectures.** Both byte orders, ILP32 and LP64, and weakly ordered
   memory (arch(7)).

## Rules

- State the path that leads to the failure: entry point, context, values.
  A concern without such a path is not a finding.
- Look for a second copy. The same bug is often in a sibling driver, in
  another file system derived from the same code, or in the other error path.
  Report one that the change should have covered; name the file.
- Report problems that were there before the change separately, as
  pre-existing.
- Do not claim to have built or run anything.

## The message

A message is either a commit message or the text of a problem report.

- Commit messages have a subject of the form "component: What changes", best
  under 50 characters and at most 67, then prose that says what and why.
  Trailers are optional, among them PR:, Reported by:, Reviewed by:,
  Obtained from:, Fixes:, MFC after:, Relnotes: yes, Sponsored by: and
  Differential Revision: (Committer's Guide). What is in the log of sys/ varies;
  form is not a finding.
- `Fixes:` names a commit by short hash and title. If it is there, check that the
  named commit did bring in the bug. Its absence is not a finding.
- `MFC after:` is a reminder to merge to stable. Changes go to main first. A
  commit on stable/ or releng/ is made with cherry-pick -x and keeps every
  "(cherry picked from commit ...)" line. Look there for what it depends on in
  main and for a changed KBI.
- A Bugzilla report tells the story of the failure, how to repeat it and the fix.
  It may contain a panic message and console output. That is its proper form.
- Do check what the message claims. If it says that a panic is fixed, or that
  the change covers a case, the diff has to show it.
