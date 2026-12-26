# EasyClass 中文版 — 手机摄像头 16:9 全屏投屏到电视

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

> **署名与说明**：本仓库是 [EddySempai/EasyClass](https://github.com/EddySempai/EasyClass) 的**简体中文汉化版**，原作者 **Eduin Contreras（EddySempai）**，采用 [MIT 许可](LICENSE)。汉化工作由 **hdljason** 完成，仅翻译界面文字、文档与提示信息，未改动原有功能逻辑与通信协议，并完整保留原作者版权声明。如需原始西语版本，请前往上游仓库。

把手机（**Android 或 iPhone**）的摄像头画面以 **16:9 横向全屏**投到电视上，铺满整个屏幕、无黑边，所有操作按钮只留在手机上，电视端保持纯净画面。

包含适合长辈使用的 **简易模式（4 个大按钮）**、APK 内置 **二维码扫描器**，以及断网时自动切换的 **本地 Wi-Fi / 手机热点离线投屏**。

---

## 主要功能

- **16:9 全屏无黑边**：自动适配任意摄像头方向（`cover` / `contain`），支持一键旋转 `0° / 90° / 180° / 270°`，即使手机锁定旋转也可用。
- **按钮只在手机上**：电视仅显示实时画面；手机端可点「隐藏」收起所有控制按钮。
- **两种界面模式**：
  - **长辈简易模式**（`?facil=1`）：4 个大按钮（*摆正方向*、*放大画面*、*冻结画面*、*隐藏按钮*）+「退出」。
  - **完整教师模式**：缩放 `1x–4x`（光学 + 数字）、拖动构图、激光笔、实时画笔、黑板 / 高对比模式、手电筒、镜像、黑屏暂停。
- **断网自动兜底**：无外网时，手机 APK 自动启动内置 HTTP/WebSocket 本地服务（`:8765`），Android TV 通过 UDP/NSD 自动发现，无需输入 IP。
- **首页门户与控制台**（`/`）：直接下载两个 APK、生成二维码、iPhone 快速入口、查看与关闭活动房间（`/api/rooms/close`）。

---

## 架构

```mermaid
flowchart LR
  Phone["📱 手机<br/>(Android APK / Safari PWA)"]
  Cloud["☁️ Node.js 服务器<br/>(Render HTTPS + WSS)"]
  Local["📡 手机内置服务器<br/>(HTTP + WS :8765 + UDP/NSD :8766)"]
  TV["📺 电视<br/>(Android TV APK / 浏览器)"]

  Phone -- "有网：WebRTC 信令 / 备用" --> Cloud
  Cloud -- "有网：房间链接 + 二维码" --> TV
  Phone -. "断网：本地 Wi-Fi 或热点" .-> Local
  Local -. "免输 IP 自动发现" .-> TV
  Phone == "16:9 实时视频（WebRTC P2P / 通用）" ==> TV
```

---

## 快速开始

### 1. 部署服务器（可选，用于云端 HTTPS）

项目附带 [`render.yaml`](render.yaml) 与 [`Dockerfile`](Dockerfile)，可直接部署到 [Render](https://render.com)（Web Service 或 Blueprint）等支持 Node.js 的平台，设置 `CLOUD_MODE=1`。部署后的首页即为下载门户、二维码与房间管理页面。

> 若只在教室局域网内使用，可跳过云端部署，直接用手机 APK 的离线模式。

### 2. 安装到设备

| 设备 | 安装方式 | 日常使用 |
| :--- | :--- | :--- |
| **Android 手机** | 从首页 `/` 或 Releases 下载 `CamaraClase-Celular.apk`，打开后点 **📷 扫描二维码**，对准电视/控制台上的二维码 | 点桌面图标「课堂相机」→ 自动开始投屏 |
| **Android TV / Google TV** | 下载 `CamaraClase-AndroidTV.apk`，首次填写服务器地址与房间号（如 `mama`），或直接点「立即离线搜索手机」 | 打开电视上的「课堂电视」 |
| **iPhone（Safari PWA）** | 在 Safari 打开 `https://<你的服务地址>/cam?auto=1&room=mama&facil=1` → **分享 → 添加到主屏幕** | 点主屏幕图标 |

### 3. 断网时

两个 APK 默认运行在 **自动（云端 + 离线）** 模式：云端 2.5 秒无响应即自动切换。手机开启本地服务（`:8765`），电视在相同 Wi-Fi 或手机热点下自动发现并连接，无需配置 IP。

---

## 在电脑上本地运行（可选）

```bash
npm install
npm start
```

Windows 也可直接双击 [`Iniciar-CamaraTV.bat`](Iniciar-CamaraTV.bat)。本地模式启动 HTTP（`3000`）供智能电视浏览器使用，以及自签名 HTTPS（`3443`）供手机在局域网使用。

---

## 目录结构

```text
├── android-app/
│   ├── phone/                 # 手机端（WebView、ZXing 扫码、离线本地服务器）
│   └── tv/                    # Android TV 端（UDP/NSD 自动发现、全屏接收）
├── apks/                      # 可直接下载安装的 APK
├── public/
│   ├── landing/               # 首页介绍与下载门户
│   ├── cam/                   # 手机相机与长辈简易模式（PWA）
│   ├── tv/                    # 电视纯净接收画面
│   ├── panel/                 # 控制台、二维码、房间管理
│   └── shared/                # 16:9 画面变换、WebSocket 客户端、画笔叠加
├── src/
│   ├── server.js              # HTTP/HTTPS 服务、APK/QR/API 路由
│   ├── rooms.js               # 房间管理、WebRTC 信令与视频转发
│   ├── certs.js               # 本地 CA 与 SAN 证书生成
│   └── network.js             # 局域网 IPv4 接口检测
├── tests/                     # 单元与集成测试（node --test）
├── Dockerfile
├── render.yaml
└── package.json
```

---

## 验证

```bash
npm run check
npm test
```

测试覆盖 `16:9` 画面变换（`cover`/`contain`、旋转与平移）、网络检测、本地证书、房间生命周期与管理员关闭（`/api/rooms/close`）、云端代理模式与 APK 下载。

---

## 许可与署名

原项目 [EasyClass](https://github.com/EddySempai/EasyClass) 由 **Eduin Contreras（EddySempai）** 创作，采用 [MIT 许可](LICENSE)。本中文版由 **hdljason** 进行简体中文汉化，保留原版权与许可声明，不主张原项目之外的权利。

```text
MIT License
Copyright (c) 2026 Eduin Contreras
```
