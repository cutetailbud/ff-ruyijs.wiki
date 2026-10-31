[English](Network-and-TLS) · **中文**

# 网络与 TLS

## Necko：Firefox 自己的网络栈

页面内的 `fetch` 与 XHR、外部脚本以及导航都经由 Necko 发出——这是 Firefox 的网络栈，支持 HTTP/1.1、HTTP/2、HTTP/3；TLS 由 NSS 完成，与真实 Firefox 用的是同一个库，没有任何模拟。每个 `Context` 都有自己的代理、TLS 配置、Cookie jar 和资源目录。

| 调用 | 网络上发生什么 |
| --- | --- |
| `load_page(url, html)` | HTML 由你提供；`url` 成为文档地址，相对地址都按它解析。带 `src` 的经典脚本从资源目录或网络读取。 |
| `navigate(url)` | 浏览器发起的顶层导航，经 Necko 请求，无 Referer，`Sec-Fetch-Site: none`，`Sec-Fetch-User: ?1`。需调用 `advance()` 让它完成请求与提交。 |
| 页面内的 `fetch` / XHR | 用 `eval()` 发起，再用 `advance()` 推进事件循环。 |

## 代理

```python
with Context(proxy="http://127.0.0.1:7890") as ctx:
    ctx.navigate("https://example.com/")
```

- 代理只属于一个上下文，不改变宿主环境，也不影响其他上下文。
- `None` 或 `""` 表示直连。
- `Context` 的 docstring 把 `proxy` 描述为显式的 HTTP(S) 代理 URL；README 的常见问题里还列出了 SOCKS5。
- 上下文卡住时，先检查代理是否可达。

随包示例在没有传 `--direct` 时会自动选择代理：先用 `--proxy`，再看环境变量 `HTTPS_PROXY` / `https_proxy` / `HTTP_PROXY` / `http_proxy`，然后检查本机 `http://127.0.0.1:7890` 是否在监听，都没有就直连。

## TLS 配置：Firefox 100 – 159

TLS ClientHello 中的密码套件、扩展、ALPN、密钥共享及其排列顺序都由真实的 NSS 库生成。Necko 传输层可以在 Firefox 100 – 159 的配置之间切换，每个版本复现该版本的 ClientHello，线上的 JA3 / JA4 指纹随之变化——可用于轮换浏览器身份，或测试站点对不同 Firefox 版本的反应。

```python
with Context(proxy="http://127.0.0.1:7890", timeout=30, tls="120") as context:
    context.load_page("https://example.com/", "")
    context.eval("globalThis.r = null; fetch('/api').then(x => x.json()).then(v => r = v)")
    context.advance(25)               # 推进事件循环直到稳定
    print(context.eval("r"))
```

- 每个上下文用 `tls=` 选择版本：`"100"` – `"159"`（也可写 `120`、`"120.0"` 或 `"firefox-120"`）。默认 159；`tls=None` 时若设置了环境变量 `NECKO_FIREFOX` 则使用它。`context.tls` 是解析后的版本。
- 在 Windows 上，这会设置该上下文 Necko 传输层的 TLS ClientHello、HTTP/2 设置和 HTTP/3 优先级。
- 它只改变网络指纹。如需页面内一致，请用 `configure_fingerprint` 设置对应版本的 User-Agent，见[指纹与环境](指纹与环境)。Akamai 示例的 `--tls` 参数会同时设置两者。

