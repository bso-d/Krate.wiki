By default Kafbat UI has one shared **Admin** account. This page replaces it with **Krate sign-in**:
every person gets their own account, signs in with a password **and** a one-time code from an
authenticator app, and gets one of two roles. Sign-in is handled by an identity service (Keycloak)
that Krate runs next to the cluster; you manage its users with `./krate identity users`. The two roles
are decided by group membership:

| A person is in the group … | Their role in Kafbat |
| --- | --- |
| `KRATE_VIEWERS` | **Viewer**: looks, but cannot change anything |
| `KRATE_ADMINS` | **Administrator**: every action |
| both | Administrator |
| neither | Refused by Kafbat UI after signing in |

Work in the installation directory (`/opt/krate/kraft`, or `/opt/krate/epc` for EPC) and put `sudo`
before each command, as on the previous pages. Do [Install Krate](Install-Krate) first, including
the public name and the certificate (step 5). Krate sign-in needs Docker Compose 2.20.2 or newer
(`docker compose version`); the Docker packages that come with the package include a newer one.

## 1. Start the sign-in service

The session limits and the two group names are fixed when this command first runs; to use other
values than the defaults, set them first (see "Optional settings" at the end of this page).

```bash
sudo ./krate identity up
```

`install` already created the passwords and secrets. `identity up` writes the identity database's
certificates and the sign-in settings (the realm `krate`), starts the identity database and Keycloak,
creates the permanent Keycloak admin account and turns the sign-in service on.

```text
Database TLS material: wrote ca.key, ca.crt, server.key, server.crt, pg_hba.conf in /opt/krate/kraft/auth/keycloak/db-tls
Realm plan: krate (local mode, identity providers: 0)
[…]
Identity preflight passed; no services changed.
==> Starting the identity database...
[… Docker prints one line for each network, volume and container it creates or starts …]
==> Creating the master realm and its temporary bootstrap admin temp-admin...
  2026-10-17 10:47:57,545 INFO  [org.keycloak.services] (main) KC-SERVICES0077: Created temporary admin user with username temp-admin
==> Starting Keycloak...
[… Docker prints one line for each network, volume and container it creates or starts …]
==> Creating the permanent Keycloak admin admin from the temporary bootstrap admin temp-admin...
Created new user with id 'd0a31bff-3031-4996-a3ac-b59966b3c781'
  ✓ Permanent admin admin ready; temporary admin(s) removed: temp-admin
  ✓ krate-cli client login verified (realm krate)
  ✓ Set KEYCLOAK_ENABLED=true in .env (Keycloak now starts and stops with the cluster)

  keycloak-db            healthy
  keycloak               started yes, ready yes, live yes
  realm krate            present
  KEYCLOAK_ENABLED       true
  journal (last 5):
    […]
    2026-10-17T10:48:14Z up bootstrapped database initialised; permanent admin admin created; temp-admin removed
    2026-10-17T10:48:17Z up ok state=pristine
  ✓ Identity is ready
```

Check it any time with `sudo ./krate identity status`: it lists the database, whether Keycloak is
started, ready and live, and the realm `krate` that holds your users. It exits with an error code
when Keycloak is not ready. The Keycloak admin account (see `./krate credentials`) is for the person
who runs the server; the Keycloak admin console is not published on the web, and you manage users
with the commands below instead.

## 2. Plan Kafbat's sign-in

```bash
sudo ./krate auth configure
```

```text
Kafbat plan: Keycloak login only (no shared form login), roles from the groups claim
  issuer: https://krate.example.com/identity/realms/krate
  clusters: cluster-1-kraft
  roles: viewer <- group KRATE_VIEWERS; administrator <- group KRATE_ADMINS
  viewer message payloads: off (KAFKA_UI_VIEWER_MESSAGES=true opts in)
  session idle: 15m (cookie SESSION; from KEYCLOAK_SESSION_IDLE_MINUTES)
  session maximum: 8h (absolute, from KEYCLOAK_SESSION_MAX_HOURS)
  placeholders for: KEYCLOAK_KAFBAT_CLIENT_SECRET (value stays in .env)
  /opt/krate/kraft/auth/ui/runtime.yml: written

==> Next: krate config set KAFKA_UI_AUTH_CONFIG=runtime.yml, then krate auth apply (Keycloak must be running: krate identity up)
```

If you left `KAFKA_UI_FQDN` blank in [Install Krate](Install-Krate) step 5, it also prints
`✓ Set KAFKA_UI_FQDN=krate.example.com in .env` (it takes the name from the public address).

