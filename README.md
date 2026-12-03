# 🜁 命定开局生成器 Destiny Opening Forge v2.0.0

面向《命定之诗与黄昏之歌 v4.3》的**全能开局工作台（手机端优先设计）**：
- **接入命定「自定义开局」**：直接读写角色卡 `start_presets`，统一管理之前的历史开局与新开局，并与自定义开局界面实时抓拍 / 一键回填。
- **完整移植「命定造物 0.2.1」**：内置 6 类自定义库视图、+ 修改回填、原费用保留、模板导入/冲突/重新加载/解除弹窗，与生成器无缝一体。
- **分世界书 × 条目前缀自动分类勾选**：实时读取酒馆全部世界书（DLC 排前），按 `[世界设定]` / `[种族]` / `[势力]` 等前缀自动折叠分组；支持**保存每轮世界书自定义选择方案**与历史轮次快照。
- **内置 4 套场景提示词 + 双模型通道**：支持酒馆主 API（`generateRaw`，免填 Key）或 OpenAI 兼容接口，用于润色开场白、AI 一键生成完整自定义开局、AI 单件造物。

---

## 一、安装（推荐 GitHub 链接安装）

### 方式 A：通过 GitHub 仓库链接安装（推荐，支持一键更新）

1. 打开酒馆（SillyTavern / TauriTavern）→ **扩展（Extensions）** → **安装扩展（Install extension）**。
2. 粘贴本仓库的 GitHub 链接并确认安装。
3. 刷新页面 → 点魔法棒（扩展菜单）→ **命定开局**（或在「自定义开局」页面顶部直接点 **开局生成器**）。

> **重要提醒**：v2.0.0 已完整移植「命定造物 0.2.1」全部功能并会在启动时自动接管旧挂载；安装本扩展后，请在**酒馆助手 → 脚本库**中关闭旧版独立「命定造物」脚本，避免重复加载。

### 方式 B：手动脚本 / 本地试玩
- 酒馆助手脚本：导入同目录 `命定开局生成器.json` 并启用。
- 本地演示：`demo.html`（无酒馆环境可跑浏览器断言与预览界面）。

---

## 二、手机端使用说明

1. **底部抽屉 & 触控热区**：手机端（`≤ 640px`）自动切为底部全宽抽屉，所有按钮/选项行 `42px+` 起，输入框字体 `15px` 防自动缩放；危险删除均采用**二次点击确认**，避免手机端弹窗打断。
2. **管理历史开局与新开局（「开局库」页）**：
   - 上区直接展示角色卡 `start_presets` 里的全部历史预设与新开局，支持搜索、**载入生成器**、**一键回填当前自定义开局界面**、**📸 抓拍当前自定义开局界面**、重命名、复制、导入/导出。
   - 下区为浏览器本机档案（`localStorage`），跨角色卡可用，支持一键转存进 `start_presets`。
3. **命定造物 0.2.1（「造物」页 → 命定造物库 / 自定义开局页面内）**：
   - 在自定义开局界面内可直接使用「自定义装备/道具/资产/技能/伙伴/开局剧情」、卡片「+ 修改」、表单「添加到自定义类」以及「开局模板插件」；
   - 在扩展面板「造物」页可直接按 6 类管理条目、调用 AI 单件造物，或重新加载/导出/解除开局模板。
4. **分世界书与每轮选择保存（「接口」页）**：
   - 按 **世界书（DLC 优先排序）→ 条目前缀 `[...]` 自动分组** 展示，支持单组全选/清空、跨书叠加勾选；
   - 可点 **✨ 建角推荐(DLC优先)** 自动勾选核心建角条目并跳过局内无关规则；
   - 每次勾选后可点 **💾 存为方案** 或 **📌 记录本轮**（AI 调用时也会自动记录当轮快照），随时从下拉框切回任意一轮的世界书选择。

---

## 三、主要 API（`window.DestinyOpening`）

- `DestinyOpening.presets`：`list / get / save / rename / duplicate / remove / fromBundle / toBundle / capture / applyToUI / exportJson / importJson`
- `DestinyOpening.zaowu`：在原有模板 API 基础上新增 `library.{list, add, remove, update, merge, match, pick}` 与 `runtime.{start, stop, status, activeEnhancer}`
- `DestinyOpening.lore`：`list / info / text / toggleEntry / setGroupSelection / recommend / parsePrefix / profiles.{list, save, load, remove} / rounds.{list, record, load, remove, clear}`
- `DestinyOpening.prompts`：`list / get / render / setOverride / reset`
- `DestinyOpening.ai`：`polishOpening / generateFullOpening / forgeItem / generatePartner`

---

## 四、构建与测试

```bash
python build.py
node --check index.js
node tests/engine.test.mjs
```
