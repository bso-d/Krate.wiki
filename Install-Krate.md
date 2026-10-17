This page installs Krate on a server **with no internet access**, from the package you copied there
in [Get the installation package](Get-the-installation-package). You need administrator access
(`sudo`) on the server. The steps are the same for both editions; the places where Ubuntu (Krate) and
RHEL (EPC) differ are marked.

## Before you start

- **The server.** Ubuntu 22.04 or 24.04 for Krate; RHEL 9 for EPC. Its processor type must match the
  package (`amd64` for x86_64, `arm64` for ARM64). Leave room for the package, the loaded images and
  the messages you will store.
- **Docker Compose 2.20.2 or newer.** Krate sign-in needs it; check with `docker compose version`. The
  Docker packages that come with the package include a newer one, but a server that already had
  Docker may have an older plugin.
- **A public name.** Decide the name people will type in their browsers, for example
  `krate.example.com`. Make it resolve to the server in your DNS, for the people who use Krate and for
  the server itself: `auth apply` (on the next page) checks the sign-in address over HTTPS from the
  server, and fails if the server cannot resolve the name. If the server cannot use that DNS record,
  add a line to the server's `/etc/hosts` instead (step 5 shows an example). You will give Krate this
  name in step 5; for Grafana and Perses sign-in it must **not** be `localhost` or an address like
  `127.0.0.1`.
- **A certificate.** Krate can make a self-signed certificate for you (browsers then show a trust
  warning), or you can supply your organisation's certificate.
- **Free ports.** The ports in the table below must be free. `./krate doctor` (step 3) checks the proxy
  and broker ports; the monitoring ports (3443, 3000, 9090 and 3100) must be free too, and `doctor`
  does not check them.

| Port on the server | Used for |
| --- | --- |
| 443 and 80 | The proxy: Kafbat UI and the sign-in pages over HTTPS (443), and the plain-HTTP port (80) |
| 9092 to 9095 and 19092 to 19095 (Krate); 9092 and 9093 (EPC) | Kafka brokers, for your applications |
| 3443 | Perses dashboards over HTTPS (after monitoring is started) |
| 3000 | Grafana, until you switch it to Krate sign-in; afterwards Grafana is served through the proxy at `/grafana/` |
| 9090 and 3100 | Prometheus and Loki, reachable from the server itself only |

## 1. Unpack the package

In the directory that holds the package and its `.sha256` file:

```bash
sha256sum -c krate-kraft-v1-amd64.tar.gz.sha256
tar -xzf krate-kraft-v1-amd64.tar.gz
cd krate-kraft-v1-amd64
```

The checksum line must end in `OK`. For EPC the file names start with `krate-epc-` instead.

## 2. Install Docker, if the server has none

If the package includes Docker packages and the server does not have Docker yet:

```bash
sudo ./krate docker-install
```

```text
  ! Added root to docker group.
  ! Run 'newgrp docker' or log out and back in before using Docker without sudo.

  ✓ Docker version 29.9.1, build dfc520d
  ✓ Docker Compose version v5.6.0
  ✓ Docker installed successfully.
```

The version numbers depend on your package. Because you ran it with `sudo`, it added `root` to the
`docker` group, as the first line says; keep putting `sudo` before every `./krate` command, as this
guide does.

| | Ubuntu (Krate) | RHEL 9 (EPC) |
| --- | --- | --- |
| Installed from | The bundled `.deb` packages, with `dpkg` | The bundled `.rpm` packages, with network repositories switched off |
| If something is missing | `dpkg` may try `apt-get` to repair missing dependencies, so make sure the server already has the operating-system packages it needs | Missing operating-system packages must be supplied locally. If `container-selinux` is not installed, the bundled copy is added when it matches the server's `selinux-policy`; otherwise install it from your RHEL media with `dnf install container-selinux` |

The server has no internet access, so check beforehand that it already has what these installers may
need.

## 3. Run the preflight check

```bash
sudo ./krate doctor
```

`doctor` checks Docker and Docker Compose, that the package matches the server's processor type, the
certificate, that the proxy and broker ports are free, and the firewall settings. It ends with:

```text
==> iptables backend
  ✓ single iptables backend (nf_tables)

────────────────────────────────────────
  ✓ All preflight checks passed.
```

If a check fails, the line says what to do. Fix it and run `doctor` again before you install.

## 4. Install

```bash
sudo ./krate install
```

`install` repeats the checks, loads the saved Docker images, copies Krate into
`/opt/krate/kraft` (`/opt/krate/epc` for EPC), creates the settings, the generated passwords and the
certificate, starts the cluster, waits until it is healthy and prints every login. To use another
directory, give it on the command line: `sudo KRATE_HOME=/srv/krate ./krate install`. The default
`/opt/krate` directory and the edition directory must be real directories, not symbolic links. The
output ends with:

```text
  Installed in /opt/krate/kraft; run its ./krate from now on, e.g.:
  /opt/krate/kraft/krate status     — check running services
  /opt/krate/kraft/krate logs -f    — follow all logs
  /opt/krate/kraft/krate identity logrotate --install   — rotate the identity journal with the host's logrotate
```

**From now on, work in the installation directory** and run `./krate` from there:

```bash
cd /opt/krate/kraft          # for EPC: cd /opt/krate/epc
```

