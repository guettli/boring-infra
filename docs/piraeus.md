# Piraeus: storage for legacy workloads

Cloud-native applications do not need Piraeus. They are stateless. Stateful services, like
databases, copy their own data to other nodes, on local disks (see [Storage](storage.md)).

A legacy workload that needs a VM is different. [KubeVirt](https://kubevirt.io/) runs the VM in
Kubernetes, like a pod. But the VM keeps its data on its own disk, and that disk must not get
lost when a node goes away.

[Piraeus Datastore](https://piraeus.io/) gives the VM such a disk. It runs
[LINSTOR](https://linbit.com/linstor/) and [DRBD](https://linbit.com/drbd/) in Kubernetes:

- **Replicated block storage.** The VM gets a raw disk, not a file share. DRBD copies it, block
  by block, to the local disks of other nodes. Every write lands on all copies.
- **Managed by Kubernetes.** The VM asks for a disk with a *PersistentVolumeClaim* (PVC).
  LINSTOR creates the copies on the nodes and keeps track of them.
- **Only local access.** Set `linstor.csi.linbit.com/allowRemoteVolumeAccess: "false"` in the
  StorageClass. Then a VM runs only on a node that has a copy of its disk. It never uses a copy
  on another node over the network.
- **When a node goes away**, KubeVirt starts the VM again on a node with a copy of its disk.
- **Drain without downtime.** For the weekly reboot (see [Drain and reboot](drain.md)),
  KubeVirt *live-migrates* the running VM to the other node that has a copy of its disk. This
  needs three things: the disk is a *ReadWriteMany* block volume (two nodes may open it at
  once), DRBD allows two primaries (`DrbdOptions/Net/allow-two-primaries: "yes"` in the
  StorageClass), and the VM has `evictionStrategy: LiveMigrate`. The
  [Piraeus example for KubeVirt](https://github.com/piraeusdatastore/linstor-csi/blob/master/examples/kubevirt/README.md)
  (an older one) shows the first two; add the local-access parameter above to its StorageClass.

Use it only for these VMs, and for the shared directories of legacy applications (see
[RWX is dead](rwx.md)). Everything else follows the rule: no shared network storage.

See the [Piraeus docs](https://piraeus.io/docs/stable/) and the
[KubeVirt docs](https://kubevirt.io/user-guide/) for more, or ask your favorite AI tool.
