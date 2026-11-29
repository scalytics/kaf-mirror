# Docs | kaf-mirror

> Index of kaf-mirror documentation, the comparison with MirrorMaker 2, the CLI reference and the Swagger API docs.

Canonical page: {{SITE}}docs.html

Documentation

# Docs, API and CLI.

The full documentation lives in the repository. This page is an index. The CLI reference is built into this site from the generated HTML in `web/docu/cli-commands.html`. The latest release is [v2.0.0](https://github.com/scalytics/kaf-mirror/releases/tag/v2.0.0). There is also a [comparison](compare.html) with MirrorMaker 2, Replicator and Cluster Linking.

## What's new in 2.0.0

A short list of what landed in this release, with links to the docs. Read the [GitHub release](https://github.com/scalytics/kaf-mirror/releases/tag/v2.0.0) and the Breaking section of the changelog before you upgrade.

- [v2.0.0 release notes](https://github.com/scalytics/kaf-mirror/releases/tag/v2.0.0)

Highlights, breaking changes, security notes and upgrade steps. The image is `ghcr.io/scalytics/kaf-mirror:v2.0.0`. `mirror-cli` downloads include Linux arm64 and Apple Silicon.

- [Shell completion](https://github.com/scalytics/kaf-mirror/blob/main/docs/shell-completion.md)

Bash, Zsh, Fish and PowerShell for `mirror-cli` and `admin-cli`.

- [Replication halt (tech preview)](https://github.com/scalytics/kaf-mirror/blob/main/docs/protection.md)

Off by default and admin-only. Freezes replication if the source looks compromised.

## Run it

- [README](https://github.com/scalytics/kaf-mirror/blob/main/README.md)

What kaf-mirror does, a quick start with two local Kafka-compatible clusters, and links to the rest.

- [Compare with MirrorMaker 2, Replicator and Cluster Linking](compare.html)

A feature table and short sections, with links to official docs.

- [Documentation index](https://github.com/scalytics/kaf-mirror/blob/main/docs/README.md)

The full list of pages in `docs/`.

- [Getting started](https://github.com/scalytics/kaf-mirror/blob/main/docs/getting-started.md)

Docker, a prebuilt image, bind mounts and binaries you build yourself.

- [Kubernetes and Helm](https://github.com/scalytics/kaf-mirror/blob/main/docs/kubernetes.md)

The Helm chart, TLS, secrets, upgrades and `volumePermissions` for kind and k3s. The values are in the [chart README](https://github.com/scalytics/kaf-mirror/blob/main/deploy/helm/kaf-mirror/README.md).

- [Run as a service](https://github.com/scalytics/kaf-mirror/blob/main/docs/run-as-a-service.md)

A systemd service on Linux.

- [Configuration reference](https://github.com/scalytics/kaf-mirror/blob/main/docs/configuration.md)

Every config key and environment variable that kaf-mirror reads, including cluster API fields and AI analysis.

## Operate it

- [Administration](https://github.com/scalytics/kaf-mirror/blob/main/docs/administration.md)

`mirror-cli` and `admin-cli`, cluster status, users, compliance reports, backup, restore and import.

- [CLI command reference](cli-commands.html)

Generated reference for `mirror-cli`, also available as [docs/cli-commands.md](https://github.com/scalytics/kaf-mirror/blob/main/docs/cli-commands.md).

- [Shell completion](https://github.com/scalytics/kaf-mirror/blob/main/docs/shell-completion.md)

Bash, Zsh, Fish and PowerShell for both CLIs.

- [Role-based access control](https://github.com/scalytics/kaf-mirror/blob/main/docs/rbac.md)

Public endpoints and the permissions for admin, operator, monitoring and compliance on auth, clusters, jobs, metrics, topics, AI, users, inventory, mirror state, compliance and events.

- [Security](https://github.com/scalytics/kaf-mirror/blob/main/docs/security.md)

Kafka authentication, TLS with a private CA or mTLS, and Kerberos.

- [Replication halt (tech preview)](https://github.com/scalytics/kaf-mirror/blob/main/docs/protection.md)

How to turn the halt on, label clusters, stop and resume all replication, and what automatic halt does and does not do.

## How it works

- [Topic mappings](https://github.com/scalytics/kaf-mirror/blob/main/docs/topic-mappings.md)

Exact names, regex and target names.

- [What a copied record keeps](https://github.com/scalytics/kaf-mirror/blob/main/docs/record-fidelity.md)

Keys, values, headers, partitions and timestamps.

- [Job metrics](https://github.com/scalytics/kaf-mirror/blob/main/docs/metrics.md)

Counters, lag and how they are counted.

- [Resilience and buffering](https://github.com/scalytics/kaf-mirror/blob/main/docs/resilience.md)

Retries, outages, offsets and shutdown.

- [Architecture](https://github.com/scalytics/kaf-mirror/blob/main/docs/architecture.md)

Where kaf-mirror fits.

- [Features](https://github.com/scalytics/kaf-mirror/blob/main/docs/features.md)

The full feature list.

- [API](https://github.com/scalytics/kaf-mirror/blob/main/docs/api.md)

Swagger and the OpenAPI files.

## Backup and project docs

- [Back up to S3 with KafScale](https://github.com/scalytics/kaf-mirror/blob/main/docs/kafscale-backup.md)

Mirror into a Kafka-compatible target that keeps immutable segments in S3.

- [Changelog](https://github.com/scalytics/kaf-mirror/blob/main/CHANGELOG.md)

Breaking changes, fixes, docs and security notes on `main`, and the history of published releases.

- [Testing](https://github.com/scalytics/kaf-mirror/blob/main/docs/testing.md)

How the tests are organized and how to run them.

- [Contributing](https://github.com/scalytics/kaf-mirror/blob/main/CONTRIBUTING.md)

How to work on the project.

- [Apache License 2.0](https://github.com/scalytics/kaf-mirror/blob/main/LICENSE)

The license for kaf-mirror.

## API (Swagger)

When kaf-mirror is running, the Swagger UI is at `http://localhost:8080/docu/swagger/`. The OpenAPI files are in `web/docu/swagger/`. Regenerate them with `make docs`.

- [swagger.json](https://github.com/scalytics/kaf-mirror/blob/main/web/docu/swagger/swagger.json)

- [swagger.yaml](https://github.com/scalytics/kaf-mirror/blob/main/web/docu/swagger/swagger.yaml)

- [Swagger UI in the repository](https://github.com/scalytics/kaf-mirror/blob/main/web/docu/swagger/index.html)

## Related

- [KafScale](https://kafscale.io)

Kafka-compatible streaming with stateless brokers and segments in S3. Source: [KafScale/platform](https://github.com/KafScale/platform).

- [Scalytics](https://www.scalytics.io)

kaf-mirror is part of [Lascaris](https://www.scalytics.io/lascaris). More open source, including [kshark-core](https://github.com/scalytics/kshark-core), is listed at [scalytics.io/open-source](https://www.scalytics.io/open-source).

- [KafShield](https://www.scalytics.io/kafshield)

More on the Kafka backup and disaster recovery on S3 pattern.

- [Apache Kafka Architecture Leadership](https://www.novatechflow.com/p/kafka-architecture-leadership.html)

The architecture guide linked from the [architecture page](https://github.com/scalytics/kaf-mirror/blob/main/docs/architecture.md).
