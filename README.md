# 坦克大战 TankWar 更新分发仓库

- 最新版本：3.7（versionCode 12）
- APK 下载：https://dakytank.github.io/tankwar-updates/TankWar-3.7.apk
- 版本清单：https://dakytank.github.io/tankwar-updates/version.json

## 国内加速镜像（jsDelivr）
- https://cdn.jsdelivr.net/gh/dakytank/tankwar-updates@main/version.json
- https://cdn.jsdelivr.net/gh/dakytank/tankwar-updates@main/TankWar-3.7.apk

## App 内自动更新规则
- App 启动进入主菜单时读取 `version.json`，若 `versionCode` 大于本地版本则弹窗提示更新。
- 下载顺序按 `apkUrls` 依次尝试（GitHub Pages → jsDelivr → raw），下载完成后按 `sha256` 校验。
- 必须使用同一签名证书打包（debug.keystore 已备份），否则无法覆盖安装。

## 发新版本时怎么更新
1. 改 `tank-war/android/app/build.gradle` 里的 `versionCode`（+1）与 `versionName`，重新打包。
2. 把新 APK 改名为 `TankWar-<版本号>.apk` 上传到本仓库根目录（旧 APK 保留，方便老版本跳过中间版本升级）。
3. 修改 `version.json` 的 `versionCode` / `versionName` / `apkFile` / `apkUrl` / `apkUrls` / `size` / `sha256` / `notes`。
4. 提交后等待 1~2 分钟 GitHub Pages 自动生效；再打开 purgee 地址刷新 jsDelivr 缓存：
   https://purge.jsdelivr.net/gh/dakytank/tankwar-updates@main/version.json