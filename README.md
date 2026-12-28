# Stratus Winder updates

Signed wireless firmware releases for the Stratus pickup winder (ESP32-S3 N16R8).

## Connect the winder

1. Save the workshop Wi-Fi details in the winder portal under **Setup → Wi-Fi**.
2. In **Updates**, set the repository to `halfbuilthq/stratus-winder-updates`.
3. Select **Check for update**. Stop and disarm the machine before installing.
4. The winder verifies the update, restarts and returns disarmed.

Updates are installed only when explicitly requested. Saved programs and machine
settings are retained. The 0.2.6 to 0.2.7 wireless installation was verified on
the controller with USB disconnected and the portal left open throughout
download, validation and restart. It returned healthy and disarmed with the
selected program and speed limit retained. The updater fixes GitHub redirect
request sizes and prevents status polling from scanning the inactive image
during final OTA validation. Winding behaviour remains unchanged from 0.2.2.

Each release contains `stratus-winder.bin` and `stratus-winder-manifest.json`.
The firmware verifies the manifest signature, board, version, image length and
SHA256 before selecting the new image. Only a newer stable version is offered.

Firmware source is kept in a separate private repository. The private signing
key remains on the owner's Mac. This public repository contains update files
and instructions, with no device Wi-Fi settings or private credentials.
