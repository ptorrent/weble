---
title: "Two Factor Authentication (2FA)"
description: "Two-factor authentication setup for Weble Cloud accounts"
path: cloud/user/two-factor-authentication
---

# OTP

OTP stands for One-Time Password. It's a form of authentication where a unique password is generated for each login attempt or transaction. This password is typically valid for only one use or for a short period of time, enhancing security compared to traditional static passwords. OTP can be generated through various methods such as SMS, email, hardware tokens, or mobile apps. The user receives the OTP and enters it along with their regular credentials to authenticate themselves. Since the password is unique and changes frequently, it significantly reduces the risk of unauthorized access even if the regular password is compromised.

## How to enable OTP Authentication

### Go to your profile settings on Security tabs
![cloud-authentication-otp.png](/cloud/cloud-authentication-otp.png?1)
### Select OTP as two factor authentication
![cloud-authentication-otp-select.png](/cloud/cloud-authentication-otp-select.png?1)
### Generate your secret
![cloud-authentication-otp-generate.png](/cloud/cloud-authentication-otp-generate.png?1)

Scan the qrcode with your OTP application

![cloud-authentication-otp-qrcode.png](/cloud/cloud-authentication-otp-qrcode.png?1)

Press confirm

> If you already have an OTP secret, an email confirmation will be required to validate the change. ![cloud-authentication-otp-qrcode-again.png](/cloud/cloud-authentication-otp-qrcode-again.png?1)
{.is-info}

### Confirm your changes
![cloud-authentication-otp-confirm.png](/cloud/cloud-authentication-otp-confirm.png?1)


# SMS

> To make this feature work, your company must have a valid SMS account.
{.is-warning}

# EMAIL

> To make this feature work, your company needs to have configured a valid SMTP server.
{.is-warning}


