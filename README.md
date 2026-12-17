# 坦克大战 TankWar 更新分发仓库

- 最新版本：3.5（versionCode 10）
- APK 下载：https://1064741387-cpu.github.io/tankwar-updates/TankWar-3.5.apk
- 版本清单：https://1064741387-cpu.github.io/tankwar-updates/version.json

## 国内加速镜像（jsDelivr）
- https://cdn.jsdelivr.net/gh/1064741387-cpu/tankwar-updates@main/version.json
- https://cdn.jsdelivr.net/gh/1064741387-cpu/tankwar-updates@main/TankWar-3.5.apk

## 发新版本时怎么更新
1. 把新 APK 改名为 `TankWar-<版本号>.apk` 上传到本仓库根目录（旧 APK 保留，方便老版本跳过中间版本升级）。
2. 修改 `version.json` 的 `versionCode` / `versionName` / `apkFile` / `apkUrl` / `size` / `sha256` / `notes`。
3. 提交后等待 1~2 分钟 GitHub Pages 自动生效。