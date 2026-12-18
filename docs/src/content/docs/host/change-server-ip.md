---
title: Change the server IP
description: Tell Deployrr your server has a new IP address, update the Dashboard and Traefik file providers, and fix what the tool does not touch.
type: how-to
tags:
  - host
  - traefik
  - app-networking
applies_to: v6.0+
related:
  - using-deployrr/move-to-new-server
  - using-deployrr/dashboard
  - reverse-proxy/traefikify
  - using-deployrr/stack-manager
  - host/proxmox-lxc
further_reading: []
videos:
  - id: rdqbAr0TFnQ
    start: 637
    title: "Deployrr 5 walkthrough: Server IP in the Prerequisites menu"
    note: "Shows Deployrr v5. Menus and steps differ in v6."
last_reviewed: 2026-12-18
status: current
old_paths: ["/using-deployrr/change-server-ip"]
sources: []
sidebar:
  order: 4
---

Use the **Change Server IP** tool when your server gets a new IP address. This happens after a DHCP change, after a router swap, or after you [move to a new server](/using-deployrr/move-to-new-server/). The tool saves the new IP and swaps it into your Dashboard, including apps you added with Dashify, and your Traefik file provider files. It does nothing else, so this page also lists what you still do by hand.

## Before you start

- Deployrr is installed and Prerequisites are done.
- You have a Pro license. Without it, or without Prerequisites, Deployrr shows a requirements box. See [Requirements not met](/getting-started/requirements-not-met/) and [Licenses](/getting-started/licenses/).
- You know the new IP and the old IP.
- [Give the server a fixed IP](/host/fixed-ip/) so it does not change again. Set a DHCP reservation in your router, or a static IP in the operating system. This is not a Deployrr step.

:::caution
The tool replaces the old IP everywhere it appears in those files. It changes only the exact address: an old IP of `192.168.1.5` does not touch `192.168.1.50`. Back up first, then check the files afterwards.
:::

## If Deployrr runs in a Proxmox LXC container

Change the address in Proxmox first, then run the Deployrr steps below. This is general Proxmox knowledge, not a Deployrr feature.

