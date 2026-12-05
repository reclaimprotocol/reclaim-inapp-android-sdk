# Reclaim Compose Example - Android

An example Android app, built with Jetpack Compose, that starts a Reclaim
verification from a Builder session URL.

## Prerequisites

- A verification session created for the in-app SDK. Create it from your
  backend, or with `curl`, using your organization secret from
  [Reclaim Builder](https://build.reclaimprotocol.org). See
  [Create the session on your backend](../README.md#1-create-the-session-on-your-backend).

## Run the example

1. Build the project and run it on a device or emulator.
2. Paste the session's `verificationUrl` and tap **Start Verification**.

The app needs no App ID or App Secret. Your backend receives the verified
result through its callback subscription.
