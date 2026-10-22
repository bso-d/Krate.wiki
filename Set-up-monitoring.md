Monitoring is optional. It adds two dashboard tools, Grafana and Perses:

- **Grafana** opens on the **Krate — Cluster Overview** dashboard and has the folders **Krate** and
  **Krate alerts**.
- **Perses** has a **KRATE** project with four dashboards. Its home page says "Krate monitoring: Kafka
  metrics from Prometheus, container logs from VictoriaLogs."

Prometheus collects the measurements and evaluates the alert rules, and Fluent Bit collects the container
logs. Alerts can also be sent by e-mail (see "E-mail alerts" below). Work in the installation directory with
`sudo`, as on the earlier pages, and start only after the cluster is healthy.

## 1. Start monitoring

```bash
sudo ./krate monitor up
```

```text
==> Starting observability stack...
Monitoring preflight passed; no services changed.
No stopped containers
[… Docker prints one line for each monitoring container it creates or starts …]
Grafana alerting ready: 14 notification rules (existing settings preserved).

  ✓ Grafana:    http://krate-server:3000
  ✓ Prometheus: http://127.0.0.1:9090 (this host only; PROM_BIND)
  ✓ Perses:     https://krate-server:3443 (local sign-in)
  ! Email delivery is off (GF_SMTP_ENABLED=false). Alerts still fire and show in Grafana.
  ! To enable: krate config set GF_SMTP_ENABLED=true (and GF_SMTP_HOST, ALERT_EMAIL_TO, ...), then krate monitor up
```

The command prints the address of each part. Prometheus and Loki have no login of their own, so they
answer on the server itself only (`127.0.0.1`). Show the addresses and logins again with `sudo ./krate monitor ui` (or
`./krate credentials`), and the services with:

```bash
sudo ./krate monitor status
```

It lists one line per service, for example alertmanager, fluent-bit, grafana, kafka-exporter,
log-discovery, loki, loki-gateway, node-exporter, perses, perses-gateway, prometheus and victorialogs.
Services with a health check show `(healthy)`. With Perses on Krate sign-in (below) it also lists
oauth2-proxy and perses-sync.

At this point both dashboards still use their own logins, shown by `sudo ./krate monitor ui` (or
`./krate credentials`): Grafana at
`http://krate-server:3000` and Perses at `https://krate-server:3443`.

### E-mail alerts (optional)

Alerts always fire and show in Grafana. E-mail delivery is off until you give Krate a mail server and
recipients, as the `monitor up` output above says:

```bash
sudo ./krate config set GF_SMTP_ENABLED=true
sudo ./krate config set GF_SMTP_HOST=smtp.example.com:587
sudo ./krate config set ALERT_EMAIL_TO=ops@example.com
sudo ./krate monitor up
```

Each `config set` prints the setting it changed:

```text
  ✓ Set GF_SMTP_ENABLED in monitoring/.env
  ✓ Set GF_SMTP_HOST in monitoring/.env
  ✓ Set ALERT_EMAIL_TO in monitoring/.env
```

`monitor up` then prints the same address lines as before, without the two "Email delivery is off"
lines.

With e-mail on as above, Grafana and Alertmanager both send alerts, so recipients receive both. The
subject tells the two senders apart:

| Sent by | Subject |
| --- | --- |
| Alertmanager | `[FIRING:1] <alert name> (<labels>)` |
| Grafana | `[FIRING:1] <alert name> Krate alerts (<labels>)` |

For example, when a broker stops, an alert named KafkaBrokerDisappeared arrives once from each.

## 2. Let people sign in to the dashboards with Krate sign-in

Do this after [Set up sign-in](Set-up-sign-in). Both dashboards can use the same accounts, passwords and
one-time codes as Kafbat UI, with the same two groups deciding who is a Viewer and who is an Admin.

**Check first:**

- Kafbat already signs people in through Krate sign-in (`identity up` and `auth apply` are done).
- Monitoring is running (section 1) and Grafana still uses its own login: run `monitor realm` before the
  switch.
- If a browser is still signed in to Grafana with its own login, sign out there before the switch: that
  session stays signed in even after Grafana changes to Krate sign-in.
- The public name (`KEYCLOAK_PUBLIC_URL`) is **not** `localhost`, `127.0.0.1` or `[::1]`. Inside a
  container `localhost` means the container itself, so `monitor realm` and `monitor up` refuse such a name
  before they change anything.
- The certificate covers the public name. If you changed the name or the certificate, run
  `sudo ./krate gen-cert`, then `sudo ./krate auth apply`.
- Every person who will sign in is in a group and has an e-mail address. Add one to an existing user
  with `sudo ./krate identity users set-email NAME ADDRESS`.

### Grafana

