# Drain and reboot

Any node can go away at any time, and production does not notice.

- **Every node can be drained and deleted at any time**, without interrupting production.
  *Draining* moves all pods away from a node, so it can go down. Run more than one *replica*
  (copy) of every pod, and use
  [PodDisruptionBudgets](https://kubernetes.io/docs/tasks/run-application/configure-pdb/), so
  Kubernetes knows how many may be down at the same time.
- **No forced drain.** A drain waits until the PodDisruptionBudgets allow it. Never force it,
  and set no drain timeout in Cluster API (leave `nodeDrainTimeoutSeconds` unset). Example:
  while CloudNativePG copies the data to a second node, the drain must not interrupt that copy.
- **Servers are rebooted every week.** A tool does it, one node after the other.
  [kured](https://kured.dev/) reboots a node when the operating system asks for it after an
  update (`/var/run/reboot-required`), only in the time window you allow, and never two nodes
  at once. With weekly OS updates that is a weekly reboot; `--reboot-sentinel-command` can
  trigger it on a schedule instead. Or Cluster API replaces the nodes with fresh ones. A node
  with an *uptime* (time since the last reboot) of more than 8 days means something is wrong.

See [Safely drain a node](https://kubernetes.io/docs/tasks/administer-cluster/safely-drain-node/)
and [kured](https://kured.dev/) for more, or ask your favorite AI tool.
