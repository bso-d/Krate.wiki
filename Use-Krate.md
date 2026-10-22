This page is for the people who use Krate day to day. Your administrator gives you the web address
of each area, your username and a one-time temporary password. Keep your password and your one-time
codes private; never send them to anyone.

| Area | Use it to | Address (ask your administrator) |
| --- | --- | --- |
| Kafbat UI | Look at the Kafka cluster: brokers, topics, consumer groups. Administrators can also change things. | `https://krate.example.com/` |
| Grafana | See cluster health, activity, logs and alerts | `https://krate.example.com/grafana/` |
| Perses | See monitoring projects and dashboards | `https://krate.example.com:3443` |

Grafana and Perses are optional. Ask your administrator whether they are set up at your site and
whether they use the same sign-in as Kafbat UI.

## Your first sign-in

The first time, you set up an authenticator app on your phone and choose a new password.
[Set up sign-in](Set-up-sign-in) shows each screen of the first sign-in. After that, every sign-in is
your username and password, and then the current one-time code.

## Kafbat UI

1. Open the Kafbat UI address. It sends you straight to the **KRATE** sign-in page. Enter your username
   and password.

   ![The KRATE sign-in page asking for a username or e-mail address and a password](images/sign-in/01-krate-sign-in.png)

2. Enter the current one-time code from your authenticator app and select **Sign In**.

   ![The KRATE sign-in page asking for the one-time code](images/signin/si-1-onetime-code.png)

   *After the password, the KRATE page asks for the one-time code from your authenticator app.*

3. Kafbat UI opens on its **Dashboard**. It lists your cluster with its version, the number of brokers,
   partitions and topics, and how much data is produced and consumed. The menu on the left leads to
   **Brokers**, **Topics** and **Consumers**. At the top right Kafbat UI shows an identification code for
   your account (a long code) rather than your name.

   ![The Kafbat UI dashboard](images/use/00-kafbat-dashboard.png)

   *The Kafbat UI dashboard: the cluster `cluster-1-kraft` with its four brokers.*

4. Open **Topics** to see the topics (named message streams). Each row shows the partitions,
   **Out of sync replicas**, the replication factor, the number of messages and the size. Kafka's own
   internal topics (marked **IN**) are listed while **Show Internal Topics** is on.

   **A Viewer** sees **+ Add a Topic** and the buttons for selected topics greyed out. The buttons stay
   greyed out even when you tick a topic. The three-dot menu at the end of each topic's row (**Clear
   Messages**, **Recreate Topic**, **Remove Topic**) is faded too. When you point at one of them,
   Kafbat UI says "You don't have a required permission to perform this action".

   ![The Topics page of a Viewer](images/use/01-kafbat-topics-viewer.png)

   *The Topics page for a Viewer, with the topics `__consumer_offsets` (marked **IN**) and `billing`: **+ Add a Topic** and the three buttons for selected topics (**Delete selected topics**, **Copy selected topic**, **Purge messages of selected topics**) are greyed out.*

   ![The three-dot menu of a topic for a Viewer, with the message "You don't have a required permission to perform this action"](images/use/07-kafbat-viewer-topic-menu-greyed.png)

   *The three-dot menu of the topic `billing` for a Viewer: **Clear Messages**, **Recreate Topic** and **Remove Topic** are faded, and pointing at one shows the message "You don't have a required permission to perform this action" (it covers part of **Recreate Topic**).*

   **An Administrator** sees **+ Add a Topic** available. The buttons for selected topics become usable
   once you tick a topic.

   ![The Topics page of an Administrator](images/use/03-kafbat-topics-admin.png)

   *The Topics page for an Administrator, with no topic ticked yet: **+ Add a Topic** is available, and the three buttons for selected topics are greyed out until you tick a topic.*

5. Open **Consumers** to see the consumer groups (applications that share the work of reading a topic):
   how many members and topics each has, how many messages it is behind (**Consumer Lag**), which broker
   coordinates it, and its state. **EMPTY** means no application is reading right now.

   ![The Consumers page](images/use/02-kafbat-consumers-viewer.png)

   *The Consumers page: two groups, `invoicing` (40 messages behind) and `reports` (not behind), both with no active member (state **EMPTY**).*

6. **Administrators only:** select **+ Add a Topic**, fill in the fields marked with `*` (the topic name
   and the number of partitions) and the settings you want, and select **Create topic**. **Cancel**
   leaves without creating anything.

   ![The form for a new topic](images/use/05-kafbat-add-topic-form.png)

   *The empty form for a new topic: name, number of partitions, cleanup policy, minimum in-sync replicas, replication factor, how long to keep data, size limits and custom parameters, with **Cancel** and **Create topic** at the bottom (in this empty form **Create topic** is greyed out).*

