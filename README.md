# PocketDesk 中继服务

[English](README.en.md)

[PocketDesk](https://www.lifedever.com/PocketDesk/) 用 iPhone、iPad 远程查看和操作自己的电脑。手机和电脑在同一个 Wi-Fi 下时直接连接；不在同一个局域网时，经**中继服务**连接：能直连时只用它交换地址，画面不经过服务器；无法直连时由它转发加密后的数据。

中继服务部署在**你自己的服务器**上，一条命令安装，不经过 PocketDesk 或任何第三方的服务器。这个仓库是它的全部源码：安装脚本、Docker 镜像的构建文件和构建流程。

- [连接方式](#连接方式)
- [隐私和安全](#隐私和安全)
- [部署教程](#部署教程)：[准备服务器](#第-1-步准备服务器) · [安装](#第-2-步安装) · [添加到 PocketDesk](#第-3-步添加到-pocketdesk) · [确认能用](#第-4-步确认能用)
- [用电脑当中继](#用电脑当中继)
- [日常管理](#日常管理)：[常用命令](#常用命令) · [更新](#更新) · [更换地址](#更换地址) · [卸载](#卸载)
- [常见问题](#常见问题)
- [核对镜像来源](#核对镜像来源) · [从源码构建](#从源码构建) · [安装了什么](#安装了什么) · [原理](#原理) · [致谢与许可](#致谢与许可)

## 连接方式

| 方式 | 什么时候 | 经过服务器 |
|---|---|---|
| 局域网 | 手机和电脑在同一个 Wi-Fi 下，直接连接 | 不经过 |
| 远程直连 | 不在同一个局域网，经中继服务交换地址后直接连接 | 只在建立连接时 |
| 远程中继 | 无法直连时（部分公司网络、手机网络）由中继服务转发 | 经过，内容端到端加密 |

远程画面顶部显示当前的连接方式。家里宽带和手机流量多数都有公网 IPv6，通常能直连。

## 隐私和安全

- **服务器看不到内容**：画面、键鼠操作、文件、剪贴板在手机和电脑之间端到端加密，经服务器转发时服务器无法读取
- **服务器能看到的**：加入了哪些设备（设备名称、公网地址、在线时间）、经它转发的流量大小。这些只在你自己的服务器上
- **数据不出你的服务器**：没有统计、没有上报，中继服务不连接 PocketDesk 或其他第三方的服务器
- **别人冒充不了你的服务器**：电脑、手机按服务器信息里的证书指纹和公钥核对服务器身份
- **只拿到入网钥匙控制不了电脑**：加入的设备之间只放行 PocketDesk 的连接端口，连上之后还要过 PocketDesk 自己的设备验证和加密
- **代码公开，镜像可核对**：这个仓库就是全部源码；Docker 镜像由 GitHub Actions 从这里构建，带构建来源证明，见[核对镜像来源](#核对镜像来源)

服务器信息里带着**管理钥匙**，拿到它的人能管理这个中继（加入、移除设备），只在自己的电脑上粘贴，不要发给别人。泄露了就 `sudo pocketdesk-relay uninstall --purge` 后重新安装，换一把新的。

## 部署教程

### 第 1 步：准备服务器

- **系统**：有公网 IP 的 Linux 服务器，用 systemd：Ubuntu 20.04、Debian 11、CentOS / Rocky 8 及以上，x86_64 或 arm64
- **配置**：1 核、1 GB 内存够用。在国内使用选国内的服务器，延迟更低。用安装脚本时第一次要在服务器上编译一个程序，内存小于 1 GB 先加 swap；用 Docker 不需要编译
- **带宽**：只在无法直连时经服务器转发，远程画面一路约 2～6 Mbps，画面静止时几乎没有流量
- **端口**：在云服务商控制台的**安全组**（防火墙）中开放三个**入方向**端口：

  | 端口 | 协议 | 用途 |
  |---|---|---|
  | 50080 | TCP | 控制服务 |
  | 50443 | TCP | 中继转发 |
  | 3478 | UDP | 直连探测（STUN） |

  服务器系统里的 ufw、firewalld 开着时，安装脚本会自己放开这三个端口；云服务商的安全组要你在控制台里加。

> **注意**：部分云服务商的轻量应用服务器不允许用于流量转发，安装前先确认服务条款。

### 第 2 步：安装

两种方式任选一种。

#### 方式一：安装脚本

登录服务器，运行：

```bash
curl -fsSL https://www.lifedever.com/PocketDesk/relay/install.sh | sudo bash
```

安装完成后，终端显示**服务器信息**（`pocketdesk://relay?` 开头的一行），第 3 步要用。首次安装需要编译程序，耗时几分钟。之后随时可以用 `sudo pocketdesk-relay info` 再看。

公网 IP 由脚本自动检测。检测结果不对时，用 `--address` 指定后重新运行：

```bash
curl -fsSL https://www.lifedever.com/PocketDesk/relay/install.sh | sudo bash -s -- --address <公网IP>
```

想先看看脚本再运行，可以先下载下来：

```bash
curl -fsSL https://www.lifedever.com/PocketDesk/relay/install.sh -o install.sh
less install.sh          # 和这个仓库里的 install.sh 是同一份
sudo bash install.sh
```

可选参数：

| 参数 | 默认 | 说明 |
|---|---|---|
| `--address <IP>` | 自动检测 | 服务器的公网 IP（IPv4 或 IPv6，暂不支持域名） |
| `--control-port <端口>` | 50080 | 控制服务的 TCP 端口 |
| `--relay-port <端口>` | 50443 | 转发的 TCP 端口 |
| `--stun-port <端口>` | 3478 | 直连探测的 UDP 端口 |
| `--mirror <前缀>` | 无 | 下载 GitHub 文件用的加速地址前缀。国内服务器连 GitHub 慢时用；下载失败也会自动改为从源码编译 |

修改端口后，安全组中开放的端口要一并修改。

#### 方式二：Docker

服务器上装了 Docker 时，也可以用镜像 `ghcr.io/lifedever/pocketdesk-relay`（linux/amd64、linux/arm64）运行：不在系统里添加服务和用户，也不用在服务器上编译。在一个空目录中运行：

```bash
curl -fsSLO https://www.lifedever.com/PocketDesk/relay/docker-compose.yml   # 就是这个仓库的 docker/docker-compose.yml
docker compose up -d
docker exec pocketdesk-relay pocketdesk-relay info
```

最后一条等中继服务启动完成（第一次要检测公网 IP、生成证书，几秒钟）再显示服务器信息。不用 docker compose 时：

```bash
docker run -d --name pocketdesk-relay --restart unless-stopped --network host \
  -v pocketdesk-relay:/data ghcr.io/lifedever/pocketdesk-relay
docker exec pocketdesk-relay pocketdesk-relay info
```

- 必须用服务器自己的网络（`network_mode: host` / `--network host`）：直连探测要看到真实地址，IPv6 也要
- 环境变量（都可以不写；写了每次启动都按它）：`PD_ADDRESS`（公网 IP，默认自动检测；写了就不能用 `address` 命令改）、`PD_CONTROL_PORT`、`PD_RELAY_PORT`、`PD_STUN_PORT`
- 配置、证书、钥匙、设备登记都在数据卷 `pocketdesk-relay`（容器里的 `/data`）。删掉容器重建、更新镜像后，服务器信息不变

### 第 3 步：添加到 PocketDesk

| 设备 | 操作 |
|---|---|
| 电脑 | 在任意一台电脑上：PocketDesk 主界面 › 连接方式 › 添加中继，粘贴服务器信息。剪贴板里已有服务器信息时自动填入 |
| 其他设备 | 「我的设备」里的其他电脑、手机自动同步，不需要再添加。电脑给每台手机单独开一把入网钥匙 |
| 多个中继 | 可以在多台服务器上分别安装、全部添加。电脑同时连着所有中继；手机同一时间用其中一个，在「设置 › 中继」或远程画面的快速面板里切换，一个不可用时自动换到另一个 |

### 第 4 步：确认能用

1. **电脑上**：主界面 › 连接方式，这个中继那一行显示「在线 · 服务器地址」
2. **服务器上**：`sudo pocketdesk-relay devices`（Docker：`docker exec pocketdesk-relay pocketdesk-relay devices`）能看到加入的电脑；手机连过这台电脑后也会出现在列表里
3. **手机上**：关掉 Wi-Fi 用手机流量打开 PocketDesk，电脑应显示在线；进入远程画面，顶部显示「远程直连」或「远程中继」

不对的话看[常见问题](#常见问题)里的排查。

## 用电脑当中继

没有云服务器时，可以用一台常开的 Mac 当中继：PocketDesk 主界面 › 连接方式 › 这台电脑当中继，填写对外地址后启动。启动后和云服务器上的中继一样，「我的设备」里的所有设备共用。这个功能用的就是这个仓库里的两个程序，PocketDesk 电脑端自带，不用另外安装。

- 对外地址二选一：公网 IPv4，在路由器上把三个端口映射到这台电脑（宽带要有真正的公网 IPv4，多层路由器的每一层都要映射）；或这台电脑的公网 IPv6，在路由器的 IPv6 防火墙中放行这三个端口，通常更省事
- 当中继期间电脑不自动睡眠，显示器照常关闭
- 不适合经常带出门的笔记本电脑：换网络后对外地址会变，这种情况用云服务器
- Windows 电脑暂时不能当中继

## 日常管理

### 常用命令

安装后，在服务器上用 `pocketdesk-relay` 命令管理。用 Docker 的，把 `sudo` 换成 `docker exec -it pocketdesk-relay`，例如 `docker exec -it pocketdesk-relay pocketdesk-relay status`。

| 命令 | 说明 |
|---|---|
| `sudo pocketdesk-relay status` | 运行状态、地址、端口、设备数 |
| `sudo pocketdesk-relay info` | 显示服务器信息 |
| `sudo pocketdesk-relay devices` | 列出加入的设备 |
| `sudo pocketdesk-relay address [IP]` | 不带 IP：当前地址和服务器上可用的地址（公网 IPv4、公网 IPv6、局域网）；带 IP：换成这个地址 |
| `sudo pocketdesk-relay logs [-f]` | 最近的日志，加 `-f` 持续显示（Docker：`docker logs -f pocketdesk-relay`） |
| `sudo pocketdesk-relay restart` | 重启中继服务 |
| `sudo pocketdesk-relay update` | 更新到最新版本，服务器信息和设备不变 |
| `sudo pocketdesk-relay install --control-port <端口>` | 修改端口后重新安装 |
| `pocketdesk-relay help` | 全部命令和参数 |

较早安装的服务器没有这个命令，重新运行一次安装命令后可用，服务器信息不变。

### 更新

- 安装脚本：`sudo pocketdesk-relay update`。脚本和已安装的一样时什么都不做
- Docker：在 `docker-compose.yml` 所在的目录运行 `docker compose pull && docker compose up -d`。用 `docker run` 启动的，先 `docker pull ghcr.io/lifedever/pocketdesk-relay`，再删掉容器、重新运行一次 `docker run` 命令

服务器信息和加入的设备不变。更新时中继服务重启几秒，已连接的设备自动重连。

### 更换地址

服务器的公网 IP 变了，运行：

```bash
sudo pocketdesk-relay address <新 IP>
```

服务器信息随之改变：在一台电脑上移除这个中继，用新的服务器信息重新添加，其他设备自动同步。换回以前用过的地址时，服务器信息和原来一样。重新运行安装命令时，如果上次用的是公网 IPv4，会重新检测一次，有变化会问要不要换（默认不换）。

### 卸载

| 命令 | 说明 |
|---|---|
| `sudo pocketdesk-relay uninstall` | 删除程序、系统服务、`pocketdesk-relay` 命令和安装时在 ufw / firewalld 中开放的端口，保留配置和数据。重新安装后服务器信息不变，电脑和手机不用重新添加 |
| `sudo pocketdesk-relay uninstall --purge` | 彻底删除，服务器上不留任何文件，包括配置、数据和系统用户 `pocketdesk-relay`，原服务器信息失效。会先确认，脚本里调用加 `-y` |

只卸载、保留了数据，之后要彻底删除：

```bash
curl -fsSL https://www.lifedever.com/PocketDesk/relay/install.sh | sudo bash -s uninstall --purge
```

Docker：`docker rm -f pocketdesk-relay` 只删容器、保留数据；彻底删除：

```bash
docker rm -f pocketdesk-relay && docker volume rm pocketdesk-relay && docker rmi ghcr.io/lifedever/pocketdesk-relay
```

不再使用时，在云服务商控制台的安全组中关闭开放的三个端口，并在 PocketDesk 中移除这个中继。安装前就已在防火墙里开放的端口不会被删。

## 常见问题

**一定要部署中继服务吗？**
只在局域网使用时不需要。手机和电脑都装了 Tailscale App 时，不在同一个局域网也能通过它连接，PocketDesk 中显示为「其他网络」。

**需要域名和 HTTPS 证书吗？**
不需要。中继服务使用公网 IP 和安装时生成的自签证书（10 年），设备按服务器信息里的证书指纹和公钥核对。

**可以部署几个中继？**
数量不限。每台服务器安装一套，相互独立。

**需要 Docker 吗？**
不需要。安装脚本把两个程序装成系统服务，开机自动启动，异常退出后自动重启。

**电脑上中继一直显示「正在连接」或「连接失败」？**
多半是端口没放开。在另一台电脑上运行 `nc -vz -w 5 <公网IP> 50080` 和 `nc -vz -w 5 <公网IP> 50443`，显示 succeeded 说明能访问；超时就检查云服务商安全组里的三个入方向端口（UDP 3478 这样测不出来，一起检查），再在服务器上看 `sudo pocketdesk-relay status`、`sudo pocketdesk-relay logs`。

**电脑上提示服务器信息已失效？**
服务器重装过（用了 `--purge`，或删掉了 Docker 数据卷），钥匙换了。在服务器上 `sudo pocketdesk-relay info` 取新的服务器信息，在电脑上移除这个中继后重新添加。

**手机用流量时连不上，顶部一直是「远程中继」很慢？**
远程中继要经服务器转发，速度取决于服务器的带宽和离你的远近。国内使用选国内服务器；家里宽带有公网 IPv6 时通常能直连。

## 核对镜像来源

Docker 镜像由这个仓库的 GitHub Actions（[.github/workflows/relay-image.yml](.github/workflows/relay-image.yml)）按 [docker/Dockerfile](docker/Dockerfile) 构建，每次构建都带 GitHub 签发的**构建来源证明**：写明这个镜像（按内容哈希）由哪个仓库、哪次提交、哪个构建流程生成，签名记录公开存档。装了 [GitHub CLI](https://cli.github.com/) 的电脑上可以核对：

```bash
gh attestation verify oci://ghcr.io/lifedever/pocketdesk-relay:latest --repo lifedever/PocketDesk-Relay
```

通过说明你拉到的镜像就是这个仓库的源码在 GitHub 上构建的，中间没有被替换。也可以按版本号核对，把 `latest` 换成版本号（`sudo pocketdesk-relay version` 或镜像标签里能看到）。

## 从源码构建

```bash
git clone https://github.com/lifedever/PocketDesk-Relay.git
cd PocketDesk-Relay
docker build -f docker/Dockerfile -t pocketdesk-relay:local .
```

两个程序在构建阶段从上游源码编译（版本写在 `docker/Dockerfile` 的 `CONTROL_VERSION`、`RELAY_VERSION`），没有修改代码。用自己构建的镜像时，把 `docker-compose.yml` 里的 `image` 换成 `pocketdesk-relay:local`。

## 安装了什么

安装脚本在服务器上放这些文件（Docker 版都在容器和数据卷里）：

| 位置 | 内容 |
|---|---|
| `/opt/pocketdesk-relay/bin/` | 两个程序：`control-server`（控制服务）、`relay-server`（中继），来源见[致谢与许可](#致谢与许可) |
| `/usr/local/bin/pocketdesk-relay` | 管理命令（就是 `install.sh`）。`sudo` 找不到 `/usr/local/bin` 的系统（CentOS 这类）另有 `/usr/bin/pocketdesk-relay` 链接 |
| `/etc/pocketdesk-relay/` | 配置、管理钥匙（只有 root 能读） |
| `/var/lib/pocketdesk-relay/` | 设备登记、控制服务和中继的密钥、两者共用的自签证书 |
| systemd 服务 | `pocketdesk-relay-control`（控制服务）、`pocketdesk-relay`（中继），以专用用户 `pocketdesk-relay` 运行，开机自启、异常退出自动重启 |

## 原理

一套中继服务有两部分：

- **控制服务**：登记设备，告诉设备彼此的地址，帮它们打洞直连
- **中继**：无法直连时转发加密后的数据；同时提供 STUN，帮设备探测自己的公网地址

电脑用服务器信息里的管理钥匙给每台手机单独开一把入网钥匙；在电脑上把一台设备从「我的设备」移除时，它在中继里的登记一并删除、钥匙作废。控制服务走 https（自签证书，名字里是公网 IP），服务器信息里的 `tls` 是证书指纹、`pin` 是控制服务的公钥，PocketDesk 两样都核对。

## 致谢与许可

中继服务直接使用这两个开源项目发布的版本，没有改动它们的代码（Docker 镜像里的许可原文在 `/usr/share/licenses/pocketdesk-relay/`）：

- [Headscale](https://github.com/juanfont/headscale)（BSD-3-Clause）：控制服务
- [Tailscale](https://github.com/tailscale/tailscale) 的 derper（BSD-3-Clause）：中继

这个仓库里的脚本和 Docker 文件按 MIT 许可开源，见 [LICENSE](LICENSE)。
