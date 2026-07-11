+++
title = "从零开始配置 VPS"
date = 2026-06-30T15:17:20+08:00
lastmod = 2026-07-12T00:49:55+08:00
translationKey = "vps-config"
tags = ["代理", "网络"]
categories = ["技术", "实用技术"]

[params]
toc = true
+++

近日，笔者对高质量 LLM 的需求，带来了对高峰期仍能保持稳定的代理、纯净度较高的 IP 地址的需要。所以笔者决定不再用机场服务作主力，转向租用海外 VPS 做个人自用代理。

折腾的两个月以来，笔者遇到了 VPS 被恶意攻击、IP 地址被封禁等问题。与此同时，网络上，比如 YouTube 的视频教程大多都极简，只能保证用户成功搭建起入站、客户端，但是既缺少对 VPS 本身安全性的保护教程，也容易使用户“知其然而不知其所以然”。当然也不乏新协议、技术相关的内容，比如使用 XHTTP 协议使被封 IP 的 VPS 重焕生机、BBRv3 的介绍等……这些都是笔者所欠缺的知识。

综上，笔者将从自身的折腾经验出发，分享如何从零开始配置 VPS，主要内容如下：

1. VPS 选购
2. 安全性配置
3. 3x-ui 安装
4. 入站与客户端配置
5. 订阅配置
6. Cloudflare Tunnel 安全发布订阅
7. 公网 IP 被封后的 XHTTP 恢复方案
8. ECH、DoH 与 H3 优化
9. 性能测试、安全边界与故障排查

此外，笔者最初撰写本博客时，3x-ui 的版本是 v3.4.1。本文记录的是一个特定时间点的配置，3x-ui、Xray、Mihomo 和 XHTTP 本身变化都很快，尤其是客户端字段与协议支持，实际部署前仍应检查官方文档和发布记录。补充XHTTP相关内容时，3x-ui 的版本来到 v3.4.2 。

参考网站：

