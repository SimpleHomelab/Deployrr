---
title: Read the Traefik logs
description: Find and follow the Traefik logs, spot certificate and routing errors, change the log level, and keep the files from filling your disk.
type: how-to
tags:
  - traefik
  - logs
  - remote-access
  - shell
apps:
  - traefik
  - dozzle
  - traefik-error-log
  - traefik-access-log
applies_to: v6.0+
related:
  - using-deployrr/bash-aliases
  - apps/home-assistant-behind-traefik
  - host/change-hostname
  - apps/theme-park-configuration
  - support/discord
further_reading:
  - title: "UDMS part 18: Learn to read Traefik logs"
    url: "https://www.simplehomelab.com/udms-18-traefik-docker-compose-guide/#Learn_to_Read_Logs"
videos:
  - id: KMZIyoZ3jWM
    start: 2723
    title: "Traefik 3 guide: Following traefik.log during staging"
    note: "Manual Docker Compose setup. Deployrr does these steps for you; use it to understand what happens."
  - id: KMZIyoZ3jWM
    start: 2114
    title: "Traefik 3 guide: Traefik logging options and log level"
    note: "Manual Docker Compose setup. Deployrr does these steps for you; use it to understand what happens."
last_reviewed: 2026-12-17
status: current
old_paths: ["/traefik/check-traefik-logs"]
sources: []
sidebar:
  order: 8
---

Traefik is the reverse proxy that sends web traffic to your apps. When an app does not load, or a certificate fails, the Traefik logs usually say why. This page shows where the logs are, how to read them, how to make them more or less detailed, and how to keep them from filling your disk.

## Before you start

- Deployrr is installed and Traefik is set up.
- You can open a terminal on your server.
- Optional: turn on the [Deployrr bash aliases](/using-deployrr/bash-aliases/). This page uses `cdd`, `traefiklogs` and `dcrec`.

## Steps

### Find the log files

Traefik writes two files:

| File | What is in it |
| --- | --- |
| `traefik.log` | Traefik's own messages: startup, certificate requests, routing and middleware errors. |
| `access.log` | One line for each request that Traefik handled, filtered by status code. |

They are in the `logs/HOSTNAME/traefik/` folder inside your Docker folder. `HOSTNAME` is your server's hostname. Deployrr recommends `/home/YOUR_USER/docker` as the Docker folder, but you choose it in **Prerequisites**, so yours may be elsewhere.

1. Go to your Docker folder.

   ```bash
   cdd
   ```

   Without the aliases, use `cd YOUR_DOCKER_FOLDER`. Replace `YOUR_DOCKER_FOLDER` with the path to your Docker folder.

2. List the log files.

   ```bash
   ls -lh logs/$HOSTNAME/traefik/
   ```

   Bash fills in `$HOSTNAME` for you. You should see `traefik.log` and `access.log`.

:::note
Deployrr sets Traefik to write its messages to the two files above. Read the files, not `docker logs traefik`.
:::

