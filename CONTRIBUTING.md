# 贡献指南 / Contributing to NRrelics

感谢你对 **NRrelics（NRrelic Bot）** 的关注与支持！无论你是想反馈 Bug、提供 OCR 识别样本、优化内置流派预设，还是完善文档与代码，我们都非常欢迎。

---

## 核心原则

在提交任何改动前，请务必遵守项目底线：

1. **绝不修改游戏数据或内存**：本工具仅通过图像识别、OCR 与键鼠模拟辅助操作，游戏存档解析必须保持**严格只读**，不接受任何涉及内存注入、存档篡改或作弊性质的 PR。
2. **保护用户遗物安全**：涉及自动售出、取消收藏或仓库导航的改动，必须保留「识别不确定时保守停止 / 禁止破坏性操作」的保护原则。
3. **不要提交个人隐私与运行产物**：请勿提交个人游戏存档、个人预设（`data/presets.json`）、`data/settings.json`、`data/relic_inventory.sqlite3`、日志文件或含玩家 ID 的 OCR 调试截图。

---

## 贡献方式

### 1. 反馈 Bug 或提出功能建议
- 请使用仓库提供的 [Issue 模板](https://github.com/limbic07/NRrelics/issues/new/choose) 提交反馈。
- 若涉及 OCR 词条识别错误或仓库导航异常，建议在「设置 → 开发者设置」开启 **OCR 调试模式**，参考 [OCR 自动采集与校对指南](docs/ocr-data-collection.md) 附上截图与识别样本（注意遮盖个人敏感信息）。

### 2. 改进内置流派预设与词条数据
- 内置流派预设位于 `data/default_presets.json`，词条库位于 `data/normal.txt`、`data/deepnight_pos.txt`、`data/deepnight_neg.txt` 等文件。
- 如果游戏更新导致词条文本微调、新增词条，或某角色流派的词条分级有更好建议，欢迎提交 Issue 或 PR，并附上游戏内截图作为依据。

### 3. 提交代码改动（Pull Request）

#### 本地开发环境准备
1. Fork 本仓库并克隆到本地：
   ```bash
   git clone https://github.com/<your-username>/NRrelics.git
   cd NRrelics
   ```
2. 建议使用 Python 3.10+ 虚拟环境并安装依赖：
   ```bash
   python -m venv .venv
   .venv\Scripts\activate
   pip install -r requirements.txt
   ```
3. 启动程序：
   ```bash
   python main.py
   ```

#### 运行测试
提交前请运行 `tests/` 下的自动化测试，确保既有逻辑未被破坏：
```bash
pip install pytest
pytest
```

#### 提交规范
- 从目标开发分支切出语义清晰的功能分支（如 `fix/ocr-wrapping`、`feat/new-preset`、`docs/update-faq`）。
- 保持单次 PR 聚焦一个明确主题，避免将无关格式化修改混入功能改动中。
- 如修改了界面交互、匹配规则或数据格式，请同步更新 `README.md` 或 `docs/` 下对应文档。
- 提交 PR 时请如实填写 PR 模板中的变更说明与验证范围。

---

## 开源协议

本仓库采用 **GNU General Public License v3.0 (GPL-3.0)** 协议发布。提交贡献即表示你同意你的贡献以同一协议向社区开放。如引入第三方数据或代码，请务必保留原作者声明及兼容的许可文本（参考 `data/relic_validation/LICENSE-MIT.txt` 与 `docs/third-party/affix-parameters/LICENSE`）。
