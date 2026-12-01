# Mi Home Studio · 米家控制台

基于开源项目 [`slightc/mi_home_cli`](https://github.com/slightc/mi_home_cli) 的图形化米家控制台。
界面仍是之前的网页版，现在装进**原生 WebView2 桌面窗口**：不启动 Edge 浏览器，
不会再有 Edge 权限提示或白屏。

> 这台机器没有 Rust/MSVC 工具链，所以没有用 Tauri 2 的 Rust 壳；
> 这版使用 Tauri 2 同款的 Windows WebView2 渲染层（C# 原生宿主），界面和交互完全一致。

不包含场景与自动化；本项目与小米公司无关。

---

## Windows 便携版（推荐）

```text
dist-webview\MiHomeStudio\MiHomeStudio.exe
```

复制整个 `MiHomeStudio` 文件夹到任意位置，双击 exe：

- 不需要安装 Python
- 不需要 cmd
- 正常使用不会打开 Edge 浏览器
- 登录有两种方式：应用内嵌的小米官方登录页（默认，登录后自动完成），或系统浏览器 + 粘贴回调链接
- 原生窗口里直接显示之前的网页版控制台
- 按系统缩放（125% / 150%）以真实分辨率渲染，字体清晰不发虚
- 首次运行在 exe 旁创建 `data\config`，凭据、缓存、日志都在这里
- 必须保留 `server\`、`_internal` 等文件夹，不要只复制 exe
- 未签名程序可能触发 SmartScreen：选择「更多信息 → 仍要运行」

![小米账号登录](screenshots/webview-login.png)

![设备概览](screenshots/webview-main.png)

重新打包：

```powershell
powershell -ExecutionPolicy Bypass -File .\build_webview.ps1
```

---

## 使用

1. 双击 `MiHomeStudio.exe`，等待原生窗口打开；
2. 点「在应用内登录小米账号」，会弹出内嵌窗口显示小米官方登录页（`account.xiaomi.com`）；
3. 用手机号 / 邮箱 / 密码 / 短信验证码登录，然后点「确认授权」；
4. 跳转 `homeassistant.local` 会被程序截住，自动换取凭据并进入控制台，无需复制任何链接；
5. 不想在程序内输入密码时，点「用系统浏览器打开」，登录授权后把地址栏整段链接粘贴回来即可；
6. 登录后进入概览，左侧可切换家庭、全部设备、实时动态、局域网和设置。

登录页面是小米自己渲染的，密码只在 `account.xiaomi.com` 上输入；内嵌窗口使用独立的 WebView2
数据目录（`data\webview2-login`），和主界面的缓存隔离。授权链接 10 分钟内有效；如果提示
「这条回调链接不属于本次登录」，说明链接来自更早的一次授权，重新点「在应用内登录」即可。
首次登录成功后会在 `data/config` 写入 `oauth_link.json`。

支持区域：中国大陆、欧洲、印度、俄罗斯、新加坡、美国。多个小米账号用不同 profile 隔离。

---

## 设备排序与置顶

- 设备列表默认**在线优先，离线靠后**，同状态按名称排序。
- 每张设备卡片右上角有 `☆`：点击置顶，变成 `★`；再次点击取消。
- 置顶关系保存在当前 profile 的 `pins.json`，刷新、重启后仍然保持。
- 置顶设备优先于在线排序，即使离线也会固定在最前。

底层接口：

```text
GET  /api/pins
POST /api/devices/{did}/pin   {"pinned": true}
```

---

## 功能

| 模块 | 已实现 |
| --- | --- |
| 登录 | 内嵌小米官方登录页 → 拦截回调自动换凭据、系统浏览器 + 粘贴兜底、token 续期、退出 |
| 账号 | profile 列表 / 切换 / 删除 / 新增、区域选择 |
| 家庭 | 家庭列表、默认家庭、全部家庭、房间筛选、房间设备数 |
| 设备 | 同步清单、搜索、在线筛选、别名、设备详情、token 查看、**在线优先排序、★ 置顶** |
| 能力 | MIoT Spec 获取与缓存、属性 / 动作 / 事件浏览、搜索、完整 JSON 下载 |
| 控制 | 属性读、批量写、回读校验、开关、灯 / 空调 / 窗帘 / 风扇语义控制 |
| 动作 | 动态入参表单、动作调用、返回结果按 out 属性命名、演练模式 |
| 实时 | 云端 MQTT SSE 推送：属性、事件、上下线、跳过重复上报 |
| 局域网 | 能力列表、广播发现、单设备探测、原始 miIO 请求、失败原因 |
| 配置 | 控制通道 cloud/auto/lan、默认家庭、扫码设备名、spec 缓存、环境体检 |
| 安全 | 凭据仅本地、token 默认打码、不返回 access_token、窗口只连本机服务 |

不包含：米家场景、自动化、摄像机报警录像、中枢网关本地控制。

---

## 数据与隐私

默认配置目录：exe 同级的 `data/config`。

```
data/config/
├── config.json
└── profiles/<profile>/
    ├── auth.json          # 访问 / 刷新 token
    ├── devices.json       # 设备清单（含局域网 token）
    ├── aliases.json
    ├── lan.json
    ├── pins.json          # 置顶设备
    ├── oauth_link.json    # 首次 OAuth 授权已完成标记
    └── spec/              # MIoT spec 缓存
```

设置 `MI_HOME_STUDIO_CONFIG_DIR` 可改变位置。本地服务只监听 `127.0.0.1`，
由 WebView2 窗口访问；不启动外部浏览器，不引用 CDN，不上传凭据。

---

## 源码运行

```powershell
pip install -r requirements.txt

# 原生 WebView2 窗口（需要先构建本地服务）
powershell -ExecutionPolicy Bypass -File .\build_webview.ps1

# 直接跑网页版调试
.\run.cmd
# 或
python -m uvicorn app.main:app --app-dir . --host 127.0.0.1 --port 11731
```

目录：

```
webview_host/Program.cs  # WebView2 原生宿主（C#）
server_main.py           # 本地服务入口（供原生宿主启动）
build_webview.ps1        # 服务 + WebView2 宿主打包
native_app.py            # 早期 Tk 版本，保留但不再作为主界面
app/service.py           # mi_home_cli core 服务封装
app/static/              # 网页版前端
app/main.py              # FastAPI 路由
```

---

## 真实账号验证

- 真实小米账号：小米网页登录 + 确认授权、token 换取、家庭与 7 台设备同步。
- 真机范围严格限定为**空气净化器**：读取 Spec、全部状态；模式「挡位」→「自动」，
  回读确认后恢复「挡位」；最终保持关机。
- 同一净化器完成语义控制 / 动作 `dry-run`，以及云端 MQTT `ready` 订阅（3 个 topic）。
- 未操作其他设备或开关。
- `pytest`：18 项后端 / 登录回调 / 演示设备测试通过。

---

## 许可与署名

本项目 MIT。协议实现来自 [`slightc/mi_home_cli`](https://github.com/slightc/mi_home_cli)
（MIT，Copyright (c) 2026 slightc），详见 [THIRD_PARTY.md](THIRD_PARTY.md)。