When you run **Proxy** > **Traefik** > **Production** (Setup Traefik Production), Deployrr renames the old log to `traefik_staging.log` and starts a new `traefik.log`. Since v6.0.43, **Proxy** > **Traefik** > **Preparation** also sets up log rotation for both files. See [Keep the log files small](#keep-the-log-files-small) below, and [Free up disk space used by Docker](/docker/free-disk-space/) for other things that fill your disk.

### Follow the Traefik log live

1. Run the alias:

   ```bash
   traefiklogs
   ```

   Or run the same thing yourself from your Docker folder:

   ```bash
   tail -f logs/$HOSTNAME/traefik/traefik.log
   ```

2. Open the app or page that fails in your browser.
3. Watch for new lines.
4. Press `Ctrl+C` to stop.

If you see `Permission denied`, put `sudo` in front of the command.

To see the log followed during a first certificate request, watch [Traefik 3 guide: following traefik.log during staging at 45:23](https://youtu.be/KMZIyoZ3jWM?t=2723) (manual Docker Compose setup; Deployrr does these steps for you).

### Follow the access log live

There is no alias for the access log. Run this from your Docker folder:

```bash
tail -f logs/$HOSTNAME/traefik/access.log
```

Traefik keeps access log lines in a buffer of 100 lines before it writes them to the file. New requests can show up late, or in a batch. Load the page a few times if nothing appears.

The access log skips most successful requests. It records status codes 204 to 299, 400 to 499 and 500 to 599. A normal `200` response is not logged.

### What to look for

Search the log for a word instead of reading everything. For example, to show the last certificate lines:

```bash
grep -i acme logs/$HOSTNAME/traefik/traefik.log | tail -n 20
```

| Where | What you see | What it usually means |
| --- | --- | --- |
| `traefik.log` | Lines with `acme` or `certificate` and the word `error` | Traefik could not get or renew a Let's Encrypt certificate. See [Traefik can't get a Let's Encrypt certificate](/reverse-proxy/certificate-errors/). |
| `traefik.log` | A message that a middleware does not exist or cannot be found | A router uses a middleware name that Traefik does not know. Check the spelling in the app's Traefik file. |
| `traefik.log` | Messages about a router or service for one app | The app's Traefik file has a mistake. See the note below the table. |
| `access.log` | A `404` for your app's address | Traefik found no router for that address. The address in the app's Traefik file does not match what you typed. See [Open a dashboard at your root domain](/reverse-proxy/point-root-domain-to-a-dashboard/) for how the `rule:` line sets the address. |
| `access.log` | A `502` for your app's address | Traefik found the router but could not reach the app. The app may be stopped, still starting, or on the wrong port. |

Each app's Traefik file is `app-APPNAME.yml` in the `appdata/traefik3/rules/HOSTNAME/` folder inside your Docker folder. A few apps, such as Traefik itself, OAuth and Authelia, use labels in their file in `compose/HOSTNAME/` instead.

:::caution[Browser says the certificate is not trusted]
Until you run **Proxy** > **Traefik** > **Production** (Setup Traefik Production), Traefik gets test certificates from the Let's Encrypt staging server. Browsers don't trust them. That is expected. Run the production setup when your test works.
:::

For a `502`, check that the app is running:

```bash
dpss
```

For a checklist that starts from the `404`, `502` or `Gateway Timeout` you see, read [One app behind Traefik shows 404, 502 or Gateway Timeout](/reverse-proxy/app-404-or-502/).

To understand how the logs and common errors fit together, read [UDMS part 18: Learn to read Traefik logs](https://www.simplehomelab.com/udms-18-traefik-docker-compose-guide/#Learn_to_Read_Logs) (manual setup; folder names differ from Deployrr).

### Change the log level

`DEBUG` is the most detailed level. It is good while you set things up, but it makes `traefik.log` grow fast. Deployrr sets the level for you:

- **Proxy** > **Traefik** > **Staging** and **Production** switch Traefik to `DEBUG` while they request a certificate. Deployrr reads the certificate progress from those lines.
- At the end, **Production** sets `INFO`. After **Staging** alone, Traefik stays on `DEBUG` until you run **Production**.

If you ran **Production** before v6.0.43, Traefik is still on `DEBUG`. Use the steps below to set `INFO` yourself. To check the level Traefik runs with now:

```bash
sudo docker inspect traefik --format '{{.Args}}' | grep -o 'log.level=[A-Z]*'
```

The levels, from most to least detail, are `DEBUG`, `INFO`, `WARN`, `ERROR`, `FATAL` and `PANIC`.

1. Open Traefik's compose file in your Docker folder:

   ```bash
   cdd
   nano compose/$HOSTNAME/traefik.yml
   ```

   If your editor is not nano, use the one you prefer.

2. Find the line that starts with `- --log.level=`. It has a note after it that lists the levels:

   ```yaml
   - --log.level=DEBUG
   ```

3. Change only the level word, for example `DEBUG` to `INFO`. Leave the note after it as it is.

4. Save the file.
5. Recreate Traefik so it reads the change:

   ```bash
   dcrec traefik
   ```

   Without the aliases, run:

   ```bash
   sudo docker compose --profile all -f YOUR_DOCKER_FOLDER/docker-compose-HOSTNAME.yml up -d --force-recreate --remove-orphans traefik
   ```

   Replace `YOUR_DOCKER_FOLDER` and `HOSTNAME` with your own values.

Recreating Traefik drops web connections for a few seconds. Nothing is lost. To go back to `DEBUG` for troubleshooting, change the word back and recreate Traefik again. The next **Staging** or **Production** run sets the level again as described above.

### Keep the log files small

Check how much space the logs use. Run this from your Docker folder:

```bash
sudo du -sh logs/$HOSTNAME/traefik/*
```

The `dlogsize` alias doesn't help here. It shows the size of Docker's own container logs, not these files.

The `DEBUG` level fills `traefik.log` fastest, so [change the log level](#change-the-log-level) to `INFO` first if your setup is still on `DEBUG`.

#### Log rotation set up by Deployrr

Since v6.0.43, **Proxy** > **Traefik** > **Preparation** adds a rule for `logrotate`, the standard Linux tool that renames and compresses log files on a schedule. The rule is in `/etc/logrotate.d/deployrr-traefik` and covers `traefik.log` and `access.log`:

- Each file starts fresh every week, or sooner if it is over 100 MB when logrotate runs. On Ubuntu and Debian, logrotate runs once a day.
- Four old copies are kept: `traefik.log.1`, then compressed `traefik.log.2.gz` and so on. Older copies are deleted. `access.log` works the same way.
- Traefik keeps writing to the same file, so you don't need to restart it.

Preparation shows `Log rotation set up: /etc/logrotate.d/deployrr-traefik (weekly or at 100 MB, 4 kept)` when it adds the rule.

- **You set up Traefik before v6.0.43:** run **Proxy** > **Traefik** > **Preparation** again to add the rule. A rerun writes some Traefik files again, so read [What overwrites or deletes your changes](/using-deployrr/what-overwrites-your-changes/) first.
- **Preparation says `logrotate is not installed, so Traefik's logs won't be rotated.`:** install the `logrotate` package with your system's package manager. On Arch, also run `sudo systemctl enable --now logrotate.timer`. Then run **Preparation** again.
- **You added `/etc/logrotate.d/traefik-access` from an older version of this page:** delete it with `sudo rm /etc/logrotate.d/traefik-access`. Deployrr's rule now covers `access.log`, and two rules for the same file make logrotate report an error.

To check the rule without changing anything:

```bash
sudo logrotate -d /etc/logrotate.d/deployrr-traefik
```

The output should name both files and show no `error:` lines.

`traefik_staging.log` is not rotated. It is the old log from before the production setup, and nothing writes to it any more. Once your apps open with a trusted certificate, you can delete it with `sudo rm logs/$HOSTNAME/traefik/traefik_staging.log`. You can't get it back after that.

### Read the logs in Dozzle

If you prefer a web page to the terminal, you can read both files in Dozzle. These apps need all **Prerequisites** steps done and **Proxy** > **Traefik** > **Production** (Setup Traefik Production) done. If something is missing, Deployrr shows a **Requirements Not Met** box that lists it.

Install each app from **Apps** > **Browse Apps**: select the app, then choose **Install**.

1. Install **Dozzle** if you do not have it yet. It needs the **Socket Proxy** app.
2. Install **Traefik Error Log for Dozzle**. It shows `traefik.log`.
3. Install **Traefik Access Log for Dozzle**. It shows `access.log`.
4. Open Dozzle and pick `traefik-error-log` or `traefik-access-log` in the container list.

When an install finishes, Deployrr shows `Traefik Error Logs should now be available on Dozzle.` or `Traefik Access Logs should now be available on Dozzle.`

## Check it worked

- `ls -lh logs/$HOSTNAME/traefik/` lists both files, and `traefik.log` is not empty.
- `traefiklogs` prints lines, and new lines appear when you open one of your apps.
- After a log level change, `traefik.log` grows more slowly or fills with fewer detail lines.
- `sudo docker inspect traefik --format '{{.Args}}' | grep -o 'log.level=[A-Z]*'` shows the level you expect.
- `ls /etc/logrotate.d/deployrr-traefik` shows the rotation rule. After the first rotation, `traefik.log.1` and `access.log.1` appear next to the logs.

## Common problems

- **The folder or files are missing.** Check that you used your own hostname and Docker folder. If you changed the hostname, see [Change the hostname](/host/change-hostname/).
- **`traefiklogs` says `command not found`.** Turn on the aliases, then open a new terminal. See [Bash aliases](/using-deployrr/bash-aliases/).
- **The log is too big to read.** Lower the log level, or search with `grep` as shown above.
- **The logs fill your disk.** See [Keep the log files small](#keep-the-log-files-small).
- **The log shows a certificate error.** See [Traefik can't get a Let's Encrypt certificate](/reverse-proxy/certificate-errors/) for the fix for each error. For `unable to obtain ACME certificate` behind a firewall that filters DNS, also see [Traefik staging fails on OPNsense](/networking/opnsense-conflict/).
- **Traefik never starts and Deployrr says `Timed out. Could not verify if Traefik is running.`** The log file may not exist yet. See [Deployrr times out waiting for a container to start](/docker/waiting-for-container/).
