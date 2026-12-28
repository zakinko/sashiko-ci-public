+++
title = "Device drivers"
paths = ["sys/dev/", "sys/arch/", "sys/rump/dev/"]
symbols = ["bus_dma*", "bus_space_*", "config_*", "CFATTACH_*", "device_*", "biodone", "softint_*"]
+++
# Device drivers: maintainer notes

- **bus_dma(9).** bus_dmamap_sync() is needed before and after each transfer,
  also with BUS_DMA_COHERENT. PRE and POST operations are not mixed in one
  call. READ and WRITE are seen from host memory: a device writing to memory is
  a READ. bus_dmamap_unload() does no sync, so the POST sync comes first.
  BUS_DMA_NOWAIT is needed where sleeping is not allowed, and then the load can
  fail.
- **Mapping lifetime.** A map is unloaded on each path after a successful load,
  and before the memory is freed.
- **autoconf(9), driver(9).** Attach runs before interrupts are enabled; work that
  needs them goes to config_interrupts(). A detach function undoes attach
  also when attach stopped half way. config_detach() runs in thread context,
  config_deactivate() in interrupt context.
- **Interrupt handlers** return 0 if the interrupt was not theirs, 1 if it was
  (driver(9)). At IPL_VM the kernel lock is held unless PCI_INTR_MPSAFE was
  set (pci_intr(9)).
- **Block devices.** Strategy and completion set b_error and b_resid, then call
  biodone() exactly once (bufferio(9)). The completion usually runs in
  interrupt context. biowait() is not used with B_ASYNC or b_iodone.
- **ioctl.** A driver returns EPASSTHROUGH for a command it does not handle
  (errno(9)). Data in the ioctl argument has been copied in already; pointers
  inside it have not.
- **Values from the device** (lengths, indices, counts) are checked before they
  are used to index an array.
- **virtio.** The order of calls is in the comment above virtio_enqueue_prep()
  in sys/dev/pci/virtio.c: abort the slot after a failed load, only unload after
  a failed reserve.