7. To sign out, open the account menu at the top right and select **Log out**. You land on the
   **KRATE** sign-in page.

   ![The Kafbat UI account menu with Log out](images/use/04-kafbat-log-out-menu.png)

   *The account menu at the top right: it shows your account's identification code and has one entry, **Log out**.*

### What you can do

Your role comes from your group; ask your administrator if you were given the wrong one.

| Area | A Viewer can | An Administrator can |
| --- | --- | --- |
| Clusters and brokers | See clusters, brokers, broker settings and log directories | Also change a broker setting. Only the settings Kafka allows to change on a running broker can be edited; the others stay greyed out. A saved value shows after you reload the page |
| Topics | See topics, their details and settings, and the consumer groups of a topic. **+ Add a Topic** and the other actions are greyed out | Also create, copy, change and delete topics, add partitions and change the replication factor. **Copy selected topic** only fills in a new topic with the selected topic's name; its settings and messages are not copied |
| Messages | Nothing, unless your site allows it: then read messages | Read and produce messages, and clear all the messages of a topic or of one partition. Clearing one partition happens at once, with no confirmation step. Kafbat UI cannot delete a single message |
| Consumer groups | See the groups and their lag | Also delete a group, reset offsets and delete offsets. Deleting a group's last offsets removes the group |

A Viewer cannot change anything in Kafbat UI. The buttons are greyed out, and when you point at one,
Kafbat UI says "You don't have a required permission to perform this action". When you open a page you
may not use, such as a topic's messages, Kafbat UI shows a **403 Forbidden** notice.

