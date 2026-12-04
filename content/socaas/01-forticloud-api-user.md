---
title: Create the FortiCloud API User
linkTitle: FortiCloud API User
weight: 10
description: Create the permission profile and API user the connector authenticates as
---

The connector signs in to FortiCloud's OAuth endpoint as an API user, not as
your web login. Create the user in the IAM area of the FortiCloud portal
(`support.fortinet.com`, sign in, then **Services > IAM**).

First the permission profile, which defines what the API user may touch:

1. Go to **Permission Profiles** and click **Add New**. Give the profile a
   name and a description, and leave the type on **Local** so the profile is
   scoped to this account:

   ![New permission profile with its basic info filled in](images/forticloud-profile-details.png)

2. Click **Add Portal**, tick **SOCaaS** in the picker (it sits at the bottom
   of the alphabetical list), and click **Add**:

   ![The portal picker with the SOCaaS entry at the bottom of the list](images/forticloud-profile-picker.png)

3. Back on the form, the SOCaaS card lists the portal's resources. Set each
   of them (Alerts, Assets, Audit Logs, Dashboards, Forensic Analysis, MFAZ,
   Onboarding, Reports, Service Requests, Settings) to read-write, then click
   **Submit**:

   ![The SOCaaS card with its resources granted](images/forticloud-profile-grant.png)

4. The profile now shows up in the Permission Profiles list:

   ![The saved profile in the Permission Profiles list](images/forticloud-profile-saved.png)

Then the API user itself:

5. Go to **Users** and click **Add API User**. Fill in an email address and a
   description, leave the permission scope on **My Assets**, and pick the
   profile you just created:

   ![The Add API User form with the SOCaaS profile selected](images/forticloud-api-user-form.png)

6. Save the user and open it. The user's page shows the assigned profile and
   the **Download Credentials** button:

   ![The API user's page with the Download Credentials button](images/forticloud-api-user-added.png)

7. Click **Download Credentials**. The security check asks for a password
   that protects the credentials ZIP:

   ![The security check for the credentials ZIP password](images/forticloud-security-check.png)

8. Unzip the file. It carries the three values the connector configuration
   needs: `apiId`, `password`, and `clientId` (`socaas`):

   ![The unzipped API credential file](images/forticloud-credentials.png)

{{% notice warning %}}
Downloading the credentials again resets the API user's password every time,
so store the ZIP somewhere safe. If you lose it, download a fresh one and
update the connector configuration's password field with the new value.
{{% /notice %}}
