# Quantumult X 分流订阅

在「设置 → 分流 → 引用资源」中编辑已有条目，替换资源地址。下面四份文件使用 Quantumult X 原生格式，无需开启资源解析器。先备份当前配置，保留节点、重写、证书和局域网规则。

| 原条目 | 建议名称 | 策略 | 内容 |
| --- | --- | --- | --- |
| 规则修正 | 规则修正 | DIRECT | 微信 DNS、腾讯视频和哔哩哔哩的少量放行规则 |
| 微信直连 | 金融直连 | DIRECT | 内地银行、香港银行、Wise、Roogoo、支付、基金与内地券商 |
| 全球加速 | 全球加速 | PROXY 或已选代理节点的「全球加速」 | Schwab、thinkorswim、TradingView、币安、欧易、Google、AI、X、Telegram 等 |
| 国内网站 | 国内网站 | DIRECT | 微信、QQ、国内应用及中国大陆 ASN |

## 四个订阅地址

**规则修正**

```text
https://raw.githubusercontent.com/shan-jianqing/qx-rules/main/Unbreak.list
```

**金融直连**（替换原「微信直连」）

```text
https://raw.githubusercontent.com/shan-jianqing/qx-rules/main/Finance.list
```

**全球加速**

```text
https://raw.githubusercontent.com/shan-jianqing/qx-rules/main/Overseas.list
```

**国内网站**（已包含微信）

```text
https://raw.githubusercontent.com/shan-jianqing/qx-rules/main/China.list
```

## 第一次使用

1. 保存并勾选四个条目，点「全部更新」。有「资源解析器」开关时，对这四项关闭。规则修正放在需要修正的广告拦截列表之前，金融直连、全球加速和国内网站按表格的相对顺序排列。若有独立的 AI、媒体、Apple 等专用规则，可以保留。
2. 主页长按风车选三色规则模式。为 PROXY、全球加速和已启用的海外专用策略组选可用节点。哔哩哔哩选直连，苹果服务按需选择，日常建议直连。引用资源中指定的强制策略会覆盖文件中的策略。
3. 检查本地分流结尾。已有 `geoip, cn, direct` 和 `final, 兜底分流` 时，把「兜底分流」选为代理即可。已有 `final, proxy` 也可直接保留。如果缺少中国大陆 IP 直连或默认出口为直连，才需在原配置的 `[filter_local]` 中调整末尾两行，保留其他本地规则，且只留一条 final。

```ini
geoip, cn, direct
final, proxy
```

## 怎么检查

打开「网络活动」，查看新产生的连接，核对主机名、命中规则和实际出口。微信、Wise、银行和支付宝的已列域名应直连，Schwab、YouTube、ChatGPT 等应显示代理节点。若结果不符，先查看有没有更具体的本地规则、广告拦截或其他强制策略。

这里按目标域名、IP 和 ASN 判断。同一 App 的第三方登录、网页、共享 CDN 和纯 IP 连接可能走不同出口。ASN 跨境运营时也可能误判。未命中的海外金融域名可能走默认代理。DIRECT 仍会保留 iOS 的 VPN 状态，也不会关闭 HTTPS 解密。不要将银行、支付和券商域名加入 MitM。若金融 App 要求关闭 VPN，请先断开 QX 再使用。

## 维护与来源

QX 更新时读取本仓库 main 分支的当前文件。上游是 2026-12-21 整理的快照，不自动同步。修改规则后保持文件名和分支不变，再在 QX 中更新资源。反馈漏分流时仅提供域名和命中策略，避免提交账号、完整 URL、证书或请求内容。

- [ddgksf2013 / Unbreak](https://github.com/ddgksf2013/Filter/blob/master/Unbreak.list) 用于核对误拦截。仅保留 8 个国内例外，不再为 Google 更新、消息连接或通用统计域名统一指定直连。
- [blackmatrix7 / WeChat](https://github.com/blackmatrix7/ios_rule_script/blob/master/rule/QuantumultX/WeChat/WeChat.list) 用于核对微信域名覆盖。相同后缀归并，支付域名归入金融，去掉按 User-Agent 整体直连的匹配，让内嵌网页按目的地分流。
- [VirgilClyne / GetSomeFries](https://github.com/VirgilClyne/GetSomeFries/blob/main/ruleset/ASN.China.list) 的中国大陆 ASN 数据依 [GPL-3.0](LICENSE) 整理。仅转换启用项，移除注释、去重并显式指定直连。AS132203 已包含在内。
- [Telegram 官方网段](https://core.telegram.org/resources/cidr.txt) 用于补充直接连接 IP 的流量。语法参考 [Quantumult X 官方示例](https://github.com/crossutility/Quantumult-X/blob/master/sample.conf)。
