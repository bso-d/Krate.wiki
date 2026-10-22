For the administrator. Run every command in the installation directory (`/opt/krate/kraft`, or
`/opt/krate/epc` for EPC) with `sudo`, as on the earlier pages.

## Check that Krate is healthy

| Command | Tells you |
| --- | --- |
| `./krate health` | Every service's health. It waits for services that are still starting (up to 120 seconds); `--no-wait` gives an instant snapshot and `--timeout N` changes the wait |
| `./krate status` | The services and their state |
| `./krate identity status` | The identity database, whether Keycloak is started, ready and live, and the realm; it exits with an error code when Keycloak is not ready |
| `./krate monitor status` | The monitoring services |
| `./krate lag` | How far behind every consumer group is; `./krate lag GROUP` shows the detail for one group and `./krate lag --topic TOPIC` the groups of one topic |

A healthy installation ends `./krate health` with `All services healthy`.

## Look at the logs

```bash
sudo ./krate logs -f kafka-92       # follow one service (here a broker)
sudo ./krate logs -f                # follow all services
sudo ./krate monitor logs grafana   # the last 100 lines of one monitoring service
```

The sign-in service keeps a journal of every change in `auth/identity-journal.log`, one line per change,
never containing a secret. Before you send a log to anyone, check that it holds no tokens or personal
information.

## Start, stop and restart

```bash
sudo ./krate stop              # stop all services; stored data is kept
sudo ./krate start             # start them again
sudo ./krate restart kafka-ui  # restart one service
sudo ./krate down              # remove the containers; volumes and stored messages are kept
```

`start` also checks the sign-in settings and ends with the health list:

```text
[…]
==> Starting cluster...
Authentication preflight passed; no services changed.
[… Docker prints one line for each network, volume and container it creates or starts …]

────────────────────────────────────────
  Service Health
────────────────────────────────────────

  krate-broker-92                     healthy
  krate-broker-93                     healthy
  krate-broker-94                     healthy
  krate-broker-95                     healthy
  krate-kafbat                        healthy
  krate-proxy                         healthy
  krate-kraft-keycloak-1              healthy
  krate-kraft-keycloak-db-1           healthy

  ✓ All services healthy
```

## Common problems

