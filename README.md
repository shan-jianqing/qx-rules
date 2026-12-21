# Quantumult X 分流订阅

四个分流 URL 保持不变。「海外网站」已改名为「全球加速」，仍使用 `Overseas.list`。在「设置 → 分流 → 引用资源」中编辑现有条目，选择策略并更新。四份文件都是 QX 原生格式，无需资源解析器。

| 资源名称 | 策略 | 用途 |
| --- | --- | --- |
| [规则修正](Unbreak.list) | DIRECT | 放行少量被误拦的国内服务 |
| [金融直连](Finance.list) | DIRECT | 内地与香港银行、支付、基金、内地证券及行情 |
| [国内网站](China.list) | DIRECT | 微信、哔哩哔哩、Microsoft Authenticator 登录、国内应用和中国大陆 ASN |
| [全球加速](Overseas.list) | PROXY | 海外应用、AI、Google Voice、TikTok、国际媒体及海外交易平台 |

## 从旧订阅迁移

1. 先备份配置，保留节点、局域网规则、广告拦截和重写。将原「海外网站」的名称改成「全球加速」。若已有同名旧资源，保留使用本仓库地址的那一条即可。名为「全球加速」的策略组可以保留，确保实际选中代理节点。
2. 点「全部更新」。确认四份资源加载成功，再取消勾选旧版的海外抖音、Google Voice、OpenAI、国际媒体、原 RuleGo 全球加速和哔哩哔哩分流。保留哔哩哔哩的去广告重写。若此前单独使用微信分流，微信已在国内网站中。
3. 建议「规则修正」放在需要修正的广告拦截前。专用策略按需保留，例如希望 Spotify 单独选节点时，可保留其原资源并放在合并规则前。其后放金融直连、全球加速和国内网站。检查是否有更具体的本地规则或强制策略覆盖了预期结果。
4. 主页用三色风车规则模式。保留已有的局域网直连、`geoip, cn, direct` 和唯一的 final。若使用 `final, 兜底分流`，把「兜底分流」选为代理。若已使用 `final, proxy`，无需再加。
5. 在「网络活动」中点开新连接，查看主机、命中规则、策略和实际出口。若更新或测试失败，可重新勾选旧资源，取消勾选对应的新资源，恢复之前的策略。

## 四个订阅地址

已有下列地址的用户只需更新。列表中的资源名称由本机的 `tag` 决定。若仍显示旧名，手动改一次即可。策略组名与资源名彼此独立。

**规则修正**

```text
https://raw.githubusercontent.com/shan-jianqing/qx-rules/main/Unbreak.list
```

**金融直连**

```text
https://raw.githubusercontent.com/shan-jianqing/qx-rules/main/Finance.list
```

**国内网站**

```text
https://raw.githubusercontent.com/shan-jianqing/qx-rules/main/China.list
```

**全球加速**

```text
https://raw.githubusercontent.com/shan-jianqing/qx-rules/main/Overseas.list
```

## 规则范围

- Chrome 打开的网页按目标网站分流。Chrome 和 Google 自身的服务域名走代理。没有为整个浏览器添加 User-Agent 代理规则。
- Microsoft Authenticator 的登录、设备注册和多因素验证相关域名直连。其他应用共用这些域名时也会直连。Copilot 和 GitHub 的主站走代理。
- `snssdk.com` 为抖音等应用共用，保留直连。`apm-misaka.biliapi.net` 随国内哔哩哔哩直连，`biliintl.com` 走代理。
- 合并上游后，部分 Apple 服务、第三方登录、共享网络和媒体资源也在代理范围内。AS20473 涵盖多个服务。仅在 User-Agent 可见时才能匹配相应规则。不同策略组的强制策略和更具体的规则可能改变出口。
- 分流依据网络请求，不能保证一个应用的所有连接走同一个出口。DIRECT 不会关闭 iOS 的 VPN 或 MitM。不要为金融应用添加解密规则。需要关闭 VPN 的场合请先断开 QX。

## 可选重写 · 养基宝去广告

