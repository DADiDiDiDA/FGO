# 命运-冠位指定 · 日常挂机

[![Release](https://img.shields.io/github/v/release/DADiDiDiDA/FGO?label=release)](https://github.com/DADiDiDiDA/FGO/releases/latest)
[![License](https://img.shields.io/github/license/DADiDiDiDA/FGO?label=license)](LICENSE)
[![MaaFramework](https://img.shields.io/badge/framework-MaaFramework-blueviolet)](https://github.com/MaaXYZ/MaaFramework)
![Platform](https://img.shields.io/badge/platform-Android%20(ADB)-3ddc84)

> 个人自用存档：基于 [MaaFramework](https://github.com/MaaXYZ/MaaFramework) 把《命运-冠位指定》的日常任务自动化。
> 任务逻辑都写在 `assets/` 里，欢迎直接 copy 改造，无需询问，也无需另行告知。
> 仅在 MuMu 模拟器上测试过。

## 它能做什么

基于 `assets/interface.json` 共提供 **8 项任务**：前 5 项默认勾选，后 3 项（免费召唤、重复刷关卡、自动推图）默认不勾选；在 MAA 启动器（MFAAvalonia）的任务列表中勾选 / 取消对应项即可自定义。

| 任务 | 说明 | 默认勾选 | 相关选项 |
| --- | --- | --- | --- |
| **进入游戏** | 进入游戏主界面，可在选项中关闭自动启动 | 是 | 选择是否启动游戏 |
| **领取邮箱奖励** | 进入邮箱一键领取全部邮件奖励（卡牌类除外） | 是 | — |
| **刷体力** | 按选项消耗体力刷取关卡，默认正常刷「搜集种火 - 等级 40」 | 是 | 刷体力方式及关卡 |
| **领取任务奖励** | 领取所有已完成的任务奖励 | 是 | — |
| **免费友情点召唤** | 进入友情点卡池，执行每日免费的 10 连友情点召唤 | 是 | — |
| **免费召唤** | 进入剧情卡池，执行每日免费的剧情召唤 | 否 | — |
| **重复刷关卡** | 连续重复刷同一关卡，直到体力耗尽或任务结束（使用时右下角需显示「开始任务」） | 否 | — |
| **自动推图** | 自动推进主线 / 活动关卡，包含选关、跳过剧情、战斗与助战选择（目前仍有较多 Bug） | 否 | 自动战斗模式 |

## 任务选项

| 适用任务 | 选项 | 可选值 | 默认 |
| --- | --- | --- | --- |
| 进入游戏 | 选择是否启动游戏 | 启动游戏 / 不启动游戏（游戏已在后台） | 启动游戏 |
| 刷体力 | 选择刷体力方式 | 正常刷 / 换青铜树苗 | 正常刷 |
| 刷体力 | └ 选择关卡类型（选「正常刷」后出现） | 搜集种火 / 修炼场 / 宝物库之门 | 搜集种火 |
| 刷体力 | └ └ 选择种火等级（选「搜集种火」后出现） | 等级 5 / 10 / 25 / 40 / 60 | 等级 40 |
| 刷体力 | └ └ 选择修炼场等级（选「修炼场」后出现） | 等级 10 / 25 / 40 / 60 / 80 | 等级 60 |
| 刷体力 | └ └ 选择宝物库等级（选「宝物库之门」后出现） | 等级 5 / 10 / 25 / 40 / 60 | 等级 40 |
| 自动推图 | 自动战斗模式 | 需要自动战斗（开启自动战斗）/ 不需要自动战斗（手动/半自动） | 需要自动战斗 |

- **选择是否启动游戏**：选择「进入游戏」任务是否自动启动 FGO，默认启动游戏。
- **选择刷体力方式**：选择「刷体力」的体力消耗方式，默认正常刷关卡。
- **选择关卡类型**：选择正常刷关卡时的关卡类型，默认搜集种火。
- **选择种火等级**：选择种火关卡的推荐等级，默认等级 40。
- **选择修炼场等级**：选择修炼场关卡的推荐等级，默认等级 60。
- **选择宝物库等级**：选择宝物库之门关卡的推荐等级，默认等级 40。
- **自动战斗模式**：选择「自动推图」时的战斗方式，默认需要自动战斗。

> 刷体力默认走「正常刷 → 搜集种火 → 等级 40」；选择「换青铜树苗」后无需再选关卡。

## 使用前准备

- **控制器**：安卓端（ADB），`display_short_side: 720`
- **模拟器**：MuMu 模拟器，分辨率建议 **1920 × 1080**

## 注意事项与已知限制

- 「重复刷关卡」使用时，游戏界面右下角应有「开始任务」字样
- 「自动推图」流程较长且**仍有很多 Bug**，失败率较高，请谨慎使用

## 安装与运行

### 下载发布包（推荐）

1. 前往 [Releases](https://github.com/DADiDiDiDA/FGO/releases/latest)，按操作系统与架构下载对应压缩包：
    - Windows 通常选择 `FGO-win-x86_64-v*.zip`（ARM 设备选 `aarch64`）
    - macOS / Linux / Android 同理，按 `<os>-<arch>` 选择
2. 解压后运行目录中的 MFAAvalonia 启动器（Windows 为 `MFAAvalonia.exe`）。
    - 启动器为非自包含发布，若提示缺少运行时，请先安装 [.NET 10 Runtime](https://dotnet.microsoft.com/download/dotnet/10.0)
    - Android 平台压缩包不含桌面启动器，仅包含 MaaFramework 资源文件
3. 按「使用前准备」完成模拟器与游戏设置，在启动器中勾选任务后开始运行

### 从源码运行与打包

本仓库基于 [MaaPracticeBoilerplate](https://github.com/MaaXYZ/MaaPracticeBoilerplate) 模板：本地调试与构建流程见 [开发文档](docs/zh_cn/develop/how_to_develop.md)；推送 `v*` 标签后由 [install 工作流](.github/workflows/install.yml) 自动打包并发布 Release。

## 项目结构

```text
assets/
├── interface.json      # 任务、选项与控制器定义（Project Interface V2）
└── resource/
    ├── pipeline/       # 任务流水线
    ├── image/          # 图像模板
    └── model/          # OCR 等模型
agent/                  # Python 自定义动作 / 识别器
docs/zh_cn/develop/     # 开发与打包说明
```

## 说明

- 自用稳定，日常够用；遇到问题会更新修复。
- 长期不更新，即视为弃坑。
- 本项目以 [MIT License](LICENSE) 开源，仅供学习与个人使用；请遵守游戏用户协议，使用脚本产生的账号风险由使用者自行承担。
