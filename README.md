# Horilla HR - Helm Chart

A Helm chart for deploying the open-source [Horilla HR](https://www.horilla.com/) Django application with a PostgreSQL database on Kubernetes.

- **Chart Version:** `0.1.0`
- **App Version:** `2.5.0` (`horilla/horilla-hr:2.5.0`)
- **Database:** PostgreSQL `16-alpine`

---

## Chart Architecture

![component diagram](./chart-architecture-diagram.png)

Incoming traffic reaches the cluster through a `NodePort` service (`<release>-app-service`), which forwards requests to the Horilla Django pod on port `8000`. The app reads non-sensitive settings from a `ConfigMap`, credentials and `DATABASE_URL` from `Secret` resources, and connects internally to PostgreSQL via a `ClusterIP` service (`<release>-postgres-service`) on port `5432`. Static files, uploaded media, and database files are stored on persistent volumes.

---

## Prerequisites

- A running Kubernetes cluster (e.g., Minikube, kind, k3s, or a cloud cluster)
- `kubectl` configured to talk to your cluster
- Helm 3 installed
- Your cluster node IP address (for example, the output of `minikube ip` on Minikube)

---

## Quick Start

### 1. Configure `values.yaml`

Before installing, update `service.nodeIPAddress` in `values.yaml` to match your cluster node IP, and replace the default database password and Django secret key for non-local environments.

### 2. Install the Chart

Run this from the directory containing `horilla-chart`:

```bash
helm install my-horilla ./horilla-chart \
  --set service.nodeIPAddress=<YOUR_NODE_IP>
```

Or pass a custom values file:

```bash
helm install my-horilla ./horilla-chart -f custom-values.yaml
```

### 3. Verify the Deployment

```bash
helm status my-horilla
kubectl get pods,svc,pvc
```

### 4. Access the Application

Open your browser and go to:

```text
http://<YOUR_NODE_IP>:<nodePort>
```

With the default configuration, the port is `30080` (e.g., `http://192.168.49.2:30080`).

### Upgrade & Uninstall

```bash
# Upgrade after changing values or templates
helm upgrade my-horilla ./horilla-chart -f custom-values.yaml

# Uninstall the release
helm uninstall my-horilla
```

> **Note:** PersistentVolumes use the `Retain` reclaim policy, so uninstalling the release does **not** delete your data on the host under `/horilla/`.

---

## Configuration

The table below lists all configurable parameters in [`values.yaml`](./values.yaml):

| Parameter | Description | Default |
| --- | --- | --- |
| `service.type` | Intended Kubernetes Service type for the app *(see note below)* | `NodePort` |
| `service.nodePort` | External NodePort exposed on the cluster node | `30080` |
| `service.nodeIPAddress` | Node/load balancer IP used for Django `ALLOWED_HOSTS` and `CSRF_TRUSTED_ORIGINS` | `192.168.49.2` |
| `db.user` | PostgreSQL database username | `horilla_user` |
| `db.password` | PostgreSQL database password (also used for `DB_INIT_PASSWORD`) | `horilla_pass` |
| `db.name` | PostgreSQL database name | `horilla_db` |
| `db.port` | PostgreSQL service port | `5432` |
| `secret_key` | Django `SECRET_KEY` for the application | `horilla-secret-key-for-production-app` |

---

## What This Chart Deploys

All release-specific resource names are prefixed with `<release>` (the Helm release name).

| Template File | Kubernetes Resource(s) | Purpose |
| --- | --- | --- |
| `templates/horilla-app-deployment.yaml` | Deployment `<release>-horilla-web-app` | Runs 1 replica of `horilla/horilla-hr:2.5.0` as UID/GID `1000:1000` with a `busybox:1.36` initContainer that fixes ownership on `/app/staticfiles` and `/app/media`. |
| `templates/db-deployment.yaml` | Deployment `<release>-postgres-deployment` | Runs 1 replica of `postgres:16-alpine` configured with `POSTGRES_DB`, `POSTGRES_USER`, and `POSTGRES_PASSWORD`. |
| `templates/services.yaml` | Service `<release>-app-service` (`NodePort`)<br>Service `<release>-postgres-service` (`ClusterIP`) | Exposes the web app on port `8000` → `nodePort`, and exposes PostgreSQL internally on port `5432`. |
| `templates/app-configmap.yaml` | ConfigMap `<release>-horilla-app-cm` | Supplies `debug`, `allowed_hosts`, `csrf_origins`, `db_host`, `db_port`, `db_name`, and `time_zone`. |
| `templates/secrets.yaml` | Secret `<release>-db-secrets`<br>Secret `<release>-app-secrets` | Stores database credentials, Django `secret_key`, `db_init_password`, and the constructed `database_url`. |
| `templates/persistent-volumes.yaml` | PersistentVolume `<release>-media-pv`, `<release>-staticfiles-pv`, `<release>-postgres-pv` | Defines release-scoped `hostPath` storage volumes on the node under `/horilla/` with `Retain` reclaim policy. |
| `templates/pvc.yaml` | PVC `<release>-media-pvc`<br>PVC `<release>-staticfiles-pvc`<br>PVC `<release>-postgres-data-pvc` | Binds directly to the corresponding PVs (`storageClassName: ""`) for mounting into the pods. |
| `templates/NOTES.txt` | *(Post-install output)* | Prints quick status commands and a reminder to set `service.nodeIPAddress`. |
| `templates/_helpers.tpl` | *(Template helpers)* | Standard Helm helper definitions. |

---

## Storage & Persistence

| PVC Name | PV Name | Size | Host Path | Container Mount Path |
| --- | --- | --- | --- | --- |
| `<release>-media-pvc` | `<release>-media-pv` | `1Gi` | `/horilla/media-<release>` | `/app/media` (app pod) |
| `<release>-staticfiles-pvc` | `<release>-staticfiles-pv` | `500Mi` | `/horilla/staticfiles-<release>` | `/app/staticfiles` (app pod) |
| `<release>-postgres-data-pvc` | `<release>-postgres-pv` | `1Gi` | `/horilla/postgres_data-<release>` | `/var/lib/postgresql/data` (db pod) |

Because the Horilla container runs as non-root user `1000:1000`, the `fix-permissions` initContainer runs `chown -R 1000:1000 /app/staticfiles /app/media` before the app starts so it can write to those volumes.

---

## Important Notes

- **Replace default secrets:** Change `db.password` and `secret_key` in `values.yaml` before deploying to any shared or production environment.
- **Hardcoded ConfigMap values:** In `templates/app-configmap.yaml`, `debug` is hardcoded to `"1"` and `time_zone` is hardcoded to `"Asia/Kolkata"`. Edit that template if you need different values (e.g., `debug: "0"` for production).
- **Hardcoded Service type:** `templates/services.yaml` sets `type: NodePort` directly rather than reading `service.type` from `values.yaml`. To use `LoadBalancer` or `ClusterIP`, update `templates/services.yaml` directly.
- **Single-node storage:** PersistentVolumes and their `hostPath` directories are scoped per release (`<release>-media-pv`, `<release>-staticfiles-pv`, `<release>-postgres-pv`), so releases do not collide on storage. However, `hostPath` storage is still best suited for single-node/local clusters—for multi-node production clusters, replace the PVs/PVCs with a dynamic `StorageClass`. (If installing multiple releases in the same cluster, assign a unique `service.nodePort` to each.)
- **Re-installing with the same release name:** Because the PVs use `persistentVolumeReclaimPolicy: Retain`, you may need to remove or recycle the old PVs manually if re-installing a release with the same name while its previous PVs are still in a `Released` state.

---

## Chart Structure

```text
horilla-chart/
├── Chart.yaml
├── values.yaml
├── README.md
├── chart-architecture-diagram.png
├── charts/
└── templates/
    ├── _helpers.tpl
    ├── NOTES.txt
    ├── app-configmap.yaml
    ├── db-deployment.yaml
    ├── horilla-app-deployment.yaml
    ├── persistent-volumes.yaml
    ├── pvc.yaml
    ├── secrets.yaml
    ├── services.yaml
    └── tests/
```
