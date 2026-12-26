# ASTER 2 号位 · FlClash 本机维护记录

**日常增删域名，改 `main` 已被引用的规则文件。调整这台机器的运行方式，改 `local-flclash-network` 的脚本。** 两个分支共用规则源，各自维护脚本。将主分支脚本整份覆盖到本机，会重新引入另一套 DNS 配置。

记录日期为 2026-12-26。验证环境为同一台 Windows 主机上的 ASTER 2 号位，FlClash 版本为 `0.9.7+2026122018`。当日基线为 [本机脚本 c0c19e4](https://github.com/BaiLiQX/BaiLiQX-Rules/commit/c0c19e4f75ed5bc2dda29233dfb97a423b6c6886) 和 [主分支 68f60fa](https://github.com/BaiLiQX/BaiLiQX-Rules/tree/68f60fadbc47f9877f5fb296196e8d955b2081d7)。以下数据用于以后复测，进程号、会话编号和节点延迟会变化。

## 先判断改动会影响谁

| 要改的内容 | 修改位置 | 2 号位如何生效 |
|---|---|---|
| 已有服务的域名、直连例外、MuMu 广告名单 | [main 的 Clash/rules](https://github.com/BaiLiQX/BaiLiQX-Rules/tree/main/Clash/rules) 中已引用的 YAML | 核心按 86400 秒周期尝试刷新对应规则源。急需生效时，在客户端可用的更新入口刷新该规则源并新建连接验证 |
| 新增或重命名规则文件、业务组、规则顺序、地区识别 | 检查两个分支各自的 `Clash/FlClash.js` | 本机需单独同步脚本逻辑，更新远程脚本并重新应用订阅。新增文件还需注册 Provider、引用规则并检查目标组 |
| 本机 DNS、探测、端口、故障转移偏好 | [本分支脚本](../Clash/FlClash.js) 和 FlClash 客户端覆写 | 仅在 2 号位调整。主分支继续服务其他设备 |
| 机场增删节点或改参数 | FlClash 订阅 | 两份订阅都关联本机脚本，当日均设为每 2 小时自动更新。更新后检查保留的手选节点是否仍存在 |
| 只换 AI 出口 | 客户端的 AI 组 | 保留原有节点定义，新建连接核对出口。若 Codex 也命中 AI 组，切换前留意正在进行的会话 |
| GeoSite、GeoIP 分类 | 客户端地理资源更新 | 当日自动更新间隔为 24 小时。分类名单可能在 YAML 不变时发生变化 |

[本机远程脚本地址](https://raw.githubusercontent.com/BaiLiQX/BaiLiQX-Rules/local-flclash-network/Clash/FlClash.js) 应关联到每份需要适配的订阅。新导入的订阅也要检查关联。脚本、订阅、规则源以及地理资源各自更新，刷新其中一项不会保证其余项已经更新。

当前 14 个规则源使用旧仓库名 `raw.githubusercontent.com/BaiLiQX/Perfect-Rules/main/Clash/rules/`。当日旧地址可用，个别请求遇到 503 后重试成功。下载成功还需检查响应内容、缓存和实际命中。修改本分支里的 YAML 副本不会改变线上规则。迁移到新仓库名时，要核对两个分支的 `ruleBaseURL`、测试中的地址断言和图标地址，逐项比对下载内容。旧链接后续能否继续解析需复查。

## 两个席位的边界

| 范围 | 当日状态 | 后续维护要求 |
|---|---|---|
| 1 号位 | Clash Verge Rev 的 `verge-mihomo.exe` 监听 `127.0.0.1:7897` | 只核对监听和连通性，不重启进程、不占端口、不修改其用户设置 |
| 2 号位 | FlClash 客户端通过 Helper 启动 `FlClashCore.exe`，混合端口为 `127.0.0.1:7890` | 当前用户 HKCU 开启系统代理，保留本地、私网和已有自定义绕过项。客户端登录自启和自动运行均开启 |
| Codex | 本席位启用了 `respect_system_proxy`，清理后观察到所有已建立的 Codex TCP 连接均到 7890 | 按当前会话筛选进程并检查实际连接。切换代理后，已有长连接可能继续使用旧端口 |
| 诊断遗留 | 7891 临时核心、独立启动脚本、临时目录和清理任务已移除，9090、9091 诊断接口已关闭 | 保留正式客户端及 Helper，不恢复临时启动项或常驻控制接口 |

两个席位共享网卡、路由和回环地址。不同用户的系统代理和不同端口能分开日常流量，无法限制另一个本机用户主动连接该端口。只使用系统代理，保持 TUN、DNS 劫持和局域网监听关闭，避免影响 1 号位和 Tailscale。绕过系统代理的软件及命中 Windows 绕过列表的请求可能不会进入 FlClash。

## 为什么保留本机适配

- **链路**　有线 IPv4 路径 MTU 实测 1480，网卡保持 1480。没有可用的公网 IPv6。FlClash 关闭 IPv6，保留 Windows 网卡原有设置。没有证据表明缺少 IPv6 足以解释本次故障。
- **解析**　当时向多家公网 DNS 发出明文 UDP/53 查询均超时，内网网关 DNS 和 Windows 解析可用。公共 DNS 的 IP 能通过 HTTPS 访问，不代表同一个 IP 的 UDP/53 可用。主分支使用域名形式的 DoH 上游，初始化解析依赖的公共 DNS 在这里有超时风险。不要把本机内网地址写死到通用分支。
- **故障证据**　曾出现核心进程存在而 7890 未监听。恢复监听后，内核查询国内域名仍超时，同一代理访问固定 IPv4 成功。早期独立核心改用系统解析后国内访问恢复，部分海外请求还出现 TLS 握手失败，切到故障转移后恢复。最后同一套 Helper 带新覆写也通过了测试。尚未单独证明端口最初未监听的原因、拦截位置或某个版本的内核缺陷。
- **取舍**　本机关闭内核 DNS、Fake-IP 缓存和强制 DNS 映射。本地解析依赖 Windows，主分支按国内外划分 DoH 的策略不生效。代理端也可能解析目标域名。此方案不保证全系统 DNS 加密或零泄漏。

### 合并脚本时保留的差异

1. 维持 `mode: rule`、`mixed-port: 7890`、`bind-address: 127.0.0.1`、`allow-lan: false`、`ipv6: false`、`tun.enable: false` 和 `dns.enable: false`。客户端 DNS 覆写键包含 `enable`、`ipv6`，两者均关闭。要检查最终配置，单看机场原始 YAML 容易误判。
2. 自动选择、地区测速和故障转移组用 `https://www.gstatic.com/generate_204`，期望 204，间隔 300 秒，超时 10000 毫秒。客户端手动测速也设为 10000 毫秒。测速结果反映该节点到探测站的当次可达性，实际业务另测。
3. 「外网通用」优先故障转移，再列自动选择、地区组和可用的机场全节点组。保留手选记录和订阅的故障转移顺序。原始节点完整保留，过滤提示项仅影响候选显示。两份订阅在适配时分别有 25、61 条节点定义，后续应对比同一份输入覆写前后的内容，不固定数量。
4. 保持局域网规则、Direct、MuMuAds、网络检测、AI 等业务组的优先级。AI 在宽泛的 Google 规则前，GitHub 在 Microsoft 前。国内直连只指向 `DIRECT`，最后由「一键代理」兜底。基线脚本生成 26 条规则，客户端当时报告 27 条，核验以实际命中为准。

## 改动后如何验收

先在本地备份客户端配置、数据库、脚本和订阅，记录当前所选组和系统代理绕过列表。使用客户端导出或停写后的一致性备份。备份包含敏感数据，留在仓库外。若当前远程维护会话依赖 7890，先在临时回环端口验证候选配置，避免直接停掉当前出口。

在仓库根目录运行以下只读检查。远程引用需已更新才能反映最新差异。

```powershell
git status --short --branch
git diff origin/main HEAD -- Clash/FlClash.js tests/flclash.test.cjs
node --test tests/flclash.test.cjs
git diff --check
```

本分支的自动化测试读取检出目录里的规则副本。主分支改过 YAML 后，还要核对线上文件和运行中的 Provider。当前测试对直连名单有明确预期，增删条目后同步检查测试用例，避免为了通过旧断言而删掉有效规则。

在 2 号位 PowerShell 中检查监听和连接。Helper 核心可能属于系统会话，判断端口归属时以实际监听进程为准。

```powershell
Get-ItemProperty 'HKCU:\Software\Microsoft\Windows\CurrentVersion\Internet Settings' |
  Select-Object ProxyEnable, ProxyServer
Get-NetTCPConnection -State Listen -LocalPort 7890,7891,7897,9090,9091 -ErrorAction SilentlyContinue |
  Select-Object LocalAddress, LocalPort, OwningProcess
$seat = (Get-Process -Id $PID).SessionId
$clients = Get-Process -Name codex -ErrorAction SilentlyContinue |
  Where-Object SessionId -eq $seat
Get-NetTCPConnection -State Established |
  Where-Object OwningProcess -in $clients.Id |
  Group-Object RemoteAddress, RemotePort | Select-Object Name, Count
```

显式指定代理端口，避免混入其他席位或环境变量的结果。以下命令丢弃响应正文，避免在记录中显示公网 IP。状态码只能说明连通情况，实际分流还要看客户端请求面板。要比较出口时，在本机分别用直连和 7890 请求同一个 IP 查询站，私下比对返回值。

```powershell
foreach ($site in 'www.baidu.com','www.bilibili.com','myip.ipip.net','github.com','www.google.com','api.ip.sb/ip','www.gstatic.com/generate_204') {
  curl.exe -q -x http://127.0.0.1:7890 --ssl-no-revoke --max-time 18 -sS -o NUL -w "$site %{http_code} via %{remote_port}\n" "https://$site"
}
curl.exe -q --noproxy '*' --ssl-no-revoke --max-time 18 -sS -o NUL -w "direct %{http_code}\n" https://www.baidu.com
```

| 验收项 | 2026-12-26 基线 |
|---|---|
| 国内 | 百度、哔哩哔哩均为 200，连接面板显示「国内直连」→ DIRECT。IPIP 返回 200，出口与显式直连一致 |
| 海外 | GitHub 200、Google 302，分别命中 GitHub、Google 组。IP 查询返回 200，出口与国内不同。探测站返回 204 |
| AI | ChatGPT 命中 AI → 外网通用 → 故障转移。连接记录只确认路由，不代表已验证账号或所有功能 |
| 台湾节点 | 当次客户端测速首轮 6/9 成功，重试后累计 8/9 成功，仍有一个超时。复测时使用相同地址和超时，结合实际网站判断 |
| 重启与隔离 | 客户端重启后分流仍正常，1 号位 7897 保持原进程并可访问 GitHub。整机重启和长时间无人值守更新尚未验收 |

当日晚间复查时，Google 返回 200。IPIP 一度在直连和 7890 两条路径上都出现 TLS 握手失败，重试后均为 200，返回的 IP 一致。遇到单站失败，先做相同时间、相同网址的直连对照，再结合其他站点和规则命中判断。

**发生回归时**，先区分端口未监听、解析超时、规则未更新和单节点故障。查看 FlClash 请求面板中的实际规则、策略组和最终出口。若只有新规则失效，先检查对应 Provider 的下载和缓存。若更换脚本后大范围失败，恢复上一次可用的本机脚本和客户端覆写，重新应用订阅再复测。保持另一席位的进程、端口、网卡和路由不变。
