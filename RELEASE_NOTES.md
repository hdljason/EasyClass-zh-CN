# EasyClass 中文版 v1.0.0

简体中文汉化版，基于上游 [EddySempai/EasyClass](https://github.com/EddySempai/EasyClass) v1.0.0。

## 署名与许可

- **原作者**：Eduin Contreras（[EddySempai](https://github.com/EddySempai)）
- **汉化处理**：hdljason（仅翻译界面文字、提示信息与文档，未改动功能逻辑与通信协议）
- **许可**：MIT，完整保留原作者版权声明（见 [LICENSE](LICENSE)）

## 本版内容

- 手机端 APK（`CamaraClase-Celular.apk`）：界面、扫码提示、权限提示、离线模式提示全部中文化，应用名「课堂相机」
- 电视端 APK（`CamaraClase-AndroidTV.apk`）：设置界面与自动发现提示全部中文化，应用名「课堂电视」
- 网页端（首页介绍、控制台、相机页、电视页、404 与安全连接提示）全部中文化
- 房间号（如 `mama`）、URL 参数（`facil`）与局域网发现协议保持不变，与上游版本兼容

## 使用方法

1. 手机安装 `CamaraClase-Celular.apk`，电视安装 `CamaraClase-AndroidTV.apk`
2. 同一 Wi-Fi 下打开手机应用点「📷 扫描二维码」或「📡 立即离线使用」
3. 电视端点「📡 立即离线搜索手机」，几秒后自动连接
4. 若要部署网页/云端服务：`npm install && npm start`（或参考 README 部署到 Render）

详细步骤见 [README.md](README.md)。
