# Krate user guide

Krate gives your organisation a Kafka workspace and monitoring dashboards. Your account determines which areas you can open and whether you can make changes.

## Get started

1. Ask your administrator for the web address of the area you need and access to it.
2. Open that address in your browser and use your organisation's Krate sign-in account.
3. Follow the [illustrated sign-in guide](Sign-in-and-dashboards) to find a dashboard and sign out.

| Area | Use it to |
| --- | --- |
| Kafka workspace | View or manage Kafka resources, according to your access. |
| Grafana | View cluster health, activity, logs and alerts. |
| Perses | View monitoring projects and dashboards. |

**Availability:** The shared sign-in for Grafana and Perses is still in Phase 4 verification. Ask your administrator whether it is enabled for your installation. The screenshots in this wiki come from an isolated test installation, so the figures on your dashboards may differ. They illustrate the steps only and are not verification evidence.

**Phase 4 status (2026-10-14):** The formal Rocky check of commit 959fed2 did not pass (88 passed, 10 failed, 1 skipped). Passing groups included Phase 1, X3 screenshots, Z4a, U12/U13, U17, U29 and U21b. Failing groups were U6, U7, U9, U10, U11, U15, U20, U22, U23 and U28. Fixes for these failures are in commit bfd1158 on branch feat/keycloak-phase4; that code has been reviewed but has not yet passed a formal gate. Still to do: a targeted Rocky re-check with state preserved, fresh-VM formal gates, and owner sign-off. See the per-row proof table in [Phase 4 evidence](Phase-4-Evidence).

## If you cannot get in

Check the address your administrator supplied. If your account is disabled, you have no access to that dashboard, or you have lost your one-time code, contact your administrator. Never send anyone your password or one-time code.

For installation and administration, use the [repository documentation](https://github.com/bso-d/Krate/tree/feat/keycloak-phase4).
