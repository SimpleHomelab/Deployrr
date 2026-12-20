---
title: Change the hostname
description: Update Deployrr after you rename your server, so it matches the new hostname and stops showing a Hostname Mismatch error.
type: how-to
tags:
  - host
  - compose
applies_to: v6.0+
related:
  - getting-started/quick-start
  - using-deployrr/custom-yml
  - reverse-proxy/check-traefik-logs
  - support/discord
further_reading: []
last_reviewed: 2026-12-20
status: current
old_paths: ["/deployrr/change-hostname", "/using-deployrr/change-hostname"]
sources:
  - type: discord
    ref: https://discord.com/channels/974306760171073556/1380986201879609515
sidebar:
  order: 5
---

Use this page after you rename the server that runs Deployrr, or after you [move Deployrr to a new server](/using-deployrr/move-to-new-server/) with a different hostname. Deployrr keeps using the old hostname in your Docker folder until you update it.

Once Prerequisites are done, the **System Health** line in the main menu shows this when the names don't match:

```txt
Error - Hostname Mismatch (Run Tools->Change Hostname)
```

There are two ways to fix it. With a Pro license, use the **Change Hostname** tool. With any other license, follow the manual steps.

## Before you start

- Deployrr is installed and Prerequisites are done. See the [Quick start](/getting-started/quick-start/).
- Rename the server itself first. Deployrr does not do this for you. On most Linux systems:

  ```bash
  sudo hostnamectl set-hostname YOUR_NEW_HOSTNAME
  ```

  Replace `YOUR_NEW_HOSTNAME` with the name you want. Then open a new terminal session.
- Both methods stop all running containers. Your apps are offline until you start them again.

## Method 1: Change Hostname tool (Pro)

1. Start Deployrr.
2. From the main menu, select **Tools**.
3. Select **Change Hostname**. Its description ends in `(Mismatch)` while the names differ.
4. Read the **Change Hostname** box. It shows the hostname in your Deployrr environment, the hostname of the Docker host, and `WARNING: All running containers will be stopped!`
5. Select **Yes**. If you select **No**, nothing changes.
6. Wait while the tool stops your containers and renames your files. It ends with `Hostname changed to` and your new name. If you set up **Delay Media Apps**, the tool also moves its script and points it at the new names (since v6.0.43). You don't need to set it up again. The tool does not change the log path of an Rclone mount: see [If you use an Rclone mount](#if-you-use-an-rclone-mount).
7. Exit Deployrr. If you use an Rclone mount, do the [Rclone mount steps](#if-you-use-an-rclone-mount) now, before your apps start. Then start Deployrr again, so it picks up the new name.
8. Start your apps again: select **Tools** > **Stack Manager** > **Up**. Deployrr shows `Docker stack is up` when done.

If your license is not Pro, step 3 shows a **Requirements Not Met** box with `License - Pro required. Current:` and your license. Use method 2 instead. If you have Pro and still see this, run **Prerequisites** > **Verify** and try again.

## Method 2: Manual steps (any license)

In these steps, `OLD` is the old hostname and `NEW` is the new one. All paths are inside your Docker folder, the one you picked in **Prerequisites** > **Docker Folder**. The recommended folder is `/home/USERNAME/docker`. Replace `USERNAME` with your Linux username.

1. Exit Deployrr.
2. Go to your Docker folder:

   ```bash
   cd /home/USERNAME/docker
   ```

   If you set up the [bash aliases](/using-deployrr/bash-aliases/), `cdd` does the same.

3. Stop all running containers:

   ```bash
   sudo docker stop $(sudo docker ps -q)
   ```

   With the bash aliases: `dstopall`.

4. Open the `.env` file:

   ```bash
   nano .env
   ```

5. Change the `HOSTNAME=` line to the new name, for example `HOSTNAME=NEW`. Save and close the file.
6. Rename the main compose file:

   ```bash
   mv docker-compose-OLD.yml docker-compose-NEW.yml
   ```

7. Rename the folders that carry the hostname. Skip any that don't exist on your system:

   ```bash
   mv compose/OLD compose/NEW
   mv logs/OLD logs/NEW
   mv appdata/traefik3/rules/OLD appdata/traefik3/rules/NEW
   ```

8. If you use an Rclone mount, do the [Rclone mount steps](#if-you-use-an-rclone-mount) now, before your apps start.
9. Start Deployrr. Then start your apps with **Tools** > **Stack Manager** > **Up**. Stack Manager needs a Basic, Plus or Pro license.

:::note
If you set up **Delay Media Apps** (**System** > **Mounts** > **Rclone** > **Delay Media Apps**), there is also a `scripts/OLD` folder. Its script still points at the old names. First do the [Rclone mount steps](#if-you-use-an-rclone-mount) below. Then start Deployrr and run **Delay Media Apps** again. It needs a Basic, Plus or Pro license and an active Rclone mount. After that you can delete the `scripts/OLD` folder.
:::

## If you use an Rclone mount

An Rclone mount set up with **System** > **Mounts** > **Rclone** > **Automount** writes its log to `logs/OLD/` in your Docker folder. Neither method updates that path, and after the rename the folder is gone. The mount keeps running until it restarts, but it fails to start at the next reboot, and your media apps can't see your files. Update the path by hand after either method, while your apps are still stopped. Media apps that run while the mount restarts can keep pointing at the old, empty mount.

If you already started your apps, stop them first:

```bash
sudo docker stop $(sudo docker ps -q)
```

After step 6 below, start them again with **Tools** > **Stack Manager** > **Up**.

1. Find the name of the mount service:

   ```bash
   systemctl list-unit-files 'rclone-*'
   ```

   It looks like `rclone-REMOTE.service`, where `REMOTE` is the name of your Rclone remote.

2. Make a backup copy of the service file:

   ```bash
   sudo cp /etc/systemd/system/rclone-REMOTE.service ~/rclone-REMOTE.service.bak
   ```

3. Replace the old hostname in the log path:

   ```bash
   sudo sed -i 's#/logs/OLD/#/logs/NEW/#' /etc/systemd/system/rclone-REMOTE.service
   ```

4. Check the change. The `--log-file=` line now shows `logs/NEW/`:

   ```bash
   grep log-file /etc/systemd/system/rclone-REMOTE.service
   ```

5. Reload systemd and restart the mount:

   ```bash
   sudo systemctl daemon-reload
   sudo systemctl restart rclone-REMOTE.service
   ```

6. Check that it runs. `systemctl status rclone-REMOTE.service` shows `active (running)`, and your files show in the mount folder.

If the mount doesn't start, put the copy back with `sudo cp ~/rclone-REMOTE.service.bak /etc/systemd/system/rclone-REMOTE.service`, run `sudo systemctl daemon-reload` and check the log path again. See also [Apps are stopped or show empty folders after a reboot](/docker/apps-not-starting-after-reboot/).

## Check it worked

- The **System Health** line in the main menu no longer shows `Error - Hostname Mismatch`.
- In **Tools**, the **Change Hostname** description ends in `(Healthy)`.
- Your apps open in the browser again.

## If something still looks wrong

- If an app does not load, [check the Traefik logs](/reverse-proxy/check-traefik-logs/) for errors.
- For other problems, ask in the [Deployrr Discord](https://www.simplehomelab.com/discord/).