| What you see | Cause and fix |
| --- | --- |
| The browser warns about the certificate | The default certificate is self-signed. Trust `certs/server.crt` on the users' machines, or install your organisation's certificate and key (see [Install Krate](Install-Krate)) |
| `Identity services skipped (run: krate identity up)` while starting | The sign-in service has not been set up yet. Run `./krate identity up` |
| `Kafbat UI is in runtime.yml mode and needs Keycloak. Run: krate identity up` | Kafbat is set to Krate sign-in but the sign-in service is not running. Run `./krate identity up` |
| `Keycloak is not ready. Run: krate identity up (then: krate identity status)` | Same: start it, then check it with `./krate identity status` |
| `auth/ui/runtime.yml differs from the Krate plan for this .env` | A setting or a new package changed what the file should contain. Run `./krate auth configure --force`, then `./krate auth apply`. With company sign-in, remove `auth/ui/runtime.yml` and `auth/keycloak/pingfederate-idp.json`, run `./krate auth configure /path/to/site.json`, then `./krate auth apply`. Recreating Kafbat UI ends every Kafbat session |
| `Another krate identity command is running (pid N)` | Another `./krate identity` command holds the lock: wait for it. A lock left by a process that has ended is removed for you |
| `identity up` refuses because another Docker network overlaps the identity subnet | It names the network and the two settings to change together: `KRATE_IDENTITY_SUBNET` and `KRATE_IDENTITY_PROXY_IP` |
| `Host ports already in use or configured twice: …` | Choose free ports, for example `./krate config set GRAFANA_PORT=13000` |
| A person lands on `/login?error` after signing in | Their account is in neither group. Check with `./krate identity users groups NAME`. Krate has no command that changes a role, so disable the account and add the person again under a new user name with `--viewer` or `--admin` (see "Give someone a different role" on [Set up sign-in](Set-up-sign-in)). For a person who signs in with a company account, fix their AD groups instead |
| The one-time code is refused | Codes change every 30 seconds; the previous code is also accepted. If the person can no longer produce a code (lost phone or app), set them up again as a new user, as in the row above |
| You cannot log in to Keycloak as its admin, or `identity up` suggests `recover-admin` | Run `./krate identity down`, then `./krate identity recover-admin`, then `./krate identity up` to confirm. Alternatively restore a backup (below) |
| The package does not match the server | `doctor` reports `bundle is X but this host is Y — images will not run`. Use the package built for the server's processor type |
| RHEL: `firewalld 'docker' zone target is …, not ACCEPT` or `INVALID_ZONE: docker` | `./krate doctor` prints the fix to run, for example `firewall-cmd --permanent --zone=docker --set-target=ACCEPT && firewall-cmd --reload && systemctl restart docker` (and, when the zone does not exist, `firewall-cmd --permanent --new-zone=docker` first) |
| Grafana log: `x509: certificate signed by unknown authority` | Run `./krate gen-cert`, then `./krate auth apply` **and** `./krate monitor up`, in that order. Running only `monitor up` leaves the proxy on the old certificate |
| Grafana: `IdP did not return a role attribute` | The person is in neither group: check with `./krate identity users groups NAME`, then fix it as in the `/login?error` row above |
| Grafana: `loginError: InternalError` | The person has no e-mail address: `./krate identity users set-email NAME ADDRESS` |
| Grafana: `User sync failed` | A disabled local Grafana user still holds that e-mail address. Roll back first (`./krate config set GRAFANA_AUTH_CONFIG=local.ini`, `./krate monitor up`), run `./krate monitor grafana-user retire LOGIN`, then switch again (`GRAFANA_AUTH_CONFIG=realm.ini`, `./krate monitor up`). A retired user stays in Grafana's list as a disabled user with a moved e-mail address; while Grafana is back on its own login you can remove it for good under **Administration → Users and access → Users** (open the user, select **Delete user**, and confirm) |
| `monitor up` ends with an error naming `idp-wait` | The sign-in service did not answer within 120 seconds. Start it (`./krate identity up`) and run `./krate monitor up` again |
| `monitor up` says to run `krate monitor realm` first | `GRAFANA_AUTH_CONFIG=realm.ini` was set without the switch. Run `./krate monitor realm`, or go back to `local.ini` |
| Perses answers `500` with "email … isn't verified" | Verify the person's address: `./krate identity users set-email NAME ADDRESS`. With company sign-in, PingFederate must assert `email_verified: true` |
| A company sign-in ends on a Krate error page | A local user with the same username or e-mail address exists; Krate never merges them. Remove or rename the local user |

These are the messages the Krate commands print.

## Back up the sign-in users

The identity database holds every user and the sign-in settings; the cluster's own data is separate. Take
a backup before any upgrade or change, and keep it with its passphrase somewhere safe:

```bash
sudo ./krate identity backup /root/krate-identity.backup
```

The command asks for a passphrase twice (or reads `KRATE_BACKUP_PASSPHRASE`; at least 8 characters)
and refuses to overwrite a file that already exists. It ends with `✓ Encrypted backup written to
/root/krate-identity.backup (mode 600)`. The file is encrypted, protected against tampering and written
with mode 600. It contains the database dump
and the Keycloak admin and client secrets that were valid at that time, so protect it like a password
store. Keycloak may keep running while you back up.

To restore, use a separately prepared recovery host with the same Krate version, run `./krate identity up`
there, then:

```bash
sudo ./krate identity down
sudo ./krate identity restore /root/krate-identity.backup
```

`restore` refuses to run while Keycloak is up, restores the dump, writes the saved secrets back into
`.env`, starts Keycloak and checks the logins. Check sign-in and roles there before you switch over.
A running Kafbat UI keeps its own copy of the old sign-in secret, so if the saved
`KEYCLOAK_KAFBAT_CLIENT_SECRET` differs from what was in `.env`, Kafbat's sign-in is refused until
Kafbat is recreated with the restored secrets: run `./krate auth apply` after the restore.
**Never restore over an active production database.** Without a backup, a lost database means every user
is gone: `./krate identity up` recreates the sign-in settings and you add the users again.

## Change a secret

```bash
sudo ./krate identity rotate KEYCLOAK_ADMIN_PASSWORD
sudo ./krate identity rotate KEYCLOAK_DB_PASSWORD
sudo ./krate identity rotate KEYCLOAK_CLI_CLIENT_SECRET
sudo ./krate identity rotate KEYCLOAK_KAFBAT_CLIENT_SECRET
```