- [NodeSeek 论坛](https://www.nodeseek.com)
- [MHSanaei/3x-ui](https://github.com/MHSanaei/3x-ui)
- [Cloudflare Tunnel 官方文档](https://developers.cloudflare.com/tunnel/)
- [Cloudflare Tunnel ingress 配置与验证](https://developers.cloudflare.com/tunnel/advanced/local-management/configuration-file/)
- [Cloudflare Tunnel 故障排查](https://developers.cloudflare.com/tunnel/troubleshooting/)
- [Cloudflare HTTP/3 官方文档](https://developers.cloudflare.com/speed/optimization/protocol/http3/)
- [Cloudflare ECH 官方文档](https://developers.cloudflare.com/ssl/edge-certificates/ech/)
- [Cloudflare Request/Response Body Buffering](https://developers.cloudflare.com/changelog/post/2026-01-27-body-buffering-settings/)
- [Xray XHTTP 官方文档](https://xtls.github.io/en/config/transports/xhttp.html)
- [XHTTP: Beyond REALITY / Discussion #4113](https://github.com/XTLS/Xray-core/discussions/4113)
- [Mihomo XHTTP transport 文档](https://wiki.metacubex.one/en/config/proxies/transport/)
- [Mihomo Releases](https://github.com/MetaCubeX/mihomo/releases)
- [RFC 9849：TLS Encrypted Client Hello](https://datatracker.ietf.org/doc/rfc9849/)
- [USENIX Security 2025：GFW 的 QUIC SNI 研究](https://www.usenix.org/conference/usenixsecurity25/presentation/zohaib)
- [FOCI 2025：ECH 与加密 DNS 研究](https://www.petsymposium.org/foci/2025/foci-2025-0016.php)

## VPS 选购

这篇博客并非广告，VPS 提供商的来源为 NodeSeek 以及 LLM 的输出（多为 ChatGPT）。笔者在选购的时候，主要是找带有三网优化（TRI）的 VPS 服务，比如 BandwagonHost、DMIT、GigsGigsCloud、Vmiss 和 Hostdare 等一系列 VPS 提供商，它们的价格、地区均有差异。对于本地用户来说，首先要关注的就是 VPS 的线路，大致有以下几种：

- TRI 在 VPS 商家语境里通常是 Tri-network optimized 的缩写，即“三网优化”。它不是某个运营商的正式线路名称，而是套餐命名方式。一般表示电信、联通、移动三家分别尽量走较优路径，例如电信走 CN2 GIA，联通走 9929 或 4837 优化，移动走 CMI/CMIN2。
- CN2 常见于电信方向，常见分类有 CN2 GT 和 CN2 GIA。GIA，即 Global Internet Access，通常比 GT 更高端，价格更贵，低峰和晚高峰的稳定性也通常更好。
- 9929 通常指联通 AS9929，也常被称为联通精品网、CUII，是一类走联通优质国际链路的线路标识。相比联通普通骨干网 AS4837，9929 一般更适合对联通用户优化，常见于香港、日本、美国西海岸等面向本地三网优化的 VPS。
- 4837 通常指联通普通骨干网 AS4837，也常被称为 169 骨干网。它覆盖面广、成本相对低，但国际方向在高峰期更容易受到拥塞影响。
- CMI 通常指移动国际线路，常见 AS 号是 AS58453；CMIN2 则是近年 VPS 圈里常见的移动高端线路说法，常与 AS58807 相关。对于移动用户，CMI/CMIN2 的体验往往比绕路国际 BGP 更稳定。

不同 VPS 的服务详情，节点速率、延迟等数据，均可以通过搜索引擎查阅到，笔者不多赘述。
此外，两个月前笔者挑选 VPS 时，就有优质线路服务短缺的问题，比如 DMIT，笔者观察了许久，时至今日多数产品也都是 "Out of stock" 的状态，其他提供商也是同理（除了配置比较豪华的服务）。现在看来当时能搞到一台 VPS 用到现在，大概是运气好吧。

成功付款后，通常会被分配到一台 VPS 供我们折腾。操作系统的选择个人认为区别不大，管理界面大致如下：

![](/uploads/posts/vps-config/Screenshot_2026-06-30_at_16.07.08.png)

通常这里会有最为重要的 VPS IP 信息，以及一些基本的管理功能。

## 安全性配置

开机后，第一步就是基本的安全性配置，避免被恶意攻击。
笔者在前几天遭遇了一次，原因是因为偷懒没有禁用密码登录，`fail2ban` 的规则也没设置好，于是在被攻击了长达 1 个小时后，IP 也被封了（可能是巧合）。这还是在 IP 被封以后，观察到 CPU 利用率一段时间内竟然持续 100%，才发现的。

首先，通过 SSH 和提供商给出的初始 root 账户连接到 VPS 上（使用提供商的 VNC console 也可以），执行下面的命令进行软件的更新，以及必要的 `ufw` 和 `fail2ban` 的安装：

```bash
apt update && apt full-upgrade -y
apt install -y sudo curl wget vim git ufw fail2ban
```

### SSH 登录

出于历史教训，应尽早关闭密码登录，仅保留 SSH 密钥登录方式。笔者使用了 VPS 官方控制台提供的 OpenSSH 配置功能，它会自动生成好密钥文件到 VPS 中，并关闭密码登录，我需要做的只是把密钥文件配置到客户端的机器上，以便于访问。

切换到客户端机器的用户目录下，找到（或者创建）`.ssh` 目录，存放生成的密钥文件，文件名随意。
之后再创建（或编辑）一个名为 `config` 的文件，需要新增内容样式如下：

```text
Host vps                            # 本地别名（以后 ssh vps）
    HostName 1.2.3.4                # VPS 的 IP 或域名
    User root                       # 登录用户名
    IdentityFile ~/.ssh/id_ed25519  # 私钥路径
    IdentitiesOnly yes              # 强制只用该密钥，避免 SSH 自动尝试其他 key
```

如果要自己生成密钥文件的话，那么流程略有不同，且 VPS 上也要进行对应操作。首先，在客户端机器上生成一个随机密钥：

```bash
ssh-keygen -t ed25519
```

把公钥复制到 VPS 上：

```bash
mkdir -p ~/.ssh
nano ~/.ssh/authorized_keys # 把生成好的密钥复制进去
chmod 600 ~/.ssh/authorized_keys
chmod 700 ~/.ssh
```

禁用密码登录：

```bash
nano /etc/ssh/sshd_config
```

找到以下字段并修改为：

```bash
PermitRootLogin prohibit-password
PasswordAuthentication no
KbdInteractiveAuthentication no
PubkeyAuthentication yes
```

最后重启一下服务：

```bash
systemctl reload ssh
```

### 改 SSH 默认端口

```bash
nano /etc/ssh/sshd_config
```

在其中找到 `Port` 字段，默认值通常是 22，我们把它改成非默认值。
改好后，在客户端机器的 `~/.ssh/` 下也进行修改（或添加）`Port` 字段为相应的值。

### ufw 配置

一开始的时候，我们安装过了 `ufw`，所以先检查一下其状态：

```bash
ufw status
```

输出应该是 `inactive`，不过这不影响我们继续配置。首先，设置其默认策略：

```bash
ufw default deny incoming  # 拒绝所有入站连接（安全默认）
ufw default allow outgoing # 允许所有出站连接（系统正常联网）
```

接下来，要放行 SSH 连接的端口和 Web 入站的端口：

```bash
ufw allow 22/tcp # 默认值是 22，但应该填我们之前修改好的值
ufw allow 443/tcp
ufw allow 443/udp # 只在真正部署 Hysteria2 或其他公网 UDP 服务时开放
```

这里需要额外说明：后文的 XHTTP + Cloudflare Tunnel 不要求 VPS 公网开放 `443/udp`，也不要求 Xray 监听公网 UDP。它的 H3 终止在 Cloudflare 边缘，VPS 上的 `cloudflared` 主动建立出站 Tunnel，再通过本机 TCP 回源到 Xray。没有实际部署 Hysteria2 等公网 UDP 服务时，就不要为了“可能会用”而提前开放端口。

最后，开启 `ufw`，并检查记录是否正确：

```bash
ufw enable
ufw status verbose
```

### fail2ban 配置

在完成 SSH 和防火墙基础加固之后，下一步是启用 `fail2ban` 来防止暴力破解 SSH 登录。

首先确认 `fail2ban` 是否已经安装并运行：

```bash
systemctl status fail2ban
```

检查完成后，启用并启动服务：

```bash
systemctl enable fail2ban
systemctl start fail2ban
```

接下来配置 SSH 防护规则。建议不要直接修改默认配置文件，而是在 `jail.d` 目录下新增配置：

```bash
nano /etc/fail2ban/jail.d/sshd.local
```

写入以下内容：

```text
[sshd]
enabled = true
backend = systemd
port = ssh
maxretry = 3   # 最多尝试三次
findtime = 10m # 10 分钟之内
bantime = 12h  # 封禁时间
```

如果你修改过 SSH 端口，需要同步更新 `port` 字段，例如：`port = 2222`

配置完成后，重启 fail2ban 使其生效：

```bash
systemctl restart fail2ban
```

然后检查 SSH jail 是否正常运行：

```bash
fail2ban-client status
fail2ban-client status sshd
```

最后确认日志中已经开始记录失败登录尝试即可，说明防护已经生效。

### 自动安全更新

用于自动安装系统安全更新，减少 VPS 暴露时间窗口。

```bash
apt install -y unattended-upgrades apt-listchanges
dpkg-reconfigure --priority=low unattended-upgrades
```

检查是否启用：

```bash
cat /etc/apt/apt.conf.d/20auto-upgrades
```

测试运行：

```bash
unattended-upgrade --dry-run --debug
```

## 3x-ui 安装

使用官方脚本安装 3x-ui 面板：

```bash
bash <(curl -Ls https://raw.githubusercontent.com/mhsanaei/3x-ui/master/install.sh)
```

安装器会生成随机用户名、密码和 Web Base Path，端口可以手动指定，也可以随机生成。这些信息在第一次登录前一定要保留好，因为登录到面板上之后，这些都可以修改。格式大致如下：

```text
Username:
Password:
Port:
WebBasePath:
Access URL:
```

之后，脚本会询问证书方式：

```text
1. Let's Encrypt for Domain
2. Let's Encrypt for IP Address
3. Custom SSL Certificate
4. Skip SSL
```

多数教程在这里会让用户选择 1，去分配一个域名给 3x-ui 面板，便于在公网直接通过这个域名访问，笔者第一次安装时也是这样做的。

但是现在我认为没有必要，或者说暴露到公网上有一定风险，所以选择了 "4. Skip SSL"，后续通过 SSH Tunnel 来访问面板。

之后脚本会询问是否绑定到 127.0.0.1，输入：y (yes)

后续检查：

```bash
ss -lntp | grep x-ui
```

如果上一步选择了 "4. Skip SSL"，输出结果应该是：

```bash
127.0.0.1:面板端口
```

或者是：

```bash
0.0.0.0:面板端口
```

安装成功之后，检查运行状态：

```bash
systemctl status x-ui --no-pager
systemctl is-enabled x-ui
```

### SSH Tunnel 访问面板

在客户端机器运行：

```bash
ssh -i ~/.ssh/你的私钥 \
  -p 你的 SSH 端口 \
  -N \
  -L 2222:127.0.0.1:面板端口 \
  root@你的 VPS 公网 IP
```

或者修改 `~/.ssh/config`，实现 SSH 连接和隧道建立的一举两得：

```text
Host vps
    HostName 1.2.3.4
    User root
    IdentityFile ~/.ssh/id_ed25519
    IdentitiesOnly yes
    LocalForward 面板端口号 127.0.0.1:面板端口号 # 新增字段用于建立隧道
```

## 入站与客户端配置

![](/uploads/posts/vps-config/Screenshot_2026-06-30_at_19.52.05.png)

### 用户配置

登录后，我建议先在左侧栏的 “面板设置” -> “安全设定” -> “管理员凭据” 中，把用户名和密码进行更换。

### 入站配置

之后，找到 “入站” -> “新建入站”，这是搭建代理服务的第一步：

1. 我们先建立一个 VLESS + TCP + REALITY 的入站，“基础配置” 页中，“备注”随意（最好不留空），“协议”选择 “vless”。
   如果之前安装面板时，给它分配了域名，那么“分享地址策略”不用更改；如果没有，那么“分享地址策略”要改为“自定义”，并在“自定义分享地址”中填写 VPS 的 IP。
   “端口”改为 443。
2. “传输” 页，“传输”项保持默认的 “RAW” 不变即可（即 TCP）。
3. “安全” 页，“安全”项选择 “REALITY”。
   “目标”栏，可以像多数教程那样，填一个大型网站的域名，比如 "www.microsoft.com:443"，同时“SNI”栏和“目标”保持一致，填 "www.microsoft.com"。
   或者说去筛选一下域名，而不是随便填，原因如下：
   - REALITY 的目标域名不是随便拿来“装样子”的，它参与服务端对外握手特征的构造，也要求你的 VPS 到这个目标站能正常建立 TLS 1.3 / h2 连接。
   - 所以不能无脑填大网站：大网站往往有复杂 CDN、区域策略、TLS 策略差异。某个域名在你本地能访问，不代表从 VPS 所在机房访问也正常。
   - 更合理的做法是结合 VPS 的物理位置和网络出口，选一个从 VPS 访问稳定、延迟较低、支持 TLS 1.3 和 h2、不会跳转异常的目标站。简单说：REALITY 目标域名要按“VPS 视角”测试，而不是按“用户浏览器视角”随便填。比如 VPS 的物理位置在日本，那么这里填微软的域名，显得非常假，因为微软在本地也有可用的服务节点，不需要用户特意访问一个日本的 IP。
4. 最后下滑，选择 “创建”，第一个入站就创建好了。

### 客户端配置

接着，我们还需要创建 “客户端”，虽然 VPS 的用途一般是个人自用，但是不同的设备也可以安排不同的客户端，便于管理。找到 “客户端” -> “添加客户端”：

1. “基本” 页，只需在 “关联入站” 项，选择对应的“入站”即可，其他的配置项按需更改。
2. “凭据” 页，只需在 "Flow" 项，选择 "xtls-rprx-vision" 即可，其他的配置项无需修改。
3. 选择 “创建”，客户端就配置完毕了。

理论上来讲，如果安装面板时分配了域名，那么现在只要点击 “客户端信息”，复制订阅链接到客户端，就算成功了。
但是订阅设置还有几项有待调整。

## 订阅配置

### 路径配置

“面板设置” -> “订阅设置” -> “常规”，找到 “URL 路径” 项进行修改（这也是面板建议我们修改的，从而保证安全性），笔者是生成了一个 “CSPRNG 随机数”，改掉了原本的 “/sub/”，但具体改成什么都可以，只要能保证其安全。

### Clash 配置

由于笔者用的客户端都是 Clash 系的，所以在此提及一下。

1. 确认 “面板设置” -> “订阅设置” -> “常规” 中的 “Clash / Mihomo 订阅” 是开启状态。
2. “面板设置” -> "Sub Formats" -> “常规”，找到 “Clash URL 路径” 进行修改，和上面路径配置同理。
3. “面板设置” -> “订阅设置” -> "Clash / Mihomo"，开启 “启用路由” 项，然后填写下面的 “全局路由规则”。

路由规则的作用是分流：需要代理的服务走 VPS，例如 OpenAI、GitHub、Google；本来就能直连且更快的流量直接走本地网络。这样延迟更低、VPS 流量消耗更少，也更不容易触发网站风控。国内网站、本地局域网、银行/政务/支付、部分游戏和 CDN，如果都走 VPS，可能变慢、风控、定位异常，甚至访问失败。像 NAS、路由器、打印机这类内网地址更不应该走代理。

具体 “全局路由规则” 该填什么，笔者给出 ChatGPT 生成的模板：

```yaml
# 1. 私网 / 广告
GEOSITE,private,DIRECT
GEOIP,private,DIRECT,no-resolve
GEOSITE,category-ads-all,REJECT

# 2. AI / Agent 显式代理
GEOSITE,openai,PROXY
DOMAIN-SUFFIX,openai.com,PROXY
DOMAIN-SUFFIX,chatgpt.com,PROXY
DOMAIN-SUFFIX,oaistatic.com,PROXY
DOMAIN-SUFFIX,oaiusercontent.com,PROXY
DOMAIN-SUFFIX,anthropic.com,PROXY
DOMAIN-SUFFIX,claude.ai,PROXY
DOMAIN-SUFFIX,githubcopilot.com,PROXY
DOMAIN-SUFFIX,copilot.microsoft.com,PROXY

# 3. 常用代理
GEOSITE,google,PROXY
GEOSITE,github,PROXY
GEOSITE,youtube,PROXY
GEOSITE,telegram,PROXY
GEOIP,telegram,PROXY,no-resolve
GEOSITE,twitter,PROXY
GEOSITE,gfw,PROXY
GEOSITE,geolocation-!cn,PROXY

# 4. 国内直连
GEOSITE,apple-cn,DIRECT
GEOSITE,microsoft@cn,DIRECT
GEOSITE,steam@cn,DIRECT
GEOSITE,category-games@cn,DIRECT
GEOSITE,cn,DIRECT
GEOIP,CN,DIRECT,no-resolve
```

## Cloudflare Tunnel：安全发布订阅

如果和笔者一样，没有给面板配置域名的话，经过了上述一系列操作，订阅现在仍然无法从公网获取。接下来，我们为订阅服务创建 Cloudflare Tunnel，保证订阅正常的获取和更新。当然，面板还是不会暴露给公网的，代理入站还是走 VPS IP 443 端口。

首先，更改 “面板设置” -> “订阅设置” -> “常规” 下的 “监听端口”，默认是 2096。

安装 Cloudflare 服务：

```bash
apt install -y cloudflared  # 安装 cloudflared
cloudflared tunnel login    # 登录 Cloudflare
```

这里会输出一个链接，我们复制到浏览器，完成 Cloudflare 的登录。

接着，创建隧道，这里仍然需要用到域名：

```bash
cloudflared tunnel create xui-sub                       # xui-sub 是示例隧道名
cloudflared tunnel route dns xui-sub <SUB_HOST>         # 给订阅域名创建 DNS 路由
```

然后写 `/etc/cloudflared/config.yml`：

```yaml
tunnel: 你的-tunnel-id
credentials-file: /etc/cloudflared/你的-tunnel-id.json

ingress:
  - hostname: <SUB_HOST>
    path: /clash/.*
    service: http://127.0.0.1:2096

  - hostname: <SUB_HOST>
    service: http_status:404

  - service: http_status:404
```

这里最关键的是：第一条只匹配 `/clash/.*`，其他路径全部 404。Cloudflare Tunnel 的 `ingress` 规则按顺序匹配；
没有 `path` 的 `hostname` 规则会匹配该域名下所有路径，所以 404 兜底必须放在订阅规则后面。
Cloudflare 官方文档也说明 `ingress rules` 会按顺序匹配，并要求最后配置兜底规则。

验证配置：

```bash
cloudflared --config /etc/cloudflared/config.yml tunnel ingress validate
cloudflared --config /etc/cloudflared/config.yml tunnel ingress rule https://<SUB_HOST>/clash/<CLASH_BASEURL>
cloudflared --config /etc/cloudflared/config.yml tunnel ingress rule https://<SUB_HOST>/anything
```

期望输出：

```text
/clash/test  → http://127.0.0.1:2096    # 默认端口是 2096
/anything    → http_status:404
```

最后安装为服务并启动：

```bash
cloudflared --config /etc/cloudflared/config.yml service install
systemctl enable --now cloudflared
systemctl status cloudflared --no-pager
```

如果还想更加安全，限制对订阅前缀的高频扫描，那么需要在 Cloudflare 的 "Security" -> "Security Rules" -> "Rate limiting rules" 中填写相应的规则，比如：

```text
(http.host eq "sub.example.com" and starts_with(http.request.uri.path, "/clash/"))
```

这一条 Tunnel 只负责发布订阅，不能和后面的代理 Tunnel 混为一谈。它把极少数订阅路径转发到 3x-ui 的订阅服务，面板管理端口依然只通过 SSH Tunnel 访问；真正承载 VLESS + XHTTP 流量的是另一个独立 hostname 和本机端口。

## 公网 IP 被封后的恢复：VLESS + XHTTP/H3 + Cloudflare Tunnel

前面的 RAW + REALITY 入站有一个很直接的问题：客户端必须先找到 VPS 的公网 IP。但是，如果 IP 被 GFW 或是其他原因封禁，还是可以解救的。

一般来说 SSH、Xray 和 VPS 的出站网络都不会坏，真正断掉的只是从客户端到 VPS 的入口。既然旧入口走不通，那么可以换一个入口，让客户端先连接 Cloudflare，再由 Cloudflare 把请求送回 VPS。

### 为什么原 IP 被封后仍然可以使用

整个连接过程大致如下：

```text
Mihomo
  → H3/QUIC + ECH
  → Cloudflare 边缘
  → Cloudflare Tunnel QUIC
  → VPS 上的 cloudflared
  → HTTP/TCP 回源到 127.0.0.1:44433
  → Xray
```

这张图看起来像是整条线路都在跑 H3，其实不是，这里把它们分清：

1. Mihomo 到 Cloudflare 使用 H3，也就是基于 QUIC 的 HTTP/3。
2. Cloudflare 再通过 Tunnel 把请求交给 VPS 上的 `cloudflared`。Tunnel 自己也可以使用 QUIC，但它和第一段不是同一条连接。
3. 到了 VPS 内部，`cloudflared` 只需要访问 `127.0.0.1:44433`，这里仍然是普通的 HTTP/TCP。

Cloudflare 目前不支持 HTTP/3 回源，所以没有必要为了这套方案去开启 x-ui 里的 QUIC Params。Xray 监听 `127.0.0.1:44433/TCP` 反而是正确的。如果回源协议写错，Cloudflare 还可能返回 502；如果绕开 Tunnel，把 Xray 的 UDP 端口直接开放到公网，又会重新依赖已经无法连接的 VPS IP。

### 在 3x-ui 建立 XHTTP 入站

笔者没有删除原来的 RAW + REALITY 入站，而是另外新建一条 XHTTP 入站。这样做比较方便：旧线路还能用的时候继续保留，出了问题也不会因为改动太多而无从排查。

面板里的选项很多，不过这次真正需要修改的主要是下面这些。其余不确定的实验性参数，先保持默认即可：

| 字段 | 配置 |
| --- | --- |
| 协议 | `VLESS` |
| Listen | `127.0.0.1` |
| 本地端口 | `44433`（示例，可自定义） |
| Transport | `XHTTP` |
| Host | `<XHTTP_HOST>` |
| Path | 128-bit CSPRNG 随机路径 |
| Mode | `packet-up` |
| Padding | `100-1000` |
| Uplink HTTP method | `POST` |
| 服务端 XMUX | 关闭 |
| x-ui QUIC Params | 关闭 |
| Flow | `xtls-rprx-vision` |
| VLESS Encryption | 由面板成对生成服务端 `decryption` 与订阅端 `encryption` |

其中 Path 可以理解为这条 XHTTP 入站的一道隐藏入口。它不应该使用日期、用户名或者几个能猜到的单词。如果不用面板自带的 CSPRNG，可以在本地运行：

```bash
python3 -c 'import secrets; print("/" + secrets.token_hex(16))'
```

这条命令会生成 16 个随机字节，也就是 128-bit 的随机值。只需要生成一次，然后分别填进服务端和客户端。（Path、UUID 和完整的 VLESS Encryption 字符串都不要出现在公开截图或日志中。）

VLESS Encryption 在面板里分成服务端的 `decryption` 和订阅端的 `encryption`。这两个值是一对，应由面板同时生成，不能从其他节点复制一个过来，也不要手工截掉其中一部分。脚本只会修改 H3、ECH 和 XMUX 等运行参数，不会替我们生成这些凭据。

还有一个容易看糊涂的地方：XHTTP 入站的安全层这里使用 `none`，客户端节点却要开启 TLS。原因是 TLS 到 Cloudflare 就结束了，Cloudflare 后面通过已有的加密 Tunnel 回到 VPS，并不等于后半段在公网明文传输。

### 复用现有 Tunnel，并使用独立 hostname

前面已经为订阅服务建立过 Tunnel，所以不需要再安装一套 `cloudflared`。可以继续使用原来的 Tunnel，只为 XHTTP 增加一个独立 hostname。笔者这里把订阅域名记作 `<SUB_HOST>`，把 XHTTP 域名记作 `<XHTTP_HOST>`，两者用途不同，不要混用。

在已有的 `/etc/cloudflared/config.yml` 中加入 XHTTP 规则，同时保留订阅路径限制和最后的 404：

```yaml
tunnel: <TUNNEL_ID>
credentials-file: /etc/cloudflared/<TUNNEL_ID>.json

ingress:
  - hostname: <XHTTP_HOST>
    service: http://127.0.0.1:44433

  - hostname: <SUB_HOST>
    path: /clash/.*
    service: http://127.0.0.1:2096

  - hostname: <SUB_HOST>
    service: http_status:404

  - service: http_status:404
```

然后为 `<XHTTP_HOST>` 单独创建 DNS 路由：

```bash
cloudflared tunnel route dns <TUNNEL_ID> <XHTTP_HOST>
cloudflared --config /etc/cloudflared/config.yml tunnel ingress validate
cloudflared --config /etc/cloudflared/config.yml tunnel ingress rule https://<XHTTP_HOST>/
systemctl restart cloudflared
```

这里的顺序不能随意调整。`cloudflared` 会从第一条开始往下匹配，最后一条 404 用来接住其他所有请求。3x-ui 的管理端口不应加入这里，它继续通过 SSH Tunnel 访问就好。

配置完成后，如果直接在浏览器里打开 XHTTP 域名，看到 404 不用马上怀疑 Tunnel 坏了。普通浏览器请求没有正确的 Path、UUID 和 XHTTP 请求结构，本来就不是一次有效连接。

### Cloudflare 侧的设置

Cloudflare 这边实际要改的内容不多。首先在 Speed 的 Protocol Optimization 中开启 HTTP/3。然后建立一条只匹配 XHTTP hostname 的 Configuration Rule，把 Request Body Buffering 和 Response Body Buffering 都设为 `None`。

所谓 Buffering，可以理解成 Cloudflare 是否先把请求或响应攒一部分，再继续转发。普通网页这么做便于安全检查，但 XHTTP 需要持续传输数据，等待缓冲反而可能拖慢连接。所以这里关闭缓冲，但只对 XHTTP hostname 生效，不能直接套到整个 Zone。

同理，也不要给这个 hostname 添加 Cloudflare Access 登录页、Managed Challenge 或太激进的 Bot/WAF 规则。XHTTP 客户端不是浏览器，不会点击登录按钮，也无法完成网页挑战，结果往往是把自己的连接一起拦住。

### 关联现有客户端并供多客户端使用

新建入站以后，还要把客户端关联进来。笔者最初差点在新入站里重新创建一批用户，后来发现 3x-ui 可以直接把已有客户端附加到另一条入站。这样既不需要复制 UUID，也不用更换原来的订阅链接；客户端刷新订阅后，会同时看到旧 Reality 节点和新 XHTTP 节点。

每个客户需要完成以下步骤：

1. 被附加到 XHTTP 入站。
2. 继续使用自己的订阅链接。
3. 刷新订阅，取得属于自己的 UUID、Path、Flow 和完整 VLESS Encryption 字段。
4. 在 Clash Verge Rev 中安装后文的 Global Extend Script。
5. 使用支持 XHTTP/H3、ECH、`reuse-settings` 和 VLESS Encryption 的新版 Mihomo。

这里又踩到一个坑：笔者自己的设备已经可以连接，但是在其他客户端上使用同一套处理方法时却一直失败。起初怀疑过 VPS、UUID 和入站关联，最后发现只是那些设备的 Mihomo 内核太旧。

从发布记录来看，`reuse-settings` 是 v1.19.23 才加入的，XHTTP 客户端的 H3 支持则从 v1.19.24 开始。截至 2026-07-11，稳定版已经到了 v1.19.28。不过版本更新很快，这里的数字只用来说明“旧内核确实可能不支持”，实际安装时还是应该去 Releases 页面确认。

脚本应用后，日志必须出现：

```text
[XHTTP-H3-ECH] updated 1 proxy(s)
```

如果显示 `skipped`，意思不是脚本运行失败，而是它没有找到符合条件的节点。这时检查最终配置中的 `type`、`network`、`server` 和 `tls` 即可，没有必要先去重装 VPS。

### Clash Verge Global Extend Script

3x-ui 生成的订阅并不会自动包含笔者想要的全部 H3、ECH 和 XMUX 设置，所以还需要 Clash Verge Rev 的 Global Extend Script，在配置加载时补上这些字段。

下面是笔者实际使用脚本的匿名化版本。使用前把 `TARGET_HOST` 换成自己的 XHTTP hostname。再次强调，它只修改加载到 Mihomo 里的运行参数，不会生成 UUID、Path、Encryption 或其他节点凭据；这些内容必须先由每个用户自己的订阅提供。

```javascript
// Clash Verge Rev persistent Global Extend Script.
// 只覆写目标 VLESS + XHTTP + TLS 节点，不生成任何节点凭据。

const TARGET_HOST = "xh.example.com"; // 改成自己的 XHTTP hostname
const DOH_SERVER = "https://dns.alidns.com/dns-query";
const DOH_BOOTSTRAP = "223.5.5.5";

function main(config) {
  if (!config || typeof config !== "object") return config;

  const proxies = Array.isArray(config.proxies) ? config.proxies : [];
  let changed = 0;

  for (const proxy of proxies) {
    if (!proxy || typeof proxy !== "object") continue;

    const isTarget =
      proxy.type === "vless" &&
      proxy.network === "xhttp" &&
      proxy.server === TARGET_HOST &&
      proxy.tls === true;

    if (!isTarget) continue;

    // H3 在 Cloudflare 边缘终止；VPS 上的 Xray 仍使用本机 TCP 回源。
    proxy.alpn = ["h3"];

    const previous =
      proxy["ech-opts"] && typeof proxy["ech-opts"] === "object"
        ? proxy["ech-opts"]
        : {};
    proxy["ech-opts"] = Object.assign({}, previous, { enable: true });

    const xhttp =
      proxy["xhttp-opts"] && typeof proxy["xhttp-opts"] === "object"
        ? proxy["xhttp-opts"]
        : {};
    xhttp.mode = "packet-up";
    xhttp["reuse-settings"] = {
      "max-concurrency": "16-32",
      "h-max-reusable-secs": "1800-3000",
      "h-keep-alive-period": 0
    };
    proxy["xhttp-opts"] = xhttp;
    changed += 1;
  }

  if (changed === 0) {
    console.log("[XHTTP-H3-ECH] skipped: target proxy not found");
    return config;
  }

  const dns =
    config.dns && typeof config.dns === "object" ? config.dns : {};
  config.dns = dns;
  dns.enable = true;

  if (!Array.isArray(dns["default-nameserver"]) ||
      dns["default-nameserver"].length === 0) {
    dns["default-nameserver"] = [DOH_BOOTSTRAP];
  }
  if (!Array.isArray(dns.nameserver) || dns.nameserver.length === 0) {
    dns.nameserver = [DOH_SERVER];
  }

  const proxyDns = Array.isArray(dns["proxy-server-nameserver"])
    ? dns["proxy-server-nameserver"]
    : [];
  if (!proxyDns.includes(DOH_SERVER)) proxyDns.push(DOH_SERVER);
  dns["proxy-server-nameserver"] = proxyDns;

  const policy =
    dns["proxy-server-nameserver-policy"] &&
    typeof dns["proxy-server-nameserver-policy"] === "object"
      ? dns["proxy-server-nameserver-policy"]
      : {};
  policy[TARGET_HOST] = [DOH_SERVER];
  dns["proxy-server-nameserver-policy"] = policy;

  console.log("[XHTTP-H3-ECH] updated " + changed + " proxy(s)");
  return config;
}
```

脚本做的事情可以拆成三部分：把 `alpn` 固定为 H3，打开 ECH，再加入 XHTTP 的 `reuse-settings`。最后这一项就是 XMUX，它会尽量复用已经建立的连接，减少反复握手。服务端面板中的 XMUX 仍然关闭，Clash 的全局 smux 也不用再加，否则反而会多套一层复用。

脚本还会为目标 hostname 补上 DoH。只有找到目标 XHTTP 节点时，它才会修改 DNS，所以不会无条件影响其他订阅。

### ECH 与 DoH：隐藏了什么，又没有隐藏什么

客户端建立 TLS 连接时，会先发出一个 ClientHello。没有 ECH 的情况下，这个“你好，我要访问哪个域名”的信息里会直接带上真实 hostname，也就是常说的 SNI。ECH 会把真正的 ClientHello 放进加密的内层，外面只留下 Cloudflare 提供的公共名称。RFC 9849 对这一过程进行了标准化；Cloudflare 当前使用的公共名称是 `cloudflare-ech.com`。

不过 ECH 只负责隐藏 ClientHello 中的真实域名，并不是把整条连接都藏起来。外部仍能看到 Cloudflare IP、UDP/443、连接时间和流量大小。Cloudflare 本身需要把请求转发到正确的 hostname，所以它仍然能看到真实 hostname、Path 和 HTTP 请求结构。到了 VPS，Xray 也需要知道通过认证的客户端和最终要访问的目标。

DNS 是另一回事。如果客户端先用普通 DNS 查询 `<XHTTP_HOST>`，域名可能在 TLS 握手之前就已经出现了。因此还需要 DoH 或 DoT，让 Mihomo 通过加密 DNS 查询 HTTPS/TYPE65 记录，并从中取得 ECHConfig。

ECHConfig 不是长期不变的，Cloudflare 可能会轮换它。笔者没有把某一次查询得到的 Base64 直接写死，而是让 Mihomo 每次通过 DNS 获取。免费 Cloudflare Zone 的控制台里也不一定能找到单独的 ECH 开关，这不代表一定要购买 Advanced Certificate Manager；先检查 HTTPS/TYPE65 记录里有没有 `ech=` 更直接。

## 性能测试、安全边界与故障排查

连接恢复以后，笔者第一件事就是测速。毕竟“能够连接”和“能够正常使用”还是两回事。下面的数据只来自笔者当时的网络和 VPS，用来说明排查过程，不能直接套到所有线路上。

### 从 H2 到 H3 的实测历程

最开始使用 H2 时，网页和小请求勉强正常，但是下载速度只有零点几 MB/s。VPS 直连测速却接近 92 Mbps，CPU 和内存也很空闲，所以问题不像是 VPS 性能不足。

为了确认是不是 H2 的问题，笔者做了一轮最简单的对比：UUID、Path、ECH、Encryption、XMUX、当前网络和下载文件都不动，只把 ALPN 从 H2 改成 H3。ALPN 是 TLS 握手时用来商量后续采用哪种应用层协议的字段，这里可以简单理解成只切换 H2/H3。结果如下：

| 传输 | 20 MB 下载结果 | 观察 |
| --- | --- | --- |
| H2 + packet-up | 约 0.525–0.674 MB/s | 高 RTT、丢包下受 TCP 队头阻塞影响明显 |
| H3 + packet-up | 约 5.07–5.79 MB/s | 三轮 20 MB 均成功，约提升 10 倍 |

差距比预想得还大。H3 的三轮 20 MB 测试全部成功，速度大约提高了 10 倍。原因不在于 H3 能降低物理延迟，而是它使用 QUIC，遇到丢包时不会像同一条 TCP 连接那样让后面的数据都排队等待，也就是文档里常说的“减少队头阻塞”。

之后继续测试，单连接 20 MB 大约为 4.79–6.60 MB/s；四路同时下载，合计约 9.5 MB/s，也就是约 76 Mbps。这个结果已经比较接近 VPS 直连的 92 Mbps，说明 XHTTP 并没有把整条线路卡死。剩下的差距更可能来自单连接、较长延迟、丢包，以及 Cloudflare 根据当前网络分配到的 Anycast 路径；如果 VPS 套餐本来就是 100 Mbps 端口，也已经离上限不远了。

当然，这只是笔者这条线路在当时的结果，不能保证换一个网络也能提高 10 倍。当前脚本只允许 H3，如果某个网络不能使用 UDP/443，它也不会自动退回 H2/TCP。速度变快的同时，也多了一个需要接受的限制。

### 后续性能优化的边界

测速不理想时，很容易继续搜索“优化参数”，然后把能找到的开关全部打开。笔者也考虑过 BBRv3 和 x-ui 的 QUIC Params，但检查以后没有这么做。

VPS 本来已经使用 `bbr + fq`，`cloudflared` 也有 4 条连接到东京 NRT 的 QUIC Tunnel，CPU 和内存都很空闲。更重要的是，慢的这一段是客户端到 Cloudflare 的 QUIC 连接，继续调整 VPS 的 TCP 拥塞控制并不能直接解决它。Xray 入站 QUIC 也不在当前连接路径中，所以仍然关闭。

后面如果继续优化，笔者认为下面这些更值得逐项测试：

- 保持 Mihomo 稳定版更新，并在升级后重新检查脚本日志和最终配置。
- A/B 测试把 XMUX `max-concurrency` 从 `16-32` 降到 `4-8`。这个值控制复用连接上的并发量，并不是越高越快。
- 只有上传慢时才测试 `sc-min-posts-interval-ms`；它影响 packet-up 的上传发包节奏，不是下载加速开关。
- 分别测试 IPv4 与 IPv6 的 Cloudflare 路由，记录实际 POP、RTT 和丢包。
- 改善运营商或 Anycast POP，往往比继续调 VPS 内核更直接。
- 大文件使用多连接下载，可以更接近线路总上限。
- 如果套餐确实只有 100 Mbps，想突破只能升级端口或更换 VPS。

这里的关键是一次只改一项。QUIC Params、BBRv3 或者一些很激进的发包参数，看起来都像是“性能开关”，但如果一起改，即使速度偶然提高，也不知道究竟是哪一项起了作用，更不知道它会不会带来新的不稳定。

### 安全边界与可能的 GFW 故障点

这套方案解决了笔者最直接的问题：客户端不再连接单独的 VPS IP，真实 SNI 也不会直接出现在 TLS ClientHello 里。但它并不是“开启以后就不会再出问题”。

Cloudflare 仍然能看到 XHTTP 外层的 hostname、Path 和 HTTP 请求形式，只是内部的 VLESS 数据又由 VLESS Encryption 保护。换句话说，它减少了暴露给沿途网络的信息，却没有让 Cloudflare 这一层完全看不见请求。

为了不把不同问题混在一起，笔者把它们整理成下面这张表。有些问题可以靠自己更换配置解决，有些则发生在客户端到 Cloudflare 的网络上，继续修改 VPS 并没有用。

| 风险 | 谁能处理 | 实际应对 |
| --- | --- | --- |
| 订阅、Path、UUID 泄露 | 使用者可控制 | 独立凭据、可信渠道、泄露后轮换，不公开截图和日志 |
| UDP/443/QUIC 干扰 | 运营商或网络策略主导 | 换网络或承载协议；本地调 Xray 参数无法解决系统性阻断 |
| DoH/TYPE65 干扰 | 解析器与网络共同决定 | 换可达解析器或网络；系统性封锁不能只靠 VPS 解决 |
| Cloudflare Anycast 路由差 | Cloudflare/运营商主导 | 比较 IPv4/IPv6、网络和 POP，保留实测记录 |
| `cloudflare-ech.com` + ECH 被整体处理 | Cloudflare、客户端实现和网络策略共同决定 | 等待实现或公共名变化，或改用其他承载；调 Path、BBR 无效 |
| VPS/Xray/cloudflared 故障 | 使用者可控制 | 监控服务、备份配置、检查监听与日志 |

为什么表里还要单独写 UDP/443 和 DoH？因为公开研究已经表明，GFW 可以读取 QUIC Initial 中仍然可见的 SNI；另外，ECH 又依赖加密 DNS 取得配置，如果 DoH 或 TYPE65 查询本身受到干扰，ECH 也可能无法正常工作。

所以笔者更愿意把这套方案理解为：它提高了针对单一 VPS IP 和真实 SNI 进行处理的难度，但外部仍能看到 Cloudflare IP、公共外层名、QUIC 连接和流量大小。它比原来的单 IP 直连多了几层保护，却不代表不可识别，更不代表以后永远不会失效。

### 故障排查

这套连接经过的环节比较多，出错时很容易在 VPS 和客户端之间来回乱改。笔者现在会从客户端开始，按照“客户端配置 → DNS/ECH → Cloudflare → Tunnel → 本机端口 → Xray”的顺序检查，并且每次只修改一个地方。

| 症状 | 优先检查 |
| --- | --- |
| 脚本显示 `skipped` | 节点的 `type`、`network`、`server`、`tls` 没有同时匹配 |
| 配置解析报错 | Mihomo 版本过旧，或当前内核不支持相应字段 |
| ECH/TYPE65 错误 | DoH 是否可达、HTTPS 记录是否含 ECHConfig、配置是否过期 |
| H3 握手超时但 Tunnel 正常 | 客户端到 Cloudflare 的 UDP/443 和运营商路径 |
| Cloudflare 404 | hostname、Path、ingress 顺序及 Host/SNI 是否一致；裸请求 404 可为正常 |
| Cloudflare 502 | `127.0.0.1:44433` 是否监听，`service` 的 HTTP/HTTPS 与端口是否写对 |
| 单流慢、并发快 | 长 RTT、单流拥塞、丢包、Anycast 路径和套餐上限 |
| `stream canceled by remote with error code 0`，但请求成功 | 可能只是 packet-up 请求被关闭或取消时的生命周期日志；结合失败率、客户端错误和 Tunnel 重连判断，不能只凭这一行认定故障 |

其中 404 和 502 最容易混淆。404 通常表示请求已经到达某条规则，只是 hostname、Path 或请求形式没有匹配；502 更像是 Cloudflare 已经找到 Tunnel，却无法连接后面的服务。例如 Xray 没有监听 `127.0.0.1:44433`，或者本来是 HTTP 回源，却误写成 HTTPS。遇到 502 时先检查本机端口和回源协议，比反复更换 UUID 更有效。

## 结语

至此，从 VPS 选购、安全加固、代理入站到订阅配置，基本流程就算走完了。更意外的是，公网 IP 后来无法连接以后，这台 VPS 也没有直接报废。通过 XHTTP 和 Cloudflare Tunnel 换一个入口，它仍然可以继续使用。

这次折腾最大的收获，倒不只是多配置了一条线路，而是终于弄明白了几件之前一直混在一起的事情：订阅 Tunnel 和代理 Tunnel 不是同一个用途；客户端的 H3 不会一路跑到 Xray；BBR 也不是看到速度慢就一定有效的开关。

实测中，H3 确实把单连接速度从不足 1 MB/s 提高到了约 5 MB/s，四路同时下载也接近 VPS 的直连上限。但换一个网络以后是否仍有同样效果，笔者也不敢保证。UDP/443、Cloudflare 路由和加密 DNS 仍然可能出问题，所以这篇文章还是和前面一样，只记录笔者在这个时间点真正配置、测试过的结果。以后再遇到新的问题，再继续补充吧。
