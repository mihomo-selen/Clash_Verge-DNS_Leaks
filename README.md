![DNS 出口与泄露检测截图](images/dns-leak-detection.png)

# Clash Verge DNS 出口与泄露：原因、区别和处理办法

## 一、先看懂检测结果

截图显示“检测到国内 DNS 泄露（6 个）”，并列出中国、日本、中国移动、Google Public DNS 等信息。它的意思是：检测网站观察到参与解析的 DNS 出口中有被识别为国内运营商或公共 DNS 的服务器。

这不等于网页流量一定绕过代理。DNS 查询负责把域名查成 IP 地址，网页连接负责访问网站；两者可能经过不同的路径。检测结果提示的是 DNS 查询出口，需要结合自己配置判断是否符合预期。

## 二、DNS、规则模式、DNS 覆写分别做什么

可以把上网过程想成先问路、再出发：

| 功能 | 通俗理解 | 主要决定什么 |
|---|---|---|
| DNS 配置 | 问谁查地址 | 域名由哪个 DNS 解析、使用什么解析模式 |
| Clash Verge 规则模式 | 选择走哪条路 | 连接走代理、直连还是拦截 |
| DNS 覆写 | 客户端设置是否盖过订阅设置 | Clash Verge 中填写的 DNS 设置是否覆盖配置文件里的 DNS |
| 扩展脚本 | 按代码修改配置 | 可以修改运行配置中的 DNS，也能按条件改其他配置 |

所以，规则模式并不能单独保证 DNS 不泄露；Fake-IP 也不能保证所有应用都经过代理。DNS 请求有没有被 Clash 接管、最终生效的 DNS 配置是什么，都需要单独确认。

## 三、这段扩展脚本做了什么

```js
config.dns = {
  enable: true,
  ipv6: false,
  "enhanced-mode": "fake-ip",
  "fake-ip-range": "198.18.0.1/16",
  "fake-ip-filter": ["*.lan", "*.local", "+.msftconnecttest.com", "+.msftncsi.com"],
  "respect-rules": true,
  "default-nameserver": ["223.5.5.5", "119.29.29.29"],
  "proxy-server-nameserver": ["https://doh.pub/dns-query", "https://dns.alidns.com/dns-query"],
  nameserver: ["https://1.1.1.1/dns-query", "https://8.8.8.8/dns-query"],
  "nameserver-policy": {
    "geosite:private,cn": ["https://doh.pub/dns-query", "https://dns.alidns.com/dns-query"]
  }
};
```

- `enable: true`：启用 Clash 内核的 DNS 服务。
- `enhanced-mode: fake-ip`：多数域名先得到一个虚拟 IP；当连接经过 Clash 时，内核可根据域名继续处理连接和分流。
- `nameserver`：指定默认 DNS 上游为 Cloudflare 和 Google 的 DoH。
- `nameserver-policy`：指定 `private`、`cn` 域名使用腾讯和阿里 DoH。因此，这些域名本来就可能由国内 DNS 解析。
- `respect-rules: true`：让 DNS 上游请求遵守 Clash 规则。请求具体走哪条路径仍取决于规则和代理组。
- `default-nameserver`：用于启动阶段解析 DNS 上游等地址。这里填写国内 DNS，所以它不是“完全不出现国内 DNS”的配置。
- `proxy-server-nameserver`：用于解析代理节点服务器地址，避免节点域名解析完全依赖系统 DNS。
- `fake-ip-filter`：列出不使用 Fake-IP 的域名例外，常用于局域网或 Windows 网络连通性检测域名。

### 为什么加上脚本后检测可能改善

原先如果某些查询直接走系统 DNS、路由器或运营商，检测网站可能会看到这些出口。脚本启用 Clash DNS、使用 Fake-IP，并指定上游后，更多查询由 Clash 处理，因此检测结果可能改变。

不过，这不是“一键保证零泄露”：脚本中仍指定国内 DNS 处理 `cn`、`private` 域名，基础解析也使用国内 DNS；另外，如果某些应用绕过 Clash，或者实际运行配置没有应用脚本，仍可能观察到系统或运营商 DNS。

## 四、减少不希望出现的 DNS 出口：按顺序排查

### 1. 确认脚本确实在当前配置生效

确认 Clash Verge 正在使用你修改的配置或订阅扩展脚本，并在更新配置后重新加载。只保存脚本但没有应用到当前运行配置，不会改变 DNS 行为。

### 2. 检查最终运行配置

查看运行配置中的 `dns` 部分，确认 `enable`、`enhanced-mode`、`nameserver` 和 `nameserver-policy` 是预期值。不要只凭脚本内容或设置开关判断，因为订阅、扩展配置和 DNS 覆写都可能影响最终结果。

### 3. 按目标调整国内域名策略

当前策略明确让 `cn` 和 `private` 域名使用阿里、腾讯 DNS。如果检测目标是尽量不让检测网站看到国内 DNS，可以调整或移除对应的国内 DNS 策略，并选用符合需求的上游。

代价是：国内网站的解析速度或结果可能变差；内网域名也可能无法正确解析。选择 DNS 上游时还要考虑它是否能从你当前网络访问，以及 DNS 请求是否按预期经过代理。

### 4. 检查 DNS 覆写

如果开启 DNS 覆写，Clash Verge 界面中的 DNS 设置可能覆盖配置文件里的对应设置。若脚本效果和预期不一致，检查运行配置并确认 DNS 覆写的当前状态。拿不准时，不要同时在多个地方重复配置；先确认最终生效值，再改一个地方并复测。

### 5. 检查 TUN 和应用是否绕过 Clash

某些应用可能不使用系统代理。需要让这些应用的连接经过 Clash 时，可以检查 TUN 是否启用，以及 DNS 是否由 Clash 接管。Fake-IP 只是一种 DNS 处理方式，它不会自动接管所有应用的网络流量。

### 6. 重新加载、清理缓存并复测

改完后重新加载 Clash 配置；必要时重启客户端或刷新系统 DNS 缓存，再用同一个检测网站复测。旧缓存可能让结果短时间内没有变化。

## 五、根据检测到的 DNS 反查原因

- **显示阿里或腾讯 DNS**：可能是 `nameserver-policy` 或 `default-nameserver` 正常生效。先判断这是否符合你的目标。
- **显示路由器或运营商 DNS**：可能有查询仍使用系统 DNS，或请求没有被 Clash 接管。
- **显示的结果和配置对不上**：检查运行配置、DNS 覆写、订阅更新和脚本是否应用。
- **网页能走代理但仍显示国内 DNS**：这两件事可以同时发生，因为网页连接和 DNS 查询路径不同。

## 六、最简检查清单

1. 当前配置确实启用了 Clash DNS 和 Fake-IP。
2. 检查运行配置，而不是只看脚本内容。
3. 确认 `nameserver-policy` 是否有意把域名交给国内 DNS。
4. 检查 DNS 覆写是否盖过了脚本或订阅配置。
5. 检查 TUN 和 DNS 接管，避免应用绕过 Clash。
6. 重新加载配置、清理缓存，再用同一网站复测。

**一句话记忆：规则模式管连接往哪走，DNS 配置管域名问谁查，DNS 覆写管客户端 DNS 设置是否覆盖订阅，扩展脚本则是修改配置的一种方式。**

## 参考资料

- [Mihomo DNS 配置文档](https://wiki.metacubex.one/en/config/dns/)
- [Clash Verge Rev 扩展配置与脚本文档](https://www.clashverge.dev/guide/extend.html)
- [Clash Verge Rev 关于 DNS 覆写的说明](https://github.com/clash-verge-rev/clash-verge-rev/discussions/6678)

