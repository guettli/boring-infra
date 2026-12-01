# Storage

Applications keep no data on a node. The services that do keep data copy it themselves.

- **No shared network storage between the nodes.** Cloud-native applications are *stateless*:
  a pod keeps no data of its own, so it can be deleted and started on another node. It needs
  no *persistent volume* (PV): a disk for a pod, requested with a PersistentVolumeClaim (PVC).
  The state lives in object storage (S3), databases, key-value stores (like Redis) and message
  brokers (like Kafka).
- **Stateful services use fast local storage.** Object storage, databases, key-value stores and
  message brokers keep their data on the local disks of their nodes. They replicate it on their
  own: the service copies its data to other nodes, for example PostgreSQL with
  [CloudNativePG](https://cloudnative-pg.io/). When a node goes away, the other copies still
  have the data.

See the [CloudNativePG docs](https://cloudnative-pg.io/documentation/) for more, or ask your
favorite AI tool.
