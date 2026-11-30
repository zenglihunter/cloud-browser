# 常驻云浏览器（Headful Cloud Browser on a VPS）

在**没有显示器**的 Linux 服务器上跑一个**有界面的真 Chromium**：AI Agent 通过 CDP 驱动它，人通过浏览器随时接管登录、验证码和 2FA。

> 一句话概括：不是 headless，而是「一块虚拟屏幕 + 一个完整浏览器 + 一个仅回环可达的调试端口 + 一个网页版的远程桌面」。

---

## 1. 它解决什么问题

| 问题 | headless 方案的表现 | 本方案 |
| --- | --- | --- |
| 被风控识别 | `navigator.webdriver`、UA 带 Headless、缺插件、WebGL/字体渲染与真机不一致 | 完整版 Chromium 跑在 X11 虚拟屏上，站点看到的是普通浏览器 |
| 登录态留不住 | 每次启动都是新环境 | 持久 profile 目录，Cookie / localStorage / 历史全部跨重启保留 |
| 验证码、2FA、扫码 | 无解 | 人通过 noVNC 接管同一个窗口，处理完 Agent 继续 |
| 调试靠截图猜坐标 | 只能截图 + 视觉模型估位置 | 通过 CDP 拿真实 DOM 与可交互元素编号 |

---

## 2. 架构

```text
                    ┌──────────────────────── 服务器 ────────────────────────┐
 你的浏览器            │                                                        │
   │                │   nginx  (仅回环)                                        │
   │  HTTPS + Basic │     └── /vnc/  ──►  websockify :6080                    │
   │  Auth          │                        └──►  x11vnc :5900                │
   └───────────────►│                                                 │       │
                    │                                                 ▼       │
                    │                                          Xvfb :99        │
                    │                                          (1440×900×24)  │
                    │                                                 │       │
                    │                                        openbox 窗口管理器 │
                    │                                                 │       │
                    │                                    完整版 Chromium  ◄────┼── Agent
                    │                                    (持久 profile)        │   │
                    │                                          ▲              │   │
                    │                        CDP :9223 ────────┘              │   │
                    └────────────────────────────────────────────────────────┘   │
                                                    Agent 走 CDP ─────────────────┘
```

### 五个进程，各管一件事

| 进程 | 端口 | 职责 | 为什么不可省 |
| --- | --- | --- | --- |
| `Xvfb` | `:99` | 虚拟 X 屏幕 | 服务器没有显卡和显示器，浏览器需要一个 X server 才能以「有头」模式启动 |
| `openbox` | — | 窗口管理器 | 没有 WM 时 Chromium 的窗口状态异常，部分站点会判定环境不完整 |
| `Chromium` | CDP `:9223` | 真正的浏览器 | 持久 profile 与登录态都在这 |
| `x11vnc` | `:5900` | 把 X 画面转成 VNC | 人工接管的通道 |
| `websockify` + noVNC | `:6080` | 把 VNC 转成网页 | 手机/平板无需装客户端即可接管 |

五个进程由**一个** systemd unit 拉起（`KillMode=control-group`），Chromium 退出即整体退出，由 `Restart=always` 自愈。

---

## 3. 前置依赖

```bash
# Debian / Ubuntu
sudo apt-get update
sudo apt-get install -y xvfb openbox x11vnc novnc websockify nginx apache2-utils

# Node.js 20+（CLI 依赖 playwright-core 连 CDP，不需要下载浏览器）
node -v && npm -v
```

Chromium 二进制不额外安装，直接复用 Playwright 缓存里已下载的完整版：

```bash
npx playwright install chromium
# 或者用系统包：apt install chromium-browser
```

---

## 4. 快速开始

### 4.1 目录约定

```bash
export BROWSER_HOME="$HOME/cloud-browser"     # 换成你自己的路径
mkdir -p "$BROWSER_HOME"
cd "$BROWSER_HOME"
```

### 4.2 配置（`browser.env`）

所有可变量集中在这里，脚本不写死路径：

