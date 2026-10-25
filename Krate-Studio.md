# Krate Studio User Guide

Krate Studio is the graphical control plane for Krate and EPC Kafka distributions. It provides a zero-CLI, multiplatform interface for operators, test and validation (TnV) engineers, customer support, and release teams.

Everything available through `./krate` and the `Makefile` can be performed directly from Krate Studio in your browser, running 100% offline without external network calls, remote CDNs, or pip packages.

---

## 1. Starting Krate Studio

Krate Studio runs on macOS, Windows, and Linux without requiring command-line configuration:

| Operating System | How to Start | What Happens |
| :--- | :--- | :--- |
| **macOS** | Double-click `Krate-UI.command` in Finder | Locates Python 3, starts the local daemon with bytecode suppression, and opens your default browser. |
| **Windows** | Double-click `Krate-UI.bat` in Windows Explorer | Detects native Python 3 or falls back to WSL2 (`wsl.exe python3 -B ui/krate_ui.py`) and launches the interface. |
| **Linux Desktop** | Double-click `Krate-UI.desktop` or run `./krate-ui.sh` | Launches the Studio daemon and opens the desktop browser via `xdg-open`. |
| **Command Line / Server** | `./krate studio` (from `kraft/` or `epc/`) or `make ui` | Starts Krate Studio on `http://127.0.0.1:8686` with a secure one-time bootstrap token. |

When launched, Krate Studio automatically exchanges the one-time bootstrap token for an `HttpOnly`, `SameSite=Strict` session cookie, clears the token from the browser address bar, and enters the dashboard.

---

## 2. Setup & System Doctor

The **Setup & Doctor** view handles first-run cluster initialization and automated preflight host verification.

![Setup & System Doctor](images/studio/01-setup-and-doctor.jpg)

### Air-Gapped Setup Workflow
The four-step workflow guides initial deployment in strict sequence:
1. **Docker Engine**: Verifies Docker daemon socket accessibility and Docker Compose version (≥ 2.20.2 required). Click **Install Docker** to install the bundled offline Docker packages if missing.
2. **TLS Certificates**: Verifies the cluster public certificate and private key in `certs/`. Click **Gen Certs** to create or renew self-signed SAN certificates covering the host FQDN and IP addresses.
3. **Offline Images**: Asserts all pinned container image archives are loaded into Docker. Click **Load Images** to load images from `images/` without network access.
4. **Start Cluster**: Boots the Kafka brokers, Kafbat UI, and Nginx TLS proxy in proper dependency order.

### Preflight Diagnostics Checklist
Evaluates six core system components before touching the host:
- **Docker Engine**: Requires version 25.0.3 or newer.
- **Docker Daemon**: Confirms daemon is active and socket permissions are valid.
- **Docker Compose**: Requires version 1.29.2+ (2.20.2+ for Keycloak SSO).
- **Compose File**: Validates syntax and presence of `docker-compose.yml`.
- **TLS Certificate**: Checks presence and validity of `certs/server.crt` and `server.key`.
- **Configuration**: Verifies `.env` settings.

When an issue is detected (such as a busy port or missing certificate), an inline **1-Click Fix** action appears directly in the checklist row to resolve the condition automatically.

---

## 3. Cluster Services & Lifecycle

The **Cluster Services** panel displays real-time container states, port bindings, and lifecycle controls.

![Cluster Services & Nodes](images/studio/02-cluster-services.jpg)

### Service Controls
- **Start All**: Boots the full cluster and runs post-start health checks.
- **Stop All**: Pauses all containers while preserving data volumes.
- **Restart All**: Performs a rolling restart of all cluster services.
- **Check Health**: Queries container health endpoints and reports instant status.
- **Service Filter Chips**: Filter the service list by **All Services**, **Brokers**, **UI & Proxy**, **Identity / SSO**, or **Monitoring**.
- **Individual Controls**: Each container card provides dedicated **Restart** and **View Logs** buttons.

---

## 4. Consumer Lag & Health Matrix

The **Lag & Health Matrix** view tracks consumer group progress, partition distribution, and message lag depth.

![Consumer Lag & Health Matrix](images/studio/03-lag-and-health-matrix.jpg)

### Single-JVM Batch Architecture
Instead of invoking a separate Java Virtual Machine for every individual consumer group, Krate Studio queries all consumer groups in a single batch call (`kafka-consumer-groups.sh --describe --all-groups`). Metrics refresh in under 2 seconds.

### Metrics & Partition Tree
- **Top Metrics**: Displays **Active Consumer Groups**, **Total Partitions**, **Max Observed Lag**, and composite **Lag Status**.
- **Show Lagging Only**: Toggle this Material UI switch to filter out caught-up groups and isolate partitions that are falling behind.
- **Tree Inspector**: Expand any consumer group to inspect individual partition IDs, current log offsets, log-end offsets, and per-partition lag numbers.

---

## 5. Configuration Editor

The **Configuration** panel manages `.env` and `monitoring/.env` settings with built-in validation.

![Configuration Editor](images/studio/04-configuration-editor.jpg)

### Editing Rules
- **Cluster .env**: Manages broker ports, cluster names, TLS hostnames (`KAFKA_UI_FQDN`), and retention periods.
- **Monitoring .env**: Configures Prometheus scrape intervals, Grafana ports, and email alert settings.
- **Automated Backups**: Every save operation automatically creates a timestamped `.env.bak` file before writing changes.
- **Protected Image Pins**: Image digests (`*_IMAGE`) are read-only in the editor to prevent accidental divergence from `.env.template`.

---

## 6. Identity & User Management

