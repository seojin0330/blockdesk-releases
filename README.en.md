<img src="logo.png" width="96" height="96" alt="">

# Blockdesk

[한국어](README.md)

Blockdesk makes it easy to set up and look after Minecraft Java servers. Keep it running on the computer that hosts the server, and manage it from a browser on that computer, on your phone, or on another computer. It runs on Windows and Linux.

NOT AN OFFICIAL MINECRAFT PRODUCT. NOT APPROVED BY OR ASSOCIATED WITH MOJANG OR MICROSOFT.

**[Download](https://github.com/seojin0330/blockdesk-releases/releases/latest)** (Windows, Linux preview)

![The Blockdesk overview page](screenshot.jpg)

## What it does

- Creates Paper, Purpur, Fabric and vanilla servers, and downloads the right Java for each version
- Start, stop, restart, live console, and charts for CPU, memory and TPS
- A record of the tunnel ping: the address for your friends is tried every 15 seconds, so you can see when it was slow or cut off in the past week. You can add other addresses to compare
- See who is online; allow list, operators, kick, ban, and a fresh start for one player
- Backups and restore; backups, restarts and commands on a schedule; a second copy in another folder
- Find and install plugins and mods, check for updates, go back to the previous version if one misbehaves
- Change the server version, with an automatic backup first
- Help with letting friends in: a game tunnel (KairoLab, needs an invite code), opening a router port, or playit.gg
- Manage several computers on one screen, for example a Linux server from Windows
- A pixel landscape for each server: day when it is on, night when it is off, with the people who are online standing in it
- Separate accounts with their own permissions, Korean and English, a layout for phones

## Install on Windows

1. Download the `windows-x64` file from https://github.com/seojin0330/blockdesk-releases/releases/latest, unzip it and run `blockdesk.exe`.
2. If "Windows protected your PC" appears, choose More info, then Run anyway. It appears because the program does not carry a paid signature yet. `SHA256SUMS.txt` lets you check the file you downloaded.
3. Your browser opens. Create an account and choose Create a server.

Blockdesk keeps its files and your servers in the `Blockdesk` folder in your user folder. The Blockdesk icon near the clock opens the page again. Closing Blockdesk from that icon leaves the game servers running.

To start with the computer, turn on "Start Blockdesk with the computer" in Settings (top right), General, and turn on "Start this server with the computer" in each server's settings.

## Install on Linux

The Linux version is still a preview. It needs a 64-bit Linux with systemd, such as Ubuntu or Debian. Download the `linux-x64` file from the same page (`linux-arm64` for ARM computers such as a Raspberry Pi) and run this as the normal user that should own the game servers.

```sh
tar xzf blockdesk-*-linux-x64.tar.gz
cd blockdesk-*-linux-x64
./install.sh
```

On a machine without a screen you do not need an account there. Connect it to another computer instead:

```sh
blockdesk pair
```

Paste the code into Blockdesk on the other computer, under Settings (top right), Computers. If the two are in different places, connect them with a VPN such as Tailscale first.

If they cannot connect, a firewall on the Linux machine may be in the way. On Ubuntu, `sudo ufw allow 6180/tcp` opens the port of Blockdesk and `sudo ufw allow 25565/tcp` the port of the game.

## Get a new version

In Settings (top right), General, choose Check for updates. If there is a new version, Blockdesk downloads it and switches to it while your game servers stay on.

Blockdesk looks for a new version when it starts and once a day, and shows "New version" at the top of the page when there is one. It never installs anything by itself. To stop it from looking, turn off "Tell me about new versions" in the same place.

## Use it from other devices

At first Blockdesk opens only on the computer it runs on. To use a phone on the same Wi-Fi, turn on "Open from other devices" in Settings (top right), General. The address starts with `https://` and shows a certificate warning the first time, because Blockdesk made the certificate itself.

Do not open the panel's port (6180 by default) to the internet on your router. Use the website below or a VPN to manage it from outside.

### Manage it from the website (being tried out)

Make a code under Settings, General, Connect to the website, and enter it at [blockdesk.my.id](https://blockdesk.my.id). You then get the same page anywhere, without an open port. It needs a KairoLab account with two-step sign-in, and only approved accounts can use it for now.

The account that enters the code can manage every server and file, so keep the code to yourself. To stop, choose Disconnect in the same place.

## Backups

Backups are ordinary zip files in `Blockdesk/backups`. You can open them without Blockdesk. If the computer breaks, they are gone with it, so enter an external drive or a synced cloud folder under "Also copy to another folder" on the server's Backups page.

## If you forget your password

Windows: press `Win + R` and enter this, with your Blockdesk account name at the end.

```
"%USERPROFILE%\Blockdesk\app\blockdesk.exe" reset-password name
```

Linux: `blockdesk reset-password name`

## Remove it

- Windows: turn off autostart in Settings (top right), General, turn off all servers, close Blockdesk from its icon, then delete the `Blockdesk` folder in your user folder and the shortcuts. Your worlds and backups are in that folder, so move them first if you need them.
- Linux: turn off all servers, run `sudo blockdesk service remove`, then delete `~/Blockdesk` and `/usr/local/bin/blockdesk`.

## What Blockdesk connects to

It sends no usage data or statistics. Apart from looking for new versions and measuring the tunnel ping, it connects only when you use a feature that needs it.

| When | Where |
| --- | --- |
| Creating a server, changing its version | papermc.io, purpurmc.org, fabricmc.net, mojang.com |
| Downloading Java | adoptium.net, github.com |
| Finding plugins and checking for updates (sends hashes of the installed files) | modrinth.com |
| Looking up a player who is invited while the server is off | mojang.com |
| When you choose Ask the router | your router, ipify.org |
| You connected the game tunnel (while that server is on, players come in through it) | tunnel.kairolab.kr, relay.kairolab.kr |
| When you choose Test from outside (sends the server address) | mcsrvstat.us |
| When you connected it to the website (stays connected while Blockdesk is on; what you see there passes through it) | blockdesk.my.id, sso-api.kairolab.kr |
| While the server is on and an address for your friends is saved (measures the ping every 15 seconds) | that address, and any others you added to the ping record |
| Looking for a new version (at the start and once a day, can be turned off), and when you choose Check for updates or Update | github.com |

## Problems and wishes

Please open an [issue](https://github.com/seojin0330/blockdesk-releases/issues). Leave out passwords, your IP address and connection codes.

This repository holds only the downloads and this guide. The licences of the software and fonts inside Blockdesk are in `licenses.txt` in each download.
