---
title: Mount a NAS share with Rclone
sidebar:
  order: 3
  label: Mount a NAS share with Rclone
description: Mount an SMB share from your NAS with Rclone so Plex, Jellyfin and the Arr apps can use it, and so it comes back after every reboot.
type: how-to
tags:
  - host
  - media
applies_to: v6.0+
related:
  - storage/rclone-mount-not-empty
  - storage/smb-nfs-mounts
  - host/shim-task-debian
  - docker/waiting-for-container
  - using-deployrr/bash-aliases
further_reading:
  - title: "UDMS part 09: Your options for remote storage in an unprivileged LXC (manual setup)"
    url: "https://www.simplehomelab.com/udms-part-9-bind-mount-remote-storage-in-proxmox-lxc-containers/#Your_Options_for_Remote_Storage_in_Unprivileged_LXC"
videos:
  - id: rdqbAr0TFnQ
    start: 1059
    title: "Deployrr 5 walkthrough: Rclone SMB remote and automount"
    note: "Shows Deployrr v5. Menus and steps differ in v6."
  - id: rdqbAr0TFnQ
    start: 1176
    title: "Deployrr 5 walkthrough: Delay Media Apps after the Rclone mount"
    note: "Shows Deployrr v5. Menus and steps differ in v6."
  - id: D-XS0biLP14
    start: 734
    title: "Rclone SMB mount: the script that starts media apps after the mount"
    note: "Manual Docker Compose setup. Deployrr does these steps for you; use it to understand what happens."
last_reviewed: 2026-12-19
status: current
old_paths: ["/host/rclone-smb-setup"]
sources: []
---

This page shows how to mount a share from your NAS on your Deployrr server with Rclone. You set it up once in the **Rclone** menu. The share then mounts on every boot, and your media apps wait for it before they start.

## Before you start

- You have a Basic, Plus or Pro license. If you don't, Deployrr shows a **Requirements Not Met** box that says "License - Basic, Plus, or Pro required".
- You finished the **Prerequisites** steps. See [Quick start](/getting-started/quick-start/).
- You know your NAS IP address (for example `192.168.1.254`).
- You have a NAS user name and password that can read the share.
- Your server has a working network connection to the NAS.

:::note
Deployrr is tested with one SMB remote through Rclone. The menu says so. Set up one remote.
:::

