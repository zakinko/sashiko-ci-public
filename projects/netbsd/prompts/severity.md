# Severity

Reason from who can trigger it, how often, and what is lost. A kernel with
DIAGNOSTIC panics where a kernel without it goes on, so give both outcomes when
a KASSERT(9) is what fires: say what happens without the assertion too.

## Critical

- Memory corruption or privilege escalation in the kernel reachable by an
  unprivileged user or from the network; the same in a set-id program or a
  network daemon.
- Silent loss or corruption of file system data in normal use.

## High

- A panic, hang or deadlock that normal use, an unprivileged user or a removable
  device can cause. This includes a sleeping call, or kmem_free(9), in
  interrupt context.
- Kernel memory disclosed to userland.
- An incompatible change of a system call, ioctl, sysctl, libc or on-disk ABI
  without a compat version.
- A build failure on a common port.

## Medium

- A leak, or a wrong result, on an error path that can be reached.
- A race that needs unusual timing and does not corrupt memory.
- A failure limited to one port, one option or one rare device.
- A missing set list entry, which makes checkflist and so the build fail.

## Low

- An error path that cannot be reached in practice.
- A manual page that no longer matches the code.
- A message that claims more than the diff does.

Style alone is not a finding, unless the misleading form hides a defect. A
preference for another interface is not a finding when the one used is correct.
