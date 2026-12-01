# boring-infra

**Boring, Kubernetes based infrastructure. Docs.**

Boring is the goal: infrastructure that does not need your attention. Nobody configures
servers by hand. Git decides what runs, Kubernetes keeps it running, and a broken node is
replaced, not repaired.

These pages build on [shellenv](https://guettli.github.io/shellenv/): the command line, git,
mise, prek and CI. Read those first.

- **[GitOps](gitops.md):** git decides what runs. Flux or Argo CD roll out every merged
  change, and sops keeps the secrets in git encrypted.
- **[Kubernetes](kubernetes.md):** even on a single machine, with k3s. RKE2 with Cilium for
  real clusters, Cluster API in the long run.
- **[Serious infrastructure](serious-infra.md):** the goals. Dumb nodes, weekly reboots, no
  shared network storage.

Each page is short and links to the upstream docs for the details.
