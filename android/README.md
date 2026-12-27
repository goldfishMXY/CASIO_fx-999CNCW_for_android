# fx-999CN CW（SimU8 样例固件）Android 版

把 Windows 版 `CASIO-999-CNCW-2026-27.exe`（CasperYC 外壳 + Casio SimU8 引擎 + 样例固件）移植到安卓：
一个全屏 WebView 加载本地打包的网页（`assets/web`），网页里跑 WASM 化的 CasioEmuMsvc 核心（跑原版固件 ROM），
界面是皮肤位图 + LCD canvas（4 级灰度 + 抗锯齿状态栏）+ 触摸按键 + 震动反馈。

## 目录

```
AndroidManifest.xml                         权限 VIBRATE、全屏竖屏 Activity
src/com/fx999cw/simu8/MainActivity.java     全屏 WebView、shouldInterceptRequest 提供 assets/web、
                                            FXLOG（日志）/ FXVIB（震动）JS 桥
res/drawable/ic_launcher.png                应用图标
assets/web/                                 前端（与仓库 app/web 相同，构建时会自动用 app/web 覆盖）
  index.html / app.js
  assets/CasioEmuCore.js/.wasm/.data        WASM 核心（单线程构建，不需要 SharedArrayBuffer）
  assets/rom.js / face.png / keys.js
```

## 构建

不使用 Gradle，直接调用 Android SDK 命令行工具（aapt / javac / d8 / zipalign / apksigner），
脚本在仓库的 `tools/build_apk.py`：

```
python tools/build_apk.py [out.apk]
```

需要修改脚本顶部的路径常量：

- `TOOLS` / `BT`：Android build-tools（需要带 `lib/d8.jar`、`lib/apksigner.jar`、`platform/android-35/android.jar`）
- `JAVA_HOME`：JDK 21（javac / keytool）
- `KEYSTORE`：签名 keystore（不存在时脚本会用 keytool 生成？——按脚本内的逻辑处理；keystore 不要提交到公开仓库）
- `BUILD`：中间构建目录

脚本会把 `app/android`（manifest、res、src、assets）拷到 `BUILD`，用 `app/web` 刷新 `BUILD/assets/web`，
然后 aapt → javac → d8 → aapt add classes.dex → zipalign → apksigner（v2+v3）签名，输出 APK。

## 网页端（同一套前端也可以单独托管）

`app/web` 是纯静态站点，可直接放到 GitHub Pages / Cloudflare Pages 等（见 `app/dist-web/README.md`）。
