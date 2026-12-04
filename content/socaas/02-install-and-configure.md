---
title: Install and Configure the Connector
linkTitle: Install and Configure
weight: 20
description: Install the connector package and verify the connection with the health check
---

## Install the connector

Get the connector package (`fortinet-socaas-<version>.tgz`) from the
[connector's GitHub repository](https://github.com/ftnt-dspille/connector-fortinet-socaas)
— either download a published package or build it from a clone with
`make pack`. It is also listed on the
[SOAR shelf](https://soarshelf.pages.dev/items/fortinet-fortiguard-socaas),
which serves a ready-to-import copy.

Import it through **Content Hub > Custom Connectors**, or install it with the
`fortisoar` CLI. After the install, the connector shows up in Content Hub with
its 13 operations and a sample collection that carries the data-ingestion
playbooks:

![Fortinet FortiGuard SOCaaS in Content Hub](images/connector-card.png)

## Configure the connection

Open the connector in Content Hub, stay on the **Configurations** tab and click
**Add New Configuration**. Fill in:

| Field | Value |
| --- | --- |
| Configuration Name | Anything you like, for example `SOCaaS` |
| API Server URL | `https://socaas.mss.fortinet.com` (the default) |
| API User | The API ID from the FortiCloud credentials ZIP |
| Password | The API user's password. The field is write-only: leaving it unchanged on a later edit keeps the stored value |
| Client ID | The FortiCloud service id sent as the OAuth `client_id`. Leave the default `socaas` |
| Verify SSL | On, unless your proxy terminates TLS with a private CA |

Save, then click the health check button. A working configuration reports
**HEALTH CHECK: AVAILABLE**, which means the OAuth token exchange against
FortiCloud and a first SOCaaS call both succeeded:

![Configuration with the health check badge](images/connector-configuration.png)

{{% notice note %}}
The connector caches the OAuth bearer token in the configuration and refreshes
it with the refresh token, so no scheduled job is needed to keep the session
alive.
{{% /notice %}}