[查看规则](YangJiBaoAds.conf) · 在「设置 → 重写 → 引用资源」点右上角的链条加号，粘贴下方地址。关闭资源解析器，保存并勾选。此文件独立于四个分流订阅。

```text
https://raw.githubusercontent.com/shan-jianqing/qx-rules/main/YangJiBaoAds.conf
```

- 开启重写。HTTPS 请求还需要已配置且信任的 MitM。不要额外添加养基宝、银行或支付服务的主机名。没有配置 MitM 时，可先只用现有的分流去广告。
- 根据[养基宝隐私政策](https://page.yangjibao.com/policy.html)列出的广告 SDK 和[社区记录](https://github.com/May-3/adblock-rules)筛选第三方广告域名，部分路径参考 [ultra+](https://yfamilys.com/rewrite/adultraplus.conf)。不加载外部脚本，不修改账户或持仓数据。
- 仅离线测试了 URL 匹配。完全退出养基宝后重新打开，在「网络活动」中检查广告请求和正常功能。已缓存或自有服务器返回的广告、开屏倒计时可能仍会出现。其他使用相同广告平台的应用也可能受影响，例如无法播放激励视频。如有异常，取消勾选此重写再测试。

## 维护与来源

2026-12-21 整理。QX 更新时读取本仓库 main 分支，不会自动拉取各上游的后续改动。反馈漏分流时请只提供必要的主机名与命中策略，切勿上传证书、账号、完整请求或订阅密钥。

合并时将域名、关键词、网络和应用标识转换为 QX 原生规则，移除其他客户端专属参数，统一出站策略、去重并处理上述两处冲突。

- blackmatrix7 的 [TikTok](https://github.com/blackmatrix7/ios_rule_script/blob/master/rule/QuantumultX/TikTok/TikTok.list) 和 [OpenAI](https://github.com/blackmatrix7/ios_rule_script/blob/master/rule/QuantumultX/OpenAI/OpenAI.list) 规则部分沿用 [GPL-2.0](LICENSE-GPL-2.0)。
- ddgksf2013 的 [Google Voice](https://github.com/ddgksf2013/Filter/blob/master/GoogleVoice.list) 和 [国际媒体](https://github.com/ddgksf2013/Filter/blob/master/Streaming.list) 并入全球加速，[StreamingSE](https://github.com/ddgksf2013/Filter/blob/master/StreamingSE.list) 并入国内网站。
- ConnersHua 的 [RuleGo Proxy](https://github.com/ConnersHua/RuleGo/blob/master/Surge/Ruleset/Proxy.list) 并入全球加速。
- 登录域名参考 [Microsoft 365 终结点](https://learn.microsoft.com/en-us/microsoft-365/enterprise/urls-and-ip-address-ranges) 与 [Authenticator 通行密钥](https://learn.microsoft.com/en-us/entra/identity/authentication/how-to-support-authenticator-passkey)。
- [ddgksf2013 / Unbreak](https://github.com/ddgksf2013/Filter/blob/master/Unbreak.list) 用于核对误拦截。仅保留 8 个国内例外，不再为 Google 更新、消息连接或通用统计域名统一指定直连。
- [blackmatrix7 / WeChat](https://github.com/blackmatrix7/ios_rule_script/blob/master/rule/QuantumultX/WeChat/WeChat.list) 用于核对微信域名覆盖。相同后缀归并，支付域名归入金融，去掉按 User-Agent 整体直连的匹配，让内嵌网页按目的地分流。
- [VirgilClyne / GetSomeFries](https://github.com/VirgilClyne/GetSomeFries/blob/main/ruleset/ASN.China.list) 的中国大陆 ASN 数据依 [GPL-3.0](LICENSE) 整理。仅转换启用项，移除注释、去重并显式指定直连。AS132203 已包含在内。
- [Telegram 官方网段](https://core.telegram.org/resources/cidr.txt) 用于补充直接连接 IP 的流量。语法参考 [Quantumult X 官方示例](https://github.com/crossutility/Quantumult-X/blob/master/sample.conf)。
