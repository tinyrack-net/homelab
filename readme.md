<div align="center">

# Homelab

**A Flux GitOps repository for my personal homelab Kubernetes cluster.**

[GitOps](#gitops) · [Disaster Recovery](#disaster-recovery) · [Bootstrap](#bootstrap) · [Version sweep](#version-sweep)

</div>

---

This repository manages the desired state of my personal homelab `production` cluster.

It runs Flux on K3s and uses the manifests under `apps` and `infrastructure` to declaratively manage applications, networking, certificates, storage, and observability.

## GitOps

- `clusters/production` is the Flux bootstrap path.
- `infrastructure/overlays/production` contains the cluster foundation.
- `apps/overlays/production` contains homelab application configuration.
- `apps/base/*` and `infrastructure/base/*` hold the workload manifests.
- Secrets are encrypted with Sealed Secrets before they are committed.
- `ansible/` prepares the replacement machine used for cluster migration.

## Disaster Recovery

Recovery uses the normal production path. There is no separate recovery Flux
installation or recovery overlay.

Before bootstrapping a replacement cluster, temporarily remove the application
entry point from Flux and push that change:

```bash
mv clusters/production/apps.yaml clusters/production/apps.yaml.bak
git add clusters/production/apps.yaml clusters/production/apps.yaml.bak
git commit -m "chore: pause applications for cluster recovery"
git push
```

Use `ansible/` to install K3s, bootstrap Cilium, and restore the Sealed Secrets
private key before bootstrapping Flux from `clusters/production`. The bootstrap
uses the same `cilium` Helm release and values that Flux adopts later. Wait until
the infrastructure and Longhorn backup target are ready. Access Longhorn without
ingress if necessary:

```bash
kubectl -n longhorn-system port-forward service/longhorn-frontend 8000:80
```

In the Longhorn UI, restore the latest `Ready` system backup created by the same
Longhorn minor version. The system backup restores application volumes from
their latest volume backups.

PostgreSQL is restored by CloudNativePG from Barman S3 backups, not from
Longhorn volume backups. Before enabling applications, remove any CNPG data
PVCs restored by an old Longhorn backup and confirm their PVs and Longhorn
volumes are gone:

```bash
kubectl get pvc -A -l cnpg.io/pvcRole=PG_DATA
kubectl delete pvc -A -l cnpg.io/pvcRole=PG_DATA
kubectl get pv
```

Enable applications again and push the change:

```bash
mv clusters/production/apps.yaml.bak clusters/production/apps.yaml
git add clusters/production/apps.yaml clusters/production/apps.yaml.bak
git commit -m "chore: resume applications after cluster recovery"
git push
```

All 17 production CNPG clusters run PostgreSQL 19 and declare `bootstrap.recovery`.
Use the `externalClusters` source and matching Barman `serverName` in each
manifest. The storage prefix may still include `18`; the active server name
ends in `-pg19`. Never restore a physical PG18 backup directly into PG19.
Keep writers, workers and scheduled jobs stopped until recovery is verified.
For a restore test use a separate cluster name, no production WAL archiver,
and isolated network policies. Check the backup ID, end WAL, table counts,
sequences, extensions and application readiness before reconnecting clients.

The `retain18-*-0102` clusters are offline-from-applications recovery copies
from the 2027-01-02 cutovers, not current replicas. Preserve their PVCs and
isolation policies. They do not include writes made after the cutovers.
Immich uses the PG19 build of pgsty VectorChord 1.5.0 and pgvector 0.8.7.
Verify both `clip_index` and `face_index` with Immich's configured probe count,
and check JuiceFS metadata and media mounts separately.

Unum runs on `unum-single` in `assistant-system` (16 GiB, one database
`core`, schemas `public`, `unum_hub` and `unum_vault`). For disaster recovery
keep the app and image automation paused. **Do not start an empty `initdb`
cluster in place of a restore.** Restore the latest verified base backup and WAL
from `unum-database-backup-store-pg18`, server `unum-single-pg19`, into an
isolated target. Use a distinct archive server name for a replacement writer.
Restore the original Vault key and matching attachment store separately. Verify
the three migration histories, OIDC, sessions, Vault and file access before
switching traffic. The application uses the CNPG-generated `unum-single-app`
connection, not separate Hub and Vault URLs.

Legacy archives are not the active recovery source. Final backups for
`assistant-database-pg18` (20270101T174043) and `unum-database-pg18`
(20270101T174044) were restored and compared before the two old clusters
were retired. The prior definitions are in Git at `468b81b`; no backup objects
were purged from S3. The active store has a 30-day retention policy; retired
prefixes may need a separate lifecycle review.

Guacamole recovery must use `guacamole-db5-store` (`database-18-db5`,
server `guacamole-db5-pg19`) for both recovery and WAL archiving. The legacy
`database-18` archive predates cutover; never use it for automatic recovery.

devenv keeps its state (users, environments, SSH host keys, tokens) in the CNPG
cluster `devenv-database-cluster` (`bootstrap.recovery` from
`s3://tinyrack-homelab/apps/devenv/database-18`), and home volumes
(`<env>-home`) come back with the Longhorn system backup. No devenv specific
step: environments whose home volume is not restored yet wait
(`AwaitingVolume`) instead of starting empty, and keep their LAN addresses
and SSH host keys. See devenv's `docs/disaster-recovery.md`.

## Bootstrap

### K3s, Cilium, and Sealed Secrets key

Store the become password and every Sealed Secrets key (`vault_sealed_secrets_keys`)
in the Ansible Vault, then let Ansible prepare everything up to the Flux boundary.
The vault password is the Bitwarden item `ansible vault (homelab)`; `vault-pass.sh`
reads `ANSIBLE_VAULT_PASSWORD` or the gitignored `.vault_pass`:

```bash
cd ansible
make vault-edit
make preflight
make check
make apply
make apply
make verify
cd ..
```

Do not bootstrap Flux until `make verify` confirms that Cilium is healthy and
that every Sealed Secrets key in the new cluster matches the Vault values. K3s starts
with Flannel, its network-policy controller, and kube-proxy disabled; Cilium must
therefore be running before Flux controllers and workloads can start.

### Flux

```bash
flux bootstrap github \
  --repository=homelab \
  --branch=main \
  --path=./clusters/production \
  --owner=tinyrack-net
```

Flux reconciles the `cilium` HelmRelease in `kube-system` and takes over the
release installed by Ansible. Multus remains the first CNI configuration and
delegates the primary Pod network to Cilium.

## Configuration files

- Keep a HelmRelease focused on chart lifecycle and load chart configuration
  from a sibling `<component>.values.yaml` through `spec.valuesFrom`.
- Generate Helm values ConfigMaps with a stable name, the
  `reconcile.fluxcd.io/watch: Enabled` label, and `values.yaml` as the data key.
- Keep application-native YAML, TOML, JSON, ENV, and Alloy River configuration
  in files named for the owning component. Use Kustomize's default name hash
  when a Pod directly mounts or imports a ConfigMap so changes roll the Pod.
- Disable the name hash only when the consumer requires a stable name, such as
  Helm values and Alloy's externally managed, dynamically reloaded ConfigMap.
- Keep credentials out of values and configuration files. Secrets remain
  encrypted SealedSecret manifests or references to existing Secrets.

## Version sweep

Renovate **is running** via `.github/workflows/renovate.yml` and keeps a
`Dependency Dashboard` issue open. The workflow only supplies the trigger: the
schedule itself lives in `renovate.json5` (`* * * * 6` (all Saturday), Asia/Seoul),
so that file is the single owner of *when* runs happen. Do not add a second
schedule in the workflow.

The workflow needs a `RENOVATE_TOKEN` repository secret (classic PAT with `repo`
and `workflow` scopes). Without it the job fails immediately with
`'token' MUST be passed using its input`.

Confirm the state before assuming an automatic update:

```bash
gh workflow list --repo tinyrack-net/homelab
gh run list --repo tinyrack-net/homelab --workflow renovate.yml --limit 5
gh issue list --repo tinyrack-net/homelab --search "Dependency Dashboard"
gh pr list --repo tinyrack-net/homelab --search renovate
```

Renovate does not cover everything, so a manual sweep is still needed for the
items below. Refresh one layer at a time, commit per layer, and verify before
moving on.

### Sweep checklist

1. **Flux controllers** — `clusters/production/flux-system/gotk-components.yaml`
   is generated, so compare its `# Flux Version:` header and image tags with the
   latest upstream release by exporting that release:
   `flux install --version=<v> --components=source-controller,kustomize-controller,helm-controller,notification-controller,image-reflector-controller,image-automation-controller --export`,
   then check `kubectl kustomize ./clusters/production/flux-system`. The local
   `flux` CLI drifts behind the deployed version, so check its version first —
   the manifest must be regenerated with a CLI of the target version.
2. **K3s** — take the version from the K3s release channel
   (`curl -s https://update.k3s.io/v1-release/channels`) or the upstream GitHub
   releases, and update both
   `infrastructure/base/k3s-upgrade/k3s-server-plan.yaml` (the `version:` field
   drives the upgrade; `upgrade.image` stays untagged) and
   `ansible/roles/setup_k3s_server/defaults/main.yml`.
3. **Helm charts** — `helm search repo <repo>/<chart> --versions` and bump
   `spec.chart.spec.version` in the owning `*.helm-release.yaml`. Render the base
   with `helm template` and `kubectl kustomize ./infrastructure/base/<name>`
   before committing, because a new chart minor can rename values keys and
   silently drop configuration. Most HelmReleases inline their values, so dedent
   the `values:` block by 4 spaces into a scratch file to render it.
4. **Remote release manifests** — `infrastructure/base/cloudnative-pg` and
   `infrastructure/base/system-upgrade-controller` pull manifests from upstream
   release URLs. Check their releases and diff the rendered output.
5. **Container images** — `docker buildx imagetools inspect <ref>` for the
   newest tag, then re-pin the digest.
6. **Node components** — K3s ships its own coredns, metrics-server,
   local-path-provisioner, and kubectl. They move with the node and are not
   pinned in this repository.
7. **Node OS packages** — `apt list --upgradable` on the node, then
   `apt-get -y -o Dpkg::Options::=--force-confold upgrade`. Check
   `/var/run/reboot-required` afterwards; a reboot restarts every workload and
   detaches/reattaches every Longhorn volume, so schedule it as its own step,
   never in the middle of a sweep. Take an etcd snapshot first:
   `k3s etcd-snapshot save --name pre-reboot-<date>`.

### What Renovate covers

`renovate.json5` has `flux` and `kubernetes` managers plus regex
`customManagers` for the cases the built-in managers miss:

| Manager | Files |
|---|---|
| CloudNativePG operands | YAML under `apps/base` and `infrastructure/base` (`imageName:`) |
| OT Redis operands | `apps/base/**/*.redis.yaml` (`quay.io/opstree/redis:`) |
| K3s Plan version | `infrastructure/base/k3s-upgrade/k3s-server-plan.yaml` |
| CloudNativePG + Barman manifests | `infrastructure/base/cloudnative-pg/kustomization.yaml` |
| BrowserOS neo image | `apps/base/browseros/*.deployment.yaml` |

`rancher/system-upgrade-controller` is deliberately disabled: its CRD and RBAC
are vendored by hand and must be refreshed manually.

### Image digests

Every `@sha256:` must be refreshed together with its tag. The node is
`linux/amd64`:

```bash
docker buildx imagetools inspect <registry>/<path>:<tag> --format '{{json .Manifest}}' \
  | jq -r 'if .manifests then (.manifests[] | select(.platform.os == "linux" and .platform.architecture == "amd64") | .digest) else .digest end'
```

The repository mixes both conventions, so **match the convention already used in
the file** rather than picking one:

| Convention | Files |
|---|---|
| **amd64** platform digest | `nginx-unprivileged`, `nextcloud-mcp-server` (postRenderer), `multus-cni` |
| **index** (multi-arch) digest | everything else, including `eceasy/cli-proxy-api`, `n8nio/n8n`, `n8nio/runners`, `searxng/searxng`, `cloudflared`, `open-webui`, `immich`, `nextcloud`, the CloudNativePG operands and `quay.io/opstree/redis` |

Getting this backwards pins the wrong image without any error from Kubernetes.

### Pitfalls found by hand

- Registry tags drift into pre-release channels: `n8nio/n8n` publishes `2.43.x`
  with `prerelease: true` while `2.42.5` is the promoted stable release. Check
  the GitHub release `prerelease` flag and the image `stable` tag before bumping.
- A new image tag may not exist for every distribution: `eclipse-mosquitto`
  publishes `2.1.x` only as `-alpine`, and `tailscale/tailscale` tags a release
  before it publishes an image. Verify the image, not just the release. Mosquitto
  2.1 refuses ConfigMap and Secret files that Kubernetes mounts through symlinks
  unless `MOSQUITTO_UNSAFE_ALLOW_SYMLINKS=true` is set.
- Docker Hub throttles anonymous pulls per egress IP, and the workstation and the
  node share one, so probing registries during a rollout can break it with `429
  Too Many Requests`. Pre-seed the node from a pull-through mirror instead of
  waiting: `k3s ctr -n k8s.io images pull mirror.gcr.io/<path>:<tag>` and then
  `k3s ctr -n k8s.io images tag mirror.gcr.io/<path>:<tag> docker.io/<path>:<tag>`.
- `kubectl get backup -A` resolves to MariaDB backups. Name the resource
  explicitly: `kubectl get backups.postgresql.cnpg.io -A`.
- A CNPG `Backup` can sit in `started` forever if the controller could not write
  its status back during an API-server stall, and that blocks every later
  `ScheduledBackup` run with "The system is already taking a backup". Confirm no
  `barman-cloud-backup`/`pg_basebackup` process is running in the instance pod
  (`kubectl exec ... -c postgres -- ps aux`), then delete just that `Backup` CR —
  its completed siblings and the S3 objects are untouched. The scheduled backup
  then runs the next missed slot.
- A failed CNPG backup whose log ends in
  `Read timeout on endpoint URL: "https://storage..."` followed by
  `ValueError: I/O operation on closed file` is a transient object-store timeout,
  not corruption. Re-run it with a one-off `Backup` CR before treating it as a
  data problem.
- The Traefik LoadBalancer IPs are not reachable from the workstation. Verify an
  ingress with `kubectl -n <namespace> port-forward service/<service> <local>:<port>`.
  Note `port-forward` to a Service rotates pods on each invoke, so a `000` there
  usually means the local forward was not ready yet, not that the route is broken.
  Public HTTPS is the fastest real check:
  `curl -o /dev/null -w '%{http_code}' https://<host>`.
- Snapshot stateful volumes before a sweep that touches storage or the node: a
  Longhorn `Snapshot` per volume, a Longhorn `SystemBackup`, and a manual CNPG
  `Backup` in every namespace. Delete those snapshots once the sweep is verified:
  they are not backed up and keep the old blocks on the node disk.
- Longhorn snapshots hold real disk space on the single node, and new volumes
  stay `faulted` ("disks are unavailable") once free space drops below
  `storage-minimal-available-percentage` (25%). Shrinking PVCs does not help:
  the space is in snapshots, not in volume sizes. The
  `longhorn-snapshot-cleanup` DeletingPolicy (`backup-cleanup`) removes any
  snapshot whose exact Completed `Backup` exists in VersityGW, except the newest
  backed-up one per volume (the base for the next incremental backup), and the
  `longhorn-snapshot-cleanup` RecurringJob (05:00) purges them. A snapshot only
  marked removed frees its space after a purge (Longhorn UI → volume → Purge
  snapshots, or the `snapshotPurge` volume action). Label a snapshot
  `tinyrack.net/protected=true` to keep it.
- **This node can restart k3s under I/O pressure.** The node is Proxmox VM 101
  on `proxmox-main`; its root disk is a thick LVM volume on an NVMe SSD, exposed
  with `ssd=1` (`/sys/block/sda/queue/rotational` is `0`). Before 2026-11-17 the
  flag was missing and the guest saw a rotational disk; etcd has logged
  `slow fdatasync` spikes up to 6s. When a lease renewal exceeds its deadline k3s
  exits with status 1 instead of retrying, so every controller pod restarts with
  exit code 255 and in-flight API writes are lost. Symptom to recognise:
  `kubectl` returning `connection refused` or `context deadline exceeded`
  mid-reconcile while everything looked healthy a minute earlier. It is not caused
  by the version being deployed. Check severity with
  `ssh homelab 'systemctl show k3s -p NRestarts'` and
  `journalctl -u k3s | grep -c 'apply request took too long'`; recover by waiting
  for `/readyz` to return `ok`, then re-run the interrupted reconcile.
- **A VM shutdown can stall in the final `systemd-shutdown` stage.** Longhorn's
  iSCSI devices disappear before every container process exits, so a process
  such as `multus-daemon` can block on I/O and `qm shutdown --timeout 300` fails
  with `VM quit/powerdown failed` while the guest already sits at
  `poweroff.target`. Check the console (`screendump` via `qm monitor 101`), send
  `sendkey alt-sysrq-s` then `sendkey alt-sysrq-u` to sync and remount read-only,
  and wait for QEMU to exit before `qm start 101`. Take an etcd snapshot first.
  After the node is back, check two things a cold boot breaks:
  - `traefik-external` loads the CrowdSec plugin from its
    `fetch-crowdsec-plugin` init container, which retries until egress works,
    so a pod no longer starts without the plugin. A pod stuck in `Init:0/1`
    after a boot means the download still fails: check that init container's
    log. (Before 2026-12, Traefik downloaded the plugin itself, started without
    it when egress was not ready, and served 404 on every `websecure` route
    while `/ping` stayed healthy.)
  - The `crowdsec-agent` DaemonSet pod keeps its name across the reboot and its
    init container fails with `user already exist`, or the pod sits in
    `Unknown` with 0 ready. Delete the pod, then remove the stale entry with
    `cscli machines delete <old-pod-name>`.
  - Forgejo's `configure-gitea` init container syncs the `issuary` OAuth source
    through the public `https://auth.winetree94.com` discovery URL. While the
    external Traefik returns 404 it crash-loops, and keeps doing so after the
    route recovers until its back-off expires. Delete the Forgejo pod once the
    discovery URL returns 200.
- Helm 4.3.3 (helm-controller 1.7.3, Flux 2.10.2) refuses external `$ref`s in a
  chart's `values.schema.json` (helm/helm#33046). Charts built on the bjw-s
  common library (immich) fail with `external schema $ref resolution is not
  supported`; their HelmReleases set `disableSchemaValidation: true`. A
  Kustomization stuck waiting on such a release does not pick up the fixed
  revision until the release is reconciled, so patch the live HelmRelease too.
- K3s v1.37.3 ships the packaged `gateway-api-crd` HelmChart with both
  `takeOwnership` and `forceConflicts`, and its install job loops on
  `forceConflicts enabled when serverSideApply disabled` (k3s-io/k3s#15101).
  `infrastructure/base/k3s-upgrade/gateway-api-crd.helm-chart-config.yaml`
  overrides it; drop it once a K3s release fixes the manifest.

## CNI migration

The production cluster was migrated from Flannel and kube-proxy to Cilium. The
one-time migration and rollback playbooks were removed after verification.

## Traefik network policy ownership

- Keep only shared entrypoint, Kubernetes API, and telemetry access in the
  Traefik infrastructure policies.
- Put route-specific access beside its owning application or proxy in a
  `<owner>.traefik.cilium-network-policy.yaml` file.
- Create the policy in `traefik-system` or `traefik-external-system`, name it
  `route-<owner>`, and add the `networking.tinyrack.net/owner` label and
  `networking.tinyrack.net/hosts` annotation.
- Use `toServices` with the backend target port for Kubernetes Services and
  `toCIDRSet` with a `cidrGroupRef` plus explicit ports for LAN or ExternalName
  backends.
- Group routes that share a backend into one owner policy. Host annotations are
  documentation and do not enable Cilium L7 HTTP filtering.

## Cilium CIDR groups

CIDR literals in network policies are replaced by `CiliumCIDRGroup` aliases so a
reader can tell which network or host a rule targets.

- Define network groups (`lan`, `vpn-server`, `vpn-control`, `tailscale`) and
  one group per LAN host in `infrastructure/base/network-security`.
- Reference groups with `fromCIDRSet`/`toCIDRSet` and `cidrGroupRef`; list
  several refs when a rule needs several networks.
- `homelab-host-firewall` depends on the `network-security` Kustomization, so a
  group always exists before a policy that references it is applied.
- Cilium has no alias for ports and `except` only accepts literal CIDRs, so those
  stay explicit and carry a comment describing their purpose.

## Sealed Secrets

```bash
kubectl create secret generic some-secret \
  --namespace some-namespace \
  --dry-run=client \
  --from-literal=SOME_SECRET_KEY=SOME_SECRET_VALUE \
  -o yaml | \
  kubeseal --cert ./tinyrack-homelab-secret-key.crt \
  > ./some.secret.yaml
```

Key management:

- The controller runs with `keyrenewperiod: "0"` and never creates keys on its own.
- Every active key is in the Ansible Vault as `vault_sealed_secrets_keys` (oldest
  first). `restore_sealed_secrets_key` restores all of them before Flux, and
  `make preflight` checks that `tinyrack-homelab-secret-key.crt` is the newest one.
- To rotate, create a new key in the cluster, append it to `vault_sealed_secrets_keys`,
  replace the committed certificate with its `tls.crt`, and run `make verify`. Keep old
  keys until every SealedSecret has been resealed.
