This page lets people sign in to Kafbat UI with their **company account** instead of a Krate-managed
password. It is optional, and it involves two groups of people: your **IAM team**, who register Krate in
PingFederate and own the company accounts and AD groups, and the **site operator**, who changes
Krate's settings and runs the commands. Do [Set up sign-in](Set-up-sign-in) first.

These steps were exercised against a test identity provider, not against a PingFederate tenant. A test
with Krate's own test users cannot prove your PingFederate or AD policy, so section 6 is how your site
confirms that everything works with **your** PingFederate. The
[IAM guide for PingFederate](https://github.com/bso-d/Krate/blob/main/sso/guides/pingfederate-iam-guide.md) is the document your IAM team works from.

## How it works

1. A person opens Kafbat UI. Kafbat UI sends them straight to Krate's identity service (Keycloak).
2. Keycloak passes them straight on to PingFederate. PingFederate signs them in the way your company
   does, with its own password and MFA rules, and sends back who they are and which AD groups they
   are in.
3. Krate creates the person's account the first time they sign in, places them in the matching Krate
   group, and returns them to Kafbat UI with a role.

| The person's AD groups | Role in Kafbat UI |
| --- | --- |
| The Viewer group | Viewer: looks, cannot change anything |
| The Admin group | Administrator: every action |
| Both | Administrator |
| Neither, or no group claim | Sign-in is refused |

The person never sees a Krate password page and is not asked for a Krate one-time code: PingFederate
applies your company's password and MFA rules. The shared Kafbat Admin account is not accepted while
this is on. Local Krate users can still sign in through the emergency route in section 5.

## 1. What your IAM team registers

Ask the IAM team to register **Keycloak** in PingFederate as a confidential OIDC client, using the
authorization code flow and a client secret. Each independent Krate installation needs its own client
and secret. Give them this table to fill in or check (it follows the
[IAM guide for PingFederate](https://github.com/bso-d/Krate/blob/main/sso/guides/pingfederate-iam-guide.md)):

| Item | Value or decision |
| --- | --- |
| Application URL | `https://krate.example.com`; a certificate that browsers trust |
| PingFederate redirect URI | `https://krate.example.com/identity/realms/krate/broker/pingfederate/endpoint`; exactly this, no wildcard |
| PingFederate issuer and endpoints | The exact issuer, authorization, token, UserInfo and JWKS URLs |
| Client ID and secret | One confidential client for this installation |
| Scopes | `openid profile email`, and any scope needed to receive AD groups |
| Identity | A stable `sub`; e-mail and name as approved; **`email_verified: true`** (see below) |
| Group claim | A top-level array, such as `groups`, in the ID token or the UserInfo response |
| Group values | The exact Viewer and Admin AD group names, including upper and lower case |
| Trust | The approved enterprise CA chain for PingFederate's HTTPS certificate |

Kafbat's own return address inside Krate is created automatically. **Do not** register it in
PingFederate. PingFederate must assert `email_verified: true`, otherwise people stay unverified and
Perses refuses their sign-in.

The network paths to approve (the port in the PingFederate URLs, usually 443):

| From | To | For |
| --- | --- | --- |
| The person's browser | The Krate public name over HTTPS | Kafbat UI and the sign-in pages |
| The person's browser | PingFederate's authorization URL | Company sign-in and MFA |
| Keycloak on the Krate server | PingFederate's token, UserInfo and JWKS URLs | Exchanging the sign-in and checking the identity |

Keep the server's clock correct. No public internet is needed while Krate runs.

## 2. Write the site file

The site file holds the values from section 1, **without any secret**. Copy the example that comes with
Krate (`sso/dual-example.json` in the installation directory) to a private file and fill it in:

```json
{
  "issuer": "https://ping.example.internal",
  "public_url": "https://krate.example.com",
  "client_id": "YOUR-PINGFEDERATE-CLIENT-ID",
  "viewer_group": "KRATE_VIEWERS",
  "admin_group": "KRATE_ADMINS",
  "groups_claim": "groups",
  "idp_truststore": "local",
  "scopes": ["openid", "profile", "email"],
  "clusters": ["cluster-1-kraft"],
  "authorization_url": "https://ping.example.internal/as/authorization.oauth2",
  "token_url": "https://ping.example.internal/as/token.oauth2",
  "userinfo_url": "https://ping.example.internal/idp/userinfo.openid",
  "jwks_url": "https://ping.example.internal/pf/JWKS"
}
```

| Key | Put here |
| --- | --- |
| `public_url` | The Krate public address, without `/identity` |
| `viewer_group`, `admin_group` | The AD group names the IAM team gave you |
| `groups_claim` | The name of the group claim |
| `clusters` | The exact Kafbat cluster names this installation shows (including remote clusters) |
| the four `…_url` keys and `issuer` | The exact addresses from PingFederate, all `https` |
| `idp_truststore` | `local` (default): a CA file in `auth/keycloak/truststores/` is needed when PingFederate is on another host. `system`: rely on the certificates the identity service's Java already trusts, and install no file |

The session limits and the viewer message setting are not in this file; they come from `.env`, as on
[Set up sign-in](Set-up-sign-in).

**The CA file.** If `idp_truststore` is `local`, put the enterprise CA in `auth/keycloak/truststores/`
as a PEM file (`.pem`, `.crt`) or a PKCS12 file (`.p12`, `.pfx`, `.pkcs12`), with file mode 644 (a file
with mode 600 is invisible to Keycloak and Krate refuses it). Keycloak reads that directory only when it
starts; `auth apply` restarts it when the files change. Never turn certificate checks off.

## 3. Apply it

Work in the installation directory, with `sudo`.

First, if you already ran `./krate auth configure` without a site file on the previous page, remove the
file it wrote. With a site file, `auth configure` refuses to replace an existing one:

```bash
sudo rm auth/ui/runtime.yml
```

Then run:

```bash
sudo ./krate auth configure /path/to/site.json
sudo ./krate identity up
sudo ./krate config set KAFKA_UI_AUTH_CONFIG=runtime.yml
sudo ./krate auth apply
```

- `auth configure` writes Kafbat's settings (`auth/ui/runtime.yml`) and the PingFederate plan
  (`auth/keycloak/pingfederate-idp.json`), and sets `KEYCLOAK_PUBLIC_URL` from `public_url`. It will
  not replace files that exist: to start over, remove both files first. Run `identity up` again here
  even if you ran it before; it applies the PingFederate plan to Krate sign-in.
- `auth apply` asks for the one value Krate cannot generate: the **client secret** PingFederate issued
  for Keycloak. Type it at the prompt. Without a terminal, feed it on standard input first (never put it
  on a command line):

  ```bash
  printf '%s\n' "$SECRET" | sudo ./krate identity rotate PING_KEYCLOAK_CLIENT_SECRET --value
  ```

  The secret is taken as PingFederate issued it: 16 or more printable characters, without spaces,
  quotes, backslash, backtick or `$`.
- `auth apply` creates PingFederate's provider and sign-in flow in Krate sign-in. Running it again prints
  `Identity provider pingfederate: No changes`. When you add or change a CA file, it restarts Keycloak
  (`Keycloak recreated with the trust material in auth/keycloak/truststores`).

## 4. What people see

A person opens `https://krate.example.com/` and is sent straight on to the PingFederate page. If they
already have a PingFederate session they go straight through; otherwise they sign in the way the company
does.

![The test identity provider's sign-in page asking for a username and password](images/company-sign-in/01-test-provider-sign-in-form.png)

*Shown against the test identity provider; your PingFederate pages will differ.*

Afterwards they are in Kafbat UI, with the role their AD groups give:

![Kafbat UI dashboard for a Viewer after the company sign-in](images/company-sign-in/02-viewer-dashboard.png)

*A Viewer who signed in through the test identity provider lands on the Kafbat dashboard, with the configured cluster listed.*

![Kafbat UI dashboard for an Administrator after the company sign-in](images/company-sign-in/03-admin-dashboard.png)

*The same dashboard for an administrator account, again after signing in through the test identity provider.*

A person in neither group is sent back to Kafbat's own sign-in page with an error. That page has one
button, **Log in with Keycloak**, to try again, and no username or password field:

![The Kafbat sign-in page with an error banner after a refused sign-in](images/company-sign-in/04-refused-sign-in.png)

*An account in neither group, signing in through the test identity provider, is sent back to the sign-in page with an error.*

## 5. Keep an emergency way in: a local administrator

While company sign-in is on, every ordinary sign-in goes to PingFederate. Create a Krate administrator
for the day PingFederate is unreachable:

```bash
sudo ./krate identity users add emergency-admin --admin --email admin@example.com
```

The new account has a one-time temporary password and, like every Krate account, must set up an
authenticator and choose a new password at its first sign-in. Do that first sign-in now, through the
route below while PingFederate is available, and store the credentials safely: not during an outage.

To use it:

1. Open Kafbat UI.
2. The browser is sent to an address like
   `https://krate.example.com/identity/realms/krate/protocol/openid-connect/auth?client_id=krate-ui&…`
   and on to PingFederate. Go back to that Krate address in the address bar (or copy it from the browser
   history before PingFederate answers), add `&kc_idp_hint=` to the end of it, and load it.
3. Krate's own sign-in form appears. Sign in with the local user's password and one-time code.

Only the address with the empty `kc_idp_hint=` shows the form; every ordinary sign-in keeps going to
PingFederate. **Test this with PingFederate unreachable before you rely on it.**

## 6. Confirm it works with your PingFederate

Run these steps once, with your IAM team, on the production network, after section 3. They cover what
only your PingFederate can answer: whether your exact addresses, certificates, groups and policies work
together. Use accounts agreed with the IAM team: one in the Viewer group only, one in the Admin group
only, one in both, one in neither, and the local emergency administrator. Keep a note of what you saw
in your own records, but never write down a password, a one-time code or the client secret.

1. **An existing PingFederate session reaches Kafbat UI.** Open Kafbat UI in a browser where you already
   have a PingFederate session. *Expected:* you arrive in Kafbat UI without typing your company
   credentials again. Then sign out of everything and try again in a brand new browser profile.
   *Expected:* the PingFederate page asks for your username and password and applies your MFA policy.
   Company credentials are typed only on PingFederate pages, never in Kafbat UI.
2. **The route uses the registered return address.** Watch the address bar while signing in: Kafbat UI,
   then `https://krate.example.com/identity/realms/krate/…`, then PingFederate, then back. The return
   must use `https://krate.example.com/identity/realms/krate/broker/pingfederate/endpoint`, and **no
   Krate username and password form appears** on the ordinary route.
3. **A Viewer can look, not change.** Sign in with the Viewer-only account. *Expected:* the cluster is
   listed read-only with consumer lag visible; message contents are refused unless your site opted in
   (`KAFKA_UI_VIEWER_MESSAGES=true`); creating, editing or deleting a topic, producing messages and
   resetting offsets are all refused with "access denied". The full table is on [Use Krate](Use-Krate).
4. **An Administrator can make an agreed change.** Sign in with the Admin-only account, create a test
   topic, check that it appears, and delete it again. Leave nothing behind.
5. **Both groups give Admin; neither gives a refusal.** The account in both groups gets full
   Administrator access. The account in neither group is refused: the browser lands on `/login?error`
   and no session exists. After you remove an account from a group, the change applies at their
   **next** sign-in; a session that is already open keeps its old role until it ends (see section 7).
6. **The shared Admin account cannot be used.** The Kafbat page where a refused person lands (shown in
   section 4) offers only the **Log in with Keycloak** button, with no username or password field, so
   the shared Admin username and password have nowhere to be typed. (The shared account only works
   when `KAFKA_UI_AUTH_CONFIG=local.yml`, that is, with Krate sign-in switched off.)
7. **The emergency administrator works with PingFederate unreachable.** In an agreed test window, with
   PingFederate unreachable (for example during its maintenance window), follow section 5.
   *Expected:* Krate's own sign-in form appears and the local administrator gets in.
8. **TLS, key rollover, logout, group removal and urgent revocation work under your policy.**
   - *TLS:* no certificate warning anywhere on the route, and the Keycloak server verifies
     PingFederate's certificate (a wrong chain fails; never turn the checks off).
   - *Signing-key rollover:* agree with the IAM team how a PingFederate signing-key change is
     announced, and confirm that sign-in still works afterwards.
   - *Logout:* **Log out** in Kafbat UI ends the Kafbat session, and the next sign-in goes to
     PingFederate again. Note whether your PingFederate session also ends.
   - *Group removal and urgent revocation:* follow section 7 and note how long it takes.

## 7. Remove a company user's access

Removing access takes **two steps**, and both are needed:

1. **In your directory.** Remove the person from the application's AD groups, or disable or delete their
   account. Krate reads the groups again at every sign-in, so a person no longer in a group is refused
   at their next sign-in.
2. **On the Krate server.** Run `sudo ./krate identity users logout NAME`. It ends every session the
   person has in Krate and, because the identity service tells Kafbat directly, their Kafbat session ends
   at once (Grafana and Perses, if they use Krate sign-in, follow later, within about five minutes).
   To stop the account signing in to Krate
   again as well, run `sudo ./krate identity users disable NAME` first and `logout` second.

A disable or delete in your directory **alone** ends no session that is already open, and the person can
sign back in silently while their Krate sign-in session lasts: that window is at most the idle limit (15
minutes by default) and the session maximum (8 hours by default). For an urgent removal, do both steps
at once; step 2 is the one that ends a live session.

## 8. Change the client secret

When the IAM team issues a new secret for Keycloak, apply it on both sides:

```bash
printf '%s\n' "$NEW_SECRET" | sudo ./krate identity rotate PING_KEYCLOAK_CLIENT_SECRET --value
```

It updates `.env` and the provider, prints `Identity provider pingfederate: secret updated`, and
restarts Keycloak once. The provider is kept, so every person's link to their account survives and
their next sign-in simply uses the new secret. Do not change the secret by removing the plan files: that
deletes the links.

## 9. Go back to Krate-managed sign-in

Remove `auth/keycloak/pingfederate-idp.json` and `auth/ui/runtime.yml`, then run:

```bash
sudo ./krate auth configure
sudo ./krate auth apply
```

This removes PingFederate's provider and sign-in flow from Krate sign-in and shows Krate's own sign-in
form on the default route again. Deleting the provider also deletes the company users' links to it: those
accounts stay in Krate but can no longer sign in, and if you apply the plan again later their sign-in ends
in an error until an administrator deletes the old accounts.

## If something does not work

- **The return address is wrong, or a token or JWKS address is refused:** compare the four addresses and
  the issuer in the site file with the IAM registration. Fix the site file, remove
  `auth/ui/runtime.yml` and `auth/keycloak/pingfederate-idp.json` (the configure command refuses to
  overwrite them), run `sudo ./krate auth configure /path/to/site.json` again and then
  `sudo ./krate auth apply`.
- **Roles are wrong or people are refused:** compare the exact AD group values with the site file's two
  group names, including case, and confirm the claim is a top-level array in the ID token or the
  UserInfo response.
- **A person is refused with an e-mail verification error** (Perses answers "email … isn't verified"):
  PingFederate must assert `email_verified: true`. Ask the IAM team to check the assertion.
- **A company sign-in ends on a Krate error page:** a local Krate user with the same username or e-mail
  address as the company identity exists. Krate never merges them. An administrator must remove or rename
  the local user.
- **The emergency route shows no form:** the emergency user may not exist yet (create it as in section 5),
  or `&kc_idp_hint=` was added to the wrong address. It goes on the Krate address, never on
  PingFederate's.
- **Anything else:** note the exact addresses, the HTTP statuses and the texts on the pages (no
  credentials) and take them to the IAM team before changing the site file.


More detail: the [IAM guide for PingFederate](https://github.com/bso-d/Krate/blob/main/sso/guides/pingfederate-iam-guide.md) covers what to agree with the IAM team and the checks to run
with them; the [PingFederate overview](https://github.com/bso-d/Krate/blob/main/sso/guides/pingfederate-sso.md) shows how Kafbat, Keycloak and PingFederate fit together.
