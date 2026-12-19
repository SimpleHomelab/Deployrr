---
title: Use one domain across several servers
description: Run Deployrr on more than one server and reach every app on subdomains of the same domain, with one Traefik on your main server.
type: guide
tags:
  - traefik
  - domain
  - remote-access
applies_to: v6.0+
apps: [jellyfin]
related:
  - reverse-proxy/traefikify
  - apps/home-assistant-behind-traefik
  - using-deployrr/second-app-instances
  - reverse-proxy/check-traefik-logs
  - reverse-proxy/point-root-domain-to-a-dashboard
further_reading:
  - title: "UDMS part 18: adding non-Docker or external apps behind Traefik"
    url: https://www.simplehomelab.com/udms-18-traefik-docker-compose-guide/#Adding_non-Docker_or_External_Apps_Behind_Traefik
  - title: "UDMS part 27: how Traefik TCP passthrough works (manual setup)"
    url: https://www.simplehomelab.com/udms-27-traefik-domain-passthrough/#The_Solution_Traefik_TCP_Passthrough
videos:
  - id: rdqbAr0TFnQ
    start: 421
    title: "Deployrr 5 walkthrough: Local vs Hybrid mode"
    note: "Shows Deployrr v5. Menus and steps differ in v6."
  - id: 6S9PwhAlZUs
    start: 543
    title: "Traefik guide: External apps (HTTP) behind Traefik with a file provider"
    note: "Manual Docker Compose setup. Deployrr does these steps for you; use it to understand what happens."
  - id: rdqbAr0TFnQ
    start: 4242
    title: "Deployrr 5 walkthrough: Domain Passthrough"
    note: "Shows Deployrr v5. Menus and steps differ in v6."
last_reviewed: 2026-12-19
status: current
old_paths: ["/traefik/multi-server-same-domain"]
sources:
  - { type: discord, ref: "https://discord.com/channels/974306760171073556/974314326494171226/1344756299841146984" }
sidebar:
  order: 17
---

You can run Deployrr on several machines and still reach all their apps on one domain, for example `jellyfin.example.com` and `sonarr.example.com`. One server runs Traefik. The others run apps. This guide is for you if you have, say, a storage server and a second server for other apps.

## Overview

You end up with this layout:

| Server | Setup Mode | What it does |
| --- | --- | --- |
| Main server | Hybrid | Runs Traefik, your domain, and your login protection. Your router sends ports 80 and 443 here. |
| Other servers | Local | Run apps. Their apps are open only on your home network. |

The main server's Traefik sends each subdomain to the right machine. You tell it where each app lives with **Traefikify**. The other servers need no domain, no Traefik and no port forwarding.

Your DNS stays as it is. The `*` CNAME record pointing to `@` that Hybrid mode asks for already covers every new subdomain.

