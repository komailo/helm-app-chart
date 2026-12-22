# app-chart

Reusable Helm chart for deploying one or more simple applications (Deployments + Services + optional Ingress) from a single `values.yaml`. Each entry under `values.apps` describes an app's container image, replica count, exposed ports, service policy, and ingress configuration.

## Features

- Multi-app support: declare any number of workloads below `values.apps`
- Batch workloads: declare CronJobs under `values.cronJobs` for lightweight scheduled tasks
- Sensible defaults: ports, service exposure, and ingress fields auto-populate when omitted
- Config data: declare shared ConfigMaps once and mount them into any workload
- Namespace bootstrap: optionally create the release namespace from the chart
- Plain Helm: no custom controllers or CRDs, so rendering works anywhere Helm 3 does
- PVC management: define persistent volumes once and (optionally) back them up with a built-in Restic CronJob

## Getting Started

```sh
helm dependency update      # no-op today, keeps workflow consistent
helm lint .                 # required validation
helm template .             # check rendered manifests
helm upgrade --install my-app . \
  --namespace demo --create-namespace \
  --values values.yaml      # or a custom values file
```

Use ad-hoc `values-<feature>.yaml` files locally to exercise new combinations (multiple apps, ingress on/off, NodePort services, etc.). Do not commit files containing secrets.

## Publishing to GitHub Packages (OCI)

The CI workflow pushes every chart build to GitHub Packages as an OCI artifact under `ghcr.io/<owner>/helm`. Consume it via Helm 3.8+:

```sh
helm registry login ghcr.io -u <github-username> --password <github-token>
helm pull oci://ghcr.io/<owner>/helm/app-chart --version <chart-version>
```

The workflow uses `${{ secrets.GITHUB_TOKEN }}` with `packages: write` permissions, so no extra secrets are required.

## Values Overview

`values.yaml` is intentionally business-focused: describe what each service needs (replicas, endpoints, ports) and let the templates translate that input into Kubernetes manifests.

### Top-Level Keys

