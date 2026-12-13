# Blattwerk – Home Assistant app

Blattwerk is self-hosted plant care for a household: plants and locations, watering and care plans, tasks,
photos, inventory and a shopping list. This repository offers it as an app (formerly "add-on") for
Home Assistant OS and Home Assistant Supervised.

## Install

1. In Home Assistant open **Settings → Apps → App store**.
2. Open the menu (⋮) → **Repositories** and add `https://github.com/Z30-Z30/blattwerk-ha-app`.
3. Install **Blattwerk**, start it and choose **Open Web UI**.

The setup dialog creates the first account. Details and options: [blattwerk/DOCS.md](blattwerk/DOCS.md).

## Good to know

- Runs on amd64 and aarch64 (for example Raspberry Pi 4/5 with a 64-bit system).
- Opens in its own browser tab on port 8780; it is not embedded in the Home Assistant sidebar.
- All data stays on your device and is part of Home Assistant backups.
