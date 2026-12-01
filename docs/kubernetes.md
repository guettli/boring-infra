# Kubernetes

## Even on a single machine { #single-machine }

Do you run services in containers? Use Kubernetes, even if you have only one machine. It is
much better than Docker or Podman:

- **You describe the state, Kubernetes keeps it.** YAML files say what should run. That is
  exactly what [GitOps](gitops.md) needs: Flux or Argo CD apply them from the repository. The
  smallest unit is a *pod*: one or more containers that Kubernetes starts and stops together.
- **It heals itself.** A crashed container is restarted, a failed health check takes it out of
  traffic, an update rolls out without downtime.
- **One way for everything.** The same `kubectl`, the same YAML files and Helm charts work on
  one machine and on a big cluster. Certificates, ingress and monitoring come as ready-made
  packages.

For a single machine, use [k3s](https://k3s.io/): one small binary, a complete Kubernetes,
ready for production. See the [k3s quick start](https://docs.k3s.io/quick-start).

For a real cluster with several machines, use [RKE2](https://docs.rke2.io/) with
[Cilium](https://cilium.io/) as the network plugin (`cni: cilium` in RKE2's
`/etc/rancher/rke2/config.yaml`). RKE2 comes from the same people as k3s and works the same
way, with a stronger focus on security.

Use k3s on your own machine, too (Linux or WSL). Then you can play with Kubernetes and test
your changes before they reach production.

## The goal: Kubernetes all the way { #cluster-api }

The final goal is Kubernetes. You need Ansible only as long as you manage Linux machines
yourself: the operating system, the packages, k3s or RKE2 on top.

In the long run, let [Cluster API](https://cluster-api.sigs.k8s.io/) manage the Kubernetes
nodes. A node is then a YAML object in git, like a deployment: Cluster API creates the machine,
upgrades it, and replaces it when it breaks. Nobody logs in to a node, and nobody patches it by
hand. A broken or outdated node is not repaired: it is replaced.

How that looks in full: [dumb nodes](nodes.md), [drain and reboot](drain.md),
[storage](storage.md) and [workloads](workloads.md).

See the [k3s docs](https://docs.k3s.io/), the [RKE2 docs](https://docs.rke2.io/), the
[Cluster API book](https://cluster-api.sigs.k8s.io/) and the
[Kubernetes docs](https://kubernetes.io/docs/home/) for more, or ask your favorite AI tool.
