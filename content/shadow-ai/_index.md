---
title: "Shadow AI: FortiNDR + FortiSOAR + FortiDLP"
linkTitle: Shadow AI
weight: 20
description: "Detect staff use of generative AI services with FortiNDR, correlate it with FortiDLP data-exposure incidents in FortiSOAR, and block the app on one endpoint after an analyst approves"
---

Shadow AI is staff using generative AI services that the organization has not
approved. This chapter builds a playbook that starts from a FortiNDR Cloud
alert. It checks whether the device reached an AI service, resolves the device
to its FortiDLP user and endpoint, and asks an analyst whether to block the app.
On approval, it blocks the generative AI app on that one endpoint through a
FortiDLP label. When the case closes, the analyst removes the label.

The chapter walks the full setup on a FortiSOAR 8.0 appliance: the two
connectors, the FortiDLP policies, the playbook, and one run from start to
finish.

## Before you start

* A FortiNDR Cloud account that receives detections from the devices you want
  to cover.
* A FortiDLP tenant with the FortiDLP agent installed on those endpoints, and
  an account that can create policies, labels and API tokens in the console.
* FortiSOAR 8.0 or later, with a role that can install connectors, import
  playbooks and run them.

{{% children %}}
