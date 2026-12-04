---
title: FortiGuard SOCaaS
linkTitle: FortiGuard SOCaaS
weight: 10
description: Deploy the Fortinet FortiGuard SOCaaS connector on FortiSOAR end to end
---

The Fortinet FortiGuard SOCaaS connector brings the SOC-escalated alerts from
the FortiGuard SOCaaS portal into FortiSOAR: ingest them on a schedule, pull
the SOCaaS side of an alert on demand, and push triage verdicts back to the
Fortinet SOC team.

This chapter walks the full setup on a FortiSOAR 8.0.1 appliance: install,
configure, verify, schedule the data ingestion, and use the two sample
use-case playbooks. The FortiSOAR screenshots are from a live appliance with
the connector installed and configured; the FortiCloud screenshots are from
the IAM area of the FortiCloud portal.

## Before you start

* A SOCaaS subscription, with at least one Fortinet Security Fabric device
  registered to it.
* A FortiCloud account whose subscription includes SOCaaS. The connector
  authenticates as a FortiCloud API user created in that account; the next
  section walks through it.
* FortiSOAR 8.0.0 or later, with a user role that can install connectors and
  run the Data Ingestion wizard.

{{% children %}}
