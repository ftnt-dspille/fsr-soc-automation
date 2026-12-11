---
title: Import the Playbook
linkTitle: Import the Playbook
weight: 40
description: "Import the Shadow AI playbook collection and set the configuration names, the label ID and the alert fields it reads"
---

The Shadow AI playbook is one playbook in the collection `Use Case - FortiNDR Cloud v2 - Shadow AI`. It starts when FortiNDR creates an alert, and it has an approval
step before it blocks anything.

## 1. Download the collection

Download the collection to import, and the readable YAML source beside it.

{{< download "/shadow-ai/shadow-ai-playbook.json" >}}shadow-ai-playbook.json (the collection to import){{< /download >}}

{{< download "/shadow-ai/shadow-ai-playbook.yaml" >}}shadow-ai-playbook.yaml (the readable source){{< /download >}}

## 2. Import it

1. Go to **Automation** > **Playbooks** and click **Import**.
2. Select `shadow-ai-playbook.json`.
3. The playbook `FortiNDR Cloud > Shadow AI: NDR + DLP` arrives inactive. Leave it
   inactive until the steps below are done.

![The Shadow AI playbook in the designer](images/02b-shadow-ai-designer.png?height=600px)

## 3. Check the configuration names

The steps call the two configurations by name. Open the playbook and confirm
each connector step uses these names:

| Steps | Connector | Configuration name |
| --- | --- | --- |
| Find AI Hits | FortiNDR Cloud v2 | `FortiNDR Cloud` |
| Resolve User, Resolve Device, Find Exposure, Block AI App | FortiDLP | `FortiDLP default` |

If your configurations use other names, change them in these steps.

## 4. Set the label ID

Open the **Block AI App** step. In its `labels` parameter, replace the placeholder
`<shadow-ai-blocked-label-id>` with the ID of the `shadow-ai-blocked` label that
you copied from FortiDLP in the previous chapter page. Save the playbook.

## 5. Check the alert fields

The playbook reads three fields from the alert:

| Alert field | What the playbook uses it for |
| --- | --- |
| `sourceIp` | The device IP. The FortiNDR detection sets it. The playbook checks FortiNDR for AI-service hits from this IP. |
| `hostName` | The endpoint's host name. The playbook uses it to find the FortiDLP agent, and the block step matches the agent by this name. |
| `userName` | The user. When the alert names one, the playbook also looks up that user in FortiDLP. |

The FortiNDR detection sets the source IP, but not the host name. Edit the alert
and enter the host name exactly as the FortiDLP agent reports it on that endpoint.
Fill in the user name when you know it.

{{% notice note %}}
The playbook has no step that copies the host name from the network. If the host
name on the alert does not match the agent, the block step finds no endpoint.
{{% /notice %}}