| Key                      | Type       | Description                                                                                        | Default |
| ------------------------ | ---------- | -------------------------------------------------------------------------------------------------- | ------- |
| `apps`                   | object map | Map of app name → configuration. Each entry renders a Deployment, Service, and optional Ingress.   | `{}`    |
| `configMaps`             | object map | Shared ConfigMaps rendered once and mounted into workloads via `apps.<name>.configMounts`.         | `{}`    |
| `extraManifests`         | list       | Additional Kubernetes objects rendered as supplied.                                                 | `[]`    |
| `cronJobs`               | object map | Map of CronJob name → configuration. Each entry renders a single-container CronJob.                | `{}`    |
| `imagePullSecrets`       | map/array  | Shared image pull Secret names applied to all workloads.                                           | `[]`    |
| `sealed-secrets-manager` | map | List of Secrets with names and [`kubeseal` ciphertext](https://github.com/komailo/helm-charts/tree/main/charts/sealed-secrets-manager). | `{}` |
| `namespace.enabled`      | bool       | When `true`, renders `templates/namespace.yaml` so Helm creates the target namespace.              | `false` |
| `persistentVolumeClaims` | object map | Map of PVC name → spec. Renders both `PersistentVolumeClaim` objects and optional backup CronJobs. | `{}`    |

### `extraManifests`

Use this list for Kubernetes resources that the chart does not generate.
Each entry is a complete Kubernetes object. Set `metadata.namespace` when the object requires a namespace other than the release namespace.

```yaml
extraManifests:
  - apiVersion: v1
    kind: ConfigMap
    metadata:
      name: example-settings
    data:
      mode: example
```

### `apps.<name>` object

| Key                | Type   | Description                                                                                                               | Default                                                |
| ------------------ | ------ | ------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------ |
| `enabled`          | bool   | Turns the entire app on/off without removing its config.                                                                  | `true`                                                 |
| `replicas`         | int    | Number of pod replicas.                                                                                                   | `1`                                                    |
| `image.repository` | string | Container image repository (e.g., `traefik/whoami`).                                                                      | **required**                                           |
| `image.tag`        | string | Image tag; falls back to `latest` if omitted.                                                                             | `latest`                                               |
| `imagePullSecrets` | array/map | Optional per-app image pull secret definitions or references.                                                          | `[]`                                                   |
| `args`             | array  | Optional array of arguments passed to the container. Each element is a string.                                             | `[]`                                                   |
| `envFrom`          | array  | Array of Kubernetes `envFrom` entries (ConfigMapRefs, SecretRefs, etc.) copied verbatim into the Deployment.              | `[]`                                                   |
| `configMounts`     | array  | Mount definitions referencing shared `configMaps`. Each entry sets a target path/`subPath`/`readOnly`.                 | `[]`                                                   |
| `ports`            | array  | Port definitions exposed on the container; also drives Service ports.                                                     | `[{ name: "http", containerPort: 80, protocol: TCP }]` |
| `service`          | object | App-wide Service defaults (e.g., `type: ClusterIP`). Per-port service overrides live under `ports[].service`.             | `{ type: ClusterIP }`                                  |
| `ingress`          | object | Optional ingress declaration. If `ingress.enabled` and hosts exist, renders `templates/ingress.yaml`.                     | disabled                                               |
| `ingress.middlewares` | object | Intent-driven Traefik middleware configuration. Supports `stripPrefix`. Automatically generates CRDs and wires Ingress annotations. | `{}` |
| `livenessProbe`    | object | Optional container liveness probe. Supports `type: command` (exec) or `type: http` (HTTP GET) alongside standard timing fields. | disabled                                               |
| `readinessProbe`   | object | Optional readiness probe using the same schema (`type: command` or `type: http`).                                           | disabled                                               |
| `lifecycle`        | object | Optional container lifecycle hooks such as `postStart` and `preStop`.                                                       | disabled                                               |
| `sidecars`         | array  | Optional list of sidecar containers to run in the same Deployment. Supports `name`, `image`, `args`, `env`, `envFrom`, `ports`, `livenessProbe`, `readinessProbe`, `lifecycle`, and `volumeMounts`. | `[]` |

### `configMaps.<name>` object

Define shared ConfigMaps once and mount them into any workload via `apps.<name>.configMounts`. The map key becomes the default Kubernetes object name unless `nameOverride` is supplied.

| Key            | Type   | Description                                                                                               | Default |
| -------------- | ------ | --------------------------------------------------------------------------------------------------------- | ------- |
| `enabled`      | bool   | Toggle without deleting the block.                                                                         | `true`  |
| `nameOverride` | string | Optional explicit ConfigMap name. Falls back to the map key when omitted.                                 | unset   |
| `labels`       | map    | Extra labels merged into metadata.                                                                         | `{}`    |
| `annotations`  | map    | Extra annotations merged into metadata.                                                                    | `{}`    |
| `data`         | map    | String key/value pairs copied to the ConfigMap `data` field.                                               | `{}`    |
| `binaryData`   | map    | Base64-encoded blobs copied to `binaryData`. Required when `data` is empty.                                | `{}`    |
| `defaultMode`  | int    | File mode used when the ConfigMap is projected as a volume (Kubernetes interprets it as octal).           | `420` (Kubernetes default) |
| `items[]`      | array  | Optional key remapping for projected volumes. Each entry defines `key`, `path`, and optional `mode`.       | `[]`    |

Example:

```yaml
configMaps:
  shared-config:
    data:
      config.yaml: |
        baseUrl: https://whoami.local
        features:
          onboarding: true
apps:
  whoami:
    image:
      repository: traefik/whoami
    configMounts:
      - name: shared-config
        path: /etc/whoami
        readOnly: true
      - name: shared-config
        path: /etc/whoami/config.yaml
        subPath: config.yaml
```

### `configMounts[]` entries

Each app's `configMounts` array declares where a shared ConfigMap should be attached inside the pod. The referenced `name` must exist under the chart-level `configMaps` map.

| Key        | Type   | Description                                                                                 | Default |
| ---------- | ------ | ------------------------------------------------------------------------------------------- | ------- |
| `name`     | string | Required reference to `configMaps.<name>`.                                                   | —       |
| `path`     | string | Required container path fed to `volumeMounts[].mountPath`.                                  | —       |
| `subPath`  | string | Optional `subPath` when only one file from the ConfigMap should appear at `path`.          | unset   |
| `readOnly` | bool   | Defaults to `true`; set `false` only when the container needs to write to the mount path. | `true`  |

### `cronJobs.<name>` object

Each entry renders a Kubernetes `CronJob` with a single container definition. Values default to sensible Kubernetes defaults unless noted.

| Key                                    | Type   | Description                                                                                                     | Default        |
| -------------------------------------- | ------ | --------------------------------------------------------------------------------------------------------------- | -------------- |
| `enabled`                              | bool   | Toggle without deleting config.                                                                                 | `true`         |
| `schedule`                             | string | Cron schedule (`* * * * *`). **Required.**                                                                      | —              |
| `concurrencyPolicy`                    | string | `Allow`, `Forbid`, or `Replace`.                                                                                | `Allow`        |
| `suspend`                              | bool   | Pauses new schedules when `true`.                                                                               | unset          |
| `successfulJobsHistoryLimit`           | int    | Successful job history retained.                                                                                | `3`            |
| `failedJobsHistoryLimit`               | int    | Failed job history retained.                                                                                    | `1`            |
| `startingDeadlineSeconds`              | int    | Time window for catching up missed schedules.                                                                   | unset          |
| `jobTemplate.backoffLimit`             | int    | Backoff limit passed to the generated Job.                                                                      | unset          |
| `jobTemplate.ttlSecondsAfterFinished`  | int    | TTL for finished Jobs.                                                                                          | unset          |
| `jobTemplate.activeDeadlineSeconds`    | int    | Maximum run time for a Job before Kubernetes marks it failed.                                                   | unset          |
| `jobTemplate.parallelism`              | int    | Number of pods that can run in parallel.                                                                        | unset          |
| `jobTemplate.completions`              | int    | Total successful pods required to mark the Job complete.                                                        | unset          |
| `pod.restartPolicy`                    | string | Pod restart policy (`OnFailure` or `Never`).                                                                    | `OnFailure`    |
| `pod.serviceAccountName`               | string | ServiceAccount bound to the Job pod.                                                                            | unset          |
| `pod.nodeSelector`                     | object | Node selector passed to the pod spec.                                                                           | `{}`           |
| `pod.imagePullSecrets`                 | array  | Optional `imagePullSecrets` list.                                                                               | `[]`           |
| `pod.tolerations`                      | array  | Tolerations for taints.                                                                                         | `[]`           |
| `pod.affinity`                         | object | Affinity/anti-affinity rules.                                                                                   | `{}`           |
| `pod.securityContext`                  | object | Pod-level security context.                                                                                     | `{}`           |
| `container.name`                       | string | Container name. Defaults to the CronJob key.                                                                    | job key        |
| `container.image.repository`           | string | Container image repository. **Required.**                                                                       | —              |
| `container.image.tag`                  | string | Image tag.                                                                                                      | `latest`       |
| `container.image.pullPolicy`           | string | Image pull policy.                                                                                              | `IfNotPresent` |
| `container.command` / `container.args` | array  | Optional overrides for the container command and args.                                                          | unset          |
| `container.envFrom`                    | array  | Copied verbatim into `envFrom`.                                                                                 | `[]`           |
| `container.env`                        | array  | Same templated env structure as Deployments (supports `tpl` and `valueFrom`).                                   | `[]`           |
| `container.resources`                  | object | Resource requests/limits map.                                                                                   | `{}`           |
| `container.securityContext`            | object | Container-level security context.                                                                               | `{}`           |
| `container.lifecycle`                  | object | Optional container lifecycle hooks such as `postStart` and `preStop`.                                           | unset          |
| `volumes[]`                            | array  | Optional shared volume definitions reused for mounts and pod volumes (same structure as `apps.<name>.volumes`). | `[]`           |

Example:

```yaml
cronJobs:
  nightly-report:
    schedule: "0 * * * *"
    concurrencyPolicy: Forbid
    container:
      image:
        repository: busybox
      command:
        - /bin/sh
        - -c
      args:
        - echo "Collected metrics" && date
    pod:
      restartPolicy: OnFailure
    volumes:
      - name: data
        mountPath: /data
        persistentVolumeClaim:
          claimName: uptime-kuma-data
```

### `ports[]` entries

| Key                  | Type       | Description                                                                                        |
| -------------------- | ---------- | -------------------------------------------------------------------------------------------------- |
| `name`               | string     | Name applied to both the container port and Service port. Defaults to `<appName>-<containerPort>`. |
| `containerPort`      | int        | Container port exposed by the pod. Defaults to `80`.                                               |
| `protocol`           | string     | `TCP` or `UDP`. Defaults to `TCP`.                                                                 |
| `service.enabled`    | bool       | Disable to keep the port internal to the pod only.                                                 |
| `service.type`       | string     | Kubernetes Service type for this port (inherits from `apps.<name>.service.type` when omitted).     |
| `service.port`       | int        | External Service port number. Defaults to `containerPort`.                                         |
| `service.targetPort` | int/string | Pod port targeted by the Service. Defaults to the port `name`.                                     |
| `service.nodePort`   | int        | Required only when the Service type is `NodePort`/`LoadBalancer`.                                  |

### `ingress` block

| Key                        | Type   | Description                                                                                                                                                                                                              |
| -------------------------- | ------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `enabled`                  | bool   | Turns ingress rendering on.                                                                                                                                                                                              |
| `className`                | string | `spec.ingressClassName`.                                                                                                                                                                                                 |
| `annotations`              | object | Arbitrary annotations applied to the Ingress metadata.                                                                                                                                                                   |
| `certManagerClusterIssuer` | string | Convenience field that adds the `cert-manager.io/cluster-issuer` annotation to the Ingress metadata.                                                                                                                     |
| `hosts[]`                  | array  | Host definitions. Each host may define `paths[]` with `path`, `pathType`, `serviceName`, and `servicePort`. When `serviceName` is omitted, defaults to the app name. `servicePort` accepts either a port name or number. |
| `tls[]`                    | array  | TLS entries; each entry's `hosts` array is copied verbatim. Secret names default to the app name.                                                                                                                        |

### Example

```yaml
apps:
  whoami:
    enabled: true
    replicas: 2
    image:
      repository: traefik/whoami
      tag: v1.10.2
    ports:
      - name: http
        containerPort: 8080
        service:
          port: 80
    ingress:
      enabled: true
      className: nginx
      certManagerClusterIssuer: letsencrypt-prod
      middlewares:
        stripPrefix:
          - /qt
      hosts:
        - host: whoami.local
          paths:
            - path: /
              pathType: Prefix
              servicePort: http
      tls:
        - hosts:
            - whoami.local

### Sidecar Example

```yaml
apps:
  nanobot:
    image:
      repository: ghcr.io/komailo/docker/nanobot/general-purpose
      tag: latest
    args: ["gateway", "--config", "/opt/nanobot/config.json"]
    volumes:
      - name: nanobot-data
        mountPath: /home/nanobot/.nanobot
        persistentVolumeClaim:
          claimName: nanobot-pvc
    sidecars:
      - name: whatsapp-bridge
        image: ghcr.io/komailo/docker/nanobot/general-purpose:latest
        args: ["channels", "login", "whatsapp"]
        volumeMounts:
          - name: nanobot-data
            mountPath: /home/nanobot/.nanobot
```

Copy the example block, rename the key (`whoami` → new service), and adjust ports/ingress requirements to onboard additional applications.


### `persistentVolumeClaims.<name>` objects

Every entry under `persistentVolumeClaims` renders a PVC from `templates/pvc.yaml`. If `hostPath` is supplied, it also renders a matching `PersistentVolume` and binds them automatically. Add a matching `volumes[].persistentVolumeClaim.claimName` inside the consuming app to mount it.

| Key                | Type   | Description                                                                                                                                      | Default         |
| ------------------ | ------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | --------------- |
| `storage`          | string | Required. Capacity request (for example `10Gi`).                                                                                                 | **required**    |
| `storageClassName` | string | Optional. Class the PVC should bind to. Automatically derived if `hostPath` is used.                                                             | unset           |
| `hostPath`         | string | Optional. Local path on the host to mount. When set, an associated `PersistentVolume` is created automatically.                                  | unset           |
| `accessMode`       | string | Optional. Access mode for the PV and PVC.                                                                                                        | `ReadWriteOnce` |
| `reclaimPolicy`    | string | Optional. Reclaim policy for the automatically created PV (only applies when `hostPath` is set).                                                 | `Retain`        |
| `backup.enabled`   | bool   | When `true`, renders Restic CronJobs for the PVC and enables the shared Restic SealedSecret.                                         | `false`         |
| `backup.schedule`  | string | Optional Cron expression for the snapshot job. Falls back to `defaults.backup.schedule`.                                                         | `*/30 * * * *`  |
| `backup.housekeepingSchedule` | string | Optional Cron expression for the housekeeping job. Falls back to `defaults.backup.housekeepingSchedule`.                                    | `@daily`        |
| `backup.pruningPolicy` | object | Optional overrides to the Retention policy used by the housekeeping job.                                                                       | see values      |

When backups are enabled:

- One CronJob handles snapshots (default every 30 minutes) using `restic/restic`, backing up `/data` (the mounted PVC).
- A second CronJob runs housekeeping once per day (default `@daily`) to prune old snapshots (`restic forget --prune`) and verify repository integrity (`restic check`).
- A suspended restore CronJob can be used to start a manual restore. All three jobs use the `restic-backup` Secret in the release namespace.

Example:

```yaml
persistentVolumeClaims:
  uptime-kuma-data:
    storageClassName: production-1
    storage: 10Gi
    backup:
      enabled: true
# ... other chart values ...
apps:
  uptime-kuma:
    volumes:
      - name: uptime-kuma-data
        mountPath: /app/data
        persistentVolumeClaim:
          claimName: uptime-kuma-data
```

#### Shared Restic credentials

Put the encrypted credentials in `.common-<cluster-name>.yaml` and load the target cluster's file before each app's values file:

```yaml
# .common-ott-production-1.yaml
restic:
  encryptedData:
    repository: "Ag..."
    password: "Ag..."
    # ssh_private_key: "Ag..."
    # ssh_known_hosts: "Ag..."
```

```sh
helm template my-app . --namespace my-app -f .common-ott-production-1.yaml -f my-app.yaml
```

Seal every value using the target cluster's Sealed Secrets public certificate and `--scope cluster-wide`. Copy the entries from `spec.encryptedData` into `restic.encryptedData`. Cluster-wide ciphertext can be unsealed under any name or namespace on the target cluster. Use credentials intended to be shared across those namespaces, and seal a separate file with each cluster's certificate.

```sh
kubectl create secret generic restic-backup --dry-run=client \
  --from-file=repository=/path/to/repository --from-file=password=/path/to/password -o yaml |
  kubeseal --scope cluster-wide --cert sealed-secrets.pem --format yaml
```

The chart requires `repository` and `password` when any PVC enables backups. Optional keys from the existing Secret, such as `ssh_private_key`, `ssh_known_hosts`, or other repository credentials, can be sealed and copied into the same map. When backups are enabled, `restic.encryptedData` supplies the single `restic-backup` SealedSecret in the release namespace. A second entry for that name and namespace in `sealed-secrets-manager.secrets` causes a render error. Use one release with PVC backups per namespace because the jobs share that Secret name.

### Private Repository Pull Secrets (`imagePullSecrets`)

Reference a Secret of type `kubernetes.io/dockerconfigjson` in the release namespace. To create it from encrypted values, use `sealed-secrets-manager.secrets` and seal the `.dockerconfigjson` key for the Secret name and release namespace.

```yaml
sealed-secrets-manager:
  secrets:
    - name: ghcr-pull-secret
      encryptedData:
        .dockerconfigjson: "Ag..."
      template:
        type: kubernetes.io/dockerconfigjson

imagePullSecrets:
  - ghcr-pull-secret
```

Root or `defaults.imagePullSecrets` entries apply to all Deployments, CronJobs, and Restic jobs. Use `apps.<name>.imagePullSecrets` to add pull secrets to a specific app.

### Upgrading to 4.0

Before upgrading, install the Sealed Secrets controller and CRD, migrate Secrets previously configured under `esm` to `sealed-secrets-manager.secrets` or provision them separately, and add the shared Restic ciphertext for releases with backups enabled. Remove the old `esm` and `clusterName` settings and the secret store settings under `globals`.

Coordinate removal of the old ExternalSecrets with creation of their replacements. If retaining an existing Secret during the handoff, release it from External Secrets ownership and annotate it with `sealedsecrets.bitnami.com/managed: "true"` for the Sealed Secrets controller to adopt. Confirm the replacement SealedSecrets have a `Synced` condition before resuming jobs or workloads that use them.
