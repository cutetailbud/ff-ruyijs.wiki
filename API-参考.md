[English](API-Reference) · **中文**

# API 参考

本页内容全部取自 [`python/ruyijs`](https://github.com/cutetailbud/ff-ruyijs/tree/main/python/ruyijs) 下的 Python 包。签名照抄源码，说明依据 docstring。标注「无 docstring」的方法是公开的，但源码里没有说明，这里只给出签名。

```python
from ruyijs import (Context, JSError, UNDEFINED, ReentrantError,
                    JSObject, JSFunction, get_runtime_path, __version__)
```

## Context

```python
Context(shell=None, timeout=10.0, environment=None, mode="default", proxy=None, tls=None)
```

启动一个 SpiderMonkey 外壳进程，并通过本机帧传输与它连接（Windows 上是命名管道，macOS 和 Linux 上是 Unix socket）。

| 参数 | 默认值 | 说明 |
| --- | --- | --- |
| `shell` | `None` | 外壳可执行文件的路径。优先于 `RUYIJS_SHELL`；不传则使用源码目录或内置的运行时。文件不存在时抛出 `FileNotFoundError`。 |
| `timeout` | `10.0` | 秒。作用于启动过程，以及取得上下文锁之后的每一次请求。必须是有限正数。超时或协议损坏会关闭上下文并结束其进程。 |
| `environment` | `None` | 启动后立即交给 `configure_environment()` 的 profile。 |
| `mode` | `"default"` | `"default"` 或 `"debug"`。debug 模式会记录 API 日志（见下文「console 与调试 API 日志」）。 |
| `proxy` | `None` | 本上下文网络请求使用的显式 HTTP(S) 代理 URL。`None` 或 `""` 表示直连。不改变宿主环境，也不影响其他上下文。 |
| `tls` | `None` | Firefox 100–159 中的一个版本，本上下文的 Necko 传输层按它发送 TLS ClientHello、HTTP/2 设置和 HTTP/3 优先级。可写作 `"120"`、`120`、`"120.0"` 或 `"firefox-120"`。`None` 保持 Firefox 159（若设置了 `NECKO_FIREFOX` 则用它）。只改变网络指纹；如需页面内一致，请配合 `configure_fingerprint` 设置对应的 User-Agent。 |

构造函数可能抛出的异常：`timeout`、`mode`、`tls` 取值非法，或代理 URL 含 NUL/CR/LF 时抛 `ValueError`；`proxy` 不是字符串、`tls` 既不是字符串也不是整数时抛 `TypeError`；进程在启动阶段退出时抛 `BrokenPipeError("ruyijs process exited (code N): …")`，并附上外壳 stderr 的末尾。

**属性**

| 名称 | 说明 |
| --- | --- |
| `closed` | 只读属性，上下文关闭后为 `True`。 |
| `timeout` | 每次请求的超时秒数。每次请求都会重新读取，因此可以在两次调用之间修改（Akamai 示例就这样做）。 |
| `tls` | 解析后的 TLS 配置版本字符串，例如 `"159"`。 |
| `mode` | `"default"` 或 `"debug"`。 |
| `shell` | 正在使用的外壳路径（`pathlib.Path`）。 |
| `locals` | 属性：页面原始的 `Window` 的存活引用，支持赋值可调用对象，成员实时读取。 |

同一个 `Context` 上的调用由内部锁串行化。

### 生命周期

| 签名 | 说明 |
| --- | --- |
| `close()` | 关闭外壳进程；重复调用没有副作用。 |
| `with Context(...) as context:` | `__exit__` 会调用 `close()`。对已关闭的上下文使用 `with` 会抛出 `RuntimeError`。 |

未调用 `close()` 就被垃圾回收的 `Context` 会结束自己的进程。

### 执行与 Python 互通

#### `eval(code, filename="<eval>", line=-1, col=-1, to_py=_TYPED, devtools=True, *, name=_TYPED)`

在页面中执行 `code`（文本或 UTF-8 字节）并返回结果。`_TYPED` 是表示「未传入」的内部哨兵值。

- 不传 `to_py` 时沿用原有的类型化快照协议，结果转换为普通 Python 值（见下文「值转换」）。
- `to_py=False` 会把 DOM、类实例和函数保留为 `JSObject` / `JSFunction` 引用；`to_py=True` 会标注顶层引用。两种模式下普通容器都转换为 Python 值。
- `filename`（或关键字别名 `name`，二者只能用一个）是堆栈中显示的源文件名；`line`、`col` 指定源码位置（32 位有符号整数）。文件名不能包含 NUL。
- `devtools` 参数会被接受，但当前绑定不会把它传给运行时。
- JavaScript 异常会抛出 `JSError`，上下文仍可继续使用。

#### `set(name, value)`

把 Python 值复制为本上下文页面全局对象的一个属性。

#### `expose(function, name=None)`

暴露一个全局宿主函数，`name` 默认取函数的 `__name__`。如果 `function` 不可调用，则把它作为数据复制到 `__ruyijs__.data[name]`：数据必须显式给出名字，且不会新增 Window 属性；知道 `__ruyijs__` 这个名字的脚本仍可访问该词法命名空间。

回调在辅助线程中运行，脚本会等待它返回。参数按 `eval` 默认模式转换，返回值按 `set()` 的规则转换。Python 异常会以错误形式回报给脚本，带上异常类型名、消息和 traceback。在回调里调用同一个 `Context` 会抛出 `ReentrantError`；回调在请求期限前没有返回则抛出 `TimeoutError("ruyijs host callback timed out")`。

#### `native(name, source, *, constructor=False)`

绑定一个原生宿主包装函数，可选地允许用 `new` 调用。`name`、`source` 为字符串，`constructor` 为布尔值。

#### `checkpoint()`

通过共享的运行时协调器排空待处理的引擎作业。

#### `collect_garbage()`

执行一次完整的引擎垃圾回收，返回 major GC 计数。

### 页面与导航

#### `load_page(url, html, *, replay_async_scripts=None)`

把页面导航到 `url`，并把 `html` 载入主文档。解析器插入的经典脚本依次执行，执行时设置 `document.currentScript`；带 `src` 的脚本通过资源目录或网络读取。之后 `readyState` 依次变为 `interactive`（`DOMContentLoaded`）和 `complete`（`load`）。第一个未捕获的脚本或监听器错误会在加载结束后抛出。返回 `{"url", "scripts"}`。

`replay_async_scripts` 可选，列出录制下来的异步经典脚本 URL，在 interactive 边界依次执行，每项之间排空到期任务。这一显式回放阶段不会还原完整的任务调度。

#### `navigate(url)`

发起浏览器自身的顶层导航（相当于地址栏输入）。请求不带 Referer，`Sec-Fetch-Site` 为 `none`，`Sec-Fetch-User` 为 `?1`；之后对该文档的 `location.reload()` 也按同样方式发出。导航在事件循环上进行：调用 `advance()` 才会完成请求与提交。返回 `{"url"}`。

### 环境与指纹

| 签名 | 说明 |
| --- | --- |
| `configure_fingerprint(fingerprint)` | 应用一份局部的、经过校验的 Firefox 指纹 profile。分组与 schema 与 `configure_environment()` 相同。字段原子合并；值由浏览器 API 自身读出，而不是作为页面全局变量注入。请在加载页面之前配置。 |
| `configure_environment(environment)` | 在第一次页面操作之前原子合并配置。字段与取值范围由运行时校验；被拒绝的配置不会改变现有状态，可以修正后重试。返回合并后的环境快照。 |
| `get_defaults()` | 返回固定的 Firefox 基线，与本上下文的覆盖值无关。 |

参数必须是纯 JSON 对象：键为字符串的 `dict`，值只能是 `None`、`str`、`bool`、`int`、有限 `float`、`list` 或 `dict`，嵌套不超过 64 层、节点不超过 100,000 个，且不能有环。详细说明与示例见[指纹与环境](指纹与环境)。

### 时钟与事件循环

| 签名 | 说明 |
| --- | --- |
| `configure_clock(mode, epoch_ms=None)` | 在页面工作或推进定时器之前选择 `"system"` 或 `"logical"` 时间。逻辑模式必须显式给出毫秒整数 epoch。返回时钟状态。 |
| `clock_status()` | 读取当前时钟和待执行定时器数量，不运行定时器。 |
| `advance(ms, step_ms=16.667, max_tasks=100000)` | 推进运行时时钟，执行有上限的宏任务和引擎作业。逻辑时间推进时不做真实等待，系统模式会等待。预算（`max_tasks`）用尽时返回实际停下的位置，剩余工作保留。`step_ms` 原样传给运行时，docstring 未进一步说明。 |
| `tick(ms=0)` | 以一个任务为预算推进，并报告实际停下的时间。 |
| `sleep(ms, step_ms=16.667, max_tasks=100000)` | 与 `advance()` 相同；逻辑模式下不等待。 |
| `drain_timers(max_tasks=100000)` | 运行当前已到期的定时器，不手动推进时钟。 |

`advance()` 可能因页面脚本错误抛出 `JSError`；随包示例都用 `try/except JSError` 包住它，记录错误后继续运行。

### 回放控制

用于复现录制下来的一次运行，需在页面执行之前配置。

| 签名 | 说明 |
| --- | --- |
| `configure_random(state0, state1)` | 恢复初始页面的 `Math.random` 状态。每个字都是恰好 16 位的十六进制字符串。状态只属于初始页面 realm；子 realm 和之后 `navigate()` 打开的文档各有独立的生成器。用 `load_page()` 回放那个页面。 |
| `configure_crypto_replay(documents)` | 有序的 `{url, values: [...]}` 列表。每个精确匹配的文档 URL 在加载时消耗一条配置。十六进制字符串描述 `getRandomValues` 调用；UUID 记录为 `{method: "randomUUID", value: "..."}`。方法、长度不符或用尽时由 Crypto 实例报告；没有计划的文档使用操作系统随机数。 |
| `crypto_replay_status()` | 文档绑定情况与调用消耗计数，不含输入字节。 |
| `configure_navigation_replay(documents)` | 最多 32 个文档的 `{url, fields}` 计时测量值。不含片段的精确 URL 按出现次序绑定。`fields` 可包含 `requestStart`、`responseStart`、`responseEnd`、`transferSize`、`encodedBodySize`、`decodedBodySize` 和 `loadEventEnd`；完成类数值在原始加载完成时才可见。不还原任务计时。 |
| `navigation_replay_status()` | 计划的 URL、字段数和绑定状态，不推进时间。 |
| `configure_timer_replay(enabled=True)` | 在页面执行前启用由宿主显式选择定时器。 |
| `pending_timers()` | 存活的公开定时器，含 Context 内的 realm/任务 ID 与到期时间。 |
| `timer_realm(target="window")` | 把一个存活的 Window（JS 表达式）解析为 Context 内的定时器 realm ID。需先启用定时器回放；该表达式可能执行脚本，并会冻结配置；查询不消耗定时器句柄。 |
| `run_timer(task_id, expected_firings, at_ms)` | 在启用的逻辑模式下选择一个到期定时器并执行其引擎作业。`at_ms` 是 owner 的绝对经过时间。不选择消息、外部完成事件或 Worker 任务，可能改变就绪定时器的先后顺序。 |
| `configure_message_replay(enabled=True)` | 无 docstring。 |
| `pending_messages()` | 无 docstring。 |
| `run_message(task_id, source_realm, target_realm, sequence, kind, at_ms)` | 无 docstring。 |

### 资源、网络记录与 Cookie

| 签名 | 说明 |
| --- | --- |
| `put_resource(url, body, status=200, headers=None)` | 以显式资源 key `url` 原子存入一个文本（`str`）或 `bytes` 响应。`headers` 是有序的名称/值对。不发出网络请求；状态码、字段和存储上限由运行时校验。 |
| `get_resource(url)` | 返回一份独立快照（正文为 `str` 或 `bytes`），不存在时返回 `None`。 |
| `resource_status()` | 共享资源的数量和已计费的存储字节数。 |
| `clear_resources()` | 清空运行时资源目录，返回清空后的状态。 |
| `net_log()` | 资源 owner 记录的页面请求，按顺序排列。每条含 `id`、`method`、`url`、`requestBody`、`status` 和 `matched`；携带 Cookie 的请求另有 `cookieNames`（只有名字，绝不含值）。日志由匹配请求的同一次调用追加，因此未命中的请求以 `matched` 为 False、`status` 为 0 列出。 |
| `export_cookies()` | 本上下文全部存活 Cookie 的快照，包括 HttpOnly。记录保留 domain/path、`hostOnly`、`secure`、`httpOnly`、`sameSite`、`session`、`expires`、`created` 和 `order`。时间为 Unix 秒；会话 Cookie 的过期时间为 `None`。不会在页面中安装任何东西。 |
| `cookie_header(url, *, source_url=None, navigation=False, method="GET")` | 为外部 HTTP(S) 请求选出 Cookie 请求头（含 HttpOnly），使用运行时的 domain/path/Secure/过期/SameSite 规则，并保留重名项。`source_url` 是发起请求的站点 URL（`None` 或 `""` 表示没有）；`navigation` 表示顶层导航。每次重定向的目标都需要重新计算。 |

Cookie 字符串以 Latin-1 映射 jar 中的字节，不丢失任何字节。更多说明见[网络与 TLS](网络与-TLS)。

### console 与调试 API 日志

| 签名 | 说明 |
| --- | --- |
| `console_log(clear=False)` | 页面写出的记录，按时间从旧到新，每条是含 `realm`（Window realm id）、`method`、`level`、`text`、`indent`、`stack` 的 dict。环形缓冲有上限，只保留最新的记录。`clear=True` 在同一条命令里读取并清空所有 realm 的记录。 |
| `clear_console()` | 丢弃全部 console 记录，返回空日志。 |
| `peek_api_log(filter=None)` | 返回已记录的 API 日志条目，不清空。 |
| `get_api_log(filter=None)` | 返回已记录的 API 日志条目并清空。 |
| `clear_api_log()` | 丢弃全部 API 日志条目，并报告剩余数量。 |

只有以 `mode="debug"` 创建的上下文才会有 API 日志。它只记录生产安装器注册过的成员的访问；脚本之后自行定义的属性不会被包装，也就不会产生记录。源码没有说明 `filter` 的格式。

### 可信输入

| 签名 | 说明 |
| --- | --- |
| `dispatch_input(event_type, *, target="document", **init)` | 派发一个可信（trusted）的 Mouse/Pointer 事件，送达时返回 True。`target` 是在本上下文中求值的 JavaScript 表达式，事件在该目标的 realm 中创建。`**init` 中的坐标与标志字段使用原生事件字典（Akamai 示例传了 `clientX`、`clientY`、`screenX`、`screenY`、`button`、`buttons`）；`timeStamp` 读取上下文时钟。不做布局与命中测试，也不自动生成兼容性鼠标事件。 |
| `click(target, *, hold_ms=80)` | 像用户一样点击元素 `target`（JavaScript 表达式）：在元素中心按 Firefox 的顺序派发可信的 pointer/mouse 事件——enter/over、move、down（会移动焦点）、运行 `hold_ms` 的事件循环、up，然后是 click（PointerEvent）及其激活行为：提交按钮会提交表单，链接会导航。 |
| `type(text, *, target=None, interval_ms=60)` | 向当前焦点元素输入 `text`（或先聚焦 `target`）。每个字符依次是 keydown、keypress、beforeinput、插入、input、keyup，字符之间运行 `interval_ms` 的事件循环。 |
| `press(key, *, target=None)` | 按下一个具名按键：Enter、Backspace、Tab、Escape 或方向键。Enter 在 textarea 中插入换行，在 input 中提交表单。 |

## 异常

| 异常 | 何时抛出 |
| --- | --- |
| `JSError(name, message, stack="")` | JavaScript 抛出异常，或运行时拒绝了请求。`RuntimeError` 的子类，带 `name`、`message`、`stack` 属性；`str(error)` 为 `"name: message"`。上下文保持打开。 |
| `ReentrantError` | 宿主回调试图进入正在等待它的 JavaScript 上下文。`RuntimeError` 的子类。 |
| `RuntimeError("ruyijs Context is closed")` | 在已关闭的上下文上调用任何方法。 |
| `TimeoutError` | 管道操作或宿主回调超过 `timeout`。上下文随之关闭。 |
| `BrokenPipeError` | 外壳在启动阶段退出；消息中带退出码和 stderr 末尾。 |
| `FileNotFoundError` | 找不到外壳或运行时。 |
| `OSError` | 在 Windows x64、macOS arm64 与 Linux x86_64 以外的平台上调用 `get_runtime_path()`。 |
| `ValueError`、`TypeError` | 参数非法、值无法转换，或单个请求超过 16 MiB（`ruyijs request exceeds 16 MiB`）。 |

请求进行中发生的其他异常（超时、管道或协议错误、宿主回调超时）都会关闭上下文并结束其进程。请求发出前的参数错误（包括 16 MiB 检查）不会关闭上下文。

## 值转换

**Python → JavaScript**（`set()`、传给 `expose()` 的数据、`JSFunction` 的参数、通过 `JSObject` 赋值）：

| Python | JavaScript |
| --- | --- |
| `None` | `null` |
| `ruyijs.UNDEFINED` | `undefined` |
| `bool` | boolean |
| `str` | string |
| `int` | number；超出 ±(2^53 − 1) 时为 BigInt |
| `float` | number（保留 NaN、±Infinity 与 −0） |
| `list`、`tuple` | Array |
| 键为字符串的 `dict` | Object |
| 同一上下文的 `JSObject` / `JSFunction` | 原对象——仅限 `JSFunction` 参数与 `JSObject` 赋值 |
| Python 可调用对象 | 会回调 Python 的可调用对象——仅限 `JSFunction` 参数与 `JSObject` 赋值 |

其他类型抛出 `TypeError`，循环引用抛出 `ValueError`，嵌套最多 64 层。

**JavaScript → Python**（不传 `to_py` 的 `eval()`、回调参数）：

| JavaScript | Python |
| --- | --- |
| `undefined` | `ruyijs.UNDEFINED` |
| `null` | `None` |
| boolean、string | `bool`、`str` |
| number | `int` 或 `float`（保留 NaN、±Infinity 与 −0） |
| BigInt | `int` |
| Array | `list` |
| Object | `dict` |

传入 `to_py=False`（或 `True`）时，引用会以 `JSObject` / `JSFunction` 返回。

## JSObject 与 JSFunction

指向某个上下文中原始 JavaScript 对象的 Python 视图，不复制任何浏览器状态。

| 操作 | 效果 |
| --- | --- |
| `obj.key`、`obj["key"]` | 读取属性。运行时报告属性不存在时抛出 `AttributeError`。 |
| `obj.key = value`、`obj["key"] = value` | 设置属性。 |
| `del obj.key`、`del obj["key"]` | 删除属性。 |
| `"key" in obj` | 检查属性是否存在。 |
| `dir(obj)` | 属性键列表。 |
| `str(obj)` | 由 JavaScript 给出的字符串形式。 |
| `obj.to_py()` | 转换为 Python 值。 |
| `fn(*args)` | 以位置参数调用 `JSFunction`；传关键字参数会抛出 `TypeError`。 |

Python 对象被垃圾回收时释放对应引用（释放请求随下一次调用发出）。引用不能传给另一个上下文。

## 函数与常量

| 名称 | 说明 |
| --- | --- |
| `get_runtime_path()` | 返回包含 `dist` 和 `vendor` 的运行时根目录。`RUYIJS_SHELL` 指定一个已存在的可执行文件及其所在的运行时根目录；否则优先使用源码目录的外壳，其次是已安装包内置的运行时。从不下载文件。 |
| `UNDEFINED` | 表示 JavaScript `undefined` 的单例，`repr` 为 `UNDEFINED`。 |
| `__version__` | 包版本字符串（`main` 上为 `"0.3.0"`）。 |

## 包会读取的环境变量

| 变量 | 作用 |
| --- | --- |
| `RUYIJS_SHELL` | 外壳可执行文件的路径（`js.exe`；macOS 和 Linux 上为 `js`）。`Context(shell=...)` 优先。 |
| `NECKO_FIREFOX` | `tls=None` 时使用的 TLS 配置版本。 |
| `RUYIJS_NECKO_PYTHON` | 仅 macOS：未设置且运行时没有内置 helper Python 时，设为当前解释器。 |
| `NECKO_CORE_LIBRARY` | 仅 macOS：未设置时，按 `dist/necko_tls/libnecko_core.dylib`、`dist/necko/libnecko_core.dylib` 的顺序取存在的那一个。 |

`Context` 用 `os.environ` 的副本构造子进程环境，并始终按 `proxy=` 在其中设置 `RUYIJS_HTTP_PROXY`；它不会修改 `os.environ` 本身。

## Python 之外

同一运行时也可以通过 C ABI 客户端库使用，该库由 `tools/client.py` 构建；Python 与 C ABI 共用同一套运行时组装，贡献者需要同时通过两者检查行为（见[贡献与许可](贡献与许可)）。
