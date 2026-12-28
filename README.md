<div align="center">

<img src="docs/assets/banner.jpg" alt="NRrelics — Elden Ring: Nightreign Relic Automation & Loadout Optimizer" width="100%" />

# NRrelics (NRrelic Bot)

**一款用于《艾尔登法环：黑夜君临》（Elden Ring: Nightreign）的遗物自动化筛选、仓库清理与精确配装优化工具**

[![Latest Release](https://img.shields.io/github/v/release/limbic07/NRrelics?style=flat-square&color=D4AF37&label=Release)](https://github.com/limbic07/NRrelics/releases/latest)
[![Total Downloads](https://img.shields.io/github/downloads/limbic07/NRrelics/total?style=flat-square&color=3B82F6&label=Downloads)](https://github.com/limbic07/NRrelics/releases)
[![GitHub Stars](https://img.shields.io/github/stars/limbic07/NRrelics?style=flat-square&color=F59E0B&label=Stars)](https://github.com/limbic07/NRrelics/stargazers)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11%20x64-0078D6?style=flat-square)](#quick-start)
[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=flat-square)](#run-from-source)
[![License](https://img.shields.io/badge/License-GPL--3.0-10B981?style=flat-square)](LICENSE)

**简体中文** · [English](README_EN.md)

[核心功能](#features) · [快速开始](#quick-start) · [使用指南](#usage) · [匹配与评分规则](#rules) · [常见问题](#faq) · [更新日志](CHANGELOG.md)

</div>

---

> [!IMPORTANT]
> **安全与非侵入承诺**：本软件仅通过本地 OCR 识别与键鼠模拟辅助操作，存档同步与规则检查均为**纯只读解密解析**，**不修改游戏内存、不注入进程、不修改游戏存档**。
>
> **使用前必读**：
> - 仓库清理前，**强烈建议**先使用内置「存档管理」备份当前游戏存档。
> - 商店筛选与仓库清理要求游戏**实际画面比例为 16:9**（推荐 `1920×1080` 或 `1280×720` 窗口化 / 无边框窗口化），且游戏语言为**简体中文**。
> - 仓库清理建议将游戏显示设置中的**亮度设为 5**（启动前将自动检测存档亮度，如遇筛选框误判可在设置页开启「相对亮度识别」）。
> - 运行自动化流程时请保持游戏窗口处于**焦点状态**；若游戏内无响应，请以**管理员身份**运行本程序。

---

<a id="features"></a>
## ✨ 核心功能

| 模块 | 亮点能力 |
| :--- | :--- |
| 🛒 **商店自动筛选** | 在小壶商人处自动单买 / 十连抽遗物，支持**普通 / 深夜**模式与**新旧版本**切换；支持按暗痕阈值停止、**发现完美遗物自动停**，以及开启 **SL 自动读档循环购买**（暗痕不足时自动切回标题恢复存档继续抽取直至达到合格遗物目标）。 |
| 🧹 **仓库自动清理** | 自动遍历遗物仪式仓库，精准区分**自由 / 已装备 / 已收藏 / 官方遗物**；支持**售出模式**与**收藏模式**、自动或手动上限检测；识别不确定时自动保守停止防止误删，且在异常暂停后支持按 `F10` **手动继续清理**。 |
| 🎯 **预设与综合评分** | **内置 222 套角色流派预设**（覆盖全部 10 名黑夜渡者，普通与深夜独立配置），开箱即用无需到处找配置；支持**分组必须词条（组内 OR / 组间 AND）**、深夜黑名单按预设例外，以及可完全自定义的正/负面**三档综合评分系统**。 |
| 📦 **遗物管理与存档同步** | 直接从 PC 游戏存档（BND4）**只读解密同步真实遗物库存**，精准获取遗物颜色、全部词条与 118 件官方遗物实际持有状态；支持本地数据库检索、手动增删改查，绝不回写或破坏游戏存档。 |
| 🧠 **精确配装优化（MILP）** | 基于 SciPy HiGHS 混合整数线性规划求解**已证明最优解**及 K 最优方案翻页，覆盖 **10 名角色 × 74 只器皿**颜色槽位；提供**普通优化**与**深度优化**（独立进程检索 300–5,000 套方案，支持伤害/抗伤指标、基准差值、2–4 套并排对比、同效替换与严格占优清理），支持**正向必备条件组（含重复词条独立计数）**、**反向排除条件**、**可叠加词条**与**左侧优先覆盖规则**（初始战技/魔法/祷告与改武器池词条）。 |
| 💾 **存档管理与规则检查** | 多磁盘自动检测 Steam 安装路径与用户，提供多槽位安全备份与一键恢复（临时文件原子替换 + 原档 `.bak` 保留）；支持对 `.sl2` / `.co2` 存档（当前存档、备份及外部存档）按角色只读执行**遗物规则检查**，可选开启 **ID 一致性检查**。 |

### 典型使用闭环

```mermaid
flowchart LR
    A["1. 存档管理 · 一键备份当前存档"] --> B["2. 商店筛选 / 仓库清理 · OCR + 222 套预设"]
    B --> C["3. 遗物管理 · 只读同步存档真实库存"]
    C --> D["4. 配装优化 · MILP 求解最优与深度备选"]
    A -.-> E["遗物规则检查 · 只读校验合法性与 ID"]
```

---

<a id="quick-start"></a>
## 🚀 快速开始

### 1. 普通玩家（开箱即用，推荐）

1. 前往 [**Releases 最新版本**](https://github.com/limbic07/NRrelics/releases/latest) 下载 Windows 64 位压缩包（如 `NRrelics-v3.1.2-windows-x64.zip`）。
2. 将压缩包解压到普通本地文件夹（请勿直接在压缩包内运行）。
3. 双击 `NRrelic_Bot.exe` 启动程序（若游戏内按键无响应，请右键「以管理员身份运行」）。
4. 程序已**内置 222 套流派预设**与本地 OCR 模型，解压即可直接使用；首次使用前请确认以下环境配置：

| 检查项 | 推荐设置 | 说明 |
| :--- | :--- | :--- |
| **游戏画面** | `1920×1080` 或 `1280×720`（窗口化 / 无边框） | 商店筛选与仓库清理要求实际画面为 16:9，支持副屏显示 |
| **游戏语言** | 简体中文 | 内置 OCR 模型与词条库基于简体中文界面文本 |
| **游戏亮度** | `5`（默认） | 仓库清理启动前会自动检测存档亮度，异常时可尝试「相对亮度识别」 |
| **运行库** | [VC++ Redistributable x64](https://aka.ms/vs/17/release/vc_redist.x64.exe) | 如遇 OCR 初始化失败，安装微软常用运行库即可解决 |

### 2. 全局快捷键

| 快捷键 | 功能 | 适用页面 |
| :---: | :--- | :--- |
| `F10` | 开始筛选 / 开始清理 / 仓库识别异常后**手动继续清理** | 商店筛选、仓库清理 |
| `F11` | 安全停止当前自动化任务 | 商店筛选、仓库清理 |

<a id="run-from-source"></a>
<details>
<summary>💻 <b>从源码运行 / 自行打包（开发者）</b></summary>

#### 环境要求
- Windows 10 / 11 (x64)
- Python 3.10+

#### 安装与运行
```bash
git clone https://github.com/limbic07/NRrelics.git
cd NRrelics

python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt

python main.py
```

#### 运行测试
```bash
pip install pytest
pytest
```

#### 使用 PyInstaller 打包
```bash
pip install pyinstaller
pyinstaller NRrelic_Bot.spec
```
打包产物位于 `dist/NRrelics/`。

</details>

---

<a id="usage"></a>
## 📖 分模块使用指南

<details open>
<summary><b>🛒 商店筛选</b></summary>

1. 在预设区启用或自定义词条预设（通用预设 / 专用预设 / 深夜黑名单）。
2. 选择模式（**普通** / **深夜**）与遗物版本（新 / 旧）。
3. 设置停止条件：默认按**暗痕数量**停止；若在「设置 → 商店筛选设置」中开启**根据合格遗物数量停止（SL 模式）**，则在暗痕不足时自动退回标题并恢复备份存档循环购买，直至达到目标合格遗物数。
4. 在游戏中打开小壶商人购买界面。
5. 点击「开始购买」或切回游戏按 `F10` 开始筛选，随时可按 `F11` 停止。

</details>

<details>
<summary><b>🧹 仓库清理</b></summary>

1. **先到「存档管理」备份当前存档**，防范预设配置失误导致误删。
2. 配置并启用需要保留的词条预设；如需操作已收藏遗物，可在「设置 → 仓库清理设置」中开启对应开关。
3. 选择遗物模式（**普通** / **深夜**）与清理模式（**售出模式** / **收藏模式**），并设置自动检测数量或手动检测上限。
4. 在游戏中打开「遗物仪式」仓库界面。
5. 点击「开始清理」或切回游戏按 `F10` 启动；若中途因识别不确定而安全暂停，处理或确认当前遗物后可按 `F10` 继续清理，或按 `F11` 结束。

</details>

<details>
<summary><b>📦 遗物管理 & 🧠 配装优化</b></summary>

#### 遗物管理
1. 点击「**刷新库存**」，选择游戏存档文件与角色槽位，程序将**只读同步**该槽位实际持有的全部普通/深夜遗物与官方遗物。
2. 可在本地库存中按类型、颜色与词条检索遗物，或手动添加 / 编辑 / 批量删除测试条目（不会写回游戏存档，官方遗物不可编辑删除）。

#### 配装优化
1. 选择目标**角色**与普通 / 深夜**流派预设**（支持勾选「显示其他角色流派」跨角色参考流派，高脚杯仍按左侧所选角色匹配）。
2. 按需添加**正向必备条件组**（组内「或」、组间「并且」，重复添加同词条将要求独立计数）或**反向条件**（排除指定词条 / 官方遗物）。
3. 选择优化模式：**普通优化**（快速求解）或**深度优化**（后台持续搜索更多高分组合，支持随时停止并保留已求得方案）。
4. 点击「**计算最优与达标组合**」，随后点击「**查看遗物组合**」查看按器皿槽位从左到右排列的实际生效顺序与逐条计分，并可通过「继续寻找下 10 套」探索更多备选配装。

</details>

<details>
<summary><b>💾 存档管理 & 遗物规则检查</b></summary>

1. 程序自动检测多磁盘 Steam 安装路径；如未命中，可在「设置」或「存档管理」页手动浏览指定。
2. 选择对应的 Steam 用户，即可一键**创建存档备份**或**恢复指定槽位备份**（恢复前会自动保留原档 `.bak` 副本；恢复存档后请到「遗物管理」重新点击「刷新库存」）。
3. 在「**遗物规则检查**」卡片中，可对当前存档、历史备份或任意外部存档按角色执行只读合法性检查，列出「合法 / 不合法 / 无法判定」明细；在设置页可额外开启 **ID 一致性检查**。

</details>

---

<a id="rules"></a>
## 🎯 词条匹配与评分规则

### 1. 基础合格判定
- 商店筛选与仓库清理共用 `core/relic_matcher.py`，对每套启用的专用预设独立判定，命中**任意一套**即可合格。
- 有效词条 = `当前启用通用预设 ∪ 当前专用预设` 中命中的不同正面词条（必须词条计入有效数，重复词条不重复计数）。
- **分组必须词条**：专用预设支持「**组内 OR、组间 AND**」，可引用通用词条及同族建议；旧版扁平必须词条继续按精确 AND 兼容。
- **有效数量门槛**：双有效模式需至少 2 条、三有效模式需至少 3 条。
- **深夜黑名单例外**：每套深夜专用预设可单独配置例外词条，仅在该预设内豁免对应负面，不增加有效词条数。
- **不确定性安全保护**：当 OCR 不完整、遗物状态未知或配置无效时，**严禁自动售出或取消收藏**。

### 2. 可选综合评分系统
在「设置 → 综合评分」中可启用或自定义全部分值（与双有效 / 三有效门槛同时生效；商店与仓库均保留达到**备选线**及以上的遗物）：

| 词条类别 | 档位等级 | 默认分值 | 说明 |
| :--- | :--- | :---: | :--- |
| **正面词条** | 重要 / 次要 / 锦上添花 | `+10` / `+6` / `+2` | 普通与深夜预设均支持将不需要的正面词条降为负面等级 |
| **负面词条** | 不可接受 / 很伤 / 几乎无负面 | `-12` / `-4` / `0` | 评分模式下黑名单默认按负面扣分，也可开启「黑名单仍强制排除」 |
| **判定阈值** | 保留线 / 备选线 | `16` / `10` | 所有档位分值与阈值均可按普通 / 深夜模式独立自定义 |

### 3. 完美遗物与历史记录
- 满足专用预设、达到至少 3 条有效词条且识别无不确定项时，标记为**完美遗物**。
- 商店筛选提供「**发现完美遗物时停止**」开关（默认关闭），开启后将立即保留该遗物并安全停止购买。
- 所有合格记录实时追加保存至程序同级 `data/relic_history.jsonl`。

> 更多底层规则与边界情况请阅读：[匹配与安全说明](docs/relic-matching.md) · [分组必须词条说明](docs/grouped-requirements.md) · [词条类别来源与限制](docs/affix-catalog-provenance.md)

---

<a id="faq"></a>
## ❓ 常见问题（FAQ）

<details>
<summary><b>1. 启动时提示「OCR 初始化失败」或闪退怎么办？</b></summary>

通常是因为系统缺少微软 C++ 运行库。请下载并安装 [Microsoft Visual C++ Redistributable (x64)](https://aka.ms/vs/17/release/vc_redist.x64.exe)，安装完成后重启程序即可。

</details>

<details>
<summary><b>2. 脚本运行后日志正常，但游戏内没有任何按键反应？</b></summary>

请尝试以下两步：
1. 右键 `NRrelic_Bot.exe`，选择**以管理员身份运行**（Windows 权限隔离会阻止普通权限程序向高权限游戏窗口发送模拟输入）。
2. 点击开始后及时切回游戏，确保游戏窗口始终处于**前台焦点状态**。

</details>

<details>
<summary><b>3. 提示「未识别到遗物详情界面 UI」或商店无法自动购买？</b></summary>

- 确认游戏实际渲染画面为 **16:9**（推荐 `1920×1080` 或 `1280×720` 窗口化 / 无边框窗口化）。
- 确认游戏内文本语言为**简体中文**，且没有帧率浮层、滤镜或弹窗遮挡遗物详情区域。
- 确认已提前打开对应游戏界面（小壶商人购买页 / 遗物仪式仓库页）后再按 `F10`。

</details>

<details>
<summary><b>4. 仓库清理进入异常，或清理中途因识别不确定暂停怎么办？</b></summary>

- 请先将游戏内「显示设置 → 亮度」调整为 **5**。
- 若仍出现筛选框进入异常，请前往「设置 → 开发者设置」开启 **实验：相对亮度识别** 后重试。
- `v3.1.1+` 仓库清理因不确定状态安全暂停后，可直接在游戏内确认光标位置后按 `F10` **手动继续清理**，无需从头再来。

</details>

<details>
<summary><b>5. 有没有现成的流派筛选预设配置？需要自己一条条配吗？</b></summary>

**不需要！** `v3.x` 已内置 **222 套覆盖全部 10 名角色的流派预设**，开箱即可直接勾选启用，也可随时微调词条分级或通过「设置 → 通用设置」导出 / 导入 JSON 与他人分享。

</details>

<details>
<summary><b>6. 发现某条词条 OCR 识别有误或漏识别，如何反馈排查？</b></summary>

在「设置 → 开发者设置」中开启 **OCR 调试模式**，程序会自动将完整窗口图、六行裁切图及识别纠错轨迹保存在 `debug_ocr/collections/` 目录。参考 [OCR 自动采集与校对指南](docs/ocr-data-collection.md) 提交 [OCR / 词条反馈 Issue](https://github.com/limbic07/NRrelics/issues/new/choose) 即可快速定位修复。

</details>

<details>
<summary><b>7. 我的预设、设置、备份保存在哪里？升级版本如何保留数据？</b></summary>

所有用户数据均保存在程序同级的 `data/` 目录中（包含 `settings.json`、`presets.json`、`relic_inventory.sqlite3`、`relic_history.jsonl` 及 `save_backups/`）。升级新版本时只需保留或迁移原有 `data/` 目录下的用户数据文件即可，旧版预设可直接导入兼容。

</details>

---

## 🛠️ 技术栈与项目结构

| 领域 | 核心组件 |
| :--- | :--- |
| **桌面界面** | PySide6 + PySide6-Fluent-Widgets（支持浅色 / 深色主题） |
| **文字识别（OCR）** | RapidOCR (`LineOnlyRapidOCR` 单行轻量推理 + `PP-OCRv6_rec_small.onnx`) + RapidFuzz 模糊纠错 |
| **图像处理与自动化** | OpenCV + Pillow + PyDirectInput / PyAutoGUI / pywin32 |
| **精确配装求解** | SciPy (`scipy.optimize.milp` / HiGHS 混合整数线性规划) + NumPy |
| **只读存档解析** | `cryptography`（纯内存只读解密 PC BND4 存档） |

<details>
<summary>📂 <b>展开查看完整目录结构</b></summary>

```text
NRrelics/
├── main.py                              # 程序入口与异步 OCR 初始化
├── core/                                # 核心业务与算法模块
│   ├── ocr_engine.py                    # 单行 RapidOCR 识别、断行合并与动态模糊纠错
│   ├── ocr_diagnostics.py               # OCR 诊断样本自动采集与校对导出
│   ├── relic_detector.py                # 遗物状态检测（自由/已装备/已收藏/官方）
│   ├── automation.py                    # 窗口定位、截图与键鼠自动操作
│   ├── shop_automation.py               # 商店购买、十连筛选、SL 自动读档循环
│   ├── repo_cleaner.py                  # 仓库清理、异常暂停与手动继续
│   ├── repo_navigation.py               # 仓库光标定位与翻页校验
│   ├── preset_manager.py                # 预设管理、默认 222 套流派与导入导出
│   ├── relic_matcher.py                 # 遗物匹配、分组必须词条与黑名单例外
│   ├── relic_scoring.py                 # 三档正负综合评分与阈值判定
│   ├── relic_recorder.py                # 合格遗物历史记录 (relic_history.jsonl)
│   ├── relic_inventory.py               # 本地遗物库存数据库管理
│   ├── save_inventory.py                # 从游戏存档同步真实遗物库存
│   ├── relic_validation.py              # PC BND4 存档只读解密与遗物规则检查
│   ├── save_manager.py                  # Steam 检测与安全存档备份/还原
│   ├── loadout_optimizer.py             # SciPy MILP 精确配装求解与 K 最优探索
│   ├── loadout_metrics.py               # 深度优化伤害/抗伤场景与指标计算
│   ├── optimizer_process.py             # 深度优化独立子进程与资源保护
│   ├── official_relics.py               # 118 件官方特殊遗物数据与评分
│   ├── affix_catalog.py                 # 词条同族与冲突元数据
│   ├── game_environment.py              # 16:9 画面、多屏与存档亮度环境检测
│   └── utils/                           # 路径、日志与调试配置工具
├── ui/                                  # PySide6 Fluent Design 界面层
│   ├── main_window.py                   # 主窗口、主题同步与全局快捷键
│   ├── pages/                           # 商店筛选 / 仓库清理 / 遗物与配装 / 存档 / 设置 / 关于
│   ├── dialogs/                         # 引导页、预设/条件组/官方评分编辑、深度对比窗口 (deep_results.py)
│   └── components/                      # 日志管理器、日志视图与遗物卡片组件
├── data/                                # 内置词条库、222 套预设、器皿、官方遗物与校验表
├── resources/models/                    # 本地 OCR 模型文件
├── tests/                               # 评分、OCR 换行、存档同步与 MILP 配装单元测试
├── docs/                                # 详细规则文档、调试指南与第三方数据来源
├── .github/                             # Issue / PR 模板配置
├── NRrelic_Bot.spec                     # PyInstaller 打包配置
└── requirements.txt                     # Python 依赖清单
```

</details>

---

## 📚 深入文档

| 文档 | 内容说明 |
| :--- | :--- |
| [深度优化与配装比较](docs/DEEP_OPTIMIZATION_3_1.md) | 深度优化操作指南、伤害/抗伤指标、基准差值对比、严格占优清理与进程资源保护 |
| [存档遗物校验规则](docs/save_validation_rules.md) | `.sl2` / `.co2` 只读遗物规则检查逻辑、ID 一致性模式与参考数据来源 |
| [词条匹配与安全行为](docs/relic-matching.md) | 合格条件、通用回退、黑名单例外、分隔符修复与不确定性保护 |
| [分组必须词条指南](docs/grouped-requirements.md) | 组内 OR / 组间 AND 编辑实例、同族建议与引用通用词条方法 |
| [词条类别元数据说明](docs/affix-catalog-provenance.md) | `affix_catalog.json` 数据来源、同族与冲突类别定义及边界说明 |
| [OCR 自动采集与校对](docs/ocr-data-collection.md) | 开启 OCR 调试模式、会话目录字段说明与定位识别异常的方法 |
| [更新日志 (CHANGELOG)](CHANGELOG.md) | 从 v1.0 至 v3.1.2 的完整版本迭代记录 |
| [贡献指南 (CONTRIBUTING)](CONTRIBUTING.md) | 反馈问题、补充预设、运行测试与提交 Pull Request 指南 |

---

## 🙏 致谢、协议与免责声明

### 致谢与第三方数据来源
- 感谢所有为本项目提交代码、预设与反馈的社区贡献者！
- 词条参数元数据参考自 [ip1259/Elden-Ring-Nightreign-Legal-Relic-Generator](https://github.com/ip1259/Elden-Ring-Nightreign-Legal-Relic-Generator)（GPLv3，许可文本保留于 `docs/third-party/affix-parameters/LICENSE`）与 [slavone/nighreign_relic_calculator](https://github.com/slavone/nighreign_relic_calculator)。
- 存档只读解析与校验参考表来自 [alfizari/Elden-Ring-Nightreign-Save-Editor](https://github.com/alfizari/Elden-Ring-Nightreign-Save-Editor)（MIT 许可，文本保留于 `data/relic_validation/LICENSE-MIT.txt`）及社区 PR #9。

### 开源协议
本项目基于 [**GNU General Public License v3.0 (GPL-3.0)**](LICENSE) 开源发布。

### 免责声明
> [!WARNING]
> 本软件仅供学习与个人辅助交流使用。程序仅通过屏幕 OCR 识别与键鼠模拟执行自动化操作，不修改游戏程序、内存或存档；但任何第三方自动化工具均可能涉及游戏服务条款风险，请自行评估并谨慎使用。使用本软件所产生的任何后果由使用者自行承担。
