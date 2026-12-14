# PocketDesk Relay

[中文](README.md)

[PocketDesk](https://www.lifedever.com/PocketDesk/en/) lets you view and control your own computer from an iPhone or iPad. On the same Wi-Fi, the phone connects to the computer directly. On different networks, it connects through the **relay service**: when a direct connection is possible, the relay only helps the devices exchange addresses and the screen never passes through the server; when it isn't, the relay forwards the encrypted traffic.

The relay service runs on **your own server**, installs with one command, and never goes through PocketDesk's or anyone else's servers. This repository is its complete source: the install script, the Docker image build files and the build workflow.

- [Connections](#connections)
- [Privacy and security](#privacy-and-security)
- [Setup guide](#setup-guide): [Prepare a server](#step-1-prepare-a-server) · [Install](#step-2-install) · [Add to PocketDesk](#step-3-add-to-pocketdesk) · [Check that it works](#step-4-check-that-it-works)
- [Use a computer as a relay](#use-a-computer-as-a-relay)
- [Maintenance](#maintenance): [Commands](#commands) · [Update](#update) · [Change the address](#change-the-address) · [Uninstall](#uninstall)
- [FAQ](#faq)
- [Verify the image](#verify-the-image) · [Build from source](#build-from-source) · [What gets installed](#what-gets-installed) · [How it works](#how-it-works) · [Credits and license](#credits-and-license)

## Connections

| Connection | When | Through the server |
|---|---|---|
| Local Network | Phone and computer on the same Wi-Fi connect directly | No |
| Remote Direct | On different networks, the devices exchange addresses through the relay service, then connect directly | Only to set up |
| Remote Relay | When a direct connection isn't possible (some office or cellular networks), the relay service forwards the traffic | Yes, end-to-end encrypted |

The top of the remote screen shows the current connection. Most home broadband and cellular networks have public IPv6, so a direct connection usually works.

## Privacy and security

- **The server can't see content**: the screen, keyboard and mouse input, files and clipboard are end-to-end encrypted between phone and computer; the server can't read them when it forwards traffic
- **What the server does see**: which devices have joined (device names, public addresses, when they're online) and how much traffic it forwards. This stays on your own server
- **Your data stays on your server**: no analytics, no reporting; the relay service doesn't connect to PocketDesk's or any third party's servers
- **No one can impersonate your server**: computers and phones check the server's identity against the certificate fingerprint and public key in the server info
- **A device key alone can't control a computer**: joined devices can only reach PocketDesk's connection ports, and every connection still goes through PocketDesk's own device verification and encryption
- **Open source, verifiable image**: this repository is the complete source; the Docker image is built from it by GitHub Actions with build provenance, see [Verify the image](#verify-the-image)

The server info contains the **admin key**. Anyone who has it can manage the relay (add and remove devices), so paste it only on your own computers and don't share it. If it leaks, run `sudo pocketdesk-relay uninstall --purge` and install again to get a new one.

## Setup guide

### Step 1: Prepare a server

- **System**: a Linux server with a public IP and systemd: Ubuntu 20.04, Debian 11, CentOS / Rocky 8 or later; x86_64 or arm64
- **Hardware**: 1 CPU and 1 GB of memory are enough. A server close to where you use it has lower latency. The install script compiles a program on the first install; with less than 1 GB of memory, add swap first. Docker doesn't compile anything
- **Bandwidth**: traffic goes through the server only when a direct connection isn't possible; the remote screen uses about 2–6 Mbps, almost nothing when the screen is still
- **Ports**: in your cloud provider's console, open three **inbound** ports in the **security group** (firewall):

  | Port | Protocol | Used for |
  |---|---|---|
  | 50080 | TCP | Control service |
  | 50443 | TCP | Relay forwarding |
  | 3478 | UDP | Direct-connection discovery (STUN) |

  If ufw or firewalld is running on the server, the install script opens these ports itself; the cloud provider's security group has to be changed in its console.

> **Note**: some cloud providers don't allow traffic forwarding on lightweight server plans. Check the terms of service before installing.

### Step 2: Install

Use either method.

#### Option 1: Install script

Log in to the server and run:

```bash
curl -fsSL https://www.lifedever.com/PocketDesk/relay/install.sh | sudo bash
```

When installation finishes, the terminal shows the **server info** (a line starting with `pocketdesk://relay?`), which you need in step 3. The first install compiles a program and takes a few minutes. You can show it again any time with `sudo pocketdesk-relay info`.

The script detects the public IP automatically. If the result is wrong, specify it with `--address` and run again:

```bash
curl -fsSL https://www.lifedever.com/PocketDesk/relay/install.sh | sudo bash -s -- --address <PUBLIC_IP>
```

To read the script before running it, download it first:

```bash
curl -fsSL https://www.lifedever.com/PocketDesk/relay/install.sh -o install.sh
less install.sh          # the same file as install.sh in this repository
sudo bash install.sh
```

Options:

| Option | Default | Description |
|---|---|---|
| `--address <IP>` | detected | Public IP of the server (IPv4 or IPv6; domain names aren't supported yet) |
| `--control-port <port>` | 50080 | TCP port of the control service |
| `--relay-port <port>` | 50443 | TCP port for forwarding |
| `--stun-port <port>` | 3478 | UDP port for direct-connection discovery |
| `--mirror <prefix>` | none | Mirror prefix for downloading files from GitHub, for servers with slow access to GitHub. If the download fails, the script builds from source instead |

If you change a port, change the open ports in the security group to match.

#### Option 2: Docker

If Docker is installed on the server, you can run the image `ghcr.io/lifedever/pocketdesk-relay` (linux/amd64, linux/arm64) instead: it adds no services or users to the system and compiles nothing on the server. In an empty directory, run:

```bash
curl -fsSLO https://www.lifedever.com/PocketDesk/relay/docker-compose.yml   # the same as docker/docker-compose.yml in this repository
docker compose up -d
docker exec pocketdesk-relay pocketdesk-relay info
```

The last command waits until the relay service has started (the first start detects the public IP and creates certificates, a few seconds) and then shows the server info. Without docker compose:

```bash
docker run -d --name pocketdesk-relay --restart unless-stopped --network host \
  -v pocketdesk-relay:/data ghcr.io/lifedever/pocketdesk-relay
docker exec pocketdesk-relay pocketdesk-relay info
```

- The container must use the host network (`network_mode: host` / `--network host`): direct-connection discovery needs the real addresses, IPv6 included
- Environment variables (all optional; when set, they apply on every start): `PD_ADDRESS` (public IP, detected by default; when set, the `address` command can't change it), `PD_CONTROL_PORT`, `PD_RELAY_PORT`, `PD_STUN_PORT`
- Configuration, certificates, keys and device registrations live in the volume `pocketdesk-relay` (`/data` in the container). The server info stays the same after you recreate the container or update the image

### Step 3: Add to PocketDesk

| Device | What to do |
|---|---|
| Computer | On any one of your computers: in the PocketDesk window, go to Connections › Add Relay and paste the server info. If the server info is on the clipboard, it fills in automatically |
| Other devices | The other computers and phones in My Devices sync it automatically; there's no need to add it again. The computer creates a separate device key for each phone |
| Several relays | Install on several servers and add them all. The computer stays connected to every relay; the phone uses one at a time, switches in Settings › Relays or in the quick panel on the remote screen, and moves to another one when a relay is unavailable |

### Step 4: Check that it works

1. **On the computer**: in the PocketDesk window, go to Connections; the relay's row shows "Online · server address"
2. **On the server**: `sudo pocketdesk-relay devices` (Docker: `docker exec pocketdesk-relay pocketdesk-relay devices`) lists the computer; a phone appears after it has connected to that computer
3. **On the phone**: turn off Wi-Fi and open PocketDesk on cellular; the computer should be online, and the top of the remote screen shows "Remote Direct" or "Remote Relay"

If something's off, see the troubleshooting entries in the [FAQ](#faq).

## Use a computer as a relay

Without a cloud server, a Mac that's always on can be a relay: in the PocketDesk window, go to Connections › Relay Through This Computer, enter its public address and start. Like a relay on a cloud server, it's then shared by every device in My Devices. It runs the same two programs as this repository; they come with PocketDesk for Mac, so there's nothing else to install.

- Choose one public address: a public IPv4, with the three ports forwarded to this computer on the router (the connection needs a real public IPv4, and every router layer needs the forwarding); or this computer's public IPv6, with the three ports allowed in the router's IPv6 firewall, which is usually easier
- While relaying, the computer doesn't go to sleep automatically; the display still turns off
- Not suited to a laptop that often leaves home: the public address changes with the network. Use a cloud server instead
- Windows computers can't be a relay yet

## Maintenance

### Commands

After installation, manage the relay with the `pocketdesk-relay` command on the server. With Docker, replace `sudo` with `docker exec -it pocketdesk-relay`, for example `docker exec -it pocketdesk-relay pocketdesk-relay status`.

| Command | Description |
|---|---|
| `sudo pocketdesk-relay status` | Status, address, ports and number of devices |
| `sudo pocketdesk-relay info` | Show the server info |
| `sudo pocketdesk-relay devices` | List joined devices |
| `sudo pocketdesk-relay address [IP]` | Without an IP: the current address and the addresses available on the server (public IPv4, public IPv6, local network); with an IP: switch to it |
| `sudo pocketdesk-relay logs [-f]` | Recent logs; `-f` keeps following (Docker: `docker logs -f pocketdesk-relay`) |
| `sudo pocketdesk-relay restart` | Restart the relay service |
| `sudo pocketdesk-relay update` | Update to the latest version; server info and devices stay the same |
| `sudo pocketdesk-relay install --control-port <port>` | Reinstall after changing a port |
| `pocketdesk-relay help` | All commands and options |

Servers installed before this command existed don't have it; run the install command once more to get it. The server info stays the same.

### Update

- Install script: `sudo pocketdesk-relay update`. Nothing happens when the installed script is already the latest
- Docker: in the directory with `docker-compose.yml`, run `docker compose pull && docker compose up -d`. If you started it with `docker run`, run `docker pull ghcr.io/lifedever/pocketdesk-relay`, remove the container and run the `docker run` command again

The server info and joined devices stay the same. The relay service restarts for a few seconds during the update, and connected devices reconnect automatically.

### Change the address

If the server's public IP changes, run:

```bash
sudo pocketdesk-relay address <NEW_IP>
```

The server info changes with it: on one computer, remove the relay and add it again with the new server info; the other devices sync automatically. Switching back to an address used before brings back the same server info. When you run the install command again and the last address was a public IPv4, the script checks it again and asks whether to switch if it changed (it doesn't switch by default).

### Uninstall

| Command | Description |
|---|---|
| `sudo pocketdesk-relay uninstall` | Removes the programs, system services, the `pocketdesk-relay` command and the ports the installer opened in ufw / firewalld; keeps configuration and data. After reinstalling, the server info is the same and computers and phones don't need to add it again |
| `sudo pocketdesk-relay uninstall --purge` | Removes everything, including configuration, data and the system user `pocketdesk-relay`; the old server info stops working. Asks for confirmation; add `-y` in scripts |

If you uninstalled and kept the data, remove everything later with:

```bash
curl -fsSL https://www.lifedever.com/PocketDesk/relay/install.sh | sudo bash -s uninstall --purge
```

Docker: `docker rm -f pocketdesk-relay` removes only the container and keeps the data; to remove everything:

```bash
docker rm -f pocketdesk-relay && docker volume rm pocketdesk-relay && docker rmi ghcr.io/lifedever/pocketdesk-relay
```

When you stop using it, close the three ports in your cloud provider's security group and remove the relay in PocketDesk. Ports that were already open in the firewall before installation aren't touched.

## FAQ

**Do I have to deploy a relay service?**
Not if you only use PocketDesk on your local network. If both the phone and the computer have the Tailscale app, they can also connect through it on different networks; PocketDesk shows this as "Other Network".

**Do I need a domain name or an HTTPS certificate?**
No. The relay service uses the public IP and a self-signed certificate created during installation (valid for 10 years); devices check it against the certificate fingerprint and public key in the server info.

**How many relays can I deploy?**
As many as you like. Each server runs its own independent copy.

**Do I need Docker?**
No. The install script sets up the two programs as system services that start at boot and restart if they exit unexpectedly.

**The relay keeps showing "Connecting" or "Connection failed" on the computer?**
Usually a port isn't open. From another computer, run `nc -vz -w 5 <PUBLIC_IP> 50080` and `nc -vz -w 5 <PUBLIC_IP> 50443`; "succeeded" means the port is reachable. If it times out, check the three inbound ports in the cloud provider's security group (UDP 3478 can't be tested this way; check it too), then look at `sudo pocketdesk-relay status` and `sudo pocketdesk-relay logs` on the server.

**The computer says "Server info is no longer valid"?**
The server was reinstalled with `--purge` (or the Docker volume was removed), so its keys changed. Get the new server info with `sudo pocketdesk-relay info`, remove the relay on the computer and add it again.

**On cellular, the remote screen stays on "Remote Relay" and feels slow?**
Remote Relay goes through the server, so speed depends on the server's bandwidth and distance. Pick a server close to where you use it; if your home broadband has public IPv6, a direct connection usually works.

## Verify the image

The Docker image is built by this repository's GitHub Actions ([.github/workflows/relay-image.yml](.github/workflows/relay-image.yml)) from [docker/Dockerfile](docker/Dockerfile). Every build carries **build provenance** issued by GitHub: it records which repository, commit and workflow produced the image (identified by its content hash), and the signature is publicly logged. With the [GitHub CLI](https://cli.github.com/) installed, verify it with:

```bash
gh attestation verify oci://ghcr.io/lifedever/pocketdesk-relay:latest --repo lifedever/PocketDesk-Relay
```

If it passes, the image you pulled was built on GitHub from this repository's source and hasn't been swapped along the way. To check a specific version, replace `latest` with the version number (shown by `sudo pocketdesk-relay version` and in the image tags).

## Build from source

```bash
git clone https://github.com/lifedever/PocketDesk-Relay.git
cd PocketDesk-Relay
docker build -f docker/Dockerfile -t pocketdesk-relay:local .
```

Both programs are compiled from upstream source during the build (versions are `CONTROL_VERSION` and `RELAY_VERSION` in `docker/Dockerfile`), without code changes. To use your own image, change `image` in `docker-compose.yml` to `pocketdesk-relay:local`.

## What gets installed

The install script puts these on the server (the Docker version keeps everything in the container and the volume):

| Location | Contents |
|---|---|
| `/opt/pocketdesk-relay/bin/` | Two programs: `control-server` (control service) and `relay-server` (relay); see [Credits and license](#credits-and-license) |
| `/usr/local/bin/pocketdesk-relay` | The management command (which is `install.sh`). On systems where `sudo` doesn't search `/usr/local/bin` (such as CentOS), there's also a link at `/usr/bin/pocketdesk-relay` |
| `/etc/pocketdesk-relay/` | Configuration and the admin key (readable by root only) |
| `/var/lib/pocketdesk-relay/` | Device registrations, keys of the control service and relay, and the self-signed certificate they share |
| systemd services | `pocketdesk-relay-control` (control service) and `pocketdesk-relay` (relay), running as the dedicated user `pocketdesk-relay`, starting at boot and restarting if they exit unexpectedly |

## How it works

A relay service has two parts:

- **Control service**: registers devices, tells them each other's addresses and helps them set up direct connections
- **Relay**: forwards encrypted traffic when a direct connection isn't possible, and provides STUN so devices can discover their public addresses

The computer uses the admin key in the server info to create a separate device key for each phone. When a device is removed from My Devices on a computer, its registration on the relay is deleted and its key stops working. The control service uses https (a self-signed certificate for the public IP); `tls` in the server info is the certificate fingerprint and `pin` is the control service's public key, and PocketDesk checks both.

## Credits and license

The relay service uses releases of these two open-source projects without changing their code (the full license texts are in `/usr/share/licenses/pocketdesk-relay/` in the Docker image):

- [Headscale](https://github.com/juanfont/headscale) (BSD-3-Clause): control service
- [Tailscale](https://github.com/tailscale/tailscale)'s derper (BSD-3-Clause): relay

The scripts and Docker files in this repository are open source under the MIT license; see [LICENSE](LICENSE).
