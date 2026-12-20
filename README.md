# FlClash · Android

Android 上的手选分流模板。日常可按业务选择地区，在八个地区组里固定节点。

**当前版本 2.2**　[Jason-FlClash-2.2.yaml](./Jason-FlClash-2.2.yaml)　·　[迭代记录](./CHANGELOG.md)　·　[历史版本](./历史版本/)

> 仓库仅提供脱敏模板。已填好地址和域名的个人副本可直接导入，请勿公开或提交。使用仓库模板时请完成下面的地址和主机名替换。

## 首次使用

1. 下载 [Jason-FlClash-2.2.yaml](./Jason-FlClash-2.2.yaml)，另存为 `FlClash.local.yaml`。保留原文件，方便对比后续更新。
2. 在 `proxy-providers` 下，将 `Airport-Source` 和 `CF-Source` 各自的 `url` 填为可用的 HTTPS 订阅地址。使用能返回 Clash 格式节点列表的订阅。不要替换规则或图标的 URL。
3. 把 `airport-source.invalid`、`cf-source.invalid` 分别替换为两条订阅地址的主机名。例如 `https://sub.example.org/list` 只取 `sub.example.org`。不要把路径或参数写入规则。每个占位域名在 DNS 策略中各有一处。两源同主机时只保留一组对应条目。
4. 在 FlClash 的「配置」页点右上角添加，选「文件」并导入副本。先保留旧配置，选中新卡片后，在仪表盘确认运行中且出站为「规则」。
5. 打开「代理」核对 `OpenAI`、`Other AI`、`Airport-Sub` 和 `CF-Sub`。展开目标地区，确认有具体节点后再使用。

## 订阅首次加载与刷新

仅给两个订阅主机配置独立的加密 DNS，使用可直连的 IP 地址引导。直连请求遵循 `nameserver-policy`，其余直连解析仍默认使用 `system`。海外业务分组、节点解析和规则优先级保持不变。

FlClash 可能为每个配置重写缓存路径。首次使用请核对两个来源的更新时间，再分别刷新并检查地区组。若更新失败，请保留旧配置和已有缓存，核查订阅是否能直连、是否重定向到其他主机，以及返回的内容是否包含 `proxies` 列表。共享错误信息时请隐藏完整地址。

## 国内直连与 DNS

1. 使用规则模式，确认 `Mainland` 选中 `DIRECT`。FlClash 可能记住原有同名组的选择。
2. 国内名单和局域网使用 `system`，直连的默认 DNS 来自当前 Wi-Fi 或移动网络。系统解析不保证加密。切换网络时，等待手机获取新的 DNS 地址后再重试。
3. 海外业务和代理节点保留独立加密解析。阿里、腾讯的地址用于代理节点、加密解析服务器和规则下载站的域名。建议关闭「常规 → 内核 → 追加系统DNS」，避免把系统 DNS 也加入海外查询。使用过自定义 DNS 时，检查「进阶配置 → DNS」中是否有覆盖模板的设置。
4. 在「连接」里检查 `vjshi.com`、`douyinstatic.com`、`bilivideo.net` 等域名。命中后应显示 `Mainland → DIRECT`。如果出现卡顿，先查看相应图片和视频资源的连接记录，再比较同一网站在 Wi-Fi 和移动网络上的表现。

`CN-Domains` 和 `CN-IP` 每天从 [MetaCubeX](https://github.com/MetaCubeX/meta-rules-dat/tree/meta/geo) 检查更新。首次下载失败时，`CN-Core` 仍覆盖上述站点等常用域名。未识别的域名可能进入 `Global`。IP 匹配只使用已有地址，减少额外查询。

[FlClash 配置合并逻辑](https://github.com/concord-net/FlClash/blob/v0.9.6/lib/common/task.dart#L428-L457) · [Android 网络 DNS 来源](https://github.com/concord-net/FlClash/blob/v0.9.6/android/service/src/main/java/com/follow/clash/service/NetworkObserver.kt)

## 默认分流

| 用途 | 策略组 | 初始选择 |
| --- | --- | --- |
| 国内服务 | `Mainland` | 直连 |
| 未单独匹配的国际流量 | `Global` | 日本 |
| Google 搜索、登录、Gemini、Flow、Google One | `Google AI` | 美国 |
| ChatGPT、OpenAI 官网和 API | `OpenAI` | 日本 |
| Claude、Grok、Perplexity 等 | `Other AI` | 日本 |
| X 与图片、视频资源 | `X` | 日本 |
| YouTube、Twitch | `Streaming` | 跟随 Global |
| Spotify | `Spotify` | 香港 |
| TradingView、Cornix | `Trading` | 日本 |
| 测速站点 | `Speed Test` | 跟随 Global，可选直连或具体节点 |

表中为初始选择。使用过同名策略组时，客户端可能沿用之前的手选结果。修改 `Global` 只会影响跟随它的业务。

## 如何换线

- **固定节点**　以 X 为例，先选 `X → Japan-Sub`，再到 `Japan-Sub` 选择节点。相同地区组共享选择。
- **同地区不同节点**　让 X 沿用 `Japan-Sub`，在 `Airport-Sub` 另选一条日本节点，再让 `OpenAI` 使用 `Airport-Sub`。其他引用该总入口的业务也会随之变化。
- **暂停 AI 新连接**　可以在三个 AI 组的任意一个中选择 `REJECT`。恢复时改回原地区。
- **预留入口**　`Japan-VPS` 暂时只有 `REJECT`，不参与默认分流。需要自动测速选线时，可主动选择 `Auto`。

## 订阅更新

模板已移除私人启动节点。两个订阅源通过 `DIRECT` 下载和刷新。九份远程规则通过隐藏的 `Update` 更新，需要有可用的日本或 CF 候选节点。如果订阅站本身无法直连，先用独立可用的连接完成初始化。不要让订阅只能经由它自己尚未加载的节点下载。

## 使用边界

- FAST.com 的页面与 API 使用测速策略。共享的 Netflix 下载域名仍沿原规则处理，单独切换 `Speed Test` 不能保证所有下载经同一节点。
- ChatGPT 语音匹配限定在 [官方清单](https://openai.com/chatgpt-voice.json) 内的 UDP 3478。[远程地址清单](https://github.com/poohyeban/shadowrocket-rules/blob/dda5c6c7b9449c948eb702f74175ad5e5732430c/rules/OpenAI/Sources/OpenAI-Voice-IP-NoResolve.list)固定到已核对的快照，后续随主配置更新。
- 订阅更新只更新节点，规则集按各自周期更新。升级主配置时，按新版模板在本地核对订阅和主机名。

## 规则与图标

公开规则来自 [blackmatrix7](https://github.com/blackmatrix7/ios_rule_script/tree/master/rule/Clash) 与 [ACL4SSR](https://github.com/ACL4SSR/ACL4SSR/tree/master/Clash)。图标来自 [Qure](https://github.com/Koolson/Qure) 和 [HotKids Rules](https://github.com/HotKids/Rules)。各资源沿用上游许可。

[FlClash 项目](https://github.com/concord-net/FlClash) · [Mihomo 代理集合](https://wiki.metacubex.one/config/proxy-providers/)
