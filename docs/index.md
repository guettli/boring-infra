# boring-infra

**Boring, Kubernetes based infrastructure. Docs.**

*These pages are my personal opinions. Take what helps you. — Thomas, author of boring-infra*

Boring is the goal: infrastructure that does not need your attention. Nobody configures
servers by hand. Git decides what runs, Kubernetes keeps it running, and a broken node is
replaced, not repaired.

These pages build on [shellenv](https://guettli.github.io/shellenv/): the command line, git,
mise, prek and CI. Read those first.

boring-infra covers:

- **[GitOps](gitops.md):** git decides what runs. Flux or Argo CD roll out every merged
  change, and sops keeps the secrets in git encrypted.
- **[Kubernetes](kubernetes.md):** even on a single machine, with k3s. RKE2 with Cilium for
  real clusters, Cluster API in the long run.
- **The goals:** [dumb nodes](nodes.md), [drain and reboot](drain.md) any node at any time,
  [storage](storage.md) without shared network disks, and [workloads](workloads.md) only in
  Kubernetes. No [RWX](rwx.md), no [DMZ](dmz.md), and [Piraeus](piraeus.md) only for legacy
  workloads.

Each page is short and links to the upstream docs for the details.

## Why

Every goal removes a kind of work that does not scale: a server that is special, a change
nobody can repeat, an update that waits for a maintenance window. What is left is git, pull
requests and [CI](https://guettli.github.io/shellenv/ci-cd/#ci).
