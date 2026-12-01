# Storage

Applications keep no data on a node. The services that do keep data copy it themselves.

- **No shared network storage between the nodes.** Cloud-native applications are *stateless*:
  a pod keeps no data of its own, so it can be deleted and started on another node. It needs
  no *persistent volume* (PV): a disk for a pod, requested with a PersistentVolumeClaim (PVC).
  The state lives in object storage (S3), databases, key-value stores (like Redis) and message
  brokers (like Kafka). No shared file system either: [RWX is dead](rwx.md).
- **Stateful services use fast local storage.** Object storage, databases, key-value stores and
  message brokers keep their data on the local disks of their nodes: a *local* PersistentVolume
  is a disk or directory on the pod's own node. They replicate it on their
  own: the service copies its data to other nodes. When a node goes away, the other copies still
  have the data.

    These run well in Kubernetes. Most come with an *operator*: a program in the cluster that
    runs the service for you. You describe the service in a YAML file, and the operator creates
    the copies, replaces a lost one, and does upgrades. The others come with a Helm chart.

    - PostgreSQL with [CloudNativePG](https://cloudnative-pg.io/)
    - MariaDB with Galera replication, with
      [mariadb-operator](https://github.com/mariadb-operator/mariadb-operator)
    - Kafka with [Strimzi](https://strimzi.io/)
    - RabbitMQ (quorum queues) with its
      [Cluster Operator](https://www.rabbitmq.com/kubernetes/operator/operator-overview)
    - NATS with JetStream, [Helm chart](https://docs.nats.io/running-a-nats-service/nats-kubernetes)
    - S3 object storage with [Garage](https://garagehq.deuxfleurs.fr/),
      [Helm chart](https://garagehq.deuxfleurs.fr/documentation/cookbook/kubernetes/)

See the docs of each project for more, or ask your favorite AI tool.
