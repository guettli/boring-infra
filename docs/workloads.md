# Workloads

Everything runs in Kubernetes, and Kubernetes needs no extras for it.

- **There is no workload outside Kubernetes.** No service runs "just on that one server".
- **No workload in VMs.** If a legacy workload really needs a VM, [KubeVirt](https://kubevirt.io/)
  runs it, managed by Kubernetes like a pod.
- **No service mesh.** A service mesh, like Istio, puts an extra proxy next to every pod for
  encryption and traffic control. You do not need it. Kubernetes networking with the network
  plugin [Cilium](https://cilium.io/) is enough.

See the [Cilium docs](https://docs.cilium.io/) and the
[KubeVirt docs](https://kubevirt.io/user-guide/) for more, or ask your favorite AI tool.
