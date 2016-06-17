# Theoretical Crumbs

### User Space

The Linux kernel uses UIDs and GIDs to identify users and detemine their access rights. Mapping UIDs and
GIDs to identifiers is handled in userspace by the OS. Because of this, UIDs in the container are the same as UIDs on the host, but users and groups created inside containers do not propogate to the host. A side effect of this is that access permissions can get confus‐ing; files can appear to be owned by different users inside and out‐side of containers.


Make sure you set a user to run the process because user space is shared between the host and the container. However a user created inside the container does not propagate to the host (Maybe fixed in the latest version).
