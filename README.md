# HyperExtreme Fold

为折叠屏提供**内屏 / 外屏 × 锁屏 / 桌面**四张独立静态壁纸，并支持四个槽位各自配置不同的壁纸效果。

## 功能

- **四槽位独立壁纸**：内屏锁屏 / 内屏桌面 / 外屏锁屏 / 外屏桌面互不影响。
- **四槽位独立效果**：每个槽位可各配视差 / 空间 / 光栅 / Alive（锁屏/桌面槽位）。
- **Alive 成对**：同一屏幕的锁屏槽启用 Alive 后，桌面槽自动跟随同一张卡，不能独立选另一张。
- **可见槽位自动切换**：折叠、解锁时停止旧效果，只启动当前可见槽位对应的效果。
- **静态壁纸独立配置页**：四张静态图与裁剪在 `功能 → 静态壁纸` 配置。
- **每槽位独立视差背景**：视差优先使用该槽位静态图，没有时回落到功能页视差背景。
- **锁屏遮罩生效屏幕**：锁屏遮罩替换支持内屏 + 外屏 / 仅内屏 / 仅外屏。
- 保留上游的空间壁纸、光栅壁纸、Alive 壁纸、锁屏遮罩替换等功能。
- 已合并上游 v1.1：Alive 显示区域/桌面模糊、壁纸链统一启停与清理。
- 上游 v1.1 的非全屏 AOD 连续过渡、全屏 AOD 模糊、AOD 壁纸交接依赖 HyperOS 4；本项目只适配 HyperOS 3，这些选项在 OS3 隐藏。

## 兼容性

- 只适配 **HyperOS 3**。
- 已在 HyperOS 3.0.304.0.WMVCNXM（MIX Fold 3，Android 16）验证。
- Alive 支持锁屏与桌面槽位；锁屏槽保留 AOD/景深。其它系统版本不在维护与受理范围内。

## 使用

1. 安装 APK。
2. 在 LSPosed / Vector 中启用模块，并勾选推荐作用域：SystemUI、miwallpaper、AOD、AICR、设置、更新器。
3. 重启作用域或设备。
4. 先在 `功能 → 静态壁纸 / 视差壁纸 / 空间壁纸 / 光栅壁纸 / Alive壁纸` 配置素材。
5. 打开 `功能 → 折叠屏四壁纸`，把素材分配到内屏/外屏的锁屏/桌面槽位后应用；该页不再选图。

视差 / 空间 / 光栅 / Alive 需要 Root + LSPosed（或兼容的 Vector 框架）。

## 链接

- 源码与更新：https://github.com/0xav10086/HyperExtreme-Fold
- Releases：https://github.com/0xav10086/HyperExtreme-Fold/releases
- 上游项目：https://github.com/22Frederic/HyperExtreme

## 许可

AGPL-3.0-only。上游版权归 22Frederic / HyperExtreme 所有；本 fork 的修改由 0xav10086 完成。
