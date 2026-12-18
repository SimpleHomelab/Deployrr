---
title: Install and manage apps from the Apps menu
description: Install apps, read their status, start, stop, restart, view logs, remove or reinstall them, and refresh the app list from the Deployrr Apps menu.
type: guide
tags:
  - docker
  - logs
  - compose
applies_to: v6.0.43+
related:
  - using-deployrr/reinstall-app
  - using-deployrr/stack-manager
  - docker/container-keeps-restarting
  - getting-started/licenses
  - getting-started/requirements-not-met
further_reading:
  - title: "UDMS part 13: Container logs with Docker commands"
    url: https://www.simplehomelab.com/udms-13-docker-and-docker-compose-commands/#Container_Logs
videos:
  - id: OnoKy73b-w4
    start: 780
    title: "Deployrr 5 intro: the Apps menu shows running, exposure and login"
    note: "Shows Deployrr v5. Menus and steps differ in v6."
  - id: rdqbAr0TFnQ
    start: 1728
    title: "Deployrr 5 walkthrough: install an app from the Apps menu"
    note: "Shows Deployrr v5. Menus and steps differ in v6."
  - id: rdqbAr0TFnQ
    start: 1954
    title: "Deployrr 5 walkthrough: Stack Manager Safe and Full delete"
    note: "Shows Deployrr v5. Menus and steps differ in v6."
last_reviewed: 2026-12-18
status: current
old_paths: ["/apps/manage-apps"]
sources: []
sidebar:
  order: 1
---

The **Apps** menu is where you install apps and look after the ones you have. This guide covers **Browse Apps**, **Manage Apps** and **Refresh Cache**, and tells you when to use Stack Manager or an alias instead.

## Overview

Go to **Apps** in the main menu. The **Apps Menu** has three entries you use for apps:

| Entry | What it does |
| --- | --- |
| **Browse Apps** | Lists the official apps and installs the one you pick. The line reads "Browse and install from N official apps". |
| **Manage Apps** | Lists the apps you installed and lets you start, stop, restart, read logs, remove or reinstall one. The line reads "Manage installed apps (N running, M stopped)". |
| **Refresh Cache** | "Sync manifests and rebuild registry". Reloads the list of apps. |

Core apps such as Traefik are in neither list. They have their own menus.

You need a Basic, Plus or Pro license to install or reinstall an app. Without one you see "License Required" and "Official apps require a paid license." Start, Stop, Restart, Logs and Remove in **Manage Apps** have no license or requirements check. See [Licenses](/getting-started/licenses/).

