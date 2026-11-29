# Compare | kaf-mirror

> kaf-mirror compared with Apache Kafka MirrorMaker 2, Confluent Replicator and Confluent Cluster Linking. Facts are taken from official docs and this repository.

Canonical page: {{SITE}}compare.html

Comparison

# kaf-mirror compared with MirrorMaker 2, Replicator and Cluster Linking.

A factual look at how you run a Kafka copy, what is preserved, and how the tools are licensed. Where another product does more, that is stated. Sources are linked at the end.

## Feature matrix

| Feature | kaf-mirror | MirrorMaker 2 | Confluent Replicator | Cluster Linking |
| --- | --- | --- | --- | --- |
| How you run it | One server binary with a built-in dashboard, or Docker or Helm | Built on Kafka Connect: a dedicated MirrorMaker cluster or connectors in an existing Connect cluster | A Kafka Connect connector, or a Replicator executable | Built into Confluent Server and Confluent Cloud |
| License | Apache 2.0. No license key. | Apache 2.0 (part of Apache Kafka) | Confluent Enterprise License. A license key is required on Confluent Platform 5.5.0 and later | Included with a Confluent Enterprise license. The destination cluster must be Confluent Server (or Confluent Cloud) |
| Dashboard for copy jobs | Yes. Operations, health, executive and compliance tabs | Configured with properties files. Connect metrics are available; there is no built-in job dashboard | Operated as a connector or executable; Confluent Control Center is a separate commercial component | Managed with Confluent tools and Confluent Cloud |
| RBAC, audit trail, compliance reports | Built in: admin, operator, monitoring and compliance roles, an audit trail and scheduled reports | Not a built-in part of MirrorMaker 2 | Confluent Platform has enterprise RBAC and audit logs as separate licensed features | Same Confluent Platform enterprise controls, on Confluent Server |
| Halt a bad write | Replication halt (tech preview), off by default and admin-only | Not a named MirrorMaker 2 feature | Not described as a built-in halt switch in the Replicator docs cited below | Not described as a built-in halt switch in the Cluster Linking docs cited below |
| What a record keeps | Key, value, headers, source partition and source timestamp. The target broker assigns new offsets | Preserves partitioning. Replicates topics and topic configurations | Replicates topics between clusters (see the Replicator docs) | Byte-for-byte mirror topics with globally consistent offsets |
| Consumer groups and ACLs | Not copied. kaf-mirror has its own consumer group per job | Can replicate consumer groups, including offsets, and ACLs | See the Replicator documentation for offset and provenance settings | See the Cluster Linking documentation for offset and migration features |
| Deleted and recreated source topics | Follows the new Kafka topic ID and copies the new topic from its earliest offsets (Kafka 2.8 or newer) | See the MirrorMaker 2 documentation for how topic recreation is handled | See the Replicator documentation | See the Cluster Linking documentation |
| Source and target | Any two Kafka-protocol clusters, including Apache Kafka, Confluent, Redpanda, Azure Event Hubs and KafScale | Apache Kafka clusters, and other Kafka-protocol clusters MirrorMaker can connect to | Kafka clusters, including Confluent Platform and Confluent Cloud, as documented by Confluent | The source can be Kafka, Confluent Server or Confluent Cloud. The destination must be Confluent Server or Confluent Cloud |

## kaf-mirror

