# Quantumult X 分流订阅

进入「设置 → 分流 → 引用资源」，编辑已有条目的名称、资源地址和策略。四份订阅均为原生格式，关闭这四项的资源解析器，保存并点「全部更新」。不用改节点、重写、证书和局域网规则。

| 资源名称 | 策略 | 适用范围 |
| --- | --- | --- |
| [规则修正](Unbreak.list) | DIRECT | 少量国内服务的误拦截例外 |
| [金融直连](Finance.list) | DIRECT | 内地银行、香港银行、Wise、支付、基金、内地券商与行情 |
| [国内网站](China.list) | DIRECT | 微信、国内应用及中国大陆 ASN |
| [海外网站](Overseas.list) | PROXY | 海外交易平台、海外 AI、Google 服务、社交和媒体 |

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

**海外网站**

```text
https://raw.githubusercontent.com/shan-jianqing/qx-rules/main/Overseas.list
```

## 设置与检查

1. 原「微信直连」的位置可改用「金融直连」，微信已合并到「国内网站」。原「全球加速」资源可改用「海外网站」，同名的代理策略组可以保留。若选用此策略组，请确认它已选中可用的代理节点。资源的强制策略会覆盖文件里的策略。
2. 建议将「规则修正」放在需要修正的广告拦截列表前面。其后保留专用规则，先匹配「金融直连」「海外网站」，最后用「国内网站」覆盖国内网络。若有更具体的域名规则，也需核对其策略。
3. 主页长按风车选三色规则模式。保留已有的局域网直连规则和 `geoip, cn, direct`。已有 `final, 兜底分流` 时给「兜底分流」选代理，已有 `final, proxy` 时可保留。不要重复添加 final。
4. 打开「网络活动」查看新连接的主机名、命中规则、实际出口。直连样例包括 `bank.za.group`、`wise.com` 和 `pilot.app.ecny.pbcdci.cn`。代理样例包括 `trade.thinkorswim.com`、`mail.google.com` 和 `chatgpt.com`。

Chrome 自身的 Google 服务走代理，浏览器里的网页按目的地分流。第三方登录、共享 CDN、纯 IP 连接及未列出的域名可能走其他出口。名单按网络目的地匹配，不能保证某个 App 的全部连接走同一出口。

DIRECT 让匹配的连接不经过代理节点，iOS 仍可显示 VPN 已连接。若银行要求关闭 VPN，请先断开 QX，确认 VPN 已断开再重新打开银行 App。DIRECT 不会关闭 HTTPS 解密，请勿把金融服务域名加入 MitM。

## 维护与来源

QX 更新时读取本仓库 main 分支的当前文件。上游是 2026-12-21 整理的快照，不自动同步。修改规则后保持文件名和分支不变，再在 QX 中更新资源。反馈漏分流时仅提供域名和命中策略，避免提交账号、完整 URL、证书或请求内容。

- [ddgksf2013 / Unbreak](https://github.com/ddgksf2013/Filter/blob/master/Unbreak.list) 用于核对误拦截。仅保留 8 个国内例外，不再为 Google 更新、消息连接或通用统计域名统一指定直连。
- [blackmatrix7 / WeChat](https://github.com/blackmatrix7/ios_rule_script/blob/master/rule/QuantumultX/WeChat/WeChat.list) 用于核对微信域名覆盖。相同后缀归并，支付域名归入金融，去掉按 User-Agent 整体直连的匹配，让内嵌网页按目的地分流。
- [VirgilClyne / GetSomeFries](https://github.com/VirgilClyne/GetSomeFries/blob/main/ruleset/ASN.China.list) 的中国大陆 ASN 数据依 [GPL-3.0](LICENSE) 整理。仅转换启用项，移除注释、去重并显式指定直连。AS132203 已包含在内。
- [Telegram 官方网段](https://core.telegram.org/resources/cidr.txt) 用于补充直接连接 IP 的流量。语法参考 [Quantumult X 官方示例](https://github.com/crossutility/Quantumult-X/blob/master/sample.conf)。
