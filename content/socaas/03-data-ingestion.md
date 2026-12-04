---
title: Ingest the SOC Alerts
linkTitle: Data Ingestion
weight: 30
description: Schedule the data ingestion and check what landed in FortiSOAR
---

The connector ships a sample collection (playbooks tagged for data ingestion)
that the Data Ingestion wizard picks up. Start it from the connector's
Configurations tab (**Configure Data Ingestion**), or from **Automation >
Data Ingestion**: expand the Fortinet FortiGuard SOCaaS row and click
**Configure Ingestion**:

![The connector's row on the Data Ingestion page](images/data-ingestion.png)

The wizard opens on its Start screen. Choose **Let's start by fetching some
data**. The Fetch Data step shows what every pull will use: the saved
configuration, the optional MSSP client scope, the fetch date range for the
preview, and the record cap:

![The wizard's Fetch Data step](images/wizard-fetch.png)

Clicking **Fetch Data** runs the Fetch playbook in preview mode and lands on
Field Mapping, where the wizard shows how each SOCaaS field lands in the
`alerts` module: the name, the status expression that maps the SOCaaS closure
workflow onto the FortiSOAR status picklist, severity, type, SLA and the rest:

![The wizard's Field Mapping step](images/wizard-mapping.png)

**Save Mapping & Continue** moves to Scheduling. Set the ingestion frequency
(15 minutes or slower; SOCaaS rate limits GETs at 100 per minute). The wizard
creates the schedule **disabled**: review the settings summary, finish the
wizard, then enable the schedule from the connector's row on the Data
Ingestion page once you are happy with the mapping:

![The wizard's Scheduling step](images/wizard-scheduling.png)

## What the wizard leaves behind

1. A three-playbook chain scoped to your configuration: Fetch (the connector's
   Get Alert List over a time window), Ingest (upsert into the `alerts`
   module), and the orchestration between them.
2. The first run backfills **7 days** of alerts (configurable in the Fetch
   playbook's Configuration step). After that, every run reads from the
   last-pull-time watermark, minus a 5 minute overlap, so nothing is missed
   between runs.
3. Ingest upserts keyed on `sourceId` (the SOCaaS alert UUID), so re-runs
   never duplicate. It is create-only by design: SOCaaS windows alerts on
   their creation date, which never changes, so a status change on the SOCaaS
   side does not re-enter the ingestion window. The use-case playbooks carry
   SOCaaS-side state back on demand.
4. **Client UUID (MSSP only)**: leave empty to ingest every alert the account
   can see (the account-level list covers all MSSP clients), or set it to one
   client's UUID from the Get Client List operation to scope ingestion.

## Check what landed

Filter the alerts grid on **Source = Fortinet FortiGuard SOCaaS**:

![SOCaaS alerts in the alerts grid](images/alerts-list.png)

Each alert carries the SOCaaS vocabulary: severity and status resolve to the
FortiSOAR picklists, the name, type, description and escalation path come from
the SOCaaS portal, and **Alert UUID** (`sourceId`) holds the SOCaaS alert UUID
that the playbooks key on:

![One SOCaaS alert's detail](images/alert-detail.png)

{{% notice note %}}
The description carries the SOCaaS-side summary (type, SLA, status, the
escalation path, and the analysis recommendation), plus the SOC report as an
attachment when the SOC team published one. The escalation path value is
masked in this screenshot.
{{% /notice %}}
