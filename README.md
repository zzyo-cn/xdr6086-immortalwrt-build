# ImmortalWrt for TP-Link TL-XDR6086 — GitHub Actions 云编译

基于 `padavanonly/immortalwrt-mt798x-mtwifi` 的 `openwrt-24.10-6.6` 分支，使用 MTK 私有 Wi-Fi 驱动（mtwifi）。

## 文件说明

- `.config`：由仓库 `defconfig/mt7986-ax6000.config` 精简而来，仅保留 `tplink_tl-xdr6086` 一台设备，其余选项与作者默认配置完全一致。
- `.github/workflows/build-xdr6086.yml`：GitHub Actions 工作流，执行完整的 ImmortalWrt 编译流程。

## 编译流程

1. 克隆源码 `openwrt-24.10-6.6`（浅克隆）
2. `scripts/feeds update -a` + `install -a`
3. 载入 `.config` 并 `make defconfig`
4. `make download` 预下载所有源码包
5. `make -j$(nproc)` 编译（失败自动 `-j1 V=s` 重试）
6. 上传 `bin/targets/mediatek/filogic/` 下的固件产物

## 触发方式

- 推送到 `main` 分支且改动 `.config` 或工作流文件时自动触发
- 或在 Actions 页面手动点击 **Run workflow**

## 预期产物

- `immortalwrt-mediatek-filogic-tplink_tl-xdr6086-squashfs-sysupgrade.bin`
- `immortalwrt-mediatek-filogic-tplink_tl-xdr6086-preloader.bin`
- `immortalwrt-mediatek-filogic-tplink_tl-xdr6086-bl31-uboot.fip`
- `sha256sums`、`profiles.json`、`build.config` 等

## 单独编译 luci-theme-design（JS 版）

`.github/workflows/build-theme.yml` 只编译主题 ipk，不打进固件：

- 下载 ImmortalWrt 24.10 SDK（mediatek/filogic）
- 拉取 `0x676e67/luci-theme-design` 的 `js` 分支到 `package/luci-theme-design`
- 只编译 `luci-theme-design` 一个包，上传 `luci-theme-design_*.ipk`

刷好固件后上传 ipk 到路由器 `/tmp`，`opkg install /tmp/luci-theme-design_*.ipk` 即可安装。

## 刷机提示

XDR6086 原厂固件需先刷入 U-Boot（`bl31-uboot.fip` + `preloader.bin`，通过原厂 Web 升级漏洞或 TTL 刷入），
之后在 U-Boot Web 界面刷入 `sysupgrade.bin`。具体步骤以仓库 README / 社区教程为准。
