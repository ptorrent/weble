---
title: "Groups"
description: "VPN host groups for shared access policies"
path: cloud/vpn/groups
---

# Two factor authentication directive
You can force users to set up two-factor authentication.

## How 2FA directive works

![group-2fa-directive.png](../../assets/cloud/group-2fa-directive.png)

## How to configure 2FA directive

- Right click on a group and press "Edit group"
- Go on `Security` tab. If the `Security` menu is not visible, this means that you do not have the right to modify the security settings for this group.
![group-2fa-security-tab.png](../../assets/cloud/group-2fa-security-tab.png)

> You cannot change the 2fa directive for your root groups.
{.is-warning}

> If you are in several groups. The most restrictive directive will be applied to your profile.
{.is-warning}
## 
|Value|Description|Remark|
|----|----|----|
|Inherit| Inherit from parents groups||
|At least one| The user will have | EMAIL |
|EMAIL| The user will receive an EMAIL to authenticate his self||
|SMS| The user will receive a SMS to authenticate his self| If the user don't have a valid phone number, EMAIL will be selected by default.|
|OTP| The user will have to use OTP| If the user has not configured his OTP, he will have a procedure to follow the next time he logs on.|
