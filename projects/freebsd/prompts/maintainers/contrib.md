+++
title = "Contributed code"
paths = ["contrib/", "crypto/", "sys/contrib/", "sys/crypto/", "cddl/contrib/"]
+++
# Contributed code: maintainer notes

- Most code here has another maintainer upstream and keeps its own style. Do not
  ask for style(9). Changes that are not needed on FreeBSD are avoided, because
  they make the next import harder (Committer's Guide).
- A local change should be small and also go upstream. The makefiles that build it
  are outside these directories and are FreeBSD's own.
- For an import, review the local differences and the build glue, not the
  imported release.
- sys/contrib/openzfs is OpenZFS with its own porting layer; Linux-looking names
  there have the behaviour of that layer.
