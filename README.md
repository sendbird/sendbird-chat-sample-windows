# SendBird Windows Sample

![Platform](https://img.shields.io/badge/platform-Windows-blue.svg)
![Language](https://img.shields.io/badge/language-C%2B%2B-red.svg)

## Prerequisites

* Visual Studio 2017

## How to run

Open `SendBird Sample.sln`.

### Use your own application

To run the sample with your Sendbird application, replace the application ID passed to `SBDMain::Init()` in `SendBirdExample/SendBirdExample.cpp`. To get your application ID, sign in to the [Sendbird Dashboard](https://dashboard.sendbird.com), select your application, and go to **Settings > Application > General**.

### Allow the sample to connect
For security, new Sendbird applications turn off logging in without an access token by default. To run this sample with only a user ID, turn it on only in a **test application**.

In the [Sendbird Dashboard](https://dashboard.sendbird.com), select your application, go to **Settings > Application > Security**, and set **Access token permission** to **Read & Write**. Then select **Save**.

Or use the [Sendbird CLI](https://tools.docs.sendbird.com/readme/quickstart) 0.7.0 or later, which requires Node.js 22.23.4+ (22.x) or 24.22.1+ (24.x). In `sendbird setup`, select your **test application** and save it as the default, because the next command changes that application.

```bash
npm install -g @sendbird/cli@latest
sendbird setup
sendbird app auth-policy set --guest-user-policy 0 --yes
```

To turn it off again, run the last command with `--guest-user-policy 2`.

A user who has been issued a token always needs it, so log in with a user ID that has none.

> **Warning**: With this setting, anyone who has your application ID can log in as any user who has no token. Don't use it in production. Select **Deny login**, and authenticate users with a token.
