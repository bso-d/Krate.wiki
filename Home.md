Krate runs a Kafka cluster on your own server and gives you everything around it: a browser
interface to look at the cluster, an HTTPS front door, a sign-in with passwords and one-time codes,
and optional dashboards. It installs from a single package and needs no internet access on the
server. The [README](https://github.com/bso-d/Krate/blob/main/README.md) describes it in one page.

## What is in a Krate installation

| Part | What it does |
| --- | --- |
| Kafka cluster | Stores and delivers your applications' messages. A Kafka **broker** is a server that handles those messages; several brokers working together form the **cluster**. |
| Kafbat UI | The browser interface for the cluster: brokers, **topics** (named message streams) and **consumer groups** (applications that share the work of reading messages). |
| HTTPS proxy | The way in from a browser for Kafbat UI (and for Grafana once it is switched to Krate sign-in): it serves them over HTTPS and passes sign-in requests on. Perses has its own HTTPS port, 3443. |
| Krate sign-in | A built-in identity service (Keycloak) that holds the users, asks for a password and a one-time code from an authenticator app, and decides who is a **Viewer** and who is an **Administrator**. It can also hand sign-in over to your company's PingFederate. |
| Monitoring (optional) | Dashboards in Grafana and Perses, with Prometheus measurements, collected container logs and alerts. |

## Choose an edition

| Edition | What it runs | Intended server | Where its commands live |
| --- | --- | --- | --- |
| **Krate** | Four brokers; Kafka manages its own coordination; data in Docker volumes | Ubuntu 22.04 or 24.04, x86_64 or ARM64 | `/opt/krate/kraft`, command `./krate` |
| **EPC** | Two brokers; message data in folders under `/data` | Red Hat Enterprise Linux (RHEL) 9, x86_64 or ARM64 | `/opt/krate/epc`, command `./krate` |

Everything in this guide applies to both editions. Where they differ, the page says so.

## Start here

Follow the pages in this order. Pages 1 to 5 are for the person who installs and runs Krate. Page 6
is for everyone who uses it. Page 7 is for the administrator when something needs fixing or
maintaining.

1. [Get the installation package](Get-the-installation-package): download it or build it on a
   connected machine, check it and copy it to the server.
2. [Install Krate](Install-Krate): install it on the server with no internet access, give it a
   name and a certificate, and check that it is healthy.
3. [Set up sign-in](Set-up-sign-in): switch Kafbat to Krate sign-in, add users and see what a
   user does at their first sign-in.
4. [Set up monitoring](Set-up-monitoring): start Grafana and Perses and let people sign in to them
   with the same Krate sign-in. (Optional.)
5. [Company sign-in with PingFederate](Company-sign-in-with-PingFederate): let people sign in with
   their company account instead. (Optional; your IAM team takes part.)
6. [Use Krate](Use-Krate): what Kafbat, Grafana and Perses look like and what you can do in them,
   how to sign out and how long a sign-in lasts.
7. [Troubleshooting and maintenance](Troubleshooting-and-maintenance): health checks, logs,
   common errors and their fixes, backup, secret changes, upgrades and removal.

| If you are … | Go to |
| --- | --- |
| The administrator installing Krate | Pages 1 to 4, then 7 |
| An IAM engineer connecting PingFederate | Page 5 |
| A user who only needs to sign in and look around | Page 6 |
| Looking for a fix | Page 7 |

## About the screenshots and examples

The screenshots in this wiki come from an example installation, so the names, addresses and figures
on your own screens will differ. In command examples `krate.example.com` stands for the public
name of your server, `krate-server` for the server's own host name and `/opt/krate/kraft` for the
installation directory (`/opt/krate/epc` for EPC). In the command output shown here, those names and
paths, and the Docker lines that list every container, network and volume, are shortened or replaced;
`[…]` marks lines that were left out.

The examples show the Krate edition. On EPC the cluster in Kafbat UI is called `cluster-epc` (plus any
cluster names listed in `kafbat.yml`), there are two brokers instead of four, and the container names
start with `epc-` (and `krate-epc-` for the sign-in service) instead of `krate-` and
`krate-kraft-`.

## If you cannot get in

Check the address your administrator gave you. If your account is disabled, you have no access to
that area, or you have lost your one-time code, contact your administrator. Never send anyone your
password or one-time code.
