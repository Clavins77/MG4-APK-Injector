# # 根据大佬 [MG4-Playground](https://github.com/MG4-Playground/MG4-APK-Injector) 原项目,使用豆包修改,自测使用正常


# macOS 全新安装操作指南

> 对应 Windows 版的 `docs/02-Windows10全新安装操作指南.md`。
> 这里按「从一台没配置过的 Mac 到车机装好 APK」的顺序写，每步都给了**预期输出**，对不上就停下排障。

前提：原理部分先读 `01-实现原理.md`（DNS 劫持 / TLS 冒充 / 内容替换三层，与平台无关）。

> **想少敲命令**：双击 `MG4Installer.app`（或 `控制台.command` 用浏览器打开），授权一次后进入**分步向导**，
> 把下面 2→7 步全变成了「点一下按钮 + 看状态灯」。本文的 CLI 流程等价，排障时更透明，建议先看一遍再上界面。

---

## 第 0 步（可选）：图形界面向导

| 步骤 | 按钮 | 门槛（不满足时「下一步」是灰的） |
|---|---|---|
| 1 自检 | 重新检测 | Python / 证书 / APK 与规则一致 |
| 2 选择联网 | A 同一 Wi-Fi：确认 Mac 局域网 IP；B 热点：打开共享设置并重新检测 | A 显示局域网 IP/网关；B 出现 `bridge*` 网卡且网关 `192.168.2.1` |
| 3 车机连接 | 刷新；同一 Wi-Fi 设备多时按车机 IP/MAC 筛选 | ARP 列表有记录；车机不主动发包时也可继续 |
| 4 DNS | 同一 Wi-Fi：启用内置 DNS 后，在车机 Wi-Fi 高级设置把 DNS 指到 Mac；热点：写 hosts，失败再启用 DNS | 同一 Wi-Fi 模式内置 DNS 运行；热点模式域名解析到本机 |
| 5 代理 | 启动代理 | 443 端口起来，状态「运行中」 |
| 6 APK | 选中包（或拖入 .apk）→ 改显示名 → 应用并重启代理 | 规则指向该包 |
| 7 安装 | 车机侧操作 | 详情改写 → 命中本地 APK → 投递 100% 三条里程碑 |
| 8 还原 | 全部还原 / 分项还原 | 状态灯全灰 |

后端 `app_server.py` 只监听 `127.0.0.1:8765`（`MG4_UI_PORT` 可改），代理仍是 `0.0.0.0:443`。
两套入口不要同时起：CLI 的 `run.sh` 和界面的「启动代理」都会抢 443。

---

## 第 1 步：装好基础工具

```bash
xcode-select --install          # 已装会提示 already installed
python3 -V                      # 期望 Python 3.9+（系统自带即可）
openssl version
dig -v 2>&1 | head -1
```

不需要 `pip install` 任何东西：macOS 版代理只用标准库。
（`certs/sign_leaf.py` 重签证书时才要 `pip3 install cryptography`。）

---

## 第 2 步：体检

```bash
cd MG4-APK-Injector-Mac
./setup.sh check
```

预期输出（APK 还没放时会有一条 FAIL，属正常）：

```
=== 环境体检 (macOS) ===
[OK] Python: Python 3.9.x (/usr/bin/python3)
[OK] 证书存在: pki/chain.pem
[OK] 证书存在: pki/leaf.key.pem
[INFO] 叶子证书到期: Nov 10 14:51:19 2027 GMT
[OK] 证书未过期
  规则: serve 2 条 / patch 1 条
  [FAIL] APK 不存在: apk/2.apk
[WARN] 没有 bridge 网卡 (互联网共享没开), 网关先用兜底 192.168.2.1
[WARN] hosts 劫持 0/3
[OK] 443/tcp 端口空闲
[OK] 53/udp 端口空闲
```

---

## 第 3 步：开「互联网共享」（macOS 版的「开热点」）

**系统设置 → 通用 → 共享 → 互联网共享**

| 选项 | 选什么 | 为什么 |
|---|---|---|
| 共享来源 | **以太网** 或 **iPhone USB** | Wi-Fi 不能既连上游又发热点 |
| 给以下设备共享 | **Wi-Fi** | 车机走 Wi-Fi 连 |
| Wi-Fi 选项 | 网络名 / 频道 / WPA2 密码 | 车机要能搜到 |

打开左侧开关。然后：

```bash
./setup.sh hotspot
```

预期：

```
[OK] 共享网卡 bridge100 已存在, 网关 192.168.2.1
    inet 192.168.2.1 netmask 0xffffff00 broadcast 192.168.2.255
```