This writes Kafbat's sign-in settings from your `.env` file and the cluster list: Keycloak is the only
way in, and the two roles come from the two groups. It also sets the sessions to 15 minutes idle and
8 hours at most, and keeps the client secret out of the file (the value stays in `.env`). Viewers
cannot read message contents unless you opt in (see "Optional settings" below).

## 3. Switch Kafbat to it

The server must be able to resolve the public name (see [Install Krate](Install-Krate), step 5).

```bash
sudo ./krate config set KAFKA_UI_AUTH_CONFIG=runtime.yml
sudo ./krate auth apply
```

```text
  ✓ Set KAFKA_UI_AUTH_CONFIG in .env
Authentication preflight passed; no services changed.
Authentication preflight passed; no services changed.
 Container krate-kraft-keycloak-1 Running
 Container krate-kraft-keycloak-1 Waiting
 Container krate-kraft-keycloak-1 Healthy
  ✓ Keycloak unchanged (same trust material and image)
Authentication preflight passed; no services changed.
 Container krate-kafbat Recreate
 Container krate-kafbat Recreated
 Container krate-kafbat Starting
 Container krate-kafbat Started
 Container krate-kafbat Waiting
 Container krate-kafbat Healthy
Authentication preflight passed; no services changed.
 Container krate-proxy Recreate
 Container krate-proxy Recreated
 Container krate-proxy Starting
 Container krate-proxy Started
 Container krate-proxy Waiting
 Container krate-proxy Healthy
  ✓ Kafbat UI recreated with the applied authentication
Public HTTPS identity discovery verified.
  ✓ Authentication applied (runtime.yml). Broker services and stored data were unchanged.
  Sign-in: Keycloak (realm krate) — manage users with krate identity users; there is no shared form login
```

`auth apply` checks your settings, the certificate and the running cluster, recreates Kafbat UI and
then the proxy, and checks the sign-in address over HTTPS. It never downloads images, never touches
the brokers or the stored messages, and stops with `Keycloak is not ready. Run: krate identity up`
if the sign-in service is not running. Kafbat UI stops accepting the shared Admin
password at this point: it no longer has a username and password form.

If the server cannot reach the sign-in address over HTTPS, `auth apply` ends with
`Public SSO readiness failed: …` and exit status 1. Kafbat UI and the proxy have already been
recreated by then. Check that the server resolves the public name to itself
(`getent hosts krate.example.com`) and that the certificate covers the name, then run `auth apply`
again. Running it again changes nothing that is already in place: it then prints
`✓ Kafbat UI unchanged (same auth file and image); user sessions kept` before
`Public HTTPS identity discovery verified.`

Open `https://krate.example.com/`. Kafbat UI now sends you straight to the **KRATE** sign-in page.

![The KRATE sign-in page asking for a username or e-mail address and a password](images/sign-in/01-krate-sign-in.png)

*The KRATE "Sign in to your account" page, with fields for the username or e-mail address and the password.*

## 4. Add users

Create each person with a role and an e-mail address:

```bash
sudo ./krate identity users add alex --viewer --email alex@example.com
sudo ./krate identity users add sam --admin --email sam@example.com
```

