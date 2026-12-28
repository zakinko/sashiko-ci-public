+++
title = "GEOM"
paths = ["sys/geom/", "lib/geom/", "sbin/geom/"]
symbols = ["g_*", "bio_*", "BIO_*", "biodone", "biowait"]
+++
# GEOM: maintainer notes

- g_new_bio(9) and g_clone_bio(9) can return NULL; g_alloc_bio() and
  g_duplicate_bio() wait and cannot. The start and done routines run in the
  g_down and g_up threads or directly in the caller, and do not sleep, so they
  use the first two and answer ENOMEM.
- Each bio is delivered once, with g_io_deliver(). A bio that was cloned is
  finished when all its children have come back; an error in one of them reaches
  the parent, together with bio_completed.
- The topology lock is an sx. It is held to create, attach, detach and destroy,
  and for g_access(9), and it is not taken in the I/O path.
- After an orphan event requests may still be on their way. A consumer closes with
  g_access() before g_detach(), and detaches only when nothing is outstanding.
- A class handles or refuses BIO_DELETE, BIO_FLUSH and BIO_GETATTR; the default is
  EOPNOTSUPP. A BIO_FLUSH that is dropped loses data at a power failure.
- Metadata read by a taste routine comes from any disk that is plugged in. Check
  every number in it.
