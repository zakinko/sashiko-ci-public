+++
title = "Network stack and mbufs"
paths = ["sys/net/", "sys/netinet/", "sys/netinet6/", "sys/netpfil/", "sys/netipsec/", "sys/netlink/", "sys/net80211/", "sys/dev/virtio/network/"]
symbols = ["m_*", "mtod", "mtodo", "if_*", "NET_EPOCH_*", "CURVNET_*", "VNET*"]
+++
# Network stack and mbufs: maintainer notes

- **mbuf(9).** m_pullup() and m_copyup() free the chain and return NULL when they
  fail. On success every pointer into the old chain is stale. The length asked for
  is at most MHLEN and is compared with m_pkthdr.len first.
- m_defrag() and m_collapse() leave the chain with the caller when they fail.
  m_unshare() frees it.
- Data is written only if M_WRITABLE() says so; a shared cluster is not.
- Allocation in the receive or transmit path uses M_NOWAIT and can fail.
- **epoch(9).** Interface and address lists are read inside NET_EPOCH_ENTER().
  A pointer from such a list is used after the exit only with a reference. No
  sleep and no M_WAITOK inside.
- **VNET(9).** A virtualised variable needs curvnet. Callouts, tasks and event
  handlers set it with CURVNET_SET() and restore it in the same block, on each
  way out. State of a vnet is freed in VNET_SYSUNINIT().
- Header fields are in network byte order. Lengths from a packet are checked
  against the mbuf before use.
