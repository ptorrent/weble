---
title: "Company"
description: "Company management — administer organization-wide settings on the Weble Cloud"
path: cloud/servers/company
---

# Company settings

The Company settings page allows administrators to configure organization-wide parameters for the Weble Cloud platform. These settings affect all users and hosts within the company.

## General

| Parameter | Description |
|---|---|
| name | Company display name. |
| address | Company address. |
| domain | Company domain name. |
| webPage | Company website URL. |
| supportEmail | Support contact email address. |
| supportPhone | Support phone number. |
| copyrightText | Copyright text displayed in the platform footer. |

## Branding

| Parameter | Description |
|---|---|
| imageLogoFile | Company logo (light background). |
| imageLogoDarkFile | Company logo (dark background). |
| imageFontFile | Custom font file. |
| faviconFile | Browser favicon. |

## Communication

| Parameter | Description |
|---|---|
| smtpConfiguration | SMTP server settings for sending emails (notifications, 2FA codes, alerts). |
| apiSmsAuthTokenSecret | API authentication token for SMS services. |
| smsDefaultCLIP | Default Caller Line Identification (sender name) for SMS messages. |

## Two-Factor Authentication defaults

| Parameter | Description |
|---|---|
| twoFactorAuthenticationDefaultEmail | Default email address for 2FA email codes. |
| twoFactorAuthenticationDefaultSMS | Default phone number for 2FA SMS codes. |
| twoFactorAuthenticationDefaultEmailSubject | Email subject line for 2FA codes. |
| twoFactorAuthenticationDefaultSMSSubject | SMS subject/CLIP for 2FA codes. |

## Access & security

| Parameter | Description |
|---|---|
| administrators | List of platform administrators. |
| roles | Available user roles. |
| locales | Supported languages for the platform interface. |
| allowHostCreation | Allow users to register new hosts. |
| extendAuthenticateMethod | Extended authentication methods. |
| logoutRedirectUrl | URL to redirect to after logout. |

## Downloads & links

| Parameter | Description |
|---|---|
| wcDownloadLink | Download link for the Weble Connect application. |
| wcHelpLink | Help/documentation link for Weble Connect. |
| iotDownloadLink | Download link for IoT gateway software. |

## Network

| Parameter | Description |
|---|---|
| defaultTincSubnetLength | Default subnet mask length for new VPN hosts. |
| defaultHostGroup | Default group for newly registered hosts. |

## Maintenance

| Parameter | Description |
|---|---|
| maintenanceEnable | Enable maintenance mode (restricts access). |
| maintenanceDateRange | Scheduled maintenance time window. |
| maintenanceMessage | Message displayed to users during maintenance. |
| maintenanceMessageEmail | Email notification sent before maintenance. |
| maintenanceMessageNotification | Push notification sent before maintenance. |