```bash
sudo ./krate monitor realm
sudo ./krate config set GRAFANA_AUTH_CONFIG=realm.ini
sudo ./krate monitor up
```

```text
  ✓ Generated GRAFANA_OAUTH_CLIENT_SECRET in monitoring/.env
  ✓ Grafana seed token krate-seed-20261017T104904 created (id and expiry in monitoring/auth/secrets/grafana-seed.meta)

  ✓ Created the krate-grafana client in realm krate
  ✓ Wrote monitoring/auth/realm.ini

==> Next: krate config set GRAFANA_AUTH_CONFIG=realm.ini && krate monitor up
  ✓ Set GRAFANA_AUTH_CONFIG in monitoring/.env
==> Starting observability stack...
Monitoring preflight passed; no services changed.

  ✓ krate-grafana client unchanged
No stopped containers
[… Docker prints one line for each step on the monitoring containers …]
Grafana alerting ready: 14 notification rules (existing settings preserved).

  ✓ Grafana:    https://krate.example.com/grafana/
  ✓ Prometheus: http://127.0.0.1:9090 (this host only; PROM_BIND)
  ✓ Perses:     https://krate-server:3443 (local sign-in)
  ! Email delivery is off (GF_SMTP_ENABLED=false). Alerts still fire and show in Grafana.
  ! To enable: krate config set GF_SMTP_ENABLED=true (and GF_SMTP_HOST, ALERT_EMAIL_TO, ...), then krate monitor up
```

`monitor realm` runs while Grafana still uses its own login. It stops if Grafana has settings, public
dashboards or snapshots that would be hidden after the switch. Otherwise it generates a secret for
Grafana's client, creates a Grafana seed token for Grafana's alert set-up (valid for 90 days; `monitor up`
renews it; its id and expiry are kept in `monitoring/auth/secrets/grafana-seed.meta`), creates the
`krate-grafana` client in Krate sign-in and writes `monitoring/auth/realm.ini`. If it lists local Grafana
users whose e-mail address a Krate user also has, retire each one before you continue:

```bash
sudo ./krate monitor grafana-user retire LOGIN
```

Retiring disables the local user and keeps its folders and dashboards; without it, that Krate user's
sign-in fails with "User sync failed". `monitor up` then recreates Grafana; it does not touch the
brokers, Kafbat, the sign-in service or the proxy. A person who signs in with Krate sign-in is a new
Grafana user with the role their group gives.

**What changes for users:**

| | Before | After |
| --- | --- | --- |
| Who signs in | Grafana's own login form | Krate sign-in only |
| Roles | Grafana's own users and roles | Viewer for `KRATE_VIEWERS`, Admin for `KRATE_ADMINS`, both give Admin, neither is refused |
| Address | `http://krate-server:3000` | `https://krate.example.com/grafana/` (the same address as Kafbat UI); Grafana's own port answers on the server only |

A Viewer's attempt to change something is refused by Grafana itself, not only hidden on the screen.

![The Grafana welcome page with the Sign in with Krate sign-in button](images/dashboards/01-grafana-sign-in.png)

*The Grafana address shows "Welcome to Grafana" with one button, **Sign in with Krate sign-in**. Using it is shown on [Use Krate](Use-Krate).*

If the person already has a Krate sign-in session (for example they are signed in to Kafbat UI in the
same browser), the button signs them in without asking for the password again.

A person in neither group is refused. After they select the button, Grafana shows its welcome page again
with the message "Login failed" and "IdP did not return a role attribute, please contact your
administrator".

![The Grafana welcome page with a Login failed message about a missing role attribute](images/dashboards/11-grafana-no-role.png)

*Grafana's welcome page for a person in neither group: the box says "Login failed" and "IdP did not return a role attribute, please contact your administrator", with the **Sign in with Krate sign-in** button below it.*

### Perses

```bash
sudo ./krate config set PERSES_AUTH_MODE=native
sudo ./krate config set PERSES_IDP=krate
sudo ./krate monitor up
```

```text
  ✓ Set PERSES_AUTH_MODE in monitoring/.env
  ✓ Set PERSES_IDP in monitoring/.env
==> Starting observability stack...
  ✓ Generated OAUTH2_PROXY_CLIENT_SECRET PERSES_SYNC_CLIENT_SECRET in monitoring/.env
Monitoring preflight passed; no services changed.

  ✓ krate-grafana client unchanged
  ✓ Created the krate-perses client in realm krate
  ✓ Created the krate-perses-sync client in realm krate
[… Docker prints one line for each monitoring container it creates or starts …]
Grafana alerting ready: 14 notification rules (existing settings preserved).

  ✓ Grafana:    https://krate.example.com/grafana/
  ✓ Prometheus: http://127.0.0.1:9090 (this host only; PROM_BIND)
  ✓ Perses:     https://krate.example.com:3443 (native sign-in)
  ! Email delivery is off (GF_SMTP_ENABLED=false). Alerts still fire and show in Grafana.
  ! To enable: krate config set GF_SMTP_ENABLED=true (and GF_SMTP_HOST, ALERT_EMAIL_TO, ...), then krate monitor up
```

