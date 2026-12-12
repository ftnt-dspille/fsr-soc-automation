---
title: Run It
linkTitle: Run It
weight: 50
description: "Run the Shadow AI playbook from a FortiNDR alert: the approval prompt, the endpoint block and the unblock step"
---

A run starts when an alert is created. Once the playbook is active, each new
FortiNDR alert that carries a device IP goes through the steps below.

## 1. Trigger the run from a FortiNDR alert

1. Go to **Automation** > **Playbooks**, open `FortiNDR Cloud > Shadow AI: NDR +
   DLP` and set it active.
2. Create or ingest a FortiNDR alert with the device IP and the host name set
   (chapter page 4, step 5).

![An ingested FortiNDR alert with its source IP and host name](images/02a-ndr-alert-record.png?height=600px)

The run then takes one of three paths:

* **No AI-service hit for the device.** The playbook adds the comment
  `Shadow AI check: no AI-service detection` and stops.
* **AI-service hits, but no FortiDLP incident for the user.** The playbook adds a
  comment that records the AI use and stops. Nothing is blocked.
* **AI-service hits and a FortiDLP incident.** The playbook adds the evidence
  comment and stops at the approval prompt.

The FortiDLP incident is the one the GenAI policy raises. In the FortiDLP console,
**Incidents** lists it with the policy that created it and the device's labels.
The list hides resolved incidents by default; turn off **Hide resolved incidents**
under the filter icon to see older ones.

![A FortiDLP incident for sensitive content sent to ChatGPT, raised by the GenAI web app policy](images/05e-dlp-incident.png?height=450px)

## 2. Approve or reject the block

At the approval prompt, read the question **Block this AI app for the user?** and
the description above it. Then choose one option:

* **Approve block** adds the `shadow-ai-blocked` label to the endpoint, and the
  playbook adds a comment that records the block. Continue with step 3.
* **Reject (allowed use)** closes the run and adds a comment that records the
  decision. Nothing changes on the endpoint.

![The approval prompt, with the Approve block and Reject (allowed use) options](images/05d-approval-prompt.png?height=400px)

![The finished run: the rejected approval takes the allowed-use path to Done](images/05c-run-view.png?height=600px)

## 3. See the block on the endpoint

The FortiDLP agent on the endpoint picks up the label on its next policy refresh,
and the block group then applies. A generative AI prompt that contains the
keyword is refused on that endpoint. The browser shows **Unable to connect** for
that app.

![A prompt on the blocked endpoint, refused by the generative AI app](images/05a-win11-blocked.png?height=500px)

## 4. Unblock when the case closes

1. In the FortiDLP console, remove the `shadow-ai-blocked` label from the endpoint.
2. Go back to the playbook run and select **Reverted** on the step
   **Unblock later: remove the label**.

The agent picks up the change on its next refresh, and the same prompt is
answered again.

![The same prompt answered after the label is removed](images/05b-win11-unblocked.png?height=500px)

{{% notice note %}}
The label-based block has no automatic revert. The unblock is the manual step
above, so the run stays open until the analyst selects **Reverted**.
{{% /notice %}}
