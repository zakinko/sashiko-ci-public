+++
title = "Third-party code"
paths = ["external/", "sys/external/", "crypto/external/"]
+++
# Third-party code: maintainer notes

- Code under a dist/ directory has another maintainer (external/README,
  doc/3RDPARTY). It keeps its own style. A local change should be small and also
  go to its maintainer. Do not ask for NetBSD style there.
- The makefiles that build it are outside dist/ and are NetBSD's own.
- An import is recorded in doc/3RDPARTY and doc/CHANGES. Review local
  differences and the build glue, not the imported release.
- sys/external/bsd/drm2 is Linux code on a compatibility layer. Linux names there
  are the layer's, with NetBSD's behaviour below them.