> 没有 `bridge100` 说明共享没起来。没插以太网/iPhone 时开关会灰掉或自动关掉。

**网段冲突自检**：如果上游路由器也是 `192.168.2.x`，先换上游网段，否则车机分不清「网关」和「路由器」。

---

## 第 4 步：放 APK 并改规则

**推荐一条命令搞定**（自动读包名/版本/算体积）：

```bash
python3 switch_apk.py apk/myapp.apk "商店里显示的名字"
python3 switch_apk.py --check      # 复核
```

不想用脚本就手动改，见下面。

<details><summary>手动改</summary>

```bash
cp ~/Downloads/myapp.apk apk/myapp.apk
python3 -c "import os;s=os.path.getsize('apk/myapp.apk');print('bytes',s,'->',s//1024,'KB /',s//1048576,'M')"
```

改 `store_rules.json` 四处（**两条 serve 都要改**，一条是旧 OSS 域名，一条是 2026-11 起的新 CDN）：

```json
"apk_path": "apk/myapp.apk",
"apk_size": <上面打印的 bytes>,
"serve": [
  { "host": "prod-dp-public-es33.oss-cn-shanghai.aliyuncs.com", "path_prefix": "/ecology/", "file": "apk/myapp.apk" },
  { "host": "prod-dp-public-es33-tos.z-onesoft.com",            "path_prefix": "/ecology/", "file": "apk/myapp.apk" }
],
"patch": [ { "set": {
  "data.appName": "你的应用名",
  "data.appPackage": "你的包名",
  "data.appActualSize": "<bytes//1024>",
  "data.appDisplaySize": "<bytes//1048576>M"
} } ]
```

</details>

改完再跑一次 `./setup.sh check`，`apk_size` 和实际不一致会直接 FAIL。

> 装多个 App 要分轮：商店一次只能挂一个 APK。每轮 `switch_apk.py` 换包 → **重启代理** → 车机清一次商店数据 → 安装。

---

## 第 5 步：劫持 DNS

```bash
sudo ./setup.sh hosts
```

预期：

```
=== hosts 劫持 -> 192.168.2.1 ===
[OK] 已备份 /etc/hosts -> /etc/hosts.mg4.bak
[OK] 已写入 3 条记录
```

然后**必须验证**：

```bash
./setup.sh dnscheck
```

预期三个域名都回 `192.168.2.1`：

```
[OK] prod-r-platform.z-onesoft.com -> 192.168.2.1 (劫持生效)
[OK] prod-dp-public-es33.oss-cn-shanghai.aliyuncs.com -> 192.168.2.1 (劫持生效)
[OK] prod-dp-public-es33-tos.z-onesoft.com -> 192.168.2.1 (劫持生效)
```

如果回的是真实公网 IP → 说明 macOS 共享 DNS 没读 hosts，跳到本篇末尾「DNS 兜底三档」。

---

## 第 6 步：启动代理

```bash
sudo ./run.sh
```

预期：

```
=== 启动车机 APK 注入 (macOS) ===
  python : /usr/bin/python3
  网关   : 192.168.2.1
[OK] APK: .../apk/myapp.apk (157605849 bytes)
[INFO] 53 已被占用, 走 hosts 模式
=== 代理 443 ===
  日志: .../proxy.log
[10:00:01] [INFO] 代理已启动: https://192.168.2.1:443  (单 SSLContext, 多 SAN)
[10:00:01] [INFO] serve 规则 2 条 / patch 规则 1 条
```

`53 已被占用` 是**正常的**（mDNSResponder 占着），hosts 模式不需要它。

### 自检（另开一个终端，代理保持运行）

```bash
sudo python3 selftest.py
```

预期结尾：`结果: N 通过 / 0 失败`（N 一般 50 多）。
离线或没放 APK 时项数会少几项，属预期；纯本地逻辑用例（chunked 解码、patch 字段改写、响应完整性）仍应全 PASS。

---

## 第 7 步：车机侧

1. 车机连上 Mac 共享出来的 Wi-Fi（密码即第 3 步设的）。
2. **设置 → 应用管理 → 应用商店 → 清除数据**。
3. 打开应用商店，进「最美天气」详情页 → 名称/包名/体积应已变成你填的。
4. 点「安装」→ `proxy.log` 出现：

```
[serve] 规则命中 prod-dp-public-es33-tos.z-onesoft.com/ecology/ecofile-xxxx.apk -> 本地 APK myapp.apk (157605849 bytes)
[serve] 投递进度 ...
[serve] 投递完成 157605849 bytes == APK 大小 157605849 OK
```

