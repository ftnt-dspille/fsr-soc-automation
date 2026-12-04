---
title: Troubleshooting
linkTitle: Troubleshooting
weight: 50
description: Symptoms, causes and fixes for the SOCaaS connector
---

| Symptom | Cause and fix |
| --- | --- |
| Health check fails | Wrong API ID, password or client id, or the API user's permission profile does not include SOCaaS. Re-check the credentials ZIP values. |
| `401` on every operation | The cached OAuth token expired and the refresh failed (for example after a password change). Re-save the configuration with the current password. |
| `RecordNotFound (no record for the given UUID)` | The UUID is not a SOCaaS alert UUID. Run the use-case playbooks on alerts that the SOCaaS ingestion created (their `sourceId` is the SOCaaS UUID), not on manually created alerts. |
| A rate-limit error naming 100 GET/min, 5 POST/min | Too many calls from one source IP. Slow the ingestion schedule (15 minutes or slower) and avoid loops over the write operations. |
| Ingestion pulls nothing new | The window is creation-date based and create-only: alerts older than the backfill window never re-enter it, and SOCaaS-side status changes do not trigger a pull. Check that the schedule is enabled and use the use-case playbooks to pull current state on demand. |
| An empty comment list | SOCaaS returns an empty list when the alert has no comments yet; that is success, not an error. |
| SSL verification errors | If a corporate proxy terminates TLS with a private CA, import the CA into the appliance trust store or turn Verify SSL off for that configuration. |
