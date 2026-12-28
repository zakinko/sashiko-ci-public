# Severity

Reason from who can trigger it, how often, and what is lost. KASSERT(9) and
WITNESS exist only in kernels with INVARIANTS and WITNESS, which main has by
default and releases do not. When one of them is what fires, give both outcomes:
say what a release kernel does too.

## Critical

- Memory corruption or privilege escalation in the kernel reachable by an
  unprivileged user, from inside a jail or from the network; the same in a
  set-id program or a network daemon.
- Silent loss or corruption of file system data in normal use.

## High

- A panic, hang or deadlock that normal use, an unprivileged user or a removable
  device can cause. This includes a sleep, or malloc(9) with M_WAITOK, in an
  interrupt thread, a callout or an epoch section.
- Kernel memory disclosed to userland.
- An incompatible change of a system call, ioctl, sysctl, libc or on-disk ABI
  without a compat version; a changed KBI on a stable branch.
- A build failure on a Tier 1 architecture.

## Medium

- A leak, or a wrong result, on an error path that can be reached.
- A race that needs unusual timing and does not corrupt memory.
- A failure limited to one architecture, one option or one rare device.
- A build failure that needs a src.conf(5) option.

## Low

- An error path that cannot be reached in practice.
- A manual page that no longer matches the code.
- A missing ObsoleteFiles.inc entry or __FreeBSD_version bump.
- A message that claims more than the diff does.

Style alone is not a finding, unless the misleading form hides a defect. A
preference for another interface is not a finding when the one used is correct.
