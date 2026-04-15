---
title: "Notification (Android/iOS)"
description: "Push notification driver for sending alerts to mobile devices via the Weble app."
path: iot/drivers/notification
---

The Notification driver sends **push notifications** to Android and iOS mobile devices via the Weble mobile application. It works similarly to the [SMTP](/en/iot/drivers/smtp) driver — writing a value to a notification address triggers a push notification to the specified user.

This is useful for:

- **Real-time alerts** — send instant push notifications when alarm conditions are triggered.
- **Mobile monitoring** — notify maintenance staff of equipment failures or threshold violations directly on their phone.

&nbsp;

# 1. Getting started

Create a new gateway and select the **Notification Android/IOS** driver. Configure:

- **AppId**: the application identifier for push notifications.
- **DefaultSubject**: the default notification title/subject.

Insert addresses with the target user's identifier. Writing a value to the address sends a push notification with the value as the message body.

&nbsp;

# 2. Gateway parameters

| Label | JSON&nbsp;Key | Description |
|---|---|---|
| Name | name | A descriptive name. |
| Cluster&nbsp;ID | cluster | Cluster identifier. |
| Description | description | Optional description. |
| AppId | appId | The push notification application identifier. |
| DefaultSubject | defaultSubject | Default notification title/subject. |

&nbsp;

# 3. Addresses

Addresses represent notification recipients (users). Writing a value to an address sends a push notification with the value as the message content. Address format is similar to the SMTP driver — recipient identifier with optional subject.

| Label | JSON&nbsp;Key | Description |
|---|---|---|
| Name | name | The recipient user identifier. |
| Description | description | Optional description. |
| Log | log | Logging mode. |

