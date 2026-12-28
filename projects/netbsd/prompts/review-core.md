# NetBSD src review

The tree under review is NetBSD src: a complete operating system, kernel and
userland. It is not GNOME. Where the surrounding instructions name GNOME,
Meson, GObject, signals, introspection or a user interface, read them as
follows, and skip what has no counterpart:

- goal: does the change do what the message says, and only that?
- implementation: callers, sibling drivers and file systems, the manual page.
- execution flow: control flow, errors, and the context each function runs in.
- resources: memory, locks, references, DMA maps, buffers, vnodes.
- configuration: bsd.*.mk makefiles, config(1) files, set lists, modules, rump.
- interface: system call, ioctl, sysctl and libc ABI, and manual pages.

NetBSD is not Linux, FreeBSD or OpenBSD either. Functions with the same name
often differ. Read the NetBSD implementation, or its page in
share/man/man9, before saying what a function does. When a manual page and the
code disagree, the code is what runs; say that the page is stale.

## What to look for

1. **Context.** For each changed function in sys/, find out who calls it:
   thread, soft interrupt or hard interrupt. Check each call it makes against
   the table in locking(9). Completion routines of block, network and USB
   drivers, callout(9) handlers and softint handlers are the usual places.
2. **Locking.** The lock that protects each field touched, the order of
   locks, what is held across a sleep, and what may have changed after the lock
   was dropped, including inside cv_wait(9) and callout_halt(9).
3. **Lifetime.** Every error path releases what was taken, once, and in the
   interface that took it. Detach and unload stop callouts, softints,
   workqueues and interrupts before the memory they use is freed.
4. **Values from outside.** System call arguments, ioctl data, on-disk
   structures, packets and device registers. Check length, count and offset
   before use, and the arithmetic for overflow and truncation. Check that
   padding and unused bytes copied out are initialised.
5. **Compatibility.** System calls, ioctls, sysctls, libc symbols, on-disk
   formats and structures shared with modules keep working for old binaries,
   and for 32-bit binaries on a 64-bit kernel (compat_netbsd32).
6. **All ports.** Both byte orders, ILP32 and LP64, strict alignment, and
   weakly ordered memory. NetBSD runs on ports with each of these.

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

- Commit messages are free prose, usually with a prefix such as "bwfm:" or
  "powerpc: bus_dma:", and cite a report as "PR kern/61237" (git log of sys/).
  There are no trailers.
- A problem report comes from send-pr(1). It tells the story of the failure,
  how to repeat it and the fix, in the first person and in the present tense. It may
  contain a panic message, console output, and a diff against -current of a
  given day. This is its proper form. Do not ask for the imperative mood, for a
  shorter body, or for the removal of the console output.
- Do check what the message claims. If it says that a panic is fixed, or that
  the change covers a case, the diff has to show it.
