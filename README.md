# Android 15 GKI 6.6.50 v4l2loopback 零 Panic 自动化云端构建仓库

本仓库专为三星 **Galaxy Tab S10 FE (`SM-X520` / `gts10fewifi`, Exynos 1580 / `s5e8855`, Android 15 GKI 6.6.50 内核)** 自动化构建 `v4l2loopback.ko` 虚拟摄像头驱动。

---

## 🎯 硬件与内核黄金基准 (KMI Baseline)
- **目标内核**：`Linux 6.6.50-android15-8-abX520XXS4AYG5-4k`
- **KMI 前缀**：`6.6.50-android15-8`
- **KCFI 强校验**：`CONFIG_CFI_CLANG=y` (开启，编译阶段强制 `-Werror=cast-function-type-strict`)
- **核心模块锚点 CRC**：`module_layout = 0x4e276f37`
- **V4L2 符号锚点**：`__video_register_device = 0x0cea54e3`
- **对齐编译器**：AOSP Clang 18 (`clang-r510928` / build 11368308)
- **默认同源内核树**：`https://github.com/dx4m/android_kernel_gts10fewifi.git` (`android15-6.6`)

---

## 🚀 如何在 GitHub Actions 一键构建

1. 确保本地更改已推送至 GitHub 仓库主分支（`main`）：
   ```bash
   cd ~/v4l2loopback-builder
   git push origin main
   ```
2. 推送完成后，GitHub 仓库页面的 **Actions** 工作流 `Build SM-X520 Samsung OEM v4l2loopback` 会自动拉取公开同源内核树 `dx4m/android_kernel_gts10fewifi` (`android15-6.6`) 并开始构建（**无需再手动上传 `kernel-src` Release**）。
   - 若需改用三星官方 OSRC 下载的压缩包，可在 **Run workflow** 页面清空 `kernel_git_url`，工作流会自动回退到从 `release_tag`（默认 `kernel-src`）下载归档。
3. 构建完成后，在页面下方的 **Artifacts** 区域下载：
   - **`v4l2loopback-smx520-samsung-oem.zip`**
4. 解压出来的 `v4l2loopback.ko` 即是通过零 Panic ELF64 ABI 门禁（`--json` 与文本报告双重校验）的驱动模块！