If your server is a Proxmox LXC container, Rclone works once FUSE is turned on for the container. You do that on the Proxmox host before part 1: see [Turn on FUSE for Rclone](/host/proxmox-lxc/#turn-on-fuse-for-rclone), or watch [Rclone SMB mount on Ubuntu/LXC: Proxmox LXC modifications at 3:29](https://youtu.be/D-XS0biLP14?t=209) (manual setup). If **Automount** ends with "Mount verification failed" in an LXC, check this setting first.

Deployrr does not block the **Rclone** menu in an LXC. It does block the separate **SMB Mount** and **NFS Mount** options. After you choose **Yes** at their first prompt, they show this message: "SMB mounting is only supported on VPS, Barebones, or Virtual Machine systems. If you are using a Proxmox LXC, then use Bind Mounts or Rclone." To choose between Rclone and a bind mount, see [Add NAS storage](/host/proxmox-lxc/#add-nas-storage), or read [UDMS part 09: Your options for remote storage in an unprivileged LXC](https://www.simplehomelab.com/udms-part-9-bind-mount-remote-storage-in-proxmox-lxc-containers/#Your_Options_for_Remote_Storage_in_Unprivileged_LXC) (manual setup, background only). If Docker itself fails in your LXC, see [Docker fails with "failed to create shim task"](/host/shim-task-debian/).

## Steps

Open the menu with **System** > **Mounts** > **Rclone**. You do the five parts below in this order. Parts 1, 2, 3 and 5 are the menu options **Install**, **SMB Remote**, **Automount** and **Delay Media Apps**. Part 4 is in **System** > **Folders**. The Rclone menu also has **Refresh Cache** and **Uninstall**.

### 1. Install Rclone

1. Select **Install**.
2. If you see "Rclone is already installed", go to part 2.
3. Read "Would you like to install Rclone?" and choose **Yes**.
4. Wait while Deployrr shows four steps. It can take a few minutes. It may ask for your sudo password.
5. Wait for "Rclone installation completed successfully".

The **Install** line in the menu now shows the Rclone version and "INSTALLED" in green.

If you see "Failed to install fuse3" or "Failed to install Rclone", check that your server can reach the internet, then run **Install** again.

### 2. Add the SMB remote

1. Select **SMB Remote** ("Add a Remote SMB Share").
2. Read "Would you like to add an Rclone SMB remote?" and choose **Yes**.
3. Fill in the form:
   - **Remote Name** is a short name you choose, such as `nas`. You will see it again in the service name and the log name.
   - **Server IP** is the IP address of your NAS, such as `192.168.1.254`.
   - **Username** is your NAS user name.
   - **Password** is your NAS password. The field shows `*` for each character you type.
4. Select **OK**.
5. Wait for "Remote connection successful" and then "Rclone SMB remote configured successfully".

Fill in all four fields. If one is empty, Deployrr shows "Incomplete information. Please re-run this step and provide all required details."

The form does not ask for a share name. (The separate **SMB Mount** option does. See [Mount an SMB or NFS share without Rclone](/storage/smb-nfs-mounts/).) You pick the folder you need in part 4.

If the connection test fails, you see one of these messages:

| Message | What to do |
| --- | --- |
| Incorrect username/password | Check the user name and password, then run **SMB Remote** again. |
| Cannot reach remote host - check IP address | Check the NAS IP address and that the NAS is on, then run **SMB Remote** again. |
| Connection test failed: followed by a line from Rclone | Read that line for the reason, fix it, then run **SMB Remote** again. |

After a failed test you also see "The remote was not saved. Run this again with the corrected details." Deployrr takes the new remote back out of `rclone.conf`, so you can run **SMB Remote** again with the same **Remote Name**. The form is filled in with the name, IP address and user name from your last attempt. Type the password again.

If you see "Remote already defined in config", a remote with this **Remote Name** already exists in `rclone.conf`, and nothing was changed. If it is the remote you set up earlier, go on to part 3. To replace it with new details, see [Use a new NAS address, user name or password](#use-a-new-nas-address-user-name-or-password).

:::note
Before v6.0.43, Deployrr kept the remote when the test failed, so running **SMB Remote** again stopped with "Remote already defined in config". If you set up a remote with an older version and its test failed, remove it as in [Use a new NAS address, user name or password](#use-a-new-nas-address-user-name-or-password) (steps 1 and 2), then run **SMB Remote** again.
:::

The **SMB Remote** line in the menu now reads "1 remote(s) defined".

To see the remote and the automount filled in on screen, watch [Deployrr 5 walkthrough: Rclone SMB remote and automount at 17:39](https://youtu.be/rdqbAr0TFnQ?t=1059) (shows Deployrr v5; menus differ in v6).

### 3. Set up the automount

1. Select **Automount**.
2. Read "Create an automount for the remote". The buttons are in an unusual order: **Cancel** is selected first, so Enter cancels. Press Tab to move to **Proceed**, then press Enter.
3. Read "Select a directory where the Rclone SMB share will be mounted". Select **OK**.
4. Read the directory browser instructions. Select **OK**. In the browser, Up and Down move, Spacebar opens a folder, Tab switches to the buttons and Esc cancels. The browser starts at `/`, not at your mount folder.
5. In the browser, pick the mount folder. To make a new folder, type its name at the end of the path, such as `/media/rclone/nas`.
6. Select **Select**. Then choose **Confirm**. Deployrr creates the folder if it does not exist.
7. Read "Select a directory where Rclone will store its cache". Select **OK**.
8. Pick the cache folder the same way. Use a folder on a disk with free space. Confirm it.
9. In the **Update Configuration** box, at "Size of Rclone cache in GB (e.g. 256 - number only):", enter a number only, such as `256`. If it is empty, or a folder you picked doesn't exist, you see "Incomplete or incorrect information. Please try again."
10. Wait for "Rclone SMB successfully mounted and configured for auto-start".

:::caution
Use an empty folder as the mount folder. Deployrr does not check what is in it. If it holds files, the mount fails. See [Rclone mount folder is not empty](/storage/rclone-mount-not-empty/).
:::

Deployrr stops your media apps during this step. You start them again at the end.

If you see "Mount verification failed", the mount did not start. The next line gives the path of the log file:

```txt
DOCKER_FOLDER/logs/HOSTNAME/rclone-NAME.log
```

`DOCKER_FOLDER` is your Docker folder, `HOSTNAME` is your server's hostname and `NAME` is the remote name you chose. To read the end of the log, replace those three values and run:

```bash
sudo tail -n 30 DOCKER_FOLDER/logs/HOSTNAME/rclone-NAME.log
```

If you run **Automount** again and the service exists but is stopped, Deployrr asks "An automount is already configured but not active. Would you like to start it now?" Choose **Yes**. You see "Rclone service started successfully", or "Failed to start service. Check" followed by the log path.

If you see "An automount is already defined and active for this remote", the share is already mounted.

The service is named `rclone-NAME.service`. You can check it any time:

```bash
sudo systemctl status rclone-NAME.service
```

Replace `NAME` with your remote name.

### 4. Point your apps at the share

Your NAS shares should appear as folders inside the mount folder. Open the mount folder and look. You pick the folder that holds your media.

1. In Deployrr, open **System** > **Folders**.
2. Select **Media Folder 1**.
3. Choose the folder on the share that holds your media, such as `/media/rclone/nas/MY_SHARE/media`. Replace the path with your own.
4. Set **Downloads Folder** the same way if your downloads live on the NAS.

At least one media folder is required for the media, downloader and Arr apps. For every folder and which apps use it, see [Set your media, downloads and other folders](/storage/folders/). To let Plex, Jellyfin or Emby use your graphics card, see [Set up GPU hardware transcoding](/apps/gpu-transcoding/).

:::note
If you change a folder path, you must recreate the apps that use it. Until then they keep the old path. A media folder you set after an app was installed needs a reinstall instead; see [Apps you installed before you set a media folder](/storage/folders/#apps-you-installed-before-you-set-a-media-folder). Recreate all your apps with this Deployrr command. See [Bash aliases](/using-deployrr/bash-aliases/).

```bash
dcrec
```

Without the aliases, run this. Replace `DOCKER_FOLDER` with your Docker folder path and `HOSTNAME` with your server's hostname:

```bash
sudo docker compose --profile all -f DOCKER_FOLDER/docker-compose-HOSTNAME.yml up -d --force-recreate --remove-orphans
```
:::

### 5. Delay your media apps at boot

Your server can start Docker before the NAS share is mounted. Then media apps write into an empty folder or crash. **Delay Media Apps** prevents this.

**Delay Media Apps** works only when the share is mounted now. Finish part 3 first.

1. Select **Delay Media Apps** ("Set Media apps to Start after Rclone").
2. Read the **PROBLEM** and **SOLUTION** text. As in Automount, **Cancel** is selected first. Press Tab to move to **Proceed**, then press Enter.
3. Wait for "Delayed media start script installed successfully".

From the next boot, your media apps, such as Plex, Jellyfin, Radarr and Sonarr, do not start by themselves. They start once the mount is ready. Deployrr checks every 5 seconds. If the mount is not ready after about 15 minutes, Deployrr stops the media app containers. Your app data stays. Fix the mount, then start them with **Tools** > **Stack Manager** > **Start Container** or **Up**. If you set this up before Deployrr v6.0.43, run **Delay Media Apps** again: the older boot script removes the containers instead, so only **Up** brings them back. See [Apps are stopped or show empty folders after a reboot](/docker/apps-not-starting-after-reboot/).

To understand how a start script waits for the mount, watch [Rclone SMB mount: the script that starts media apps at 12:14](https://youtu.be/D-XS0biLP14?t=734) (manual setup; Deployrr does these steps for you).

The menu shows "DONE" next to **Delay Media Apps** once it is set up.

Last, start your apps now. Run this Deployrr command:

```bash
dcup
```

Without the aliases, run this. Replace `DOCKER_FOLDER` and `HOSTNAME` as before:

```bash
sudo docker compose --profile all -f DOCKER_FOLDER/docker-compose-HOSTNAME.yml up -d --build --remove-orphans
```

## Check it worked

1. In **System** > **Mounts** > **Rclone**, the **Automount** line reads "Rclone SMB Share (MOUNT_FOLDER mounted)" with "mounted" in green. `MOUNT_FOLDER` is the folder you picked.
2. List the mount folder. Replace `MOUNT_FOLDER` with your path. You should see your NAS shares:

   ```bash
   ls MOUNT_FOLDER
   ```

3. Reboot the server:

   ```bash
   sudo reboot
   ```

4. After it is back, check that the service is running. Replace `NAME` with your remote name:

   ```bash
   sudo systemctl is-active rclone-NAME.service
   ```

   It prints `active`.

5. Wait a minute, then check that your media apps are running. Run this Deployrr command:

   ```bash
   dps
   ```

   Without the aliases, run `sudo docker ps -a`. Your media apps show a status that starts with "Up".

If the apps run but their library is empty, see [Media app shows an empty library](/apps/media-library-empty/).

If the apps do not come back, read the timer logs in the same folder as the Rclone log. Replace the two values as before:

```bash
sudo tail -n 20 DOCKER_FOLDER/logs/HOSTNAME/rclone-NAME-timer.log
sudo tail -n 20 DOCKER_FOLDER/logs/HOSTNAME/rclone-NAME-timer.err
```

The `.log` file says "Media containers started" with a date. The `.err` file says "Media containers start failed" if the mount never became ready.

## Change the mount folder, cache or NAS details

Once the automount is set up, running **Automount** again only shows, after the confirmation box, "An automount is already defined and active for this remote", or offers to start it. To change the mount folder, the cache folder or the cache size, you remove the automount service and run **Automount** again. To use a new NAS address, user name or password, you replace the remote in `rclone.conf`.

:::caution
These steps stop your media apps and unmount the share until you finish. Make the backup in step 1 first. Check that the new mount works before you reboot.
:::

In the commands below, replace `NAME`, `DOCKER_FOLDER` and `HOSTNAME` as in part 3.

### Change the mount folder, cache folder or cache size

1. Back up the service file to your home folder:

   ```bash
   sudo cp /etc/systemd/system/rclone-NAME.service ~/rclone-NAME.service.bak
   ```

2. Stop your media apps:

   ```bash
   sudo docker compose --profile media -f DOCKER_FOLDER/docker-compose-HOSTNAME.yml down
   ```

3. Stop the mount and remove its service:

   ```bash
   sudo systemctl stop rclone-NAME.service
   sudo systemctl disable rclone-NAME.service
   sudo rm /etc/systemd/system/rclone-NAME.service
   sudo systemctl daemon-reload
   ```

4. Run **Automount** again, as in [part 3](#3-set-up-the-automount). Pick the folders and enter the cache size you want now. The size box shows your old value; the folder browser starts at `/`. Use an empty mount folder, as in the caution in part 3.
5. If you changed the mount folder:
   - Run **Delay Media Apps** again, as in [part 5](#5-delay-your-media-apps-at-boot). It writes the new folder into the start script. Without this, the script waits for the old folder at boot and stops your media apps after about 15 minutes.
   - Set your media and downloads folders to paths inside the new mount folder in **System** > **Folders**. Then recreate or reinstall the apps that use them, as in [part 4](#4-point-your-apps-at-the-share).
6. Start your apps with `dcup`, or the full command at the end of part 5.
7. Do steps 1 and 2 of [Check it worked](#check-it-worked). Reboot only when the share shows up in the new mount folder.

If **Automount** fails or you cancel it partway, Deployrr may already have saved the new folders. The menu then shows the new folder as "not mounted", and **Delay Media Apps** and **Refresh Cache** stop with a "must be mounted" message. To go back, set up the old values again through the menu:

1. Look up your old folders and cache size in the backup:

   ```bash
   grep -E 'rclone mount|cache-dir|cache-max-size' ~/rclone-NAME.service.bak
   ```

2. If the service file exists again (a failed **Automount** leaves it in place), stop and remove the service again with the commands in step 3 above.
3. Run **Automount** again with the old mount folder, cache folder and cache size.
4. Start your apps with `dcup`.

Rclone no longer uses the old cache folder. You can delete it to free space once the new mount works. Check the path first, and delete only the folder you picked as the old cache.

### Use a new NAS address, user name or password

Keep the same **Remote Name**. The automount service finds the remote by its name, so it keeps working with the new details. If you pick a new name, Deployrr only knows the new one. **Automount** then sets up a second service. The old one keeps mounting at every boot, and **Uninstall** no longer removes it.

1. Back up `rclone.conf`:

   ```bash
   sudo cp DOCKER_FOLDER/appdata/rclone/rclone.conf DOCKER_FOLDER/appdata/rclone/rclone.conf.bak
   ```

2. Delete the remote from `rclone.conf`. Do this even if only the IP address changes. Otherwise **SMB Remote** stops with "Remote already defined in config". Open the file:

   ```bash
   sudo nano DOCKER_FOLDER/appdata/rclone/rclone.conf
   ```

   Delete the lines from `[NAME]` down to the next `[` line (or the end of the file), and save.
3. Run **SMB Remote** with the same **Remote Name** and the new details. Type the password again. Wait for "Remote connection successful".
4. Stop your media apps, restart the mount so it reads the new details, then start your apps:

   ```bash
   sudo docker compose --profile media -f DOCKER_FOLDER/docker-compose-HOSTNAME.yml down
   sudo systemctl restart rclone-NAME.service
   dcup
   ```

   Without the aliases, use the full command at the end of part 5 instead of `dcup`.

5. Do steps 1 and 2 of [Check it worked](#check-it-worked) before you reboot.

If the connection test fails, Deployrr leaves `rclone.conf` as it was after step 2. Fix the details and repeat step 3. To go back to the old details, copy `rclone.conf.bak` back over `rclone.conf` and run the commands in step 4 again.

## Other options in the Rclone menu

- **Refresh Cache** ("Clear/refresh Rclone Cache") makes Rclone read the files on your NAS again. Use it when new files do not show up. It needs the share to be mounted. Deployrr asks "Clear cache for remote: NAME?" first. It ends with "Cache refresh operation completed". If you see "No active mount found for NAME" before that, the refresh did nothing because the mount is not running.
- **Uninstall** ("Remove everything (Rclone and Startup Scripts, etc.)") warns that it will uninstall Rclone, unmount all remotes and remove startup scripts. **Uninstall** is selected first, so pressing Enter starts it. Use Tab to move to **Cancel** if you don't mean it. It unmounts your Rclone mount folder and removes Rclone, fuse3, the `rclone-NAME` service and the delayed media start, then shows "Rclone uninstalled successfully". It keeps `rclone.conf` and your mount folder.
