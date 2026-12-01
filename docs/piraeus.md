# Piraeus: disks for VMs

Cloud-native applications do not need Piraeus. They are stateless, and stateful services copy
their own data to other nodes, on local disks (see [Storage](storage.md)).

A legacy workload that needs a VM is different. [KubeVirt](https://kubevirt.io/) runs the VM in
Kubernetes, like a pod. But the VM keeps its data on its own disk, and that disk must not get
lost when a node goes away.

[Piraeus Datastore](https://piraeus.io/) gives the VM such a disk:

- **Replicated block storage.** [DRBD](https://linbit.com/drbd/) copies the disk, block by
  block, to the local disks of other nodes. Every write lands on all copies.
- **Managed by Kubernetes.** The VM asks for a disk with a *PersistentVolumeClaim* (PVC).
  Piraeus creates the copies on the nodes and keeps track of them.
- **When a node goes away**, KubeVirt starts the VM on a node with a copy of its disk.

Use it only for these VMs. Everything else follows the rule: no shared network storage.

See the [Piraeus docs](https://piraeus.io/docs/stable/) and the
[KubeVirt docs](https://kubevirt.io/user-guide/) for more, or ask your favorite AI tool.
