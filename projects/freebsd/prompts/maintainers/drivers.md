+++
title = "Device drivers"
paths = ["sys/dev/", "sys/arm/", "sys/arm64/", "sys/amd64/", "sys/i386/", "sys/powerpc/", "sys/riscv/", "sys/x86/", "sys/cam/"]
symbols = ["bus_dma*", "bus_space_*", "bus_setup_intr", "bus_teardown_intr", "bus_alloc_resource*", "bus_release_resource*", "device_*", "make_dev*", "destroy_dev*", "DRIVER_MODULE", "DEVMETHOD", "virtqueue_*"]
+++
# Device drivers: maintainer notes

- **bus_dma(9).** bus_dmamap_sync() is needed before and after each transfer,
  also with BUS_DMA_COHERENT. PRE and POST operations are not mixed in one
  call. READ is device to memory, WRITE is memory to device. The POST sync comes
  before bus_dmamap_unload().
- **Deferred loads.** Without BUS_DMA_NOWAIT, bus_dmamap_load() may return
  EINPROGRESS and call back later, with the lock taken through the tag's
  lockfunc. A tag without one panics then. With BUS_DMA_NOWAIT the load can
  fail with ENOMEM. The callback looks at its error argument first, and the
  segment array is valid only inside it. The mbuf loads always imply NOWAIT.
- **Tags and maps.** The parent is bus_get_dma_tag(dev). Unload before
  bus_dmamem_free() or bus_dmamap_destroy(). The map from bus_dmamem_alloc()
  is not created or destroyed by hand. A tag with maps left is not destroyed.
- **Interrupts, BUS_SETUP_INTR(9).** A filter returns FILTER_HANDLED,
  FILTER_STRAY or FILTER_SCHEDULE_THREAD, and takes spin mutexes only. The
  ithread handler returns nothing and does not sleep. Without INTR_MPSAFE it runs
  under Giant. bus_teardown_intr() waits for the handler, so it is not called
  with a mutex that the handler takes.
- **Attach and detach.** Detach undoes attach, also when attach stopped half
  way, and may refuse with EBUSY. A failed attach does not leave a resource
  behind. bus_generic_detach() detaches and deletes the children;
  bus_detach_children() only detaches them (sys/kern/subr_bus.c). The softc is
  freed by the bus after detach.
- **cdev, make_dev(9).** Prefer make_dev_s(), which sets si_drv1 before the node
  is visible. destroy_dev() waits for threads in the driver's methods, so it is
  not called with a mutex held, nor from d_close or a cdevpriv destructor; use
  destroy_dev_sched() there.
- **ioctl.** A driver returns ENOTTY or ENOIOCTL for a command it does not
  handle; devfs turns the second into the first. The ioctl argument has been
  copied in already; pointers inside it have not.
- **Values from the device** (lengths, indices, counts) are checked before they
  are used to index an array.
- **virtio.** virtqueue_enqueue() fails with ENOSPC or EMSGSIZE and has then
  taken nothing (sys/dev/virtio/virtqueue.c). The caller still has to unload and
  to keep or free the buffer.
