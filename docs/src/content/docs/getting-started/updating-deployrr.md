---
title: Update Deployrr
description: Update Deployrr to the latest version with one command, or from the prompt at startup, and know what to expect on screen.
type: how-to
tags:
  - updates
  - install
applies_to: v6.0+
related:
  - getting-started/install-errors
  - getting-started/quick-start
  - support/discord
  - getting-started/videos-and-guides
  - getting-started/reset-or-remove-deployrr
further_reading:
  - title: Deployrr changelog
    url: https://github.com/SimpleHomelab/Deployrr/blob/main/CHANGELOG.md
last_reviewed: 2026-12-20
status: current
old_paths: ["/deployrr/updating-deployrr"]
sidebar:
  order: 10
---

You can update Deployrr with one command, or say yes when Deployrr offers an update as it starts.

This page updates Deployrr itself. To update your apps, see [Update your apps](/using-deployrr/update-apps/).

## Before you start

- Deployrr v6 is installed. If not, follow the [Quick start](/getting-started/quick-start/).
- Your server is online.
- `sudo` is installed and your user can use it. Deployrr needs it to start and to update. See [Create a regular user with sudo rights](/getting-started/install-errors/#create-a-regular-user-with-sudo-rights).
- `wget` is installed. Deployrr needs it to start and to check for updates. See [Deployrr needs wget](#deployrr-needs-wget).
- To see which version you run, open **Help** from the main menu and read **Your Version**. See [Help menu](/support/help-menu/#check-your-version).

:::caution
A new version can include changes that need you to reinstall an app or edit your setup. Read the [changelog](https://github.com/SimpleHomelab/Deployrr/blob/main/CHANGELOG.md) before you update.

Deployrr v5 cannot be updated to v6 with these steps. v6 needs a fresh install. See [Move from Deployrr v5 to v6](/getting-started/move-from-v5/). If you are still on v4, see the archived [v4 to v5 migration](/archive/v4-to-v5-migration/) steps. If you still run Deployarr (the old name), see [Migrate from Deployarr to Deployrr](/archive/deployarr-to-deployrr/).
:::

## Update with the command

1. Open a terminal on your server as your normal user.
2. Run this command, without `sudo` in front. Deployrr asks for your password when it needs it.

   ```bash
   deployrr update
   ```

3. Deployrr starts up first. If a newer version is out, you see the startup update prompt from [Update when Deployrr offers it](#update-when-deployrr-offers-it). Press Enter to go on to the updater. If you type `y` there, Deployrr exits instead and shows the npx command.
4. The **Deployrr CLI Updater** screen shows your **Local Version**, the **Latest Version** and the **Install Method** (`npx` or `curl`).
5. Wait while the update runs. It uses the same method you used to install Deployrr and prints the command it runs. If Deployrr can't tell how it was installed, it uses the `curl` installer.

If you already have the latest version, Deployrr shows `Deployrr is already up-to-date (v...)` and asks:

```text
Would you like to force reinstall Deployrr anyway? (y/N):
```

- To reinstall anyway, type `y` and press Enter.
- To cancel, press Enter. Deployrr shows `Update cancelled.`

## Update when Deployrr offers it

When a newer version is out, Deployrr tells you as it starts:

```text
You are running version X. There is a newer version: Y.
Update to vY using npx? Press Y/y to exit and update, or any other key to continue:
```

1. Type `y` and press Enter. Deployrr exits and shows `Exiting. Please run: sudo npx @simplehomelab/deployrr@latest`.
2. Run that command:

   ```bash
   sudo npx @simplehomelab/deployrr@latest
   ```

To skip the update, press Enter instead. Deployrr shows `Continuing with v...` and opens as usual.

:::note
This prompt always suggests the `npx` command, even if you installed with `curl`. If you installed with `curl`, use `deployrr update` instead. It keeps your install method. If you run the npx command anyway, your install method becomes `npx`. See [npx or curl](#npx-or-curl-switch-your-install-method).
:::

## Run the installer again

`deployrr update` runs your original install command for you. If it doesn't work, you can run that command yourself.

If you installed with npx:

```bash
sudo npx @simplehomelab/deployrr@latest
```

If you installed with curl:

```bash
sudo bash -c "$(curl -fsSL https://files.deployrr.app/install.sh)"
```

Running the install command again also gets you the latest program files when Deployrr is already installed. It downloads the current version and installs it over the old one. With npx you see something like this:

```text
Deployrr Installer
Installing app files...
Downloading Deployrr v6.0 (x86_64)...
...
Run: deployrr
```

npm may also print its own `New major version of npm available` notice. You can ignore it. When you see `Run: deployrr`, start Deployrr with `deployrr`.

You also need this after **Settings** > **Reset**, which deletes the Deployrr program. See [Refresh, Reset or Remove Deployrr](/getting-started/reset-or-remove-deployrr/).

## npx or curl: switch your install method

Both installers download the same Deployrr program into `/opt/deployrr` and link the `deployrr` command. They differ in what they need and in what `deployrr update` runs later:

| Install method | Needs | `deployrr update` runs |
|---|---|---|
| `npx` | Node.js, npm and `curl` | `sudo npx -y @simplehomelab/deployrr@latest` |
| `curl` | `curl` | the curl installer |

If Node.js and npm are already on your server, either works. If not, the curl installer saves you from installing them. If you plan to remove Node.js, switch to curl first, or `deployrr update` fails with `sudo: npx: command not found`.

The installer you ran last sets your install method. The updater screen shows it as **Install Method**. To switch, run the other installer once:

- **To curl**: run the curl command from [Run the installer again](#run-the-installer-again). Nothing else is needed.
- **To npx**: install Node.js and npm first. Check that `sudo npx --version` prints a version number. Then run the npx command from [Run the installer again](#run-the-installer-again).

Then run `deployrr update`. The updater screen shows the new **Install Method**. If you are already on the latest version, press Enter to skip the reinstall.

Switching does not stop, change or remove your running apps or your Docker folder.

## If the update fails

Find the message you see, then follow the fix.

`deployrr update` runs Deployrr's normal startup before the updater. So a problem that stops Deployrr from starting also stops the update.

### "Could not check for updates" or "Problem with some dependencies"

As Deployrr starts, it looks up the latest version online. If that fails, you see:

```text
Could not check for updates (network error). Continuing...
```

Deployrr then downloads the files it needs to run. If that fails too, it stops with `Problem with some dependencies` and never reaches the updater. If you see only the first message and Deployrr opens, only the version check failed.

When you run `deployrr update`, the updater looks up the version once more. If that fails, it shows `Could not retrieve latest version information. Please check your internet connection.` and stops.

Check these causes in order.

#### Deployrr needs wget

Deployrr needs `wget` and `tar`. The Prerequisites > Packages step does not install them. Ubuntu and Debian usually have them already. Minimal installs may not.

If one is missing, Deployrr stops as it starts with `Deployrr needs these commands, which are not installed:` and shows the command to install them. Run that command, then run `deployrr update` again. See ["Deployrr needs these commands"](/getting-started/install-errors/#deployrr-needs-these-commands-which-are-not-installed).

Versions before v6.0.43 don't check for `wget` first. A missing `wget` then shows the messages above even when your internet works. Check with `command -v wget`: if it prints nothing, install it with `sudo apt install wget` (Debian and Ubuntu), `sudo dnf install wget` (Fedora and the RHEL family) or `sudo pacman -S wget` (Arch).

#### Your server is offline or can't resolve names

Test the connection with either command:

```bash
ping -c 3 registry.npmjs.org
```

```bash
curl -I https://registry.npmjs.org
```

If both fail, fix your server's network or DNS first. See [No internet on the server or in containers after setup](/docker/no-internet-in-containers/).

#### Something on your network blocks the lookup

A firewall or a DNS blocker such as Pi-hole can block `registry.npmjs.org` or `files.deployrr.app`. Allow both, then run `deployrr update` again.

#### Deployrr's server is down for a short time

`Problem with some dependencies` can also mean Deployrr's own server is down for maintenance. Wait a few minutes and try again.

### "Update failed."

`deployrr update` prints the install command after `Running:`. `Update failed.` means that command ended with an error. The reason is in the lines printed above `Update failed.`. Find your line in this list.

- `Required command not found: curl`: see [Required command not found](/getting-started/install-errors/#required-command-not-found-curl).
- `sudo: npx: command not found`: see below.
- `Unsupported architecture`: see [Unsupported architecture](/getting-started/install-errors/#unsupported-architecture).
- `Failed to download binary` or `Download failed`: see [Failed to download binary](/getting-started/install-errors/#failed-to-download-binary-or-download-failed).

For any other message, see [Install errors](/getting-started/install-errors/).

#### "sudo: npx: command not found"

You installed with npx, and `sudo` can no longer find `npx`, for example because you removed Node.js and npm. To fix it, run the curl installer once:

```bash
sudo bash -c "$(curl -fsSL https://files.deployrr.app/install.sh)"
```

The curl installer saves curl as your install method. After that, `deployrr update` uses curl. The updater screen shows `Install Method: curl`.

:::note
The curl installer only downloads the Deployrr program into `/opt/deployrr`, links the `deployrr` command and saves the version and install method. It does not stop, change or remove your apps or the Docker folder.
:::

### After you fix the cause

Run the update again:

```bash
deployrr update
```

If you are already on the latest version, Deployrr asks if you want to force a reinstall. See [Update with the command](#update-with-the-command).

If it still fails, ask on [Discord](/support/discord/). Include the lines printed above `Update failed.`. Remove your domain and other personal details first.

## Check it worked

- After `deployrr update`, you see `Deployrr has been updated successfully!` and then `Restarting Deployrr...`. Deployrr opens again on its own.
- If you see `Update failed.`, `Could not retrieve latest version information. Please check your internet connection.` or `Problem with some dependencies`, see [If the update fails](#if-the-update-fails).
- If Deployrr shows `Could not check for updates (network error). Continuing...` as it starts and then opens, it could not check for a new version. See [If the update fails](#if-the-update-fails) to fix it.
