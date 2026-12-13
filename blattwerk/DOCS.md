# Blattwerk

Plant care for a household: plants and locations, watering and care plans, tasks, photos, inventory and shopping list.

## First start

1. Start the app and choose **Open Web UI** (or open `http://homeassistant.local:8780`).
2. The setup dialog creates the first account, which becomes the administrator.

## Options

| Option | Default | Meaning |
|---|---|---|
| `cookie_secure` | off | Send the sign-in cookie only over HTTPS. Turn on only when you reach Blattwerk through HTTPS, otherwise sign-in fails. |
| `trust_proxy` | off | Trust `X-Forwarded-*` headers. Turn on only behind a reverse proxy. |

The port (8780) can be changed under **Network**.

## Data and backups

Everything lives in the app's own data folder (database, photos, key file) and is part of Home Assistant backups. The app is stopped briefly while a backup runs.

## Limits

- Blattwerk opens in its own browser tab. It is not embedded in the Home Assistant sidebar.
- It has its own accounts; Home Assistant users are not used.