1. In the Proxmox web interface, select the container.
2. Open **Network**, select the network device (usually `net0`) and select **Edit**.
3. With **IPv4** set to **Static**, type the new address with its prefix in **IPv4/CIDR**, for example `192.168.1.60/24`. Check the **Gateway**. Select **OK**.

   If **IPv4** is set to **DHCP**, change the reservation in your router instead. See [Give your server a fixed IP](/host/fixed-ip/#proxmox-lxc-and-vm).

4. Restart the container so it uses the new address. An SSH session to the old IP stops working, so use the container's **Console** in Proxmox or connect again to the new IP.
5. Check the address inside the container:

   ```bash
   ip -4 addr show
   ```

Set the address only in Proxmox, not inside the container as well. For other Proxmox settings, see [Run Deployrr in a Proxmox LXC](/host/proxmox-lxc/).

## Steps

### Back up the files the tool changes

All paths are inside your Docker folder. The recommended folder is `/home/USERNAME/docker`. Replace `USERNAME` with your Linux username. Replace `HOSTNAME` with your server's hostname.

1. Exit Deployrr, or open a second terminal.
2. Copy the Dashboard services file:

   ```bash
   sudo cp /home/USERNAME/docker/appdata/deployrr-dashboard/config/services.yaml /home/USERNAME/docker/appdata/deployrr-dashboard/config/services.yaml.bak
   ```

   Skip this step if you don't run the Dashboard.

3. Copy the Traefik rules folder:

   ```bash
   sudo cp -r /home/USERNAME/docker/appdata/traefik3/rules/HOSTNAME /home/USERNAME/docker/appdata/traefik3/rules/HOSTNAME-backup
   ```

   Skip this step if you don't run Traefik.

:::note
Traefik reads only the `rules/HOSTNAME` folder. The `HOSTNAME-backup` folder sits next to it, so Traefik ignores the copy. Don't put the backup inside `rules/HOSTNAME`.
:::

### Run the tool

1. Start Deployrr.
2. Select **Tools**.
3. Select **Change Server IP**. Its description reads "Adapt Deployrr to a new server IP" and shows the server IP Deployrr uses now.
4. At "Enter the previous (current) Docker Host IP:", check the IP. The box is filled in with the server IP Deployrr uses now. If that is not the old IP that is in your files, type the old IP. Select **OK**.
5. At "Enter the new Docker Host IP (LAN IP or WAN IP for VPS):", type the new IP and select **OK**. Use the LAN IP of the server, or the public IP if the server is a VPS.

   Both boxes take a plain IPv4 address only, such as `192.168.1.60`, with no slash or port. Spaces are removed. If a box is empty, you see "The IP address can't be empty." If the entry is not an IPv4 address, you see that it "is not a valid IPv4 address". The box then asks again.

   If both IPs are the same, you see "The new IP is the same as the previous IP. Nothing to change." and go back to **Tools**.

6. Read the **Update Service IP** box. It says Deployrr will update the IP for services in the Deployrr Dashboard and in all Traefik file providers to the new IP.
7. Select **Yes**. Nothing is saved before this step. If you select **Cancel** in either IP box, or **No** here, you go back to **Tools** and nothing changes.
8. Read the lines Deployrr prints. See the next section.
9. Read "Going back to the menu in 60 seconds. Or, press OK to go back now...". Press Enter, or wait, to go back to **Tools**. There is no final success message.

Deployrr saves the new IP in two places: as `SERVER_LAN_IP` in the `.env` file in your Docker folder, and in its own settings. You don't need to run **Prerequisites** > **Server IP** afterwards.

:::note[If you used Change Server IP before v6.0.43]
Older versions saved the new IP only in `.env`, not in Deployrr's own settings. Menus and later installs could then use the old IP again. Go to **Prerequisites** > **Server IP**, check that the box shows your current IP, and select **OK** once. If the Dashboard or the Traefik rules files still show the old IP, run **Tools** > **Change Server IP** again and type the old IP in the first box.
:::

### Read the output

First you see `[INFO] Server IP saved: NEW (was OLD)`. Then you see "Updating Deployrr Dashboard services file...", with one of these lines for the `services.yaml` file:

| Line | Meaning |
| --- | --- |
| `[INFO] Updated OLD to NEW in FILE.` | The old IP text was found in the file and the exact address is replaced. If the file held only a longer address, such as `192.168.1.50` for an old IP of `192.168.1.5`, nothing changed. |
| `[INFO] No occurrence of OLD found in FILE.` | The file did not contain the old IP. Nothing changed. |
| `[WARNING] FILE does not exist. No update performed.` | You have no Dashboard installed. |

Then you see "Updating Traefik file providers...". Deployrr checks the `app-*.yml` files in the `appdata/traefik3/rules/HOSTNAME` folder:

| Line | Meaning |
| --- | --- |
| `[INFO] Updated OLD to NEW in FILE.` | One line for each file that held the old IP. |
| `[INFO] No occurrence of OLD found in any app-*.yml file in FOLDER.` | No file held the old IP. |
| `[WARNING] FOLDER does not exist or contains no app-*.yml files. No update performed.` | You have no such files. |

Only files named `app-*.yml` are changed. Other files in the rules folder, for example ones you named differently, are not.

Last, if you added apps with **Tools** > **Dashify** and their entries held the old IP, one more `[INFO] Updated OLD to NEW in FILE.` line names Deployrr's own list of those apps. That way, a later **Tools** > **ReDash** keeps them on the new IP.

"No occurrence" is normal for apps you installed from the Deployrr menu. Their rules files point at the Docker bridge address (usually `172.17.0.1`) and the app's host port, not at your LAN IP. Traefik is not on the app's Compose network, so it reaches the app that way. See [The networks in your Compose files](/using-deployrr/connecting-apps/#the-networks-in-your-compose-files). Files that do hold the old IP are usually ones you made with [Traefikify](/reverse-proxy/traefikify/) and pointed at this server's IP.

### Check the changed files

1. Open the Dashboard services file and look for IPs that should not have changed:

   ```bash
   sudo nano /home/USERNAME/docker/appdata/deployrr-dashboard/config/services.yaml
   ```

2. Compare the rules folder with your backup:

   ```bash
   sudo diff -r /home/USERNAME/docker/appdata/traefik3/rules/HOSTNAME-backup /home/USERNAME/docker/appdata/traefik3/rules/HOSTNAME
   ```

   Every changed line should show the old IP replaced by the new one. Fix any other IP that changed by mistake.

## Fix what the tool does not change

The tool does not touch anything outside the files above. Do these yourself:

- Update the port forwards in your router to point at the new IP.
- Update DNS records that hold the server IP. If you use Hybrid or VPS, this includes the A record.
- Update firewall rules that name the old IP. See [UFW firewall on a VPS](/networking/ufw-firewall-vps/).
- Update bookmarks that use the old IP.
- Update other servers that point at this one. For example, the main server's Traefik may send traffic for a remote app to this server. See [Traefikify](/reverse-proxy/traefikify/) and [Multiple servers on one domain](/reverse-proxy/multi-server-same-domain/).
- Update remote apps you added to the Dashboard by hand.

### Recreate apps that use the server IP

Four apps read the server IP from the `.env` file in their compose files:

- Plex
- Open WebUI
- Paperless-ngx
- BookStack

A running container keeps the old value until you recreate it. For each of these apps you run, go to **Tools** > **Stack Manager** > **Recreate** and pick the app at "Select an app to recreate:". Pick `all` to recreate every app at once. Stack Manager needs a Basic, Plus or Pro license. See [Stack Manager](/using-deployrr/stack-manager/).

## Where Deployrr keeps the server IP

Deployrr keeps the server IP in two places: as `SERVER_LAN_IP` in the `.env` file in your Docker folder, and in its own settings. Each menu changes a different part:

| Menu | What it changes |
| --- | --- |
| **Prerequisites** > **Server IP** | Both copies. No other file. |
| **Tools** > **Change Server IP** | Both copies, plus the old IP in the Dashboard `services.yaml`, the `app-*.yml` rules files and the list of apps you added with Dashify. |
| **Tools** > **.env Editor** | The `.env` copy only. It saves the value in single quotes and moves the variable to the end of `.env`. See [Edit .env and secrets](/using-deployrr/edit-env-and-secrets/). |

So after a change, run **Change Server IP** as in the steps above. Editing `SERVER_LAN_IP` in the `.env` Editor alone leaves the Dashboard, the rules files and Deployrr's own copy on the old IP.

## Check it worked

- In **Tools**, the **Change Server IP** description shows the new IP.
- In **Prerequisites** > **Server IP**, the box is filled in with the new IP. Select **Cancel** to leave it as it is.
- Your apps open in the browser at their usual addresses.
- The links on your [Dashboard](/using-deployrr/dashboard/) work. If a link does not change, refresh the page.
- If an app does not load, [check the Traefik logs](/reverse-proxy/check-traefik-logs/).
