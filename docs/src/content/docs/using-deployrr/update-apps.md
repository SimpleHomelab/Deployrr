---
title: Update your apps
description: Update one app or your whole stack, see which apps have newer recommended versions, and pin or unpin an app version.
type: how-to
tags:
  - updates
  - compose
applies_to: v6.0+
related:
  - docker/rate-limit
  - using-deployrr/backups
  - using-deployrr/bash-aliases
  - getting-started/updating-deployrr
  - support/discord
further_reading:
  - title: "UDMS part 13: Updating services with Docker Compose"
    url: https://www.simplehomelab.com/udms-13-docker-and-docker-compose-commands/#Updating_Services
videos:
  - id: Nuo83uzTWco
    start: 548
    title: "Deployrr 6 intro: local images, backup locations and version pinning"
last_reviewed: 2026-12-20
status: current
old_paths: []
sources: []
sidebar:
  order: 2
---

Use **Tools** > **Stack Manager** to update one app or all of them. You can also check which apps have a newer recommended version, and keep an app on one version with a version pin. For the other Stack Manager options, such as Start, Stop, Recreate, Disable and Delete, see [Stack Manager](/using-deployrr/stack-manager/).

:::note
This page is about your apps. To update Deployrr itself, see [Update Deployrr](/getting-started/updating-deployrr/).
:::

## Before you start

- You finished **Prerequisites**. See the [Quick start](/getting-started/quick-start/).
- You have a Basic, Plus or Pro license. **Update Stack**, **Update App** and **Check Pins** need it. Without it you see a "Requirements Not Met" box.
- For version pins, you have a Pro license. **Settings** > **Version Pins** needs Pro.
- Make a backup before a big update. See [Back up and restore your Docker folder](/using-deployrr/backups/). Backups need Pro.

:::caution
The Stack Manager screen warns you: "IMPORTANT! The options below depend on patterns, spacing, and indentation adhering to Deployrr standards. Manual changes/deviations may cause unexpected behaviors."
:::

An update uses the image version your compose files ask for. An app that has a version pin stays on that version until you change the pin. Not every app has a pin. Apps without one, such as Socket Proxy and Nginx Proxy Manager, always get the newest image.

## Update one app

1. In Deployrr, go to **Tools** > **Stack Manager**.
2. Choose **Update App** ("Update a single app (smart pull or rebuild)").
3. At "Select an app to update:", type the number of your app and press Enter. The list shows all your containers, running and stopped.

   Type the number of the **exit** entry to leave. You see "No changes made."

4. Wait. Deployrr shows "Pulling latest image for APP...", stops the app and starts it again.
5. Look for "APP updated and restarted".

If the app is one Deployrr builds locally from source, it rebuilds the app instead. You see "APP rebuilt and restarted".

If the new image can't be pulled, for example at the Docker Hub pull limit, you see "Pull failed for APP: nothing was changed. See Docker's message above." Your app keeps running on its old version. If a local build fails, you see "Rebuild failed for APP: the running container was left alone. See the message above." Read Docker's message to find the cause. For pull limits and other pull errors, see [Docker image pulls fail](/docker/rate-limit/).

## Update the whole stack

1. Go to **Tools** > **Stack Manager**.
2. Choose **Update Stack** ("Pull updates and recreate entire stack").
3. If you see the **Stack Update Mode** menu, choose an option. It appears when some of your apps are built locally from source. It lists them under "Local-build apps detected:". Under "Choose update scope:" you can pick:

   | Option | What it does |
   | --- | --- |
   | **1** Full | Pulls hub images and rebuilds the custom apps. |
   | **2** Standard | Pulls hub images only and skips the custom apps. |
   | **3** Custom | Rebuilds the custom apps only and skips the hub pull. |

4. Wait. Normally you see "Pulling latest hub images..." and then "Recreating stack with updates..." (or "Recreating stack with all updates..." in Full mode).
5. Look for one of these lines:
   - "Docker stack fully updated (hub + custom)"
   - "Docker stack updated (hub images)"
   - "Docker stack updated (custom apps only)"