Windows wheel 自带的配置表（`_tls_profiles.py`，说明见 [docs/tls-profile.zh-CN.md](https://github.com/cutetailbud/ff-ruyijs/blob/main/docs/tls-profile.zh-CN.md)）分成 7 组，而不是 60 份互不相关的握手：

| 版本 | 相对上一组的变化 |
| --- | --- |
| 100–118 | 17 个套件值、6 个组、1 个额外 key share，没有 GREASE ECH，没有证书压缩，没有 SCT |
| 119–131 | 打开 GREASE ECH |
| 132–134 | 混合组放在最前，2 个额外 key share，打开证书压缩 |
| 135–150 | 打开 SCT |
| 151–153 | 套件列表少 1 个值（剩 16 个） |
| 154–155 | 套件列表再少 1 个值（剩 15 个） |
| 156–159 | 去掉 2 个有限域组（剩 5 个组） |

### macOS 上

macOS 源码构建中，当 arm64 的 `libnecko_core.dylib` 报告 NSS 3.131 时，直连 HTTPS 经这个库跟随 `tls=`；走代理、库缺失或 NSS 版本不同时，仍走 donor 的 `xpcshell`。页面只复查了 100 和 159，另有八个分组边界版本做了库内请求。细节和尚未完成的部分见 [docs/macos.zh-CN.md](https://github.com/cutetailbud/ff-ruyijs/blob/main/docs/macos.zh-CN.md)、[docs/tls-profile.zh-CN.md](https://github.com/cutetailbud/ff-ruyijs/blob/main/docs/tls-profile.zh-CN.md)、[docs/tls-profile-report.zh-CN.md](https://github.com/cutetailbud/ff-ruyijs/blob/main/docs/tls-profile-report.zh-CN.md)、[docs/closed-route.zh-CN.md](https://github.com/cutetailbud/ff-ruyijs/blob/main/docs/closed-route.zh-CN.md)。

## 离线资源

资源目录让你自己提供响应，甚至可以在没有网络的情况下复跑整条已捕获的流程：

```python
context.put_resource("https://smoke.test/app.js",
                     "window.loaded = document.title + ':' + location.host;")
context.load_page("https://smoke.test/",
                  "<!doctype html><title>smoke</title><script src='/app.js'></script>")
print(context.eval("window.loaded"))   # smoke:smoke.test
```

- `put_resource(url, body, status=200, headers=None)` 以 `url` 为 key 原子地存入 `str`（文本）或 `bytes` 正文，不发任何网络请求。`headers` 是有序的名称/值对。状态码、字段和存储上限由运行时校验。
- `get_resource(url)` 返回独立快照或 `None`；`resource_status()` 返回资源数量和已计费字节数；`clear_resources()` 清空目录。
- 资源目录只属于一个上下文；iframe 使用创建者的那一份。
- 资源网络的 owner 记录（[docs/owners/RESOURCE_NETWORK.md](https://github.com/cutetailbud/ff-ruyijs/blob/main/docs/owners/RESOURCE_NETWORK.md)）写明了契约：对已存在的 key 执行 `put`，完整校验后整体替换；`get` 先匹配精确 URL，再匹配去掉查询串的 URL；上限为 key 16 KiB、资源 10,000 个、单个正文 8 MiB、每份 header 列表 256 个字段 / 64 KiB、目录总计费 64 MiB；`put` 失败时保留原值。

## 网络记录

`net_log()` 按顺序返回页面发出的请求。每条含 `id`、`method`、`url`、`requestBody`、`status` 和 `matched`（是否由资源目录命中）；携带 Cookie 的请求还会列出 `cookieNames`——只有名字，绝不含值。DataDome 示例就是从 `requestBody` 里读出 interstitial 的 POST 正文。

## Cookie

- 上下文的 Cookie jar 由 `document.cookie`、`CookieStore`、HTTP 请求和各个 frame 共用。Necko 会保存页面内响应的 `Set-Cookie`，并在之后的页面内请求中带上；DataDome 示例正是靠这一点带着新拿到的 Cookie 请求首页。
- `export_cookies()` 导出全部存活 Cookie（含 HttpOnly）的快照，包括 domain/path、各标志位、`sameSite`、过期时间（Unix 秒；会话 Cookie 为 `None`）、创建时间和顺序。
- `cookie_header(url, *, source_url=None, navigation=False, method="GET")` 给出运行时会为该请求选出的 Cookie 头，用于你自己用别的 HTTP 客户端发出的请求。每个重定向目标都要重新计算。那条外部响应里的 `Set-Cookie` 不会存进上下文，需要自行处理。

## 与 Firefox 对齐的细节（摘自 CHANGELOG）

- fetch / XHR / `sendBeacon` 的 `Origin` 和正文 `Content-Type`，以及重定向过程中的 `Sec-Fetch-Site`（0.2.0）。
- 导航与资源计时报告 Necko 实测的 DNS、连接和 TLS 阶段；复用的连接读取 `fetchStart`，与 Firefox 一致（0.2.1）。
- IP 字面量不做解析查询，域名有缓存（`network.dnsCacheExpiration` 60 秒，1600 条）（0.2.1）。

## 相关项目

[ruyiHttp](https://gitee.com/losenine888/ruyiHttp)：基于 Firefox 原生网络组件的 Requests 风格 Python 请求库。
