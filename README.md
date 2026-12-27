# CASIO fx-999CN CW（SimU8 样例固件）移植

把 Windows 版 `CASIO-999-CNCW-2026-27.exe`（CasperYC 外壳 + Casio SimU8 引擎 + 样例固件）移植到 Android APK 与网页。
运算由原版固件 ROM 在 WASM 化的 CasioEmuMsvc 核心里执行（含 SimU8 主机协议/按键/LCD、4 级灰度 + 状态栏、
Bcd 算术外设 CU8Bcd 等外设建模）。

## 目录

| 路径 | 内容 |
|---|---|
| `app/android/` | **APK 源码**：`AndroidManifest.xml`、`MainActivity.java`、`res/`、`assets/web/`、`README.md` |
| `app/web/` | 前端（index.html / app.js / assets）——APK 与网页版共用 |
| `app/dist-web/` | 网页版部署目录（GitHub Pages 用：`app/web` + `.nojekyll` + 部署 README） |
| `app/dist/` | 构建产物 APK：`fx999cw_simu8.apk` |
| `tools/build_apk.py` | APK 构建脚本（aapt → javac → d8 → zipalign → apksigner，无 Gradle） |
| `ref/casioemumsvc/` | WASM 核心 C++ 源码（CasioEmuMsvc 修改版，含 SimU8Host / SimU8Bcd / 状态栏等，约 99MB） |

## 构建 APK

```
python tools/build_apk.py
```
需按 `tools/build_apk.py` 顶部常量配置 Android build-tools / android.jar / JDK 21 / 签名 keystore。
详见 `app/android/README.md`。

## 网页版

`app/dist-web/` 整个目录推到 GitHub Pages 即可（详见 `app/dist-web/README.md`）。

## 版权

`rom.js`（固件 ROM）与 `face.png`（皮肤图）版权归 CASIO 所有，仅供个人学习研究，请勿公开分发。
