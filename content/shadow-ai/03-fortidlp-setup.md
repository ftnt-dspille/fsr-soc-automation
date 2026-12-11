---
title: FortiDLP Setup
linkTitle: FortiDLP Setup
weight: 30
description: "Create the GenAI upload policy, the shadow-ai-blocked label and the block group in FortiDLP, with the settings to change from the defaults"
---

The FortiDLP side has three parts: a policy group that detects sensitive content
sent to generative AI apps, a label that marks the endpoints the SOC has blocked,
and a block group that applies only to labeled endpoints. Build them in the
FortiDLP console before you run the playbook.

## 1. Create the policy group

1. In the FortiDLP console, go to the policies area and create a policy group
   named `Generative AI upload`.
2. Add a policy to the group from the template **Sensitive content sent to GenAI
   web app**. Name the policy `Sensitive content sent to GenAI web app`.
3. Change these settings from the template defaults before you save:

| Setting | Set it to | Why |
| --- | --- | --- |
| Website parameters | **Prohibit selected** | The default, **Allow selected**, exempts the listed apps (ChatGPT, Claude, Gemini and Copilot), so the policy never matches them. |
| Raise incident | On | The default is off. With it on, each match creates a FortiDLP incident that the playbook can find. |
| User account types | All types | The default is Corporate only. All types also covers personal and anonymous accounts on generative AI apps. |
| Keyword | A content keyword, for example `CONFIDENTIAL` | A keyword gives a reliable trigger for testing. Use the words your own sensitive content contains. |

4. Enable the policy group and publish it, so the agents receive the policy.

![The Generative AI upload policy group with its GenAI policy](images/03a-dlp-policy-group.png?height=500px)

![The GenAI policy with Prohibit selected and all user account types](images/03c-dlp-genai-policy-settings.png?height=500px)

## 2. Create the label

Create a label named `shadow-ai-blocked` in the FortiDLP console. Copy the label's
ID from its details. You enter that ID in the playbook in the next chapter page.

In the console the label is under **Admin settings > Entity labels**.

![The shadow-ai-blocked label under Admin settings, Entity labels](images/03d-dlp-entity-labels.png?height=450px)

## 3. Create the block group

1. Create a second policy group named `Shadow AI - Block (approved by SOC)`.
2. Add a policy from the same template, named `Block sensitive GenAI prompt
   (SOC-approved)`. Use the same website, account-type and keyword settings as
   the detection policy, and turn on **Block browser request**.
3. Scope the group to the label: set its included labels to
   `shadow-ai-blocked`. The group then applies only to agents that carry the label.
4. Enable the group and publish it.

![The block group scoped to the shadow-ai-blocked label](images/03b-dlp-block-group.png?height=500px)

{{% notice warning %}}
Do not add the label `shadow-ai-blocked` to a broad set of endpoints by hand.
The block group enforces on every endpoint that carries the label, and the
playbook is the only step that should add it.
{{% /notice %}}
