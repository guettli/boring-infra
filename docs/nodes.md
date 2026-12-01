# Dumb nodes

Servers are not pets. Nobody configures them, and nobody needs to remember them.

- **No Ansible, no Terraform.** Nobody configures servers. There is nothing to configure.
  Until Cluster API manages the nodes, Ansible is the stopgap for the Linux machines you still
  manage yourself, see [Kubernetes](kubernetes.md#cluster-api).
- **Not much fiddling at the
  [root level](https://guettli.github.io/shellenv/mise/#three-levels).** The operating system
  of a node is small and the same everywhere. You do not install packages on it, and you do
  not log in to change it
  ([look, don't touch](https://guettli.github.io/shellenv/ssh/#look-dont-touch)).
- **Linux servers are dumb nodes.** They are created and deleted, again and again. A node has
  no name you need to remember, and nothing on it that you need to keep.
- **[Cluster API](https://cluster-api.sigs.k8s.io/) creates, updates and deletes Kubernetes
  clusters.** A cluster and its nodes are YAML in git, like everything else. A provider for
  your hypervisor or for bare metal creates the machines. The nodes may be VMs or bare metal.

See the [Cluster API book](https://cluster-api.sigs.k8s.io/) for more, or ask your favorite AI
tool.
