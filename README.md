# FlClash · Android

Android 上的手选分流模板。日常可按业务选择地区，在八个地区组里固定节点。

**当前版本 2.0**　[Jason-FlClash-2.0.yaml](./Jason-FlClash-2.0.yaml)　·　[迭代记录](./CHANGELOG.md)　·　[历史版本](./历史版本/)

> 两个订阅地址已留空。下载后在本机填写，直接订阅本页文件无法获取节点。只在自己的设备上保存含地址的副本。

## 首次使用

1. 下载 [Jason-FlClash-2.0.yaml](./Jason-FlClash-2.0.yaml)，另存为 `FlClash.local.yaml`。保留原文件，方便对比后续更新。
2. 在 `proxy-providers` 下，将 `Airport-Source` 和 `CF-Source` 各自的 `url` 填为可用的 HTTPS 订阅地址。使用能返回 Clash 格式节点列表的订阅。不要替换规则或图标的 URL。
3. 在 FlClash 的「配置」页点右上角添加，选「文件」并导入副本。点新卡片，在仪表盘确认运行中且出站为「规则」。
4. 打开「代理」核对 `OpenAI`、`Other AI`、`Airport-Sub` 和 `CF-Sub`。展开目标地区，确认有具体节点后再使用。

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

模板已移除私人启动节点。两个订阅源首次通过 `DIRECT` 下载，远程规则沿用 `Update`。如果订阅站本身无法直连，先用独立可用的连接完成初始化。不要让订阅只能经由它自己尚未加载的节点下载。

## 使用边界

- FAST.com 的页面与 API 使用测速策略。共享的 Netflix 下载域名仍沿原规则处理，单独切换 `Speed Test` 不能保证所有下载经同一节点。
- ChatGPT 语音匹配限定在 [官方清单](https://openai.com/chatgpt-voice.json) 内的 UDP 3478。内置清单是静态快照，更新版本时需重新核对。
- 订阅更新只更新节点，规则集按各自周期更新。升级主配置时，重新下载模板并在本地填写订阅。

## 规则与图标

公开规则来自 [blackmatrix7](https://github.com/blackmatrix7/ios_rule_script/tree/master/rule/Clash) 与 [ACL4SSR](https://github.com/ACL4SSR/ACL4SSR/tree/master/Clash)。图标来自 [Qure](https://github.com/Koolson/Qure) 和 [HotKids Rules](https://github.com/HotKids/Rules)。各资源沿用上游许可。

[FlClash 项目](https://github.com/concord-net/FlClash) · [Mihomo 代理集合](https://wiki.metacubex.one/config/proxy-providers/)
