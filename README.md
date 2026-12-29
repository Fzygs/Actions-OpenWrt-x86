# Actions-OpenWrt-x86

使用 GitHub Actions 自动编译基于 [`coolsnowwolf/lede`](https://github.com/coolsnowwolf/lede)（`master` 分支）的 `x86_64` 固件。

## 固件特性

- **源码基底**：`coolsnowwolf/lede`（`master`，OpenWrt 25.12 基底 / Linux 6.18 / LuCI `openwrt-25.12`）
- **镜像格式**：同时产出 Legacy BIOS 与 UEFI 引导镜像（`combined.img.gz` 与 `combined-efi.img.gz`），GRUB 等待时间 `3` 秒，分区大小 `64 MB`（Kernel）+ `448 MB`（RootFS）
- **包管理器**：APK（命令行使用 `apk update && apk add <pkg>`，Web 端为「系统 → 软件包」`luci-app-package-manager`）
- **默认配置**：
  - 默认管理地址：`http://10.10.10.1`（由 `diy-part2.sh` 修改）
  - 默认主题：`luci-theme-bootstrap`，默认简体中文界面
- **内置插件与功能**：
  - 防火墙与网络加速：`firewall4` + `luci-app-firewall`（内置 FullCone NAT、TCP BBR 与软硬件流卸载，替代旧版 `luci-app-turboacc`）
  - 科学上网：`luci-app-ssr-plus`（`fw876/helloworld`，Nftables 透明代理 + Xray + ChinaDNS-NG）
  - 常用服务：`luci-app-ddns`（阿里云 / DNSPod）、`luci-app-upnp`、`luci-app-arpbind`、`luci-app-filetransfer`、`ipv6helper`
  - 瘦身优化：禁用内核调试/追踪项，移除显卡固件与声卡驱动以减小固件体积并缩短编译耗时（保留全部有线/USB 网卡驱动、微码与传感器支持）

## 更新记录

### 2026-12-29
- 对齐 `coolsnowwolf/lede` 最新 25.12 基底（`openwrt-25.12` LuCI + APK + Linux 6.18），移除过时的 `feeds.conf.default` 与未使用的 `init_build_environment.sh`。
- 将 7,512 行完整 `.config` 替换为精简 `.diffconfig`，补齐 UEFI 镜像输出并剔除显卡/声卡与内核调试冗余。
- 优化 `build-openwrt.yml` 与 `update-checker.yml`：补齐 `permissions` 与 `success()` 守卫、精简单步清盘、增加 `dl` 缓存与旧缓存自动清理、升级全部 Action 至稳定版本、改用 `git ls-remote` + `workflow_call` 触发自动构建。

## 致谢

- [Lenyu2020/Actions-OpenWrt-x86](https://github.com/Lenyu2020/Actions-OpenWrt-x86) — 本项目 Fork 来源与工作流思路参考
- [coolsnowwolf/lede](https://github.com/coolsnowwolf/lede) — Lean 的 OpenWrt/LEDE 源码仓库
- [P3TERX/Actions-OpenWrt](https://github.com/P3TERX/Actions-OpenWrt) — GitHub Actions 编译 OpenWrt 原始模板
- [fw876/helloworld](https://github.com/fw876/helloworld) — SSR-Plus 及相关依赖源码
- [klever1988/cachewrtbuild](https://github.com/klever1988/cachewrtbuild) — OpenWrt 工具链与 ccache 缓存支持

## License

本项目基于 [MIT License](LICENSE) 开源。