Each command changes the value in Keycloak or the database first, then in `.env`, restarts what uses it
and checks the result. It ends with `✓ KEY rotated in Keycloak and .env`, with the name of the key. A new value is generated, or read from standard input with `--value`. Rotating
`KEYCLOAK_KAFBAT_CLIENT_SECRET` restarts Kafbat UI and so ends every Kafbat session. `./krate config set`
refuses to change these four values once the sign-in service has been set up; use `rotate`. The
PingFederate secret has its own command, on [Company sign-in with PingFederate](Company-sign-in-with-PingFederate).

## Other regular jobs

- **Renew the identity database certificate** (it is valid for 398 days; `identity up` warns when it
  expires within 30 days): `sudo ./krate identity renew-db-tls`.
- **Keep the journal small:** `sudo ./krate identity logrotate --install` hands
  `auth/identity-journal.log` to the server's logrotate.

## Upgrade to a new package

1. [Get the new package](Get-the-installation-package), check its checksum and unpack it anywhere.
2. If you use monitoring, in the old installation run `./krate monitor down` (never with `-v`).
3. From the new package's directory run `sudo ./krate install`, with the cluster running or stopped. It
   replaces only the release files and loads the new images. Your settings, passwords, certificates,
   sign-in files and stored messages stay, and new settings are added.
4. If you use monitoring, run `sudo ./krate monitor up` in the installation directory and check the
   dashboards.
5. If Kafbat then refuses to start with `auth/ui/runtime.yml differs from the Krate plan`, follow the
   fix in the table above.

An installation made before `/opt/krate` existed is found automatically; if its containers are gone,
name the old directory: `./krate install --from /path/to/krate-kraft-v1-amd64`.

## Uninstall

```bash
sudo ./krate uninstall            # removes the containers; the volumes and stored data are kept
sudo ./krate uninstall --purge    # removes the containers AND deletes the Kafka and identity data
```

`--purge` deletes the Kafka messages kept in Docker volumes **and the identity database, that is every
user**, and cannot be undone. It asks you to type `yes`. Take an identity backup first.

```text
  ! WARNING: --purge will delete all Kafka data (broker logs, ZK state, offsets)
  ! and the identity database (Keycloak users and settings, volume keycloak_db_data).
  ! This is irreversible. Keep a copy first: krate identity backup <file>

==> Removing containers and volumes...
[… Docker prints one line for each container, network and volume it removes …]
  ✓ Done
```

**`--purge` alone leaves the monitoring data in place.** Grafana, Prometheus, Loki and Perses keep their
data in separate volumes, which stay until you remove them. To remove them too, run this before or after
the purge:

```bash
sudo ./krate monitor down -v
```

It prints one line for each monitoring volume it removes (17 here). If the monitoring containers are
still running, they are stopped and removed first, with extra lines before these:

```text
 Volume krate-kraft-monitoring_perses_rendered Removed
 Volume krate-kraft-monitoring_prometheus_data Removed
 Volume krate-kraft-monitoring_fluent_bit_state Removed
 Volume krate-kraft-monitoring_oauth2_proxy_rendered Removed
 Volume krate-kraft-monitoring_grafana_rendered Removed
 Volume krate-kraft-monitoring_perses_migrate_rendered Removed
 Volume krate-kraft-monitoring_alertmanager_rendered Removed
 Volume krate-kraft-monitoring_perses_data Removed
 Volume krate-kraft-monitoring_victorialogs_data Removed
 Volume krate-kraft-monitoring_perses_sync_rendered Removed
 Volume krate-kraft-monitoring_alertmanager_data Removed
 Volume krate-kraft-monitoring_gateway_rendered Removed
 Volume krate-kraft-monitoring_fluent_bit_sources Removed
 Volume krate-kraft-monitoring_grafana_data Removed
 Volume krate-kraft-monitoring_perses_sync_state Removed
 Volume krate-kraft-monitoring_loki_data Removed
 Volume krate-kraft-monitoring_perses_seed_state Removed
```

Without `-v`, `monitor down` removes only the containers and keeps the data.

On EPC the messages are in folders under `/data`, so they survive `--purge`; to delete them, stop the
cluster and remove the broker folders yourself.


More detail: the [README](https://github.com/bso-d/Krate/blob/main/README.md) covers the everyday commands, installing and updating a package, and
`uninstall --purge`.