`monitor up` creates Perses' two clients in Krate sign-in and generates their secrets itself. Roles
come from the same groups: Viewer or Admin, both give Admin, and a person in neither group is refused
after signing in (see below). For people who sign in with their company account and whose AD groups
change, the change reaches Perses within about five minutes (a third of the idle limit). A Perses sign-in
lasts 8 hours by default.

`monitor up` prints the Perses address at the public name on port 3443, `https://krate.example.com:3443`;
`./krate monitor ui` and `./krate credentials` print the same address. Perses uses the same certificate as
the proxy, so a browser shows the same trust warning for port 3443 until the certificate is
trusted, unless the warning was already accepted for that name in this browser.

What a person sees when they open that address:

1. A person who is **not yet signed in to Krate** is sent to the KRATE sign-in page first: username and
   password, then the one-time code. A person who already has a Krate sign-in session (for example from
   Kafbat UI in the same browser) skips this and goes straight to step 2, with no new password prompt.

   ![The KRATE sign-in page that Perses sends a person to](images/dashboards/06-perses-keycloak-sign-in.png)

   *The KRATE sign-in page that Perses sends a person to when they are not signed in yet.*

2. Perses shows its own sign-in page with one button, **Sign in with Krate sign-in**.

   ![The Perses sign-in page with its Sign in with Krate sign-in button](images/signin/si-2-perses-signin.png)

   *The Perses sign-in page: the Perses logo and one button, **Sign in with Krate sign-in**.*

3. Selecting the button opens the Perses home page.

   ![The Perses home page after signing in](images/signin/si-3-perses-home.png)

   *The Perses home page after signing in: the Krate monitoring banner, the **krate-overview** dashboard under Important Dashboards, and the KRATE project with its four dashboards.*

A person in neither group is refused after signing in on the KRATE page: Perses answers with an OAuth2
Proxy page, "403 Forbidden".

![The OAuth2 Proxy 403 Forbidden page](images/dashboards/12-perses-no-role.png)

*The "403 Forbidden" page that a person in neither group sees after signing in: **More Info**, **Go back** and **Sign in**, and "Secured with OAuth2 Proxy" at the bottom.*

Using Perses is shown on [Use Krate](Use-Krate).

### Go back

- **Grafana:** `sudo ./krate config set GRAFANA_AUTH_CONFIG=local.ini`, then `sudo ./krate monitor up`.
  Grafana's own login works again on `http://krate-server:3000`; only Grafana is recreated, and the realm
  client is kept so switching again is two commands. After Grafana goes back, the public `/grafana/`
  address leads to Kafbat UI's sign-in page, so use `http://krate-server:3000`.
- **Perses:** set `PERSES_AUTH_MODE=local` and clear `PERSES_IDP` (`sudo ./krate config set PERSES_IDP=`),
  then `sudo ./krate monitor up`. Perses' own admin login returns; `./krate monitor ui` shows
  its password.

## 3. Find every address and login again

`sudo ./krate credentials` prints every address and login in one place; `sudo ./krate monitor ui` prints
only the monitoring part. With Krate sign-in on it has three sections:

| Section | What it shows |
| --- | --- |
| **Kafbat UI** | The address (`https://krate.example.com/`), the sign-in method ("Keycloak (realm krate) — manage users with krate identity users") and a note that the certificate is self-signed |
| **Monitoring** | Grafana's address (`https://krate.example.com/grafana/`, as `monitor up` prints), its method line, user and password, and Perses' address and method line. Grafana's method line reads "Krate sign-in (realm krate); the user below is Grafana's own login, kept for the rollback on this host". For Perses on Krate sign-in the method reads "Krate sign-in (realm krate)". With Krate sign-in on, Grafana's own login form is off; its user and password are kept for going back |
| **Keycloak admin** | A note that the Keycloak admin console is not published (the proxy answers 404 for `https://krate.example.com/identity/admin/`; use `krate identity` commands or `kcadm` from the server), the admin user name `admin` and its password |

The last line says where the values are stored (`.env` and `monitoring/.env`, mode 600) and how to change
one: `krate config set KEY=VALUE`. The output includes passwords, so keep it off shared screens and out of
logs.

Next: [Use Krate](Use-Krate) shows what users see. If something goes wrong,
[Troubleshooting and maintenance](Troubleshooting-and-maintenance) lists the Grafana and Perses sign-in
messages and their fixes.


More detail: the [README](https://github.com/bso-d/Krate/blob/main/README.md) covers monitoring and the everyday commands.