Everything specific to your site lives there: `.env`, `monitoring/.env`, the certificate in `certs/`
and the sign-in files under `auth/`. Show every address and login again at any time with:

```bash
sudo ./krate credentials
```

It lists Kafbat UI, Grafana and Perses and, once the sign-in service exists, the Keycloak admin
account.

**EPC only.** EPC stores broker data in folders on the server, not in Docker volumes: under
`KAFKA_DATA_DIR` (default `/data`), where it creates `krate/broker-92` and `krate/broker-93`. Make sure
that disk is mounted before you install. `./krate disk` shows how much of it is used against the
configured budget. For applications on other machines, set `KAFKA_ADVERTISED_HOST` to the server's
name, then run `./krate restart`.

## 5. Give Krate its public name and certificate

Tell Krate the public name once, before you set up sign-in:

```bash
sudo ./krate config set KEYCLOAK_PUBLIC_URL=https://krate.example.com/identity
```

```text
  ✓ Set KEYCLOAK_PUBLIC_URL in .env
```

The server itself must resolve this name too. If your DNS does not do that for the server, add a line
with the server's own IP address and the name to the server's `/etc/hosts`, for example
`192.0.2.10 krate.example.com`.

Then create the certificate that covers that name and restart the proxy so it uses it:

```bash
sudo ./krate gen-cert
sudo ./krate restart proxy
```

```text
==> Generating self-signed TLS certificate (CN=krate-server; names krate-server,krate.example.com,localhost,192.0.2.10)...
  ✓ Certificate written to certs/server.crt (replace with an org-CA cert anytime)
```

The names in the output are the server's host name, the name from `KEYCLOAK_PUBLIC_URL`, `localhost`
and the server's first IP address. The certificate is self-signed, so a browser shows a trust warning until you trust
`certs/server.crt` on the users' machines.

**To use your organisation's certificate instead,** put its certificate and private key at
`certs/server.crt` and `certs/server.key` in the installation directory. The key file must have
mode 600, the certificate must be valid for at least another day, and it must cover the public name.
Then run `sudo ./krate restart proxy`.

Optionally set the name Kafbat UI uses for itself. Left blank, Krate uses the server's host name until
you set up sign-in on the next page, which fills it in with the public name:

```bash
sudo ./krate config set KAFKA_UI_FQDN=krate.example.com
```

Like the `config set` above, it confirms with `✓ Set KAFKA_UI_FQDN in .env`.

## 6. Check that everything is healthy

```bash
sudo ./krate health
```

`health` waits for services that are still starting (up to 120 seconds; `--no-wait` gives an
instant snapshot) and then lists each service. A healthy Krate cluster shows:

```text
────────────────────────────────────────
  Service Health
────────────────────────────────────────

  krate-broker-92                     healthy
  krate-broker-93                     healthy
  krate-broker-94                     healthy
  krate-broker-95                     healthy
  krate-kafbat                        healthy
  krate-proxy                         healthy

  ✓ All services healthy
```

An EPC installation lists two brokers instead of four. When the sign-in service is installed in the
next section, two more lines appear for it. `./krate status` lists the services and their state.

## 7. Open Kafbat UI

1. Open `https://krate.example.com/` in a browser. A self-signed certificate makes the browser warn
   you first; accept it for now. In Chrome, select **Advanced**, then
   **Proceed to krate.example.com (unsafe)**; other browsers word it differently.

   ![Chrome's "Your connection is not private" page for krate.example.com, with Advanced and Back to safety](images/install/01-browser-certificate-warning.png)

   *Chrome's "Your connection is not private" page for `krate.example.com` (NET::ERR_CERT_AUTHORITY_INVALID), with **Advanced** and **Back to safety**.*

   ![The same page after selecting Advanced, with the link Proceed to krate.example.com (unsafe)](images/install/01b-proceed-link.png)

   *After **Advanced**: Chrome explains that the certificate is not trusted and offers **Proceed to krate.example.com (unsafe)** at the bottom.*

2. Kafbat UI shows its first sign-in page. Until you switch to Krate sign-in (next page) it is a
   username and password form for one shared **Admin** account. `./krate credentials` shows that
   username and its generated password.

   ![Kafbat UI's Sign in page with Username, Password and Log in](images/install/02-kafbat-shared-sign-in.png)

   *Kafbat UI's **Sign in** page, with **Username**, **Password** and **Log in**, before Krate sign-in is switched on.*

3. Sign in. The dashboard lists your cluster.

The shared Admin account is meant for this first look. [Set up sign-in](Set-up-sign-in) replaces it
with named users, passwords and one-time codes.

## Good to know

- **HTTPS protects the Kafbat UI only.** The Kafka broker ports use plaintext without client
  authentication, and the monitoring web endpoints use HTTP. Restrict access to those ports at your
  network or add the protection your deployment needs.
- **One server is one point of failure.** The brokers run on the same machine. EPC also needs both of
  its nodes up to keep working.
- **Applications on other machines.** Krate advertises `localhost` on ports `19092` to `19095` by
  default, so applications on other machines need the listener settings in the edition's Compose file
  changed. EPC uses `KAFKA_ADVERTISED_HOST`, as above.

Next: [Set up sign-in](Set-up-sign-in).


More detail: the [README](https://github.com/bso-d/Krate/blob/main/README.md) covers installation on a VM, everyday commands and the limits to
understand.