```bash
# 虚拟屏幕
DISPLAY_NUM=99
SCREEN_WIDTH=1440
SCREEN_HEIGHT=900
SCREEN_DEPTH=24

# 仅回环
CDP_HOST=127.0.0.1
CDP_PORT=9223
VNC_PORT=5900
NOVNC_PORT=6080

# 持久登录态
PROFILE_DIR="$HOME/.cloud-browser-profile"
BROWSER_LANG=en-US

# 可选：走住宅代理 / 家宽出口
# PROXY_SERVER=socks5://127.0.0.1:1080
```

> 端口只要不冲突即可；`:99` 是最常见的选择，被占用时改成 `:7x`。

### 4.3 systemd 服务

`/etc/systemd/system/cloud-browser.service`：

```ini
[Unit]
Description=Headful Cloud Browser (Xvfb + Chromium + x11vnc + noVNC)
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=%i
Group=%i
WorkingDirectory=%h/cloud-browser
ExecStart=%h/cloud-browser/start-browser-stack.sh
Restart=always
RestartSec=3
KillMode=control-group
StandardOutput=journal
StandardError=journal

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now cloud-browser@$USER
systemctl status cloud-browser@$USER --no-pager
```

### 4.4 验证

```bash
# CDP 通不通
curl -s http://127.0.0.1:9223/json/version | head -20

# 三个端口是否都只在回环
ss -lntp | grep -E '9223|5900|6080'
# 期望：全部 127.0.0.1，没有 0.0.0.0
```

### 4.5 公网入口

只反代 noVNC 一个端口，其他三个不对外：

```nginx
location /vnc/ {
    auth_basic           "Restricted";
    auth_basic_user_file /etc/nginx/.htpasswd-browser;

    proxy_pass          http://127.0.0.1:6080/;
    proxy_http_version  1.1;
    proxy_set_header    Upgrade $http_upgrade;
    proxy_set_header    Connection "upgrade";
    proxy_set_header    Host $host;
    proxy_read_timeout  3600;
    proxy_send_timeout  3600;
}
```

```bash
sudo htpasswd -c /etc/nginx/.htpasswd-browser youruser
sudo nginx -t && sudo systemctl reload nginx
```

打开 `https://你的域名/vnc/` 即可看到服务器上的浏览器画面。

---

## 5. 安全模型

本方案的安全边界**不在浏览器内，而在反代上**。三条硬规则：

1. **CDP 绝不暴露公网。** `--remote-debugging-address=127.0.0.1` 是唯一的正确写法。CDP 没有任何鉴权，谁碰到它，谁就拥有这个浏览器里所有站点的登录态。
2. **raw VNC 绝不暴露公网。** `x11vnc -listen 127.0.0.1`，对外只走 noVNC + 反向代理。
3. **profile 目录权限收紧。** 里面是明文 Cookie 和 localStorage：

```bash
chmod 700 "$PROFILE_DIR"
```

最小可行方案是「一道 Basic Auth」，够用于个人自用。要更强的边界，再叠两样（都是 10 分钟工作量）：

- `x11vnc -rfbauth ~/.vnc/passwd`：VNC 层自带密码，防反代被绕过
- 反代路径改成随机 token（`/vnc-8f3a2c/`）：防扫描器撞 401 撞出登录框

---

## 6. 人机共用同一个 profile

这是整个方案最值钱的一步，也是最容易被做错的：

```text
Agent 正常跑（CDP 驱动）
   │
   ├─ 撞上登录 / 验证码 / 2FA / 滑块
   │     ↓
   │  Agent 停手，通知人
   │     ↓
   │  人打开 /vnc/ 接管，在同一个窗口里完成
   │     ↓
   └─ Agent 继续，复用同一份 Cookie 和会话
```

**必须共用一个 profile。**「noVNC 那个浏览器已登录，Agent 的 headless 浏览器是另一个未登录会话」是最常见的失败形态——两份 profile，两份登录态，风控两头都记账。

---

## 7. 反自动化检测要点

启动参数里这几个是有实际作用的，别删：

