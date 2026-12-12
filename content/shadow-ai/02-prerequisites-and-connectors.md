---
title: Prerequisites and Connectors
linkTitle: Prerequisites and Connectors
weight: 20
description: "Install and configure the FortiNDR Cloud v2 and FortiDLP connectors, with the API tokens each one needs"
---

The playbook uses two connectors: the FortiNDR Cloud v2 connector, which
reads the detections and the AI-service hits, and the FortiDLP connector, which
looks up users, endpoints and incidents and applies the label. Install and
configure both before you import the playbook.

## 1. Install the FortiNDR Cloud v2 connector

The FortiNDR connector is not on the SOAR shelf yet. Get the package from the
connector's [GitHub repository](https://github.com/ftnt-dspille/fortinet-fortindr-cloudv2),
or download the packaged copy below. Version 1.2.9 is the one that includes the
`find_ai_service_hits` operation the Shadow AI playbook calls.

{{< download "/shadow-ai/fortinet-fortindr-cloudv2-1.2.9.tgz" >}}fortinet-fortindr-cloudv2-1.2.9.tgz (about 44 KB){{< /download >}}

To build the same package from a clone of the repository, run this in the folder
that holds the `fortinet-fortindr-cloudv2` connector folder:

```bash
tar --exclude=__pycache__ --exclude=images -czf fortinet-fortindr-cloudv2-1.2.9.tgz fortinet-fortindr-cloudv2
```

1. Import the package through **Content Hub** > **Custom Connectors**. The
   connector then shows in Content Hub with its operations.
2. Open the connector, stay on the **Configurations** tab and click
   **Add New Configuration**. Set the **Configuration Name** to
   `FortiNDR Cloud`. The playbook looks up this exact name.
3. Fill in the fields:

| Field | Value |
| --- | --- |
| Cloud Region | **US Region** or **EU Region**, matching your FortiNDR Cloud tenant |
| API Token | The API key you create in the FortiNDR Cloud console (step 4 below) |
| Account UUID | The UUID of the FortiNDR Cloud account the connector acts on |
| Verify SSL | On, unless your network inspects TLS with a private CA |

4. Create the API key in the FortiNDR Cloud console for the account the
   connector uses, and copy the key and the account UUID. Paste the key into
   the **API Token** field and do not keep it in a shared note.
5. Save, then run the health check. A working configuration reports
   **Available**.

![The FortiNDR Cloud v2 configuration with the cloud region, the account UUID and the API token set](images/02d-fortindr-cloud-config.png?height=600px)

## 2. Install the FortiDLP connector

The FortiDLP connector is in Content Hub.

1. In **Content Hub**, search for `Fortinet FortiDLP`, select version **1.1.0**
   and install it.

![The installed Fortinet FortiDLP connector in Content Hub, version 1.1.0](images/02c-contenthub-fortidlp.png?height=600px)
2. Open the connector, stay on the **Configurations** tab and click
   **Add New Configuration**. Set the **Configuration Name** to
   `FortiDLP default`. The playbook looks up this exact name.
3. Fill in the fields:

| Field | Value |
| --- | --- |
| Server URL | The `https://` address of your FortiDLP console, with no trailing slash, for example `https://fortidlp.example.com` |
| API Access Token | The token you create in the FortiDLP console (step 4 below) |
| Verify SSL | On, unless the tenant uses a certificate your FortiSOAR appliance does not trust |
| Source | **live** |

4. Create the token in the FortiDLP console. Open **Admin settings**, then
   **Operators** > **Access tokens**. Enter a name, pick a role and a duration,
   and click **Create**. The token's role must include the permissions for the
   operations you run. A token with the Global Administrator role covers every
   operation in this chapter.

   ![The FortiDLP Access tokens page with the create form and the existing tokens](images/02f-dlp-access-tokens.png?height=500px)

5. Save, then run the health check. It reads the FortiDLP version with the token,
   and the configuration reports the check as successful.

![The FortiDLP default configuration with the server URL, the access token and the health check status](images/02e-fortidlp-config.png?height=600px)

{{% notice note %}}
The tokens are secrets. The connectors store them as password fields, so the
values are masked on screen and in logs. Create each token once, paste it into
its configuration, and keep the original out of tickets and chat.
{{% /notice %}}