kaf-mirror is a single server binary with a dashboard. A job consumes from a source cluster and produces to a target. Writes are idempotent by default. Source offsets are committed only after the target acknowledges the write, so a restart resumes from the last committed offset. It does not keep source offsets on the target, and it does not copy consumer groups or ACLs. It does not do point-in-time restore of a topic. For a backup that a bad delete on the source cannot reach, copy into a target your producers cannot touch, for example [KafScale on S3](https://github.com/scalytics/kaf-mirror/blob/main/docs/kafscale-backup.md).

## MirrorMaker 2

Apache Kafka's MirrorMaker 2 is built on the Kafka Connect framework. It can run as a dedicated MirrorMaker cluster or as connectors in an existing Kafka Connect cluster. Administrators define replication flows in a properties file, typically `connect-mirror-maker.properties`. Official docs list topic and configuration replication, consumer group and offset replication, ACL replication, preserved partitioning, automatic detection of new topics and partitions, and a range of metrics, including end-to-end replication latency. It is part of Apache Kafka and is licensed under Apache 2.0. It does not ship a kaf-mirror-style dashboard, RBAC roles, audit trail or compliance reports.

## Confluent Replicator

Confluent Replicator copies topics between Kafka clusters. It runs as a Kafka Connect connector or as a Replicator executable. Confluent's license documentation lists Replicator under the Confluent Enterprise License. On Confluent Platform 5.5.0 and later, Confluent documents that Replicator requires a license key and that there is no trial period on those versions. It is a commercial product with a different operations model from an Apache 2.0 binary you start yourself.

## Cluster Linking

Cluster Linking is built into Confluent Server and Confluent Cloud. Confluent documents byte-for-byte replication with globally consistent offsets and identical content across partitions. It is included at no extra licensing cost beyond a Confluent Enterprise license subscription. The destination cluster must be Confluent Server (Confluent Platform 7.8.x or later) or Confluent Cloud; the source can be Kafka, Confluent Server or Confluent Cloud. That offset-preserving design is something kaf-mirror does not claim: kaf-mirror keeps record fields and partitions, and the target broker assigns new offsets.

## uReplicator

uReplicator is Uber's open source Apache Kafka replicator, published on GitHub. Uber describes it as a Kafka replicator that uses Apache Helix for worker management, designed for their scale. It is a different architecture from a single server binary with a dashboard. This page does not attempt a feature-by-feature match, because Uber's public document is the project README rather than a product manual at the same level as the Apache Kafka and Confluent docs above.

## When to use what

- **kaf-mirror** when you want a Kafka backup or a live copy you can operate from a dashboard, with RBAC, an audit trail and Apache 2.0, including targets that are not Confluent Server.

- **MirrorMaker 2** when you already run Kafka Connect and you want consumer group and ACL replication as part of Apache Kafka.

- **Confluent Replicator** when you are on Confluent Platform and have an Enterprise license for Replicator.

- **Cluster Linking** when the destination can be Confluent Server or Confluent Cloud and you need byte-for-byte mirrors with consistent offsets.

## Sources

Competitor facts are taken from these official pages. kaf-mirror facts are taken from this repository, including [record fidelity](https://github.com/scalytics/kaf-mirror/blob/main/docs/record-fidelity.md), [resilience](https://github.com/scalytics/kaf-mirror/blob/main/docs/resilience.md), [RBAC](https://github.com/scalytics/kaf-mirror/blob/main/docs/rbac.md), [Replication halt](https://github.com/scalytics/kaf-mirror/blob/main/docs/protection.md) and [LICENSE](https://github.com/scalytics/kaf-mirror/blob/main/LICENSE).

- [Apache Kafka: Geo-Replication (Cross-Cluster Data Mirroring)](https://kafka.apache.org/42/operations/geo-replication-cross-cluster-data-mirroring/)

- [Confluent: Manage Confluent Platform Licenses](https://docs.confluent.io/platform/current/installation/license.html)

- [Confluent: Configure and Run Replicator](https://docs.confluent.io/platform/current/multi-dc-deployments/replicator/replicator-run.html)

- [Confluent: Docker Image Reference (cp-enterprise-replicator, Confluent Enterprise License)](https://docs.confluent.io/platform/current/installation/docker/image-reference.html)

- [Confluent: Cluster Linking for Confluent Platform](https://docs.confluent.io/platform/current/multi-dc-deployments/cluster-linking/index.html)

- [Uber uReplicator on GitHub](https://github.com/uber/uReplicator)