`投递完成 ... OK` 是成功标志，之后车机安装的就是你的 APK。

---

## 日志怎么读

| 日志行 | 含义 |
|---|---|
| `--> POST prod-r-platform.z-onesoft.com/eco/ippf/...` | 车机打到了本机（DNS 劫持 OK） |
| `[patch] 改写成功 N 个字段: ...` | 详情 JSON 改成功 |
| `patch 未命中任何字段, 原样转发` | 字段路径对不上，检查 `set` 的点路径 |
| `响应不是 JSON (enc=...), body前32字节=` | 上游回的不是 JSON（被 WAF/登录页挡了，或压缩没解开） |
| `[serve] 规则命中` | 下载被拦下，走本地 APK |
| `[pass] 原样转发` | 非规则域名透传 |
| `TLS 握手失败: ... SSLV3_ALERT_HANDSHAKE_FAILURE` | 车机不认这张叶子证书（信任库已更新），本方案失效 |

---

## DNS 兜底三档（macOS 特有）

Windows 版只需要 hosts，因为 ICS 的 DNS 代理明确会读 hosts。macOS 的共享 DNS 由 mDNSResponder 提供，
**系统版本之间行为不一致**，所以做了三档：

### A 档：hosts（默认）

```bash
sudo ./setup.sh hosts && sudo ./run.sh --no-dns
```
最省事，多数机器通。

### B 档：自己接管 53

```bash
sudo ./run.sh --dns
```

* 起来：`[OK] DNS 已接管 192.168.2.1:53`，`dns.log` 里能看到车机查询，`<- 劫持` 表示命中。
* 起不来：`绑定 192.168.2.1:53 失败: Address already in use` → mDNSResponder 占着，走 C 档。

单独起（便于盯着日志）：

```bash
sudo python3 dns_hijack.py --port 53 --wildcard z-onesoft.com
```

### C 档：pf 重定向 + 内置 DNS（终极兜底）

```bash
sudo ./setup.sh pf-dns on
sudo python3 dns_hijack.py --listen 127.0.0.1 --port 15353 --wildcard z-onesoft.com
```

`pf-dns on` 生成 `/etc/pf-mg4-dns.conf`：

```
rdr pass on bridge100 inet udp from any to 192.168.2.1 port 53 -> 127.0.0.1 port 15353
```

并执行 `pfctl -f /etc/pf-mg4-dns.conf -e`。这条绕开「共享 DNS 认不认 hosts」的问题，
连 mDNSResponder 占着 53 都不影响。

* 关掉：`sudo ./setup.sh pf-dns off`（`pfctl -d` + 还原 `/etc/pf.conf`）
* ⚠️ 这会**替换当前 pf 规则集**。你的 Mac 没自定义 pf 规则就没影响。
* 为什么用 15353 而不是 5353：5353 是 mDNS（Bonjour）的端口，一定被占。

---

## 常见问题

**Q：必须用 sudo 吗？**
绑 443 和 53（<1024）必须 root，改 `/etc/hosts`、pf 也要 root。`setup.sh check` 不需要。

**Q：sudo 之后 Python 换了个，装的东西找不到？**
`sudo` 走 secure_path，未必是你 `which python3` 那个。`run.sh` 里已经优先 `/usr/local/bin`、`/opt/homebrew/bin`、`/usr/bin`；
要指定就用 `sudo /path/to/python3 proxy_server.py`。

**Q：能不开共享、直接用车机和 Mac 同一个 Wi-Fi 吗？**
可以，但必须在车机 Wi-Fi 高级设置里把 DNS 手动指向 Mac 的局域网 IP，并在向导第 4 步启用 Mac 内置 DNS；此时只改 Mac 的 `/etc/hosts` 对车机无效。路由器不能开 AP/客户端隔离。若车机不允许单独改 DNS，仍需用 iPhone USB/有线作为上游开 Mac 热点，或在路由器侧改 DHCP DNS。

**Q：证书过期了？**
`python3 certs/sign_leaf.py` 重签（需要 `pip3 install cryptography`），重启代理即可。当前证书到 2027-11-10。

**Q：能同时只在代理里看流量、不替换 APK 吗？**
可以，把 `store_rules.json` 的 `serve` 清空（`"serve": []`）就只做详情改写，不影响下载。

---

## 还原顺序

```bash
sudo ./setup.sh pf-dns off      # 如果动过 pf
sudo ./setup.sh restore
# 代理窗口 Ctrl+C
# 系统设置 → 通用 → 共享 → 关掉互联网共享
```