The **Identity & Users** panel manages local Keycloak directory accounts, roles, database backups, and secret rotation.

![Identity & User Management](images/studio/05-identity-and-users.jpg)

### Adding a User
Click **Add User** to open the user provisioning dialog:

![Provision User Account](images/studio/05b-modal-add-user-mui-switches.jpg)

1. Enter the username (lowercase letters, digits, `.`, `_`, `@`, `-`).
2. Enter an optional email address (mandatory when Grafana or Perses realm SSO is enabled).
3. Toggle assigned roles using the Material UI switches:
   - **Admin**: Full cluster, topic, and security administrative rights (`KRATE_ADMINS`).
   - **Viewer**: Read-only topic inspection and metrics rights (`KRATE_VIEWERS`).
4. Click **Provision User**.

### One-Time Password Reveal Card
To prevent temporary passwords from leaking into persistent server logs or terminal history, Krate Studio extracts the generated temporary password into an ephemeral modal:

![One-Time Password Generated](images/studio/05c-modal-otp-reveal.jpg)

- The temporary password is shown **once only**.
- It is scrubbed from the server ring buffer and SSE stream.
- Click **Copy to Clipboard** to copy the password for the operator. The user must enroll TOTP and set a new password on first login.

---

## 7. SSO & Dual Auth Orchestrator

The **SSO Wizard** automates Keycloak client provisioning, OpenID Connect (OIDC) federation, and rolling service reconciliation for Grafana and Perses.

![SSO & Dual Auth Orchestrator](images/studio/06-sso-wizard.jpg)

### 5-Stage Execution Pipeline
Click **Run SSO Orchestration** to run the zero-downtime transition:
1. **Stage 1 — Discovery & Preflight**: Asserts PostgreSQL health, Keycloak admin token validity, and TLS certificate SAN coverage.
2. **Stage 2 — Realm & Clients**: Provisions the `krate-grafana` or `krate-perses` OIDC client and configures group mappers.
3. **Stage 3 — Dual Auth Provisioning**: Updates configuration while preserving local admin fallback credentials.
4. **Stage 4 — Service Reconciliation**: Recreates the monitoring proxy and target containers with the updated SSO profile.
5. **Stage 5 — Verification & Probe**: Probes the OIDC token endpoint and verifies authentication paths.

If enterprise federation ever experiences an outage, click **Emergency Fallback to Local** to immediately restore local basic authentication.

---

## 8. Cluster Observability & Health Probes

The **Observability** view provides direct links to monitoring portals and displays active Prometheus health probes.

![Cluster Observability & Metrics](images/studio/07-observability.jpg)

### Monitoring Portals
- **Grafana Dashboards** (`:3000` or `/grafana/`): Pre-seeded broker performance, JVM metrics, and host resources.
- **Kafbat UI** (`:8080`): Topic management, message browser, and consumer group inspector.
- **Perses Observability** (`:3443`): Declarative GitOps dashboards over HTTPS.
- **Loki Log Streams**: Centralized log explorer for brokers, Keycloak, and proxy containers.

### Health Probes Table
Continuously monitors critical Kafka alert conditions:
- `UnderReplicatedPartitions`: Alerts when topic partitions fall below replica quorum.
- `OfflinePartitionsCount`: Alerts when partitions have no active broker leader.
- `BrokerActiveController`: Verifies exactly one active KRaft controller node.
- `DiskSpaceLow`: Warns when host storage utilization exceeds 85%.

---

## 9. Release Artifacts & Remote SSH Bootstrapper

The **Release & Gates** view provides package inspection, formal acceptance gate testing, and zero-CLI remote server management.

![Release Artifacts & Acceptance Gates](images/studio/08-release-and-gates.jpg)

### Zero-CLI Remote Host Bootstrapper
Allows managing an air-gapped target VM directly from a laptop without opening an SSH terminal on the server:
1. Enter the **Target Remote Host / IP**, **SSH Username**, **Port**, and optional **SSH Password** or key.
2. Click **Verify Host Fingerprint (TOFU)**.
3. Krate Studio connects via `ssh-keyscan` and displays the host key fingerprint dialog:

![SSH Host Key Verification TOFU](images/studio/08b-modal-tofu-ssh-fixed.jpg)

4. Verify the fingerprint matches your server console and click **Trust & Connect**.
5. Krate Studio records the verified key, starts the remote agent over loopback, and tunnels all UI operations through OpenSSH.

---

## 10. Live Execution Terminal Drawer

The collapsible **Live Execution Terminal** provides visibility into background jobs and command streams.

![Live Execution Terminal Drawer](images/studio/09-live-terminal-drawer.jpg)

- **Slide-Up Drawer**: Click **Terminal** in the top AppBar to toggle the drawer.
- **ANSI Terminal Output**: Streams real-time color output for all executing tasks.
- **Stream Reconnection**: A 10,000-line ring buffer per job ensures that refreshing the browser or switching views never loses in-progress output (`Last-Event-ID` automatic resume).
- **Controls**: Filter lines with the search input, toggle **Auto-Scroll**, or clear the display.

---

## 11. Dark & Light Theme Modes

Click the Sun/Moon icon in the top AppBar to toggle between dark and light themes:

![Light Theme Mode](images/studio/10-light-mode.jpg)

- **Dark Mode**: Material UI dark palette (`#121212` background, `#1e1e1e` paper surfaces) with high-contrast text.
- **Light Mode**: Material UI light palette (`#f4f6f8` background, `#ffffff` paper cards) with subtle elevation shadows.
- Preferences are saved automatically to local storage.
