# Sign in and use dashboards

The screenshots on this page show an isolated Krate test installation. Your organisation's addresses, account names and figures will differ. They illustrate the steps only and are not verification evidence. Shared sign-in for Grafana and Perses is still being verified for Phase 4. Ask your administrator whether it is enabled at your site.

Phase 4 status (2026-10-14): the formal Rocky check of commit 959fed2 did not pass (88 passed, 10 failed, 1 skipped). Fixes are in commit bfd1158 on branch feat/keycloak-phase4, reviewed but not yet gate-proven. Still to do: a targeted Rocky re-check with state preserved, fresh-VM formal gates, and owner sign-off.

Your administrator gives you the web address for each dashboard and access to it. Keep your password and one-time codes private. On your first sign-in, follow any prompts to change your temporary password and set up an authenticator app.

## Grafana: see cluster health

1. Open the Grafana address your administrator supplied. In the tested setup, the address ends in `/grafana/`. Select **Sign in with Krate sign-in**.

   ![Grafana sign-in page with the Sign in with Krate sign-in button](images/phase4-8a2d217/01-grafana-sign-in.png)

2. On the **KRATE** page, enter your username or email and password, then select **Sign In**. Complete any one-time-code prompt that follows.

   ![Krate page asking for username or email and password](images/phase4-8a2d217/02-keycloak-password-form.png)

3. Grafana opens the **Krate — Cluster Overview** dashboard. Read the cards for broker availability, topics and consumer lag. A fresh test installation can show **No data** on some cards; ask your administrator about missing information on your installation.

   ![Grafana Krate Cluster Overview opened by a Viewer in the Mac test](images/phase4-8a2d217/03-grafana-viewer-overview.png)

4. To find another dashboard, select **Dashboards** in the left menu, then open a folder such as **Krate** or **Krate alerts**. Use the search box if you know a dashboard's name.

   ![Grafana Dashboards page showing the Krate and Krate alerts folders](images/phase4-8a2d217/04-grafana-viewer-dashboards.png)

5. When finished, open the account menu in the top right and select **Sign out**. In the test, the next sign-in opened the **KRATE** password page again.

   ![Krate password page shown after Grafana sign-out in the Mac test](images/phase4-8a2d217/05-grafana-after-sign-out.png)

An account with **Viewer** access can read dashboards. Changes to dashboards and monitoring settings require the access your administrator assigns. If a change is refused, ask your administrator whether your role should allow it.

## Perses: see monitoring projects

1. Open the Perses address your administrator supplied. The tested setup took the browser to the same **KRATE** sign-in page. Enter your account details and complete any one-time-code prompt.

   ![Krate sign-in page reached from the Perses address](images/phase4-8a2d217/06-perses-keycloak-sign-in.png)

2. When Perses shows **Sign in with Company sign-in**, select it to finish signing in. The Perses home page then opens.

3. On the Perses home page, find the **Projects** section. Select the **KRATE** project card.

   ![Perses home page with the KRATE project card in Projects](images/phase4-8a2d217/07-perses-viewer-landing.png)

   The other project card in this screenshot is test data. Your list may differ.

4. Open **Krate — Cluster Overview** to see the monitoring dashboard. Use the time control at the top right to change the period shown.

   ![Perses Krate Cluster Overview opened by a Viewer in the Mac test](images/phase4-8a2d217/09-perses-viewer-overview.png)

5. When finished, open the account menu at the top right and select **Logout**. In the test, Perses returned to the **KRATE** password page.

   ![Krate password page shown after Perses Logout in the Mac test](images/phase4-8a2d217/10-perses-after-logout.png)

The **Admin** and **Config** headings can appear at the top even for a Viewer. Their presence does not mean you can change settings. Your assigned access controls what actions work. Contact your administrator if a needed action is refused.

## If something looks wrong

| What you see | What to do |
| --- | --- |
| You cannot sign in or your account is disabled | Confirm the address with your administrator and ask them to check your account. |
| You can sign in but cannot open a dashboard | Tell your administrator which address and dashboard you opened, and copy the error message without including your password or one-time code. |
| Charts show **No data** | Check the time period first. If the expected figures are still missing, tell your administrator which chart and period you selected. |
| You can view a dashboard but a change is refused | Ask your administrator whether your role includes editing access. |

For installation or recovery, administrators can use the [repository documentation](https://github.com/bso-d/Krate/tree/feat/keycloak-phase4).