To see the two modes explained, watch [Deployrr 5 walkthrough: Local vs Hybrid mode at 7:01](https://youtu.be/rdqbAr0TFnQ?t=421) (shows Deployrr v5; menus differ in v6).

## Before you start

- The main server is set up with a domain, Cloudflare and Traefik Production, and Traefik is running. Follow the [Quick start](/getting-started/quick-start/) if it is not.
- You have a Plus or Pro license on the main server. **Traefikify** and Hybrid mode need it. Local mode works with a Basic, Plus or Pro license.
- On the main server, all **Prerequisites** steps are done and the **Socket Proxy** app is running. **Traefikify** needs both. If something is missing, Deployrr shows a **Requirements Not Met** box that lists it.
- The servers can reach each other on your network. A VPN between sites also works.
- If you want login protection on an app, that auth app (for example Authelia) is already running on the main server.

## Set up the main server

1. In Deployrr, open **Prerequisites**. The current mode shows next to **Setup Mode**.
2. If it shows Local, select **Setup Mode**. The setting switches each time you select it. The **Server Setup Mode** box should say `Hybrid mode ENABLED`.
3. Meet the Hybrid requirements listed in the box and in the [Quick start](/getting-started/quick-start/): a domain, Cloudflare DNS with an A record and a `*` CNAME record, Cloudflare SSL mode set to FULL, and ports 80 and 443 forwarded to this server.
4. Go to **Proxy** > **Proxy Type** and pick Traefik. Switching a server to Local mode clears this choice, so check it if the server was in Local mode before.
5. Set up Traefik with **Proxy** > **Traefik** > **Production** and make sure Traefik is running.

:::caution
Keep the main Traefik on your most reliable server. If this server is off, every app on every server is unreachable from your domain.
:::

## Set up each other server

1. Install Deployrr on the server.
2. Open **Prerequisites** and check the mode next to **Setup Mode**. If it shows Hybrid, select **Setup Mode** once. The box should say `Local mode ENABLED`. In Local mode, apps are open on the internal network only. No reverse proxy, domain name or port forwarding is needed.
3. Install your apps as usual.
4. Open each app in a browser on your network, at `http://SERVER_IP:PORT`. Write down the IP address and the port. You need both next.

## Add each app to the main server's Traefik

Do this on the main server, once for each app on another server. [Put any app behind Traefik with Traefikify](/reverse-proxy/traefikify/) explains every prompt in more detail.

1. In Deployrr, go to **Proxy** > **Traefik** > **Traefikify**.
2. Read the **Traefikify** box and confirm that you want to proceed.
3. Answer the prompts:
   - `Enter a name for the App.`: a lowercase name, for example `jellyfin`
   - `Enter a subdomain for the App.`: the default is the name without hyphens
   - `Host IP Address of the App.`: the IP address of the other server, not the main server
   - `WebUI protocol (http/https) of the App:`: `http` for most apps. Type exactly `http` or `https`.
   - `WebUI port number of the App:`: the port you wrote down
4. At **Pick an Authentication Method**, pick the method you want. Authelia, Authentik, Google OAuth and TinyAuth only show up if they are running on the main server. Basic HTTP Auth and No Authentication are always there. **Skip** means no authentication. [Choose a login method](/reverse-proxy/choose-login-method/) helps you pick.
5. At **Pick an Exposure Method**, pick how you reach the app. In Simple Traefik mode, the only choice is **Both** (internal and external). Advanced mode, under **Proxy** > **Traefik** > **Traefik Mode**, adds **Internal** and **External**. Advanced mode also needs your router to forward ports 80 and 443 to ports 81 and 444 on the main server.
6. If the Deployrr Dashboard is running, Deployrr asks if you want to add the app to it. Say yes to see the app in the Dashboard's **Apps (Remote)** section. See [Set up and maintain the Deployrr Dashboard](/using-deployrr/dashboard/).

Deployrr creates a file named `app-NAME.yml` in `appdata/traefik3/rules/HOSTNAME/` inside your Docker folder. `NAME` is the app name and `HOSTNAME` is the main server's hostname. Traefik picks up the new file on its own, so you don't need to restart it. To see how such a file works when you write it by hand, watch [Traefik guide: External apps (HTTP) behind Traefik at 9:03](https://youtu.be/6S9PwhAlZUs?t=543) (manual Docker Compose setup).

If you see `Connection to http://192.168.1.20:8096 could not be verified`, setup still continues. Your IP address and port will differ. Check the IP address and the port, and see the limits below.

If you made a mistake, run **Traefikify** again with the same name. Deployrr asks if you want to overwrite the file. You can also remove the app with **Un-Traefikify** in the same menu.

## Example: Jellyfin on a second server

Your main server runs Traefik for `example.com`. A second server at `192.168.1.20` is in Local mode and runs Jellyfin.

1. On the second server, open `http://192.168.1.20:8096`. Jellyfin loads. Use the port that your Jellyfin uses if it differs from 8096.
2. On the main server, go to **Proxy** > **Traefik** > **Traefikify** and confirm.
3. Enter these values:
   - Name: `jellyfin`
   - Subdomain: `jellyfin`
   - Host IP address: `192.168.1.20`
   - Protocol: `http`
   - Port: `8096`
4. Pick an authentication method and an exposure method.
5. Open `https://jellyfin.example.com`.

Replace `example.com` and `192.168.1.20` with your own domain and IP address.

If the Jellyfin app on an LG TV or Xbox then shows error -27, see [Jellyfin app on LG webOS TV or Xbox shows error -27](/apps/jellyfin-client-on-lg-webos/).

## Check it worked

1. Open `https://SUBDOMAIN.YOUR_DOMAIN` in a browser. Replace the placeholders with your subdomain and domain.
2. You should see the app, or your login page if you picked an auth method.
3. Turn off Wi-Fi on your phone and open the same address. This tests access from outside your network. Skip this step if you chose **Internal**.

If the page does not load, [read the Traefik logs](/reverse-proxy/check-traefik-logs/) on the main server.

## Limits

- The main server is a single point of failure. If it is down, no app is reachable by its domain name. Apps on other servers still work at their local `IP:PORT` address.
- The main server must reach each other server. A VPN, a different network or a different site all work if the main server can open the app's IP address and port.
- The app's port must be open to the main server. If a firewall runs on the other server, allow the app's port from the main server's IP address.
- Give each other server a fixed IP address, or a DHCP reservation on your router. The IP address is saved in the app's file. If the address changes, the app stops loading until you fix it.

## If the other server runs its own Traefik

Your router can usually send ports 80 and 443 to one machine only. If another server runs its own Traefik for a different domain, use **Domain Passthrough** on the main server instead of **Traefikify**. The main server then hands every request for that domain to the other server.

It needs the same things as **Traefikify**: Prerequisites done, Socket Proxy running, Traefik Production done and Traefik running, and a Plus or Pro license.

### Prepare the other server

1. Set the server up with its own domain, Cloudflare and Traefik Production. Follow the [Quick start](/getting-started/quick-start/).
2. In Cloudflare, point that domain's `A` record and `*` CNAME record to the same public IP address as your main server. Your router sends ports 80 and 443 to the main server, so traffic for both domains arrives there.
3. Do not forward any ports to the other server. It gets its certificates through Cloudflare, so it needs none for that.

**Prerequisites** > **Domain Checks** on the other server tests ports 80 and 443 on your public IP address, and your router sends those to the main server. The first run, before the other server's Traefik is running, passes. If you run it again later, it stops with `Port 80 is reachable but something is already listening on it`. Then turn on Expert mode in **Settings** and answer `Y` when Deployrr asks to override.

### Add the passthrough

Do this on the main server.

1. Go to **Proxy** > **Traefik** > **Domain Passthrough** and confirm the box.
2. Enter a name for the host, for example `synology`. Deployrr makes it lowercase. Use a different host name for each passthrough. Two passthroughs with the same host name clash in Traefik.
3. Enter the other server's IP address on your network, for example `192.168.1.100`.
4. Enter the domain to pass through, for example `example.net`. Deployrr makes it lowercase. Use only letters, digits, dots and hyphens, with at least one dot. A part between dots can't start or end with a hyphen. Otherwise Deployrr stops with `"DOMAIN" is not a valid domain name (for example example.com)`.

All three answers are required. Deployrr saves `domain-DOMAIN.yml` in `appdata/traefik3/rules/HOSTNAME/` in your Docker folder and shows `Passthrough for DOMAIN to IP is set`. `HOSTNAME` is the main server's hostname. Traefik picks the file up on its own, with no restart. If the file exists, Deployrr asks if you want to overwrite it.

The passthrough covers the domain itself and all its subdomains, for example `example.net` and `app.example.net`. It doesn't catch other domains that only contain the same text, such as `myexample.net`.

To remove a passthrough, move that file out of the rules folder. Traefik drops the rule. Keep the file as a backup. There is no menu item for this.

### If you added a passthrough before v6.0.43

Older versions wrote the passthrough rule in an older Traefik format. That rule could catch any address that contained the domain's text, so passing through `lab.net` also caught `mylab.net` and sent your own apps to the other server. Rewrite each passthrough once. The passed-through domain may not load for a moment while you do this.

1. [Back up your Docker folder](/using-deployrr/backups/).
2. Run **Proxy** > **Traefik** > **Domain Passthrough** again with the same host name, IP address and domain, and select **Yes** to overwrite.
3. If Deployrr doesn't ask to overwrite, you probably typed the domain with capital letters the first time, so the old file name has them too. Move the old `domain-*.yml` file out of the rules folder, then run step 2 again.
4. Check the files. Replace `DOCKER_FOLDER` with your Docker folder. This command should print nothing:

   ```bash
   sudo grep -L 'HostSNI(' DOCKER_FOLDER/appdata/traefik3/rules/$(hostname)/domain-*.yml
   ```

   Any file it lists still has the old rule. Run step 2 again for that domain.

To go back, put the old file from your backup back in the rules folder.

:::caution
The passthrough always goes to port 443 on the other server. That port is the Internal entrypoint of its Traefik. In Advanced Traefik mode, Internal apps listen only on 443 and External apps only on 444. If the other server uses Advanced mode, its Internal apps become reachable from the internet and its External-only apps don't load through the passthrough. Keep the other server in Simple mode (**Proxy** > **Traefik** > **Traefik Mode**), where new apps are always Both. Switching modes doesn't change apps you already set to Internal or External. Set those back to Both under **Manage Exposure** before you switch to Simple. If you need Internal-only apps there, protect them with a [login](/reverse-proxy/choose-login-method/) or an [IP allowlist](/reverse-proxy/restrict-access-using-ip-allowlist/).
:::

### Check it worked

1. Turn off Wi-Fi on your phone.
2. Open an app on the other domain, for example `https://APP.example.net`. Replace the placeholders with your own app and domain.
3. You should see the app, served with the other server's certificate.

If it fails, [read the Traefik logs](/reverse-proxy/check-traefik-logs/) on both servers.

### Things to know

- The passthrough does not forward the visitor's address. This is how a plain TCP passthrough works. The other server's Traefik sees connections from the main server, so IP allowlists and CrowdSec there see the main server's address.
- Port 80 is not passed through. The main server redirects `http` requests to `https`, and the browser then connects again on 443, which is passed through.

To see it in use, watch [Deployrr 5 walkthrough: Domain Passthrough at 1:10:42](https://youtu.be/rdqbAr0TFnQ?t=4242) (shows Deployrr v5; menus differ in v6). To understand how the passthrough works underneath, read [UDMS part 27: the Traefik TCP passthrough solution](https://www.simplehomelab.com/udms-27-traefik-domain-passthrough/#The_Solution_Traefik_TCP_Passthrough) (manual setup, background only; follow the steps above in Deployrr v6).

## Next steps

- Put a Home Assistant that runs elsewhere behind Traefik: [Home Assistant behind Traefik](/apps/home-assistant-behind-traefik/).
- Add more apps and link them: [Connect your apps to each other](/using-deployrr/connecting-apps/).