Always give `--viewer` or `--admin`: a person created with neither is in no group and is refused by
Kafbat UI after signing in, and Krate has no command to change a role afterwards (see "Give someone a
different role" below). A person created without either prints `✓ User NAME created`, with no group in the line, and
cannot use Kafbat UI (see "Someone was created without a role" below). Each command above prints a
block like this one, here for the first command (the password is hidden):

```text
Created new user with id '2f7cf70e-56d8-41a4-a46f-5d5eac165709'

  Temporary password for alex (shown once; a new one is required at first login):
  <the one-time temporary password appears here>

  ✓ User alex created in group KRATE_VIEWERS
```

The one-time **temporary password** is shown only once, so hand it to the person by a safe route. The
address is stored as already verified. Always give `--email`: Grafana and Perses refuse sign-in
for a user without one, and the command requires it as soon as either of them signs in through Krate
sign-in.

List the users and check a person's groups:

```bash
sudo ./krate identity users list
sudo ./krate identity users groups alex
```

With these two users the list reads:

```text
  USERNAME                         ENABLED  EMAIL
  alex                             true     alex@example.com
  sam                              true     sam@example.com
```

`users groups alex` prints the name of each group the person is in, here `KRATE_VIEWERS`.

## 5. What a user does at their first sign-in

Send each person the address of Kafbat UI, their username and their temporary password. They
need an authenticator app on their phone; the setup page lists FreeOTP, Google Authenticator and
Microsoft Authenticator. Then they, in this order:

1. Open the address. Kafbat UI sends them straight to the **KRATE** sign-in page (shown above).
2. Enter the username and the temporary password and select **Sign In**.
3. **Mobile Authenticator Setup** appears. Install one of the listed apps, scan the barcode with it
   (or select **Unable to scan?** to type the key instead), enter the one-time code the app shows and
   select **Submit**. A name for the device is optional.

   ![The Mobile Authenticator Setup page](images/sign-in/02-authenticator-setup.png)

   *The Mobile Authenticator Setup page: the apps to install, the barcode (hidden in this capture), the fields for the one-time code and a device name, and a **Sign out from other devices** checkbox.*

4. **Update password** appears: "You need to change your password to activate your account." Enter a
   new password twice and select **Submit**. The temporary password was only for this first sign-in.

   ![The Update password page](images/sign-in/03-new-password.png)

   *The Update password page, with fields for the new password and its confirmation, and a **Sign out from other devices** checkbox.*

5. Kafbat UI opens on its **Dashboard**.

   ![The Kafbat UI dashboard after the first sign-in](images/use/00-kafbat-dashboard.png)

   *The Kafbat UI dashboard: the cluster, its four brokers and its menu on the left.*

From then on, every sign-in asks for the username and password, and then for the current one-time code:

![The KRATE sign-in page asking for the one-time code](images/signin/si-1-onetime-code.png)

*After the password, the KRATE page asks for the one-time code from your authenticator app.*

The code changes every 30 seconds; the previous code is still accepted, so a code typed just as it
changes works. An older code is refused with "Invalid authenticator code."; type the code the app
shows now. How the screens look to a user day to day is on [Use Krate](Use-Krate).

## 6. Manage users

| Command | What it does |
| --- | --- |
| `./krate identity users list` | Lists the users, whether each is enabled and their e-mail address |
| `./krate identity users add NAME --viewer --email ADDRESS` | Creates a user in a group with a one-time temporary password; use `--admin` instead of `--viewer` for an administrator |
| `./krate identity users disable NAME` / `enable NAME` | Stops, or allows again, new sign-ins by that user |
| `./krate identity users logout NAME` | Ends **every** session of that user at once, Kafbat's included |
| `./krate identity users reset-password NAME` | Gives a new one-time temporary password, shown once; at the next sign-in the person also sets up their authenticator app again and chooses a new password |
| `./krate identity users groups NAME` | Shows which groups the user is in |
| `./krate identity users set-email NAME ADDRESS` | Sets the e-mail address and marks it verified |

Passwords are never typed on the command line.

### Remove someone's access: disable, then sign out

Do both steps, in this order:

```bash
sudo ./krate identity users disable alex
sudo ./krate identity users logout alex
```

```text
  ✓ User alex disabled
  ✓ Sessions of alex ended; the next access needs a new sign-in
```

`disable` only stops **new** sign-ins; it does not end a session that is already open. That session
keeps working until it reaches the idle limit (15 minutes without a request) or the session maximum
(8 hours after sign-in), whichever comes first. `logout` ends every session of the user, and
Kafbat's session ends at once: the person's next page load in Kafbat UI goes to the **KRATE** sign-in
page, and signing in there shows that the account is disabled.

![The KRATE sign-in page saying the account is disabled](images/sign-in/04-account-disabled.png)

*The KRATE sign-in page after a disabled person tries to sign in: "Account is disabled, contact your administrator."*

To let the person in again, enable the account:

```bash
sudo ./krate identity users enable alex
```

```text
  ✓ User alex enabled
```

The person can then sign in as before.

If Grafana and Perses also use Krate sign-in, their sessions end later than Kafbat's: Grafana within
about five minutes and Perses at its next refresh (15 minutes by default). Keycloak's own "Sign out all
active sessions" does **not** end a Kafbat session, so use `users logout`.

### Give someone a different role

Krate has no command that changes a person's role: `users groups NAME` only shows it, and the Keycloak
admin console is not published. To give someone the other role, disable their account and add the
person again under a **new user name** with the role they need. Keycloak refuses an e-mail address
that another account already has, so first give the old account a different address. If you skip the
`set-email` step, `users add` stops with `User exists with same email` and creates nothing:

```bash
sudo ./krate identity users disable alex
sudo ./krate identity users logout alex
sudo ./krate identity users set-email alex alex.old@example.com
sudo ./krate identity users add alex2 --admin --email alex@example.com
```

The four commands print:

```text
  ✓ User alex disabled
  ✓ Sessions of alex ended; the next access needs a new sign-in
  ✓ E-mail address of alex set and marked verified
Created new user with id '<the new id>'

  Temporary password for alex2 (shown once; a new one is required at first login):
  <the one-time temporary password appears here>

  ✓ User alex2 created in group KRATE_ADMINS
```

`sudo ./krate identity users list` then shows the old account disabled with its other address, and
the new one enabled with the address the person uses:

```text
  USERNAME                         ENABLED  EMAIL
  alex                             false    alex.old@example.com
  alex2                            true     alex@example.com
  sam                              true     sam@example.com
```

Hand the new temporary password to the person; they go through the first sign-in again with the new
user name. (People who sign in with their company account get their role from their AD groups; see
[Company sign-in with PingFederate](Company-sign-in-with-PingFederate).)

### Someone was created without a role

A person added without `--viewer` or `--admin` goes through the first sign-in as usual. Afterwards
Kafbat UI shows its own **Sign in** page saying "Invalid credentials", with a **Log in with Keycloak**
button. Selecting that button, or opening the address again, brings them back to the same page.

![Kafbat UI's Sign in page saying Invalid credentials, with a Log in with Keycloak button](images/sign-in/06-no-role-refused.png)

*Kafbat UI's own **Sign in** page with "Invalid credentials", a **Keycloak** card ("Use an account issued by the organization") and the **Log in with Keycloak** button.*

To fix it, add the person again under a new user name with `--viewer` or `--admin`, as in "Give
someone a different role" above (give the old name another e-mail address first if the new one gets
the same address), and end the sessions of the old name:

```bash
sudo ./krate identity users logout NAME
```

Until you do, the person's browser keeps signing them in as the old user, and they land on the same
error.

### Reset a password

```bash
sudo ./krate identity users reset-password alex
```

```text
  Temporary password for alex (shown once; a new one is required at first login):
  <the one-time temporary password appears here>

  ✓ Temporary password set for alex
```

Hand the temporary password to the person. They then, in this order:

1. Sign in with their username and the temporary password.
2. Type the one-time code from the authenticator app they already have.
3. **Mobile Authenticator Setup** appears again. They set up the app a second time; this time a
   **Device Name** is required.
4. **Update password** appears. They choose a new password.

From then on, the one-time code page shows each device by its name to pick from before they type the
code.

![The KRATE sign-in page showing two devices, Phone and Phone 2, above the one-time code field](images/sign-in/05-choose-device.png)

*The KRATE sign-in page with the two devices ("Phone", "Phone 2") to choose from above the **One-time code** field.*

A reset does not help someone who lost their phone or app: the code is asked before anything else, so
set that person up under a new user name, as in "Give someone a different role" above.

## Optional settings

- **Let viewers read message contents.** Off by default: without it a Viewer sees the **Messages**
  tab greyed out. To allow it, run
  `sudo ./krate auth configure --viewer-messages --force` and then `sudo ./krate auth apply`. The
  first command prints `✓ Set KAFKA_UI_VIEWER_MESSAGES=true in .env (viewers may read message payloads)`
  and the plan line `viewer message payloads: on`.
  `--no-viewer-messages` withdraws it again (also with `--force`, then `auth apply`) and prints
  `✓ Set KAFKA_UI_VIEWER_MESSAGES=false in .env (viewers no longer read message payloads)`.
  `auth apply` restarts only Kafbat UI for this, and people who are already signed in get the change at
  their next page load, without signing in again, as long as their sign-in has not ended.
- **Session limits.** `KEYCLOAK_SESSION_IDLE_MINUTES` (default 15) and `KEYCLOAK_SESSION_MAX_HOURS`
  (default 8) are read when the sign-in service first creates its realm, so choose them with
  `./krate config set` **before** the first `./krate identity up`. If you change them after the first
  `identity up`, Kafbat UI (and Grafana, once it uses Krate sign-in) follow the new values the next
  time their settings are written (`sudo ./krate auth configure --force`, then `sudo ./krate auth apply`;
  `sudo ./krate monitor up` for Grafana), but the sign-in service keeps the values it was created with,
  so the two disagree. Leave them as they were set.
- **Group names.** `KEYCLOAK_VIEWER_GROUP` and `KEYCLOAK_ADMIN_GROUP` default to the names above and
  are fixed once the realm exists, so set other names with `./krate config set` **before** the first
  `./krate identity up`. Changed later, `users add` refuses with
  `✗ Group … does not exist in realm krate (…)`; set the value back.
- **After changing the public name or a Kafbat setting.** Run `sudo ./krate auth configure --force`
  and then `sudo ./krate auth apply`.
- **Go back to the shared Admin account.** `sudo ./krate config set KAFKA_UI_AUTH_CONFIG=local.yml`,
  then `sudo ./krate auth apply`. The identity service and its users are kept.

Next: [Set up monitoring](Set-up-monitoring), or [Company sign-in with PingFederate](Company-sign-in-with-PingFederate)
if people should sign in with their company account instead.
