# RWX is dead

*ReadWriteMany* (RWX) is a Kubernetes access mode: pods on several nodes mount the same volume
and write to it at the same time. Behind it is a shared file system over the network, like NFS
or a cluster file system.

Cloud-native applications do not need it. They keep files in object storage (S3): uploads,
images, reports, backups. Every pod reads and writes them through the S3 API, from any node.
No pod shares a directory with another pod. See [Storage](storage.md).

A shared file system is a dependency for every pod that uses it. When it is slow or hangs, all
of these pods are slow or hang, on all nodes.

## Legacy applications

An old application that really needs a shared directory gets one from [Piraeus](piraeus.md).
Since LINSTOR Operator 2.10, a PVC with `accessModes: [ReadWriteMany]` works: under the hood
it uses NFS and DRBD Reactor, see
[ReadWriteMany volume access](https://linbit.com/drbd-user-guide/linstor-guide-1_0-en/#s-kubernetes-readwritemany-volume-access).
Use it only for these applications, and plan to move them to S3.

## Avoid Ceph and Longhorn

Do not use [Ceph](https://ceph.io/en/) or [Longhorn](https://longhorn.io/). Both make network
storage the normal case for every pod, and that is what these pages avoid.

See the [Kubernetes docs on access modes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/#access-modes)
for more, or ask your favorite AI tool.