**Update Stack** only pulls images for apps that Deployrr installed. Services you added in `custom.yml` start again on the image they already have. To update them, see [Update your custom.yml services](/using-deployrr/custom-yml/#update-your-services-to-a-newer-image).

If a pull or a local build fails, Deployrr ends with a warning instead of the success line:

- **A pull failed** (Full or Standard): you first see "Some images could not be pulled. Pulling one at a time to find which..." Deployrr still recreates the stack, then shows "Stack recreated, but these images could not be pulled and kept their old version: ...". The listed apps run on their old image.
- **A local build failed in Full mode:** "These local builds failed to rebuild (see the messages above): ...". The listed apps keep their old build.
- **A local build failed in Custom mode:** "These local builds failed to rebuild and were left as they are (see the messages above): ...". Custom mode pulls nothing. Deployrr doesn't recreate the listed apps, so they keep running on their old build.

Read Docker's messages above the warning to find the cause. For pull limits and other pull errors, see [Docker image pulls fail](/docker/rate-limit/). Once fixed, run **Update Stack** again.

:::note
Before Deployrr v6.0.43, Update App and Update Stack reported success even when a pull failed. If you use an older version, read the Docker output and look for `Error`.
:::

## See which apps have a newer recommended version

1. Go to **Tools** > **Stack Manager**.
2. Choose **Check Pins** ("Compare app version pins with recommended").

The **Check Version Pins** screen compares the pins in your `.env` file with the versions Deployrr recommends. It shows these groups:

| You see | What it means |
| --- | --- |
| "N pin(s) match the recommended version" | These apps are up to date. |
| "Deployrr recommends a newer version (N):" | Each line reads `APP  current -> recommended`. |
| "Newer than recommended, kept (N):" | Your pin is newer than the recommended version. Each line shows `current (recommended: X)`. |
| "Can't compare, check manually (N):" | Deployrr could not compare these pins. Check them yourself. |

If everything is fine, you see "All version pins are at or above the recommended versions." If only some pins need a manual check, you see "No pins are older than recommended. Check the N pin(s) above manually."

Check Pins does not change anything. If it lists apps to update or to check, it shows a note with these steps:

- Change the app's pin in **Settings** > **Version Pins** (Pro), then run **Tools** > **Stack Manager** > **Update Stack**.
- Check the app's logs afterwards and fix any breaking changes.
- Compose and config changes, such as new options or security settings, need a reinstall instead. Go to **Tools** > **Stack Manager** > **Delete**, then install the app again.
- Create a backup first.
- Read the [release notes](https://github.com/SimpleHomelab/Deployrr/tree/main/releases).

To see when a change needs a restart, a recreate or a reinstall, see [Restart, Recreate or Reinstall an app after a change](/using-deployrr/restart-recreate-reinstall/).

## Pin or unpin an app version

A pin keeps an app on one version. This keeps core apps stable. If an app uses a `latest` tag, it may update unexpectedly.

1. Go to **Settings** > **Version Pins** ("Edit Docker Image Version Pins").
2. Read the **About Version Pinning** box and confirm.
3. The list screen is titled **Version Pins** and shows the path to your `.env` file. At "Select a variable to edit:", choose the pin. Each name ends in `_VERSION_PIN`, for example `TRAEFIK_VERSION_PIN`.
4. In the **Edit Version Pin** box, type the new version after "Edit version number for NAME:". The box opens with the current value.
5. Select **OK**.
6. Run **Update App** for that app, or **Update Stack**, so the new version is used.

If you leave the box empty or unchanged, nothing changes. A version can't contain a single quote (`'`): you see a **Value Not Saved** box and nothing changes. Choose **Back** to leave the screen.

### When Deployrr ships newer default versions

Updating Deployrr doesn't change the versions your apps use. Deployrr saves every pin in your `.env` file when you set it up, and your setup keeps those pins, even for an app you install for the first time later. Only new Deployrr setups get the new default versions by themselves. Deleting an app with **Tools** > **Stack Manager** > **Delete** and installing it again also gives it the new default for most apps, including Traefik, Authelia and the Deployrr Dashboard. One exception: a TinyAuth pin set to `v4` is moved to `v5` for you.

:::caution
Delete is not a safe way to get a newer version. Both kinds of delete remove the app's container, its compose file and its settings in `.env`. A **Full** delete also removes its `appdata` folder and secrets. See [Stack Manager Delete](/using-deployrr/stack-manager/#delete). To move to a newer version, change the pin as below.
:::

To move an app to a newer recommended version:

1. Run **Check Pins** to see which apps have one.
2. Read the release notes of Deployrr and of the app. They may list steps to do first, such as a backup.
3. Change the pin in **Settings** > **Version Pins** (Pro). Without Pro, edit the line in your `.env` file by hand, for example `TRAEFIK_VERSION_PIN='3.8.2'`. Keep the single quotes. See [Edit .env values and secrets](/using-deployrr/edit-env-and-secrets/).
4. Run **Update App** for that app.

To go back, set the old version again and run **Update App**. Some apps change their database when they start on a new version, so going back may need a backup.

There is no separate unpin option. To let an app always take the newest image, set its pin to `latest`, if the image offers that tag. Some apps already ship with `latest` as the recommended pin. To go back to a pinned version, type that version number again.

Version pinning comes up in [Deployrr 6 intro: local images, backup locations and version pinning at 9:08](https://youtu.be/Nuo83uzTWco?t=548).

:::caution
A `latest` tag may update an app unexpectedly. Test upgrades before you update a pinned version. You can also use the default versions Deployrr sets. Deployrr updates these periodically after testing.
:::

If you see "No .env file found. Please complete Docker Setup first.", finish Docker setup first. If you see "No version pins found. Version pins are created when you install apps that support version pinning.", your apps have no pins to edit.

## Update from the terminal

Any license can use the Bash aliases `dcpull` and `dcup`.

1. Run this to pull the latest images for all apps, one at a time. It skips apps that are built locally:

   ```bash
   dcpull
   ```

2. Run this to start the apps. It rebuilds if needed and removes leftover containers:

   ```bash
   dcup
   ```

The aliases exist only after you turn on Deployrr's Bash aliases in **Prerequisites** > **Bash Aliases**. See [Bash aliases](/using-deployrr/bash-aliases/).

To understand how pulling and restarting works with plain Docker Compose, read [UDMS part 13: Updating services with Docker Compose](https://www.simplehomelab.com/udms-13-docker-and-docker-compose-commands/#Updating_Services) (manual setup; it uses its own alias file, not Deployrr's).

## Check it worked

- Go to **Tools** > **Stack Manager** > **Containers Status**. It lists all containers, stopped ones too. The **Version** column shows the version of each container. Some images leave it empty.
- Open the app. It loads and works.
- Run **Check Pins** again. It lists no older pins.
- Look at the app's logs for errors. The `dclogs` alias shows the last 50 lines of your app logs and follows them.
- If an app is stopped after the update, start it with [Stack Manager](/using-deployrr/stack-manager/) > **Start Container**. For Traefik, see [Read the Traefik logs](/reverse-proxy/check-traefik-logs/).
- Old images can stay on disk after updates. To clear them, see [Free up disk space used by Docker](/docker/free-disk-space/).
