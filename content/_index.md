---
title: SOC Automation with FortiSOAR
weight: 1
description: |
  Hands-on SOC automation with FortiSOAR: connect the FortiGuard SOCaaS portal,
  ingest its alerts, and automate the SOC workflow around them.
archetype: home
---

![fortinet](fortinet.svg?height=100px)

## SOC Automation with FortiSOAR - Workshop

---

This workshop walks security-operations teams through automating the SOC with
FortiSOAR, starting with Fortinet's own SOC service: the **FortiGuard SOCaaS**
portal and its alerts.

### Chapter 1 - FortiGuard SOCaaS (~2 hours - Hands-on)

Deploy the Fortinet FortiGuard SOCaaS connector on a FortiSOAR appliance end to
end:

* Create a least-privilege **FortiCloud API user** for the connector
* Install the connector and **verify the connection** with the health check
* Schedule **data ingestion** so SOC-escalated alerts land in FortiSOAR
* Run the sample **use-case playbooks**: pull the SOCaaS side of an alert on
  demand, and push a triage verdict back to the portal

> **You will need:** a SOCaaS subscription with at least one registered device,
> a FortiCloud account that includes it, and FortiSOAR 8.0.0 or later.

### Chapter 2 - Shadow AI: FortiNDR + FortiSOAR + FortiDLP (~1 hour - Hands-on)

Detect staff use of generative AI services with FortiNDR Cloud, correlate it with
FortiDLP data-exposure incidents in FortiSOAR, and block the app on one endpoint
after an analyst approves:

* Install the **FortiNDR Cloud v2** and **FortiDLP** connectors
* Configure the FortiDLP **GenAI upload** policy, the **shadow-ai-blocked** label and the block group
* Import the **Shadow AI** playbook and run it from a FortiNDR alert, then unblock

{{% children %}}
