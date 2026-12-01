# RWX is dead

*ReadWriteMany* (RWX) is a Kubernetes access mode: pods on several nodes mount the same volume
and write to it at the same time. Behind it is a shared file system over the network, like NFS
(the Linux cousin of a Windows file share) or a cluster file system such as CephFS.

This page is about a shared directory. The VM disks in [Piraeus](piraeus.md) also use RWX, but
as a raw block device: two nodes open the same disk only for the moment of a live migration.
No directory is shared. That stays.

Cloud-native applications do not need a shared directory. They keep files in object storage
(S3): uploads, images, reports, backups. Every pod reads and writes them through the S3 API,
from any node. See [Storage](storage.md).

Object storage is a dependency, too. But a failed S3 request is an error: the application sees
it, logs it, and tries again. A hanging NFS mount blocks the process inside the kernel. The
application cannot react, and often the pod cannot even be stopped. All pods that use the share
hang, on all nodes.

## Legacy applications

An old application that really needs a shared directory gets one from [Piraeus](piraeus.md).
Since Piraeus Operator 2.10, a PVC with `accessModes: [ReadWriteMany]` works. Piraeus exports
the volume as an NFS share, and *DRBD Reactor*, a small program on the nodes, moves the NFS
server to another node when its node goes away. It is slower than a normal volume, and it should
run on three or more nodes (DRBD *quorum*: a majority of the copies must be reachable before a
node may write). See
[ReadWriteMany volume access](https://linbit.com/drbd-user-guide/linstor-guide-1_0-en/#s-kubernetes-readwritemany-volume-access)
and the [release notes](https://github.com/piraeusdatastore/piraeus-operator/releases/tag/v2.10.0).
Use it only for these applications, and plan to move them to S3.

## Avoid Ceph and Longhorn

Do not use [Ceph](https://ceph.io/en/) or [Longhorn](https://longhorn.io/). The reason is
operational complexity:

- **Ceph** is a large distributed system of its own: monitors, managers, OSDs, and metadata
  servers for CephFS. Even with [Rook](https://rook.io/), you need someone who knows Ceph well.
- **Longhorn** has two data engines. In its default polling mode, the V2 engine keeps its CPU
  cores close to 100% busy, even when idle. *The V1 engine is slow. — Thomas, author of
  boring-infra*

Piraeus uses [DRBD](https://linbit.com/drbd/). DRBD is a mature kernel module, battle-tested
for more than 20 years. Piraeus adds LINSTOR on top, but the data path is DRBD alone. Piraeus
stays the one exception, limited to legacy workloads.

See the [Kubernetes docs on access modes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/#access-modes)
for more, or ask your favorite AI tool.
