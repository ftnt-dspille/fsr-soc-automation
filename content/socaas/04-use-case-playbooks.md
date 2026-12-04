---
title: Use-Case Playbooks
linkTitle: Use-Case Playbooks
weight: 40
description: Pull the SOCaaS side of an alert on demand and push triage verdicts back
---

The connector also installs a playbook collection, **SOC Use Cases - Fortinet
FortiGuard SOCaaS**, with two sample playbooks:

![The SOC Use Cases collection](images/use-case-playbooks.png)

{{% notice note %}}
Both ship **inactive**; slide the toggle to Active on the playbook list when
you are ready to use them.
{{% /notice %}}

## Pull the SOCaaS side of an alert (Get Alert Details and Comments)

This playbook is record-driven: it runs on an ingested SOCaaS alert and reads
the SOCaaS alert UUID from that alert's `sourceId` field, so there is nothing
to type. Open the alert, click **Execute**, and pick **SOCaaS - Get Alert
Details and Comments**:

The run pulls the full SOCaaS alert (correlated events, indicators, assets,
endpoints, forensic analysis, attachments) plus the SOCaaS comment thread, and
summarizes it in one line, for example:

```
SOCaaS alert <uuid> (<portal id>) - status Closed (No Activity),
severity High, SLA Met. Correlations: 0 events, 0 indicators, 0 assets,
0 endpoints, 0 attachments. SOCaaS recommendation: While no immediate
action is required... 2 comment(s) on the SOCaaS portal.
```

When the run finishes, the alert's **Playbook Logs** panel shows the FINISHED
run with every step green:

![A finished run, opened from the alert's Playbook Logs](images/use-case-run.png)

## Push a triage verdict back to SOCaaS (Update Alert Status)

This playbook needs analyst input, so it runs from the playbook's own
**Execute** (it does not appear in a record's Execute menu, because FortiSOAR
hides playbooks that prompt for input from that menu). In **Playbooks**, open
the SOC Use Cases collection, select **SOCaaS - Update Alert Status** and click
**Execute** with:

* **source_id**: the alert's SOCaaS UUID (the alert's `sourceId` field).
* **status**: a value from the SOCaaS closure workflow: `inprogress`,
  `confirmed`, `closed(duplicate)`, `closed(falsepositive)`,
  `closed(riskaccepted)` or `closed(resolved)`.
* **closure_notes**: why you closed it.

The playbook moves the alert through the SOCaaS workflow and leaves a comment
the Fortinet SOC team reads next to the alert in the portal.

{{% notice info %}}
Both write operations respect the SOCaaS rate limits (5 POST/minute, 60
POST/hour per source IP); each playbook run sends at most two POSTs.
{{% /notice %}}