The **Apps Menu** also lists **ShellInABox** under SYSTEM APPS. It is not a Docker app, so **Manage Apps** doesn't show it. See [Parts that don't run in Docker](#parts-that-dont-run-in-docker).

## Install an app with Browse Apps

1. Go to **Apps** > **Browse Apps**. The title shows how many apps you can pick, in the form "Browse Apps (N apps)".
2. Find the app in the list. It is sorted by name. Each line has the app name and a short description.
3. Select the app and choose **Install**.
4. At "Do you want to install this app?", choose **Yes**.
5. Answer the questions that follow. See [The install questions](#the-install-questions).
6. Look for "APP installation complete!". If it fails, you see "APP installation failed". Read the messages above it.

To see an install from start to finish, watch [Deployrr 5 walkthrough: install an app at 28:48](https://youtu.be/rdqbAr0TFnQ?t=1728) (shows Deployrr v5; menus and steps differ in v6).

After the list loads, a marker after the description tells you the state of each app:

| Marker | Meaning |
| --- | --- |
| **[Running]** (green) | The app is installed and running. |
| **[Installed]** (yellow) | The app is installed but not running. |
| No marker | The app is not installed. |

If the list is empty, you see "No apps found in registry." and "Please check that the apps registry is properly configured." Try **Refresh Cache** (see below).

### The install questions

Which questions you see depends on the app. You may see some or all of these:

- **Already Installed.** This shows when you pick an app that is already installed or running. It says "plex is already running." or "plex is already installed." The name is the app's short name in lowercase. It lists what a reinstall does: stop the existing container, recreate it with the latest image and keep data volumes. Choose **Yes** to go on or **No** to cancel. **Yes** also removes the app's entry from the [Deployrr Dashboard](/using-deployrr/dashboard/). It is added again at the end of the install. See [Reinstall an app and keep its data](/using-deployrr/reinstall-app/).
- **Port Configuration.** "Enter the port for APP". Deployrr suggests the first free port. If you type a port that is not a number in the allowed range, you see "Invalid Port" and Deployrr uses the suggestion. If your port is taken, you see "Port In Use" and Deployrr uses the suggestion. For a clash you can't fix, see [Port is already in use](/docker/port-already-in-use/).
- **Password Configuration.** Deployrr suggests a password. Keep it or type your own. Leave the box empty to use the suggestion.
- **GPU Selection.** For apps that can use a GPU. Pick a GPU, or choose the CPU. If you cancel, the app uses the CPU. See [GPU hardware transcoding](/apps/gpu-transcoding/).
- **Traefik Subdomain.** "Enter a subdomain for APP". It shows when Traefik is running and the app supports it. Use lowercase letters and no spaces. If you cancel or leave it empty, Deployrr uses the default.
- **Pick an Authentication Method.** The login for the app. **Skip** leaves the app with no Traefik login. See [Choose a login method for your apps](/reverse-proxy/choose-login-method/).
- **Pick an Exposure Method.** **Both**, **Internal** or **External**. You see it only in Advanced mode. **Default (Internal)** keeps the app on your LAN. In Simple mode there is no prompt, and the app is exposed on both. See [Simple vs Advanced Traefik mode](/reverse-proxy/simple-vs-advanced-mode/).

### Change an answer later

You don't have to reinstall an app to change most answers. This table shows where each answer is saved and the page with the steps.

| Question | Where your answer is saved | To change it later |
| --- | --- | --- |
| **Port Configuration** | A port setting in your `.env` file, such as `SONARR_PORT`. You open the app at `http://YOUR_SERVER_IP:PORT`. | Edit the setting and recreate the app. See [Change the port of an installed app](/docker/port-already-in-use/#fix-b-change-the-port-of-an-installed-app). If the app is behind Traefik, also change the port in its rules file. |
| **Password Configuration** | A password setting in your `.env` file. | See [Edit .env and secrets](/using-deployrr/edit-env-and-secrets/). Some apps use this password only to create the first login. After that, change it inside the app. |
| **GPU Selection** | GPU lines in the app's compose file. | Install the app again over the existing one and pick another GPU or the CPU. This replaces your edits to its compose file. See [If the app is already installed](/apps/gpu-transcoding/#3-if-the-app-is-already-installed). |
| **Traefik Subdomain** | The app's Traefik rules file. A few apps use Docker labels instead. | Edit the file. See [Change the subdomain of an app you already installed](/reverse-proxy/change-app-subdomain/). |
| **Pick an Authentication Method** | The same rules file or labels. | Use **Security** > **Manage Auth** (Pro license), or edit the file. See [Change the login method](/reverse-proxy/change-app-subdomain/#change-the-login-method). |
| **Pick an Exposure Method** | The same rules file or labels. | Use **Proxy** > **Traefik** > **Manage Exposure** (Advanced mode, Plus or Pro license). See [Change the exposure](/reverse-proxy/change-app-subdomain/#change-the-exposure). |

A reinstall asks every question again, but it doesn't always reuse your old answers:

- The app gets a new port. The port box treats the app's current port as taken, so it suggests the next free one. If you type the current port, you see **Port In Use** and Deployrr uses the suggestion. After the reinstall, open the app at the new port. If the app is behind Traefik, put the new port in its rules file, as in [Change the port of an installed app](/docker/port-already-in-use/#fix-b-change-the-port-of-an-installed-app). To keep the old port instead, change it back in `.env` and recreate the app.
- The password box suggests a new password. Choosing **OK** with the suggestion, or leaving the box empty, saves the new one. Type your old password to keep it.
- Passwords and keys that Deployrr made for the app without asking, such as a database password, are kept. You see "Keeping existing secret: NAME" for each one. To get a new one on purpose, delete that file in the `secrets` folder of your Docker folder before you reinstall.
- An existing Traefik rules file stays as it is, so new subdomain, login and exposure answers don't reach Traefik. See [Change login or exposure](/using-deployrr/reinstall-app/#change-login-or-exposure).

:::note
If you see **License Required**, see [Licenses](/getting-started/licenses/). If you see a **Requirements Not Met** box, finish the items it lists first. See [Requirements Not Met](/getting-started/requirements-not-met/).
:::

## See your installed apps with Manage Apps

1. Go to **Apps** > **Manage Apps**.
2. Read the list. The title shows the count, for example "Manage Apps (3 installed)".

If you have no apps, you see "No apps installed." Use **Browse Apps** to install one.

Each line shows the app name and a marker in brackets:

| Marker | Meaning |
| --- | --- |
| **[Installed]** (yellow) | The app is stopped. |
| **[Running]** (green) | The app is running, and Deployrr found no Traefik details for it. |
| **[Running; EXPOSURE; LOGIN]** | The app is running. After the first semicolon you see where it is reachable, then its login. For example, **[Running; Int; Authelia]**. Either part can be missing. |

For a running app that has a Traefik rules file, the marker can show:

- Exposure: **Ext** (external only), **Int** (internal only) or **Int & Ext** (both).
- Login: **Authelia**, **Authentik**, **Google OAuth**, **TinyAuth**, **Basic Auth** or **No Auth**.

The text above the list gives a colour legend: green is running or secure, yellow is stopped or basic, and red is no auth. Login names are green for the strong methods, yellow for **Basic Auth** and red for **No Auth**.

For the same idea in an earlier version, watch [Deployrr 5 intro: the Apps menu at 13:00](https://youtu.be/OnoKy73b-w4?t=780) (shows Deployrr v5; menus and steps differ in v6).

:::note
A container that keeps crashing and restarting can still show as **Running**. If an app shows **Running** but doesn't work, see [A container keeps restarting, is unhealthy or has exited](/docker/container-keeps-restarting/).
:::

## Manage one app

1. In **Manage Apps**, select the app and choose **Manage**.
2. In the **Manage: APP** box, check the status line. It says Running or Stopped.
3. Pick an action.

The actions you see depend on the status:

| App status | Actions |
| --- | --- |
| Running | **Logs**, **Restart**, **Stop**, **Remove** |
| Stopped | **Start**, **Logs**, **Remove**, **Reinstall** |

### Start, Stop and Restart

Each one shows a title such as "Starting APP", then one step, then Docker's own output, then a result:

| Action | Success message | Failure message |
| --- | --- | --- |
| **Start** | "APP started successfully" | "Failed to start APP" |
| **Stop** | "APP stopped successfully" | "Failed to stop APP" |
| **Restart** | "APP restarted successfully" | "Failed to restart APP" |

On failure, read Docker's error message just above the result line. It often names the cause, such as a port that is already taken. If it doesn't help, check the app's logs with **Logs**. Or run this in a terminal. Replace `NAME` with the app's container name, which is the app's short name such as `plex`:

```bash
sudo docker logs NAME
```

With the Deployrr bash aliases: `dlogs NAME`. See [Bash aliases](/using-deployrr/bash-aliases/).

To understand how container logs work, read [UDMS part 13: Container logs with Docker commands](https://www.simplehomelab.com/udms-13-docker-and-docker-compose-commands/#Container_Logs) (manual setup, background only).

### Logs

**Logs** shows "Logs: APP" and "Showing last 50 lines (Ctrl+C to exit)". It then keeps following new lines. Press Ctrl+C once to stop following the log and go back to the menu. Deployrr keeps running. Pressing Ctrl+C twice closes Deployrr.

### Remove

**Remove** takes the app out of your setup. It asks two questions, then prints each step as it goes.

1. Choose **Remove**.
2. In the **Remove APP** box, read "This will remove the APP container". It asks "Remove app data as well?":
   - **No** keeps the app's data in the `appdata` folder, its passwords and secrets (the files in `secrets` and the app's values in `.env`), so a reinstall can open the kept data again.
   - **Yes** removes the container and all of the app's data, its secret files and its `.env` values. That includes the copy of a password that Deployrr keeps in `.env` for some apps, such as `sshwifty_password`. If the app was built on your server, it also deletes that built image.
3. In the **Confirm Removal** box, check "Remove Data: Yes" or "Remove Data: No". Choose **Yes** to proceed with the removal, or **No** to cancel.
4. If the app has linked containers, such as a database, the **Multicontainer App Removal** box asks how to go on. Pick **Remove APP only**, **Remove APP + all dependencies** or **Cancel removal**. **Cancel removal** leaves the app running as it was. Nothing has been stopped or removed at this point.
5. Wait for the steps to finish. Look for "APP removed successfully".

The steps stop the container and remove it. They also remove the app's compose configuration, its Traefik configuration, its [Deployrr Dashboard](/using-deployrr/dashboard/) entry and its saved settings. Its `.env` values and secrets go only if you answered **Yes** to removing app data. The last step, "Cleaning up...", removes the `appdata` folder only on **Yes** too.

**Remove** has no backup prompt and doesn't remove the app's Docker volumes. Stack Manager **Delete** > **Full** removes the app's own volumes and lists each one.

If you ever see "Cannot remove dependency directly", Deployrr names the app to remove instead. Nothing was removed. Remove that app.

### Reinstall

**Reinstall** shows only when the app is stopped. It prints "Reinstalling APP", runs the install questions again and ends with "APP reinstalled successfully", or "APP reinstallation failed". It skips the **Already Installed** box. Some apps show a question box before the install, for example ZeroTier's **ZeroTier Host Networking** or Cloudflare Tunnel's **Cloudflare Tunnel Token Required**. If you choose **No** there, you see "Reinstall cancelled. Nothing was changed."

:::caution
Reinstall replaces the app's compose file with the default one. Any edits you made to it by hand are lost.
:::

See [Reinstall an app and keep its data](/using-deployrr/reinstall-app/) for what it keeps and resets.

## Refresh the app list

**Refresh Cache** reloads the list of apps that **Browse Apps** and **Manage Apps** show. Use it when:

- An app you expect is missing from **Browse Apps**.
- You see "No apps found in registry."
- You see "App Not Found" with the advice to try refreshing the apps cache.

1. Go to **Apps** > **Refresh Cache**.
2. In the **Build App Cache** box, read "This will sync all app manifests and rebuild the cache". Choose **Yes**.
3. Watch the sync steps, ending with "Building app registry...".
4. Look for "Registry built (N apps)" and "Cache marker created".

If you see "Cache build incomplete", the sync of the apps you can install failed. The sync downloads app files, so check that your server is online, then run it again. Other "sync failed" lines are warnings and don't stop the build.

The only requirement is the Disclaimers step. If you see a **Requirements Not Met** box, see [Requirements Not Met](/getting-started/requirements-not-met/).

### The cache expires after 7 days

When the cache expires, **Prerequisites** shows **Build Cache** as EXPIRED. Installs then show "Prerequisites - All steps must be completed" until you refresh it. **Prerequisites** > **Build Cache** does the same thing as **Apps** > **Refresh Cache**. Run either one. See [Prerequisites](/getting-started/prerequisites/).

## Which tool to use

| You want to | Use |
| --- | --- |
| Install an app | **Apps** > **Browse Apps** |
| Start, stop or restart one app and see if it worked | **Apps** > **Manage Apps** > the app |
| Read the last 50 log lines and follow new ones | **Apps** > **Manage Apps** > the app > **Logs**, or `dlogs NAME` |
| Start or stop one app by number, or all at once | **Tools** > **Stack Manager** > **Start Container** (lists apps that are not running) or **Stop Container** (lists apps that are running or keep restarting) |
| Apply a change after you edit an app's compose file | **Tools** > **Stack Manager** > **Recreate**, or `dcrec APP`. See [Restart, Recreate or Reinstall](/using-deployrr/restart-recreate-reinstall/) |
| Restart one app from the terminal | `dcrestart APP` |
| Remove an app and its container but keep its data | **Manage Apps** > **Remove** with **No**, or **Tools** > **Stack Manager** > **Delete** > **Safe** |
| Remove an app and all its data | **Manage Apps** > **Remove** with **Yes**, or **Stack Manager** > **Delete** > **Full** |
| Install an app again with default settings | [Reinstall an app and keep its data](/using-deployrr/reinstall-app/) |

In the aliases, replace `APP` with the app's name. See [Bash aliases](/using-deployrr/bash-aliases/).

**Remove** and Stack Manager **Delete** both remove the container, compose file, Traefik rules file, Dashboard entry and saved settings. They differ in what they ask and what they keep:

| | Manage Apps > Remove | Stack Manager > Delete |
| --- | --- | --- |
| You choose | Remove app data: Yes or No | **Safe** or **Full** |
| App data | Kept on No, deleted on Yes | Kept on **Safe**, deleted on **Full** |
| Secrets | Kept on No, deleted on Yes | Kept on **Safe**, deleted on **Full** |
| The app's `.env` values, such as its port | Kept on No, deleted on Yes | Deleted on both. On **Safe**, the `.env` copy of a password stays |
| The app's own Docker volumes | Kept | Removed on **Full** (a volume another container still uses is kept) |
| Offers a backup first | No | Yes |
| License and Prerequisites check | None | Every Stack Manager option checks for a Basic, Plus or Pro license and finished Prerequisites |

See [Stack Manager](/using-deployrr/stack-manager/) for every option.

## Parts that don't run in Docker

A few things Deployrr sets up run on the server itself as system services, not as containers. **Manage Apps** and `docker ps` don't list them, and Docker commands and the Deployrr aliases don't control them.

| Part | Where you set it up | What its menu line shows | Service name | Page |
| --- | --- | --- | --- | --- |
| ShellInABox | **Apps** > SYSTEM APPS > **ShellInABox** | **RUNNING**, or **STOPPED** when installed but not running | `shellinabox` | [Install ShellInABox](/apps/shellinabox/) |
| CrowdSec Firewall Bouncer | **Security** > **Firewall Bouncer** | **RUNNING** while the service runs, otherwise nothing | `crowdsec-firewall-bouncer` | [Block bad visitors with CrowdSec](/reverse-proxy/crowdsec/) |
| Rclone mount | **System** > **Mounts** > **Rclone** > **Automount** | Your mount folder, then **mounted** or **not mounted**. Before setup: "SMB Share via Rclone" | `rclone-NAME`, where `NAME` is your remote name | [Mount a NAS share with Rclone](/storage/rclone-smb-setup/) |
| Delay Media Apps | **System** > **Mounts** > **Rclone** > **Delay Media Apps** | **DONE** once set up | `start-media-after-boot` | [Apps are stopped after a reboot](/docker/apps-not-starting-after-reboot/) |

Delay Media Apps runs once at boot. It waits up to 15 minutes for the Rclone mount, starts your media apps, and then exits. `systemctl status` shows it as inactive afterwards. That is normal. If the mount never appears, it stops the media apps instead. To see what happened at the last boot, look in the `logs/HOSTNAME` folder inside your Docker folder: `rclone-NAME-timer.log` says when the media apps started, and `rclone-NAME-timer.err` says when they failed to start.

To check, stop, start or read the log of one of them, use the general Linux commands below. Replace `SERVICE` with the service name from the table.

```bash
sudo systemctl status SERVICE
sudo systemctl stop SERVICE
sudo systemctl start SERVICE
sudo journalctl -u SERVICE -n 50
```

To remove the Rclone mount and Delay Media Apps, use **System** > **Mounts** > **Rclone** > **Uninstall**. It unmounts the share and removes Rclone and both services. ShellInABox has no remove option in Deployrr. Remove it by hand as in [Remove it](/apps/shellinabox/#remove-it), including its Traefik rules file and Dashboard entry. Afterwards the **Apps Menu** still shows ShellInABox as **STOPPED**.

## Next steps

- Fix an app that shows **Running** but keeps failing: [A container keeps restarting, is unhealthy or has exited](/docker/container-keeps-restarting/).
- Update your apps: [Update your apps](/using-deployrr/update-apps/).
- Open your apps from one page: [Deployrr Dashboard](/using-deployrr/dashboard/).
