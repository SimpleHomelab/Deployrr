---
title: Generate a sanitized log for support
description: Make a Deployrr log with your domain, username and public IP replaced, check it by hand, and share it safely when you ask for help.
type: how-to
tags:
  - logs
  - support
applies_to: v6.0+
related:
  - support/discord
  - support/diagnostics
  - support/help-menu
  - reverse-proxy/check-traefik-logs
  - getting-started/reset-or-remove-deployrr
further_reading: []
videos:
  - id: OnoKy73b-w4
    start: 904
    title: "Deployrr 5 walkthrough: Generate a sanitized log in Settings"
    note: "Shows Deployrr v5. Menus and steps differ in v6."
last_reviewed: 2026-12-20
status: current
old_paths: []
sources: []
sidebar:
  order: 2
---

When you ask for help, people need to see your logs. This page shows you how to make one log file that Deployrr cleans up for you, and how to check it before you share it.

## Before you start

- Finish **Prerequisites** first, so the log has your full setup. On a new install where Deployrr has no saved settings yet (for example, you haven't started **Prerequisites**), you see "No deployrr_constants file found. Complete required information in main menu". Domain 1 is optional: without it (Local mode), the screen shows "No domain set: skipping domain replacement" and replaces the rest.
- Your server has internet access. Deployrr looks up your public IP online. If the first lookup service gives no IP, you see "Trying alternate method" and it tries a second one.
- You have run Deployrr at least once, so there are logs to collect.

## Steps

1. Start Deployrr from the folder where you want the log saved.

   Deployrr saves the log in the folder you are in when you run `deployrr`.

2. From the main menu, select **Settings**.
3. Select **Logs** ("Generate Sanitized Deployrr Log"). The screen is titled **Sanitized Log for Troubleshooting**.
4. Read the warnings in step 1/4, then press `Y` to continue. Any other key takes you back.
5. Wait for the screen to finish. It collects Deployrr's own log and, if you have one, the Traefik log. Both go into one file.
6. Note the path after `Location:`. The screen ends with "Sanitized log ready for sharing".

Each run makes a new file named `deployrr-log-sanitized-YYYYMMDD_HHMMSS.log`.

To see where this option sits in the menu, watch [Deployrr 5 walkthrough: Generate a sanitized log in Settings at 15:04](https://youtu.be/OnoKy73b-w4?t=904). It shows Deployrr v5, so menus and steps differ in v6.

### If the screen shows an error

- "No deployrr.log or traefik.log found, so there is nothing to sanitize. No file was created.": there are no logs to collect yet. Reproduce your problem, then run **Logs** again.
- "Could not replace ... in the log", followed by "Sanitization failed. Do not share this log": a replacement did not run, so the file still holds private details. The line shows the file's path. Don't share it. Run **Logs** again. If it fails again, check and edit the file by hand as shown below, or delete it.

## What gets replaced

| In the log | Becomes |
| --- | --- |
| Domain 1 | `example.com` |
| Your Linux username | `USERNAME` |
| Your public IP, when it matches the IP Domain 1 points to | `XXX.XXX.XXX.XXX` |
| Your public IP, when it differs (for example Cloudflare proxy is on) or Domain 1 is not set or does not resolve | `CIP.CIP.CIP.CIP` |
| The IP Domain 1 points to, when it differs from your public IP | `RIP.RIP.RIP.RIP` |

Only IPv4 addresses are replaced. IPv6 addresses stay as they are.

Every match is replaced, even inside other words. For example, other words that contain your username change too. This is cosmetic.

:::caution
Deployrr does not replace everything. It leaves Domain 2 and any other domains, local network IPs, your hostname, email addresses, tokens, passwords and API keys. You must check the log yourself before you share it.
:::

### If your public IP is not replaced

If both lookup services fail, step 3/4 shows "Could not find your WAN IP. Check the log for it yourself before sharing." The rest is still replaced. Open the file and remove your public IP by hand.

Before Deployrr v6.0.43, the public IP stayed in the log when Domain 1 was not set (Local mode) or did not resolve, and step 3/4 showed an `[ERROR]` line. If you shared a log from such a setup, check it for your public IP. Update Deployrr to get the fix. See [Update Deployrr](/getting-started/updating-deployrr/).

## Check the log before you share it

The file is owned by root. To edit or delete it, use `sudo`. If you can't open it as your normal user, use `sudo` for that too.

1. Find your public IP and your server's hostname:

   ```bash
   curl -4 ifconfig.me
   hostname
   ```

2. Search the log for your private details. Replace `YOUR_LOG_FILE` with the path you noted. Replace `YOUR_DOMAIN`, `YOUR_PUBLIC_IP` and `YOUR_HOSTNAME` with your own values. The `@` finds email addresses.

   ```bash
   grep -n -i -E "YOUR_DOMAIN|YOUR_PUBLIC_IP|YOUR_HOSTNAME|@" YOUR_LOG_FILE
   ```

3. Search for other secrets:

   ```bash
   grep -n -i -E "token|password|secret|api[_-]?key" YOUR_LOG_FILE
   ```

4. Check for your public IPv6 address. Deployrr doesn't replace IPv6 addresses. This prints your public IPv6, or an error if your server has none:

   ```bash
   curl -6 ifconfig.me
   ```

   If it prints an address, search the log for its first three groups (the parts between the colons), for example `2001:db8:1234`:

   ```bash
   grep -n -i "YOUR_IPV6_START" YOUR_LOG_FILE
   ```

5. Also look for Domain 2 and any other domain you use.
6. If you find anything private, open the file and edit it:

   ```bash
   sudo nano YOUR_LOG_FILE
   ```

   To search inside nano, press `Ctrl+W`. To save and exit, press `Ctrl+X`, then `Y`, then `Enter`.

7. Search again until nothing private is left.

:::note
`CIP` stands for your own public IP and `RIP` for the IP Domain 1 points to. Both are already replaced. When the Cloudflare proxy is on, `RIP` is a Cloudflare address, which is not private. Other IPv6 addresses in the log, such as Cloudflare's, are not private either. Only your own needs removing.
:::

## Share the log

1. Attach the file to your message on Discord. Do not paste it as text. See [Get help on Discord](/support/discord/).
2. When you are done, delete the file if you want:

   ```bash
   sudo rm YOUR_LOG_FILE
   ```

## Check it worked

- The screen showed "Sanitized log ready for sharing", not "Sanitization failed".
- The file exists at the path after `Location:`.
- Your domain shows as `example.com` and your username as `USERNAME`.
- Searching for your public IP, your hostname and the start of your IPv6 address finds nothing.

:::note
**Settings** > **Reset** and **Settings** > **Remove** delete Deployrr's logs. If you may need help, generate a log first. See [Refresh, Reset or Remove Deployrr](/getting-started/reset-or-remove-deployrr/).
:::
