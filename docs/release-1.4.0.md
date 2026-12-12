# QuickShot 1.4.0

本机 1.3.12 统一版的源码基线为 `wlzh/quickshot` 的 `0904a33`，已包含在上游 `cclank/quickshot` 的 `b6d06fb` 中。1.4.0 延续该能力线。本说明不代表公开 Release 或自动更新源已发布。

The local 1.3.12 baseline, `0904a33` on `wlzh/quickshot`, is an ancestor of upstream `b6d06fb`. Version 1.4.0 continues that feature line. These notes do not imply publication to GitHub Releases or the automatic update feed.

## 新增与变更 / Changes

- 开启双击复制后，在选区或识别窗口上双击均可直接复制。/ With double-click copy enabled, double-click either a selection or a detected window to copy it directly.
- 复制和保存 PNG 时永久烘焙像素化和模糊遮挡，并以不透明底色保护遮挡区域；编辑时仍可调整标注。/ Copied and saved PNGs bake in pixelation and blur with an opaque backing; annotations remain editable in the editor.
- 主编辑器可一次选取多个图片文件；文件与剪贴板导入共享图片尺寸上限。/ Choose multiple files at once in the main editor; file and clipboard imports share image size limits.
- 滚动截图可直接复制长图，或进入编辑器；已有选区标注时先提示清除。/ Copy a stitched image directly or open it in the editor; clear selection annotations before starting a scrolling capture.
- 设置中的目录状态异步检查；相对路径及含 NUL 的设置值回退到系统下载目录。/ Settings check directory status asynchronously. Relative paths and settings values containing NUL fall back to the system Downloads directory.
- 保留设置文件中的未知键，并过滤原型污染相关键。/ Settings preserve unknown keys and filter prototype-pollution keys.
- CI 使用受支持的 macOS runner；另更新了中英文操作文案与截图文档。/ CI uses supported macOS runners, with updated bilingual action labels and capture documentation.

## 能力清单 / Capability Checklist

| 能力 / Capability | 核对入口 / Verification |
| --- | --- |
| 选区、识别窗口、多屏捕获 / Region, detected-window and multi-display capture | `RegionSelector`、`captureGeometry`；实际多屏需物理验收 / Physical multi-display verification |
| 单击窗口暂存复制、双击窗口复制、样式复制 / Pending single-click, direct double-click and styled copies | `test:capture-interactions`；真实剪贴板与物理点击需正式应用验收 / Installed app clipboard and physical clicks |
| 滚动截图拼接、复制与进编辑器、标注守卫 / Scroll stitching, copy, edit and annotation guard | `test:scroll-stitcher`；实际系统采集走两个出口 / Check both routes with system capture |
| 菜单主编辑器入口、空态、剪贴板与多文件导入 / Tray editor, empty canvas, clipboard and multiple file imports | 编辑器夹具及正式应用 / Editor fixture and installed app |
| 清空画布、撤销和拼接单块删除 / Clear, undo and remove a stitched piece | `reset.test.ts`、编辑器交互 / Editor interactions |
| 标注工具栏、焦点标注、样式预设、会话工具复位与草稿清理 / Annotation toolbar, focus, presets, tool reset and draft cleanup | `verify`、`test:capture-interactions` |
| 复制与保存烘焙遮挡、图片限制 / Baked redactions in copy and save, image limits | 夹具 PNG 像素检查及正式应用导出 / Fixture PNG pixel checks and installed export |
| 可配置保存目录、无效路径回退、未知设置键 / Save destination, invalid-path fallback and unknown settings keys | 主进程设置测试及隔离数据检查 / Main-process tests and isolated settings checks |
| 本地 OCR、文本提取与置顶预览 / Local OCR, extraction and pin preview | `test:ocr-helper`、正式应用或 UI 夹具 / Installed app or UI fixture |

安装、签名预检与回滚详见 [本机更新流程](local-macos-release.md)。夹具通过不等同于正式应用的实际录屏、预览和保存验收。

See the [local macOS update procedure](local-macos-release.md) for preflight, installation and rollback. Fixture passes do not establish real screen capture, preview or disk save in the installed app.
