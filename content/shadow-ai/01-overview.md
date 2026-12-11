---
title: Overview
linkTitle: Overview
weight: 10
description: "The Shadow AI flow from a FortiNDR detection to an endpoint block and unblock"
---

Three products each see part of the same event. FortiNDR sees a device reach a
generative AI service. FortiDLP sees what the user sent to that service. The
analyst decides what to do about it. FortiSOAR connects them into one case and
carries out the decision on one endpoint.

## The flow

1. **FortiNDR detects AI-service traffic.** FortiNDR Cloud raises a detection
   when a device talks to a generative AI service. The FortiNDR connector
   ingests each detection as a FortiSOAR alert that carries the device IP.
2. **FortiSOAR correlates.** The playbook asks FortiNDR which AI services the
   device reached, resolves the device to its FortiDLP user and endpoint, and
   looks for FortiDLP incidents for that user. A FortiDLP incident means
   sensitive content matched a policy when it was sent to a generative AI web
   app.
3. **The analyst approves.** The alert gets a comment with the NDR and DLP
   evidence. The playbook then stops at an approval prompt, and the analyst
   chooses **Approve block** or **Reject (allowed use)**.
4. **FortiDLP blocks that endpoint.** On approval, the playbook adds the label
   `shadow-ai-blocked` to the endpoint. A FortiDLP block group scoped to that
   label blocks the browser request to the generative AI app. Other endpoints
   do not carry the label and are not affected.
5. **The analyst unblocks.** When the case closes, the analyst removes the label
   from the endpoint, then selects **Reverted** on the playbook's last step.

The playbook adds a comment to the alert about the block. It does not message
the user. The analyst follows up with the user and points them to approved AI
tools.

![FortiNDR detections ingested as FortiSOAR alerts](images/01-fortindr-alerts.png?height=600px)

## What FortiSOAR adds

FortiNDR and FortiDLP each see half of the story. Without FortiSOAR, an analyst
reads two consoles, matches an IP address to a laptop by hand, decides, and then
edits a FortiDLP policy group. A policy group change applies to everyone in it.
FortiSOAR turns that into one case and one approval:

| Without FortiSOAR | With FortiSOAR |
| --- | --- |
| FortiNDR flags traffic to an AI service from an IP address. Nobody knows whose laptop it is. | The alert starts the playbook, which resolves the IP address to the FortiDLP user and agent. |
| Someone searches the FortiDLP console separately to see whether sensitive content was sent. | The playbook pulls the matching FortiDLP incidents into the same case, so network and data evidence sit together. |
| Blocking means editing a FortiDLP policy group, which applies to everyone in it. | One approval labels only that endpoint. The block group applies to labeled agents only. |
| No record of who decided what, and why. | The approval prompt records the analyst's decision, and the run log keeps each step. |
| Unblocking is forgotten or done by hand. | The last step names the action to take, and the analyst selects **Reverted** when it is done. |
| Allowed use still gets escalated. | The analyst can choose **Reject (allowed use)**. The case closes and nothing changes on the endpoint. |

In short: two products' detections become one correlated case, the response
targets one endpoint, a person approves it, it can be undone, and every step is
recorded.
