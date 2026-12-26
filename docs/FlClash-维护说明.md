# FlClash 维护说明

日常增删网站、调整策略组选项和同步客户端的方法参见 [FlClash 规则修改指南](FlClash-规则修改指南.md)。本文主要记录 Fork 的设计取舍、边界及上游同步约定。

> **本机分支请先读 [ASTER 2 号位维护记录](FlClash-ASTER2.md)**。本机与主分支共用已引用的规则源，脚本、解析和测速设置各自维护。

## 当前改动

- AI 为手动选择组，候选按“外网通用 → 自动选择 → 故障转移 → 地区测速组 → 真实机场节点”排列；自动/故障组复用订阅中引用安全的分组，地区组沿用既有地区顺序，真实节点保持订阅顺序。流量、到期、更新节点/客户端和安卓/电脑/iOS 客户端说明等提示条目从 AI 菜单过滤，原订阅节点定义保持不变。
- 本机“外网通用”优先故障转移，其次为自动选择、地区测速组和可识别的机场全节点组。保留客户端已保存的选择。
- 业务分流组和“一键代理”的候选统一按“外网通用 → 自动选择 → 故障转移 → 地区测速组 → 国内直连 → 真实机场节点”排列。只重排已有候选，缺少的选项不补入；AI 原本没有国内直连，其他 11 个业务组及一键代理原本没有单条节点，均保留原有候选集合。多个自动/故障组按类别集中排列，类别内保留原顺序。
- 选择“外网通用”时，业务随该组选择自动选择、故障转移、地区测速组或机场名称组；具体原始节点请在机场名称组内选取，不再直接铺在“外网通用”。地区测速组和“国内直连”本身不加入这些引用。为防循环，引用任何业务组或“外网通用”的机场组都不会再被加入“外网通用”；业务组不直接加入机场名称组。原先业务若选中了机场名称组，更新后需重新选择“外网通用”或其他有效选项。
- 本机关闭内核 DNS，使用系统解析。主分支的境外 DoH 和节点解析策略仅适用于加载该版本脚本的设备。
- Copilot 推理端点归入 AI；GitHub Pages、容器仓库、Web IDE 和周边域名归入 GitHub。VS Code、包源及其余 Microsoft 服务保持原策略。
- AI 明确规则覆盖 Google AI 专用域名和常用 AI 服务的核心入口/API/资源，保留 GeoSite 分类兜底；Google 共享登录和普通搜索仍归 Google。见 [AI 分流说明](AI-分流说明.md)。
- 本机覆写明确关闭 TUN、Fake-IP 和 IPv6，保持系统代理模式。

## 原生资源自动更新

在 FlClash 的“资源”页右上角更多菜单中：

1. 将“自动更新”设为开启。
2. 将“自动更新间隔”设为 24 小时，或按自己的使用频率调整。

GeoSite/GeoIP 的下载和加载使用 FlClash/Mihomo 原生更新器。没有附加下载器、备份服务、更新历史记录系统或独立定时任务。

这是客户端运行期间的资源更新安排，不是电脑关机后仍在执行的云端任务。不要把“已开启”当作每次下载都必然成功。

该开关还控制远程脚本、图标等资源的自动更新，不只更新 Geo 数据。机场订阅自己的自动更新和运行核心 rule-provider 的 interval 则是不同层次。

## 跟随上游、跟随 fork 与固定版本

| 方式 | URL 形态 | 更新后会发生什么 | 维护责任 |
|---|---|---|---|
| 跟随上游分支 | `n0de-sudo/Perfect-Rules@main` | 上游改文件后，后续下载可取得新内容；CDN 可能有缓存延迟 | 依赖上游的修改和维护节奏 |
| 跟随 fork 分支 | `BaiLiQX/Perfect-Rules@main` | 只取得 fork 上已有的内容；fork 不会自动合并上游提交 | fork 维护者选择何时同步上游 |
| 固定提交 | URL 中使用完整 commit SHA | 重复下载仍是同一内容 | 维护者主动提升版本，更新前较容易比较变化 |

本机脚本取自 `local-flclash-network`。规则 Provider 从本 Fork 的 `main` 读取，缓存使用 `./rules/<文件名>-github.yaml`，图标仍使用 jsDelivr。Direct 在业务组之前匹配并交给「国内直连」→ DIRECT。

多数 provider 仅引用 GEOSITE 分类。固定小 YAML 的版本，不等于固定客户端 GEOSITE.dat 的完整名单版本。

## 后续同步上游

需要同步时，由维护者先读取 `n0de-sudo/Perfect-Rules` 的 main 差异，再合并到本 fork。不会定时自动合并上游。

同步时保留 AI 手动选节点、业务组防循环、规则顺序和本 Fork 的资源地址。对照[本机差异清单](FlClash-ASTER2.md#合并脚本时保留的差异)复核故障转移优先、系统解析、测速和双席位隔离。

同步前保留工作区未提交改动；有冲突时逐项处理，不用强制同步或历史重写覆盖 fork。发布前运行 `node --test tests/flclash.test.cjs`，再验证修改涉及的实际规则名单和代表站点。

本地 checkout 的 `origin` 为本 fork，`upstream` 为 n0de-sudo/Perfect-Rules；新 checkout 需自行添加 upstream。FlClash 资源自动更新只下载本 fork 已发布的内容，不负责合并 Git 提交。

## Windows 系统代理与 DNS 边界

- 2 号位使用规则模式和当前用户的系统代理，保持 TUN 关闭。
- 本机依赖 Windows 可用的 DNS。主分支使用的 Fake-IP 和按 GeoSite 分流的 DoH 在这里关闭。
- 不再监听 `0.0.0.0:53`，也不做 DNS 劫持。经 HTTP 系统代理的浏览器通常把目标域名交给代理处理，但其他程序可能绕过系统代理并调用 Windows DNS。可在 Windows 11 开启系统 DoH 保护这些非代理 DNS 查询，但这不是全系统代理，也不能承诺零泄漏。
- 测试时检查 FlClash 最终生效配置、浏览器目标连接及物理网卡 DNS 流量；DNSLeakTest 只能反映看到的解析器，不能单独证明 DNS 数据包从哪个出口发出。
- 本机适配仅在 Windows ASTER 2 号位验证。其他设备继续按自身网络条件选用脚本。

## 来源

- [FlClash 原生 Geo 更新入口](https://github.com/chen08209/FlClash/blob/main/core/geo.go)
- [资源自动更新](https://github.com/chen08209/FlClash/blob/main/lib/providers/actions/resources.dart)
- [资源页开关与周期](https://github.com/chen08209/FlClash/blob/main/lib/views/resources.dart)
- [Mihomo DNS](https://wiki.metacubex.one/config/dns/)
- [Mihomo TUN](https://wiki.metacubex.one/config/inbound/tun/)