![A topic's Messages page opened by a Viewer, with a 403 Forbidden notice](images/use/08-kafbat-viewer-messages-forbidden.png)

*A topic's messages page opened by a Viewer: the **Messages** tab and **Produce Message** are greyed out, the list says "No messages found", and the notices "Something went wrong" and "403 Forbidden" appear at the bottom right.*

Some parts of Kafbat UI show nothing or an error for everyone, Administrators included: a topic's
**Statistics** tab opens with a "404 Not Found" notice, a broker's **Metrics** tab stays blank, and the
**ACLs** tab says "No ACL items found". The **Metrics** tab stays blank because Krate does not give
Kafbat UI a source of broker metrics; broker metrics are on the Grafana and Perses dashboards described
further down this page. That is not a fault with your account.

Krate runs without an ACL authorizer and without a Schema Registry, Kafka Connect or KSQL server. Krate's
Kafbat UI shows no pages for application settings, KSQL, Schema Registry or Kafka Connect, for anyone,
Administrators included.

## Grafana

1. Open the Grafana address your administrator gave you. Select **Sign in with Krate sign-in**.

   ![The Grafana welcome page with the Sign in with Krate sign-in button](images/dashboards/01-grafana-sign-in.png)

   *The Grafana welcome page with its one button, **Sign in with Krate sign-in**.*

2. If you are not signed in yet, the **KRATE** page asks for your username, password and one-time
   code, as for Kafbat UI. If you already signed in to Kafbat UI in this browser, Grafana signs you in
   without asking again.

   ![The KRATE sign-in page](images/dashboards/02-keycloak-password-form.png)

   *The KRATE sign-in page that Grafana sends you to when you are not signed in yet: username or e-mail address and password.*

3. Grafana opens the **Krate — Cluster Overview** dashboard. Read the cards for brokers up, topics,
   under-replicated partitions and total consumer lag, and the graphs below them. Tell your
   administrator if figures you expect are missing.

   ![The Krate Cluster Overview dashboard in Grafana](images/dashboards/03-grafana-viewer-overview.png)

   *The **Krate — Cluster Overview** dashboard: brokers up, topics, under-replicated partitions and total consumer lag, with graphs of messages per second, consumer lag by group and broker count.*

4. To find another dashboard, select **Dashboards** in the left menu and open a folder such as **Krate**
   or **Krate alerts**. Use the search box if you know a dashboard's name.

   ![The Grafana Dashboards page showing the Krate and Krate alerts folders](images/dashboards/04-grafana-viewer-dashboards.png)

   *The Grafana **Dashboards** page: **Shared with me** and the folders **Krate** and **Krate alerts**.*

5. To sign out, open the account menu at the top right, which shows your account's identification code,
   and select **Sign out**. Grafana then shows its own welcome page, with **Sign in with Krate
   sign-in**. Signing out of Grafana also ends your Krate sign-in, so Kafbat UI asks you to sign in
   again, and Perses notices within about five minutes.

   ![Grafana's welcome page shown after signing out](images/dashboards/05-grafana-after-sign-out.png)

   *Grafana's welcome page after signing out, with the **Sign in with Krate sign-in** button.*

A **Viewer** can read dashboards. Changing dashboards and settings needs the Admin role.

## Perses

1. Open the Perses address your administrator gave you. If you are not signed in to Krate yet, the
   **KRATE** sign-in page comes first: enter your username and password, then the one-time code. If you
   already have a Krate sign-in session, for example from Kafbat UI in the same browser, you go straight
   to the next step without a new password prompt.

   ![The KRATE sign-in page reached from the Perses address](images/dashboards/06-perses-keycloak-sign-in.png)

   *The KRATE sign-in page that Perses sends you to when you are not signed in yet.*

2. Perses shows its own sign-in page with one button, **Sign in with Krate sign-in**. Select it.

   ![The Perses sign-in page with its Sign in with Krate sign-in button](images/signin/si-2-perses-signin.png)

   *The Perses sign-in page: the Perses logo and one button, **Sign in with Krate sign-in**.*

3. The Perses home page opens. Find **Projects** and select the **KRATE** project card.

   ![The Perses home page with the KRATE project card in Projects](images/dashboards/07-perses-viewer-landing.png)

   *The Perses home page: the Krate monitoring banner, the **krate-overview** dashboard under Important Dashboards, and the **KRATE** project with its four dashboards.*

4. On the project page that opens, the project's dashboards are listed. Open **Krate — Cluster
   Overview**. Use the time control at the top right to change the period shown.

   ![The Krate Cluster Overview dashboard in Perses](images/dashboards/09-perses-viewer-overview.png)

   *The **Krate — Cluster Overview** dashboard in Perses, with the same cards and graphs as in Grafana.*

5. To sign out, open the account icon at the top right. The menu shows a name for your account,
   **Switch Theme**, **Profile** and **Logout**. Select **Logout**. This ends your Krate sign-in as
   well, and you land on the **KRATE** sign-in page. If the KRATE page asks "Do you want to log out?",
   select **Logout**.

   ![The Perses account menu with a name for the account, Switch Theme, Profile and Logout](images/use/06-perses-account-menu.png)

   *The Perses account menu at the top right: a name for your account, **Switch Theme**, **Profile** and **Logout**.*

   ![The KRATE sign-in page shown after logging out of Perses](images/dashboards/10-perses-after-logout.png)

   *The KRATE sign-in page you land on after logging out of Perses.*

The **Admin** and **Config** headings can appear at the top even for a Viewer; that does not mean you
can change settings. A Viewer sees no **Create Dashboard**, **Create Project** or **Import Dashboard**
buttons, and Perses refuses a Viewer's attempt to create a project.

## How long you stay signed in

A sign-in ends when you have not used it for the idle limit (15 minutes by default), and it always ends
at the session maximum (8 hours by default). The maximum counts from the first request of your sign-in,
whether you were working or away: your next click after it sends you to the sign-in page, and anything
you had not yet sent is not done. Nothing stored in Kafka changes; you only sign in again.

Your administrator can end your sessions: Kafbat UI's at once, Grafana's and Perses' within about five
minutes. If your access changes, for example to another role, the change applies the next time you sign
in.

## If something looks wrong

| What you see | What to do |
| --- | --- |
| The KRATE page says "Account is disabled, contact your administrator." | Your account has been disabled. Ask your administrator; once they enable it again you can sign in as before. |
| You cannot sign in for another reason | Check the address with your administrator and ask them to check your account. |
| Kafbat UI shows its **Sign in** page with "Invalid credentials" after you signed in, and **Log in with Keycloak** brings you back to it | Your account has no role (it is in neither group). Ask your administrator to set you up with one; you will get a new temporary password and may get a new user name. The page keeps coming back until your administrator has done that. |
| Grafana shows its welcome page with "Login failed" and "IdP did not return a role attribute, please contact your administrator" after you selected **Sign in with Krate sign-in** | Your account has no role (it is in neither group). Ask your administrator to set you up with one, as in the Kafbat UI row above; you will get a new temporary password and may get a new user name. |
| After you signed in on the **KRATE** page, Perses shows a **403 Forbidden** page from OAuth2 Proxy | Your account has no role (it is in neither group). Ask your administrator to set you up with one, as in the Kafbat UI row above; you will get a new temporary password and may get a new user name. |
| The one-time code is refused | Type the code the app shows now; it changes every 30 seconds. If you can no longer produce a code (lost phone or app), ask your administrator to set you up again. |
| You can sign in but cannot open a dashboard | Tell your administrator which address and dashboard you opened and copy the error message, without your password or one-time code. |
| Charts show **No data** | Check the time period first. If the expected figures are still missing, tell your administrator which chart and period you chose. |
| You can see something but a change is refused | Your role may not allow it. Ask your administrator whether it should. |
| You were working and the app asks you to sign in again | This is the session maximum ending the sign-in. Sign in again; nothing stored was lost. |