```bash
--disable-blink-features=AutomationControlled   # 去掉 navigator.webdriver
--no-first-run --no-default-browser-check        # 去掉首次启动痕迹
--disable-infobars                               # 去掉「受自动化软件控制」提示
--use-gl=angle --use-angle=swiftshader           # 无 GPU 时保证 WebGL 可用
--enable-unsafe-swiftshader
--lang=en-US                                     # 固定语言，避免站点按语言改行为
```

**行为层的拟人比参数更重要**（这部分在 CLI 里实现）：

- 鼠标：先平滑移动到目标附近，再落点，带随机停顿
- 输入：逐字输入，字符间隔 35–110ms 随机；不要用「一次性 set value」
- 滚动：分步滚动，不要 `scrollTo(0, 99999)`
- 等待：优先等元素可见，不要固定 sleep 一个魔数

---

## 8. 资源实测

单浏览器（一个标签页为主）在 **2 核 / 11G** 的 ARM 机器上：

| 指标 | 数值 | 说明 |
| --- | --- | --- |
| 整栈常驻内存 | **2.64 GB** | cgroup 实测 |
| 峰值 | **4.83 GB** | 多标签 + 富媒体页面时 |
| Chromium 主进程 | 353 MB | 渲染子进程另计，共享内存会重复计入 RSS |
| Xvfb | 30 MB | |
| x11vnc | 25 MB | |
| websockify | 24 MB | |
| openbox | 14 MB | |
| 线程数 | 245 | Chromium 多进程模型 |

**结论：2G 内存的机器能跑起来但不宽裕，4G 是舒服的起点，8G 才能同时开多个重站点。** 内存瓶颈几乎全部来自 Chromium 的渲染进程，虚拟屏幕和转发层加起来不到 100 MB。

CPU 是典型的「平时几乎不占、页面渲染时飙一下」：连续运行 13 小时累计 CPU 时间约 1.6 小时。

---

## 9. 排坑清单

| 症状 | 原因 | 处理 |
| --- | --- | --- |
| 启动报 `SingletonLock` 已存在 | 上次异常退出留下的锁 | 启动脚本里先 `rm -f $PROFILE_DIR/SingletonLock` 等三个文件 |
| 找不到 Chromium | Playwright 缓存路径带版本号，且 arm64/x64 目录名不同 | 用 `ls -1d ~/.cache/ms-playwright/chromium-*/chrome-linux*/chrome \| sort -V \| tail -1` 自动发现 |
| 改了配置不生效 | `browser.env` 只在启动时 source | 改完必须 `systemctl restart cloud-browser@$USER` |
| 重启服务把命令自己也杀了 | `systemd` 的 `KillMode=control-group` 会向整个 cgroup 发信号 | 用 `systemd-run` 起脱离 cgroup 的临时 unit 延迟重启，不要在服务内部直接 `systemctl restart` 自己 |
| 9222 连不上 / 连到了别的浏览器 | 机器上还有另一个无头抓取服务（如 obscura）占了 9222 | 本栈固定用 9223，别混用 |
| 手机能连 but 画面卡死 | noVNC 的 websocket 路径没转发对 | 反代必须带 `Upgrade` / `Connection` 头，且 `path=` 参数与 location 前缀一致 |

---

## 10. 与同类项目的定位差异

| 项目 | 形态 | 适合谁 |
| --- | --- | --- |
| 本项目 | 单 systemd 服务、零容器、约 200 行可读脚本 | 只给**自己的** Agent 用、想完全看懂每一行的人 |
| [verge-browser](https://github.com/zzzgydi/verge-browser) | Docker Compose + FastAPI + React dashboard，多 sandbox | 要给多个 Agent / 多人共用，需要隔离和 UI |
| [ai-social-browser](https://github.com/blueberriely/ai-social-browser) | Python 服务 + 动作动词化（feed/like/reply/post） | 目标明确是刷推特/小红书，想直接用现成动作 |

取舍很清楚：**功能越少，越看得懂，也越不好移植**。本项目刻意不做多租户、不做 dashboard、不做动作层——那些交给上层的 Agent 框架。

---

## 11. License

MIT
