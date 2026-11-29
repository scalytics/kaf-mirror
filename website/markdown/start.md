# Get started | kaf-mirror

> Run kaf-mirror locally with Docker, or install the Helm chart. Download v2.0.0, including mirror-cli for Apple Silicon.

Canonical page: {{SITE}}start.html

Quick start

# Run kaf-mirror with Docker or Helm.

The latest release is [v2.0.0](https://github.com/scalytics/kaf-mirror/releases/tag/v2.0.0). The commands below are copied from the [getting started guide](https://github.com/scalytics/kaf-mirror/blob/main/docs/getting-started.md) and the [Kubernetes guide](https://github.com/scalytics/kaf-mirror/blob/main/docs/kubernetes.md). Paste them from a clone of the repository. Commands that build from this repository run the current `main` branch. The `v2.0.0` image and chart default include the password file location and the image listen-address change. `v1.3.1` and older do not.

## Download 2.0.0

Get the binaries from the [v2.0.0 release](https://github.com/scalytics/kaf-mirror/releases/tag/v2.0.0). `mirror-cli` is built for Linux (amd64 and arm64), macOS (Intel and Apple Silicon) and Windows (amd64). The server and `admin-cli` binaries are Linux amd64 only. The Docker image `ghcr.io/scalytics/kaf-mirror:v2.0.0` is published for linux/amd64 and linux/arm64. `:latest` points at the same release.

On Apple Silicon:

```
curl -L -o mirror-cli https://github.com/scalytics/kaf-mirror/releases/download/v2.0.0/mirror-cli-darwin-arm64
chmod +x mirror-cli
./mirror-cli --help
```

On Linux arm64, download `mirror-cli-linux-arm64` the same way. The other builds, including `mirror-cli-darwin-amd64`, `mirror-cli-linux-amd64` and `mirror-cli-windows-amd64.exe`, are on the release page.

## 1. Run locally with Docker

Start the app and two local Kafka brokers from the repo root:

```
make dev-up # uses docker compose
```

The UI and API are at `http://localhost:8080`. The compose file uses `configs/docker.yml`, which binds `0.0.0.0` so the published port answers. Production requires TLS unless `server.allow_insecure` is set.

Data and logs are in the Docker volumes `kaf-mirror_kaf-mirror-data` (`/app/data`) and `kaf-mirror_kaf-mirror-logs` (`/app/logs`). They are kept when the container restarts or is recreated.

On first start, the server seeds roles and permissions and creates `admin@localhost` with a random password. The password is not printed. The server writes it to a file named `kaf-mirror-bootstrap-<random>` in the database directory and prints the file path in the log. In the container that directory is `/app/data`. Read the password, deliver it securely, then delete the file:

```
docker compose -p kaf-mirror logs kaf-mirror | grep "Password File"
docker compose -p kaf-mirror exec kaf-mirror sh -c 'cat /app/data/kaf-mirror-bootstrap-*'
docker compose -p kaf-mirror exec kaf-mirror sh -c 'rm /app/data/kaf-mirror-bootstrap-*'
```

Stop and clean. This also deletes the data and log volumes:

```
make dev-down
```

If you need to recreate roles or bootstrap again when the DB is empty:

```
docker compose -p kaf-mirror exec kaf-mirror ./admin-cli repair
```

To reset the initial admin password, `admin-cli` writes the new password to `/tmp/kaf-mirror-admin-reset-<random>` in the container and prints that path:

```
docker compose -p kaf-mirror exec kaf-mirror ./admin-cli reset-admin-password admin@localhost
docker compose -p kaf-mirror exec kaf-mirror sh -c 'cat /tmp/kaf-mirror-admin-reset-*'
docker compose -p kaf-mirror exec kaf-mirror sh -c 'rm /tmp/kaf-mirror-admin-reset-*'
```

## 1b. Run an image you build

To run the current `main` branch, build and run locally. Keep `/app/data` and `/app/logs` on named volumes so they survive a restart or a new container:

```
docker build -t kaf-mirror:local .
docker run -d --name kaf-mirror -p 8080:8080 \
-v kaf-mirror-data:/app/data \
-v kaf-mirror-logs:/app/logs \
kaf-mirror:local
```

`make docker-run` does the same, in the foreground, with the local `kaf-mirror:latest` tag. To run a published release instead, replace `kaf-mirror:local` with `ghcr.io/scalytics/kaf-mirror:v2.0.0`, or with `ghcr.io/scalytics/kaf-mirror:latest`, which points at the newest published release:

```
docker pull ghcr.io/scalytics/kaf-mirror:v2.0.0
```

The UI and API will be at `http://localhost:8080`:

```
curl -s http://localhost:8080/health
```

Stop the container with `docker stop -t 45 kaf-mirror`, so it has time to stop its jobs.

The image sets `KAF_MIRROR_SERVER_HOST=0.0.0.0`, so the server listens on all container interfaces. The image runs in `development` mode. If you mount a config with `mode: "production"`, give it TLS or set `server.allow_insecure`.

Read the bootstrap admin password, then delete the file:

```
docker logs kaf-mirror | grep "Password File"
docker exec kaf-mirror sh -c 'cat /app/data/kaf-mirror-bootstrap-*'
docker exec kaf-mirror sh -c 'rm /app/data/kaf-mirror-bootstrap-*'
```

## 2. Run with Helm

The Helm chart is in `deploy/helm/kaf-mirror`. A default install starts and answers `/health` on storage that honors `fsGroup`. The chart's default image tag is `v2.0.0`:

```
helm upgrade --install km deploy/helm/kaf-mirror --wait
kubectl port-forward svc/km-kaf-mirror 8088:8088
```

On kind or k3s with the default `local-path` storage, which does not honor `fsGroup`, kaf-mirror refuses to start on the volume. Turn on the init container that gives the volume to the kaf-mirror user. Add this values file and pass it with `-f`:

```
cat > volume-permissions-values.yaml <<'VALUES'
volumePermissions:
  enabled: true
VALUES
helm upgrade --install km deploy/helm/kaf-mirror -f volume-permissions-values.yaml --wait
```

That init container runs as root and adds `CHOWN`, `FOWNER` and `DAC_OVERRIDE`. A namespace under the restricted Pod Security standard rejects it. Use storage that honors `fsGroup`, or a volume already owned by UID 100 and GID 101, and leave `volumePermissions.enabled` false. See "Storage permissions" in the [chart README](https://github.com/scalytics/kaf-mirror/blob/main/deploy/helm/kaf-mirror/README.md).

To run the current `main` branch instead, build the image from this repository, make it available to the cluster, and point the chart at it:

```
docker build -t kaf-mirror:local .
cat > km-values.yaml <<'VALUES'
image:
  repository: kaf-mirror
  tag: local
  pullPolicy: IfNotPresent
VALUES
helm upgrade --install km deploy/helm/kaf-mirror -f km-values.yaml --wait
kubectl port-forward svc/km-kaf-mirror 8088:8088
```

Pass `-f km-values.yaml` first on every later `helm upgrade`, followed by the values files of the other settings you use, such as `-f volume-permissions-values.yaml`. Helm does not keep values from an earlier upgrade, so an upgrade without `km-values.yaml` goes back to the default image.

In another terminal:

```
curl -s http://localhost:8088/health
```

The bootstrap password is written to `/app/data/kaf-mirror-bootstrap-<random>` on the PVC. Read it with `kubectl exec deploy/km-kaf-mirror -- sh -c 'cat /app/data/kaf-mirror-bootstrap-*'`, then delete the file.

kaf-mirror with idempotent writes on, the default, is verified to mirror into and out of [KafScale v2.1.0](https://github.com/KafScale/platform/releases/tag/v2.1.0) and later. Set `KAFMIRROR_DISABLE_IDEMPOTENT_WRITES=true` only for KafScale before v2.1.0. KafScale v2.1.0's `make demo` forces auto-create on with one partition and ignores `KAFSCALE_AUTO_CREATE_TOPICS=false`, so pre-create each target topic with the source partition count ([KafScale issue 446](https://github.com/KafScale/platform/issues/446) ). Pre-create every target on KafScale v2.1.0 regardless of `KAFSCALE_AUTO_CREATE_TOPICS`: a fresh broker seeds an `orders` entry that can prevent kaf-mirror from creating it.

- **TLS:** by default the server runs without TLS (`config.server.allowInsecure: true`). For production, create a TLS Secret, set `config.server.tls.existingSecret` to its name and `config.server.allowInsecure` to `false`.

- **Kafka TLS:** for a private CA or mTLS to the brokers, put the files in a Secret and set `kafkaTLS.existingSecret`. The Secret is mounted at `/app/kafka-tls`.

- **Tokens:** `secretEnv` sets `KAF_MIRROR_AI_TOKEN`, `KAF_MIRROR_AI_API_SECRET` or `KAF_MIRROR_MONITORING_SPLUNK_HEC_TOKEN` from a Secret key. Do not pass secrets with `--set`.

- **AI:** off by default. Set `config.ai.provider` to turn it on.

- **Upgrades:** the Deployment uses the `Recreate` strategy, because SQLite on a ReadWriteOnce volume must not be opened by two pods. Keep one replica.

All values are listed in the [Helm chart README](https://github.com/scalytics/kaf-mirror/blob/main/deploy/helm/kaf-mirror/README.md).
