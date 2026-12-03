# 🜁 命定开局生成器 Destiny Opening Forge v2.4.0

面向《命定之诗与黄昏之歌 v4.3》的**全能开局工作台（手机端优先设计 · 全面融合原版自定义开局界面）**：
- **自定义开局界面内嵌「✨ AI 自助生成」工作台（v2.4.0 全面融合）**：直接在自定义开局顶部栏及 Step 1~3（基础设定、自定义装备/道具/资产/技能表单、自定义伙伴表单、【自定义开局】剧情、自定义类列表）唤起 AI 生成，支持「完整开局」「单项生成」「接口与世界书」一站操作。
- **生成产物先存入自定义类 + 同品质最低档转生点消耗**：AI 生成的装备/道具/资产/技能/伙伴/开局剧情会先按原版 `custom_start` 同品质最低档（如普通物品 `5` 点、普通资产 `100` 点、第一层级伙伴 `100` 点）自动定费并存入角色卡自定义类，再由你一键选中、填入表单微调或回填整套开局。
- **支持单独单项生成 & 原版内置开局预设学习**：可单独用 API 生成主角基础设定、装备、道具、资产、技能、伙伴或开局剧情；生成时支持自动读取或挑选原版自定义开局内置的开局预设（`backgrounds.json`）、基础设定表（`baseInfo.json`）及造物范例供 AI 学习。
- **「造物」为核心首页（移除掷骰与钩子）**：外置工作台保留历史 `start_presets` 开局库、造物库拼接、MVU 状态栏主题自适应收藏与提示词模板编辑。
- **酒馆连接预设直连**：支持直接调用酒馆（SillyTavern / TauriTavern）已保存的连接预设（`ConnectionManagerRequestService`），无需重复填写 API Key / URL，同时保留酒馆主 API（`generateRaw`）与独立 OpenAI 兼容接口。
- **Lv.25 / 第七层级「登神长阶」严格 MVU Zod 规范与修复**：在「造物」内置 `登神长阶`（开启/神位/神国/要素/权能/法则）可视化编辑与 `start_presets` 无损透传，注入时自动将中英文混杂或嵌套字段规整为严格格式，并提供「🛠 修复当前聊天登神长阶」一键修复功能。
- **MVU 状态栏收藏按钮主题自适应**：状态栏浮窗按钮及收藏弹窗实时跟随当前状态栏主题配色设置（支持明暗模式与自定义强调色）。
- **接入命定「自定义开局 1.2.5」 & 分世界书前缀勾选**：直接读写角色卡 `start_presets`、6 类造物库实时挂载，并支持严格绑定角色卡的分世界书前缀分类勾选与方案快照。

---

## 一、安装（推荐 GitHub 链接安装）

### 方式 A：通过 GitHub 仓库链接安装（推荐，支持一键更新）

1. 打开酒馆（SillyTavern / TauriTavern）→ **扩展（Extensions）** → **安装扩展（Install extension）**。
2. 粘贴本仓库的 GitHub 链接并确认安装。
3. 刷新页面 → 点魔法棒（扩展菜单）→ **命定开局**（或在「自定义开局」页面顶部直接点 **开局生成器**）。

> **重要提醒**：v2.1.0 已完整内置自定义开局增强与 MVU 状态栏收藏；安装本扩展后，建议在**酒馆助手 → 脚本库**中关闭旧版独立「命定造物」副本，避免重复加载。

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

- `DestinyOpening.rollCharacterProfile` / `rollReincarnationPoints` / `calcCustomStartCost` / `resolveTalentSpec`：严格对齐原版自定义开局与 DLC 公式 Roll 属性、设定与转生点
- `DestinyOpening.presets`：`list / get / save / rename / duplicate / remove / fromBundle / toBundle / capture / applyToUI / exportJson / importJson`
- `DestinyOpening.zaowu`：在原有模板 API 基础上新增 `library.{list, add, remove, update, merge, match, pick}`、`mvu.{statData, list, collect, collectCategory, isCollected}` 与 `runtime.{start, stop, status, activeEnhancer}`
- `DestinyOpening.lore`：`list / info / text / toggleEntry / setGroupSelection / recommend / parsePrefix / binding.{get, bind, unbind, listChars} / profiles.{list, save, load, remove} / rounds.{list, record, load, remove, clear}`
- `DestinyOpening.prompts`：`list / get / render / setOverride / reset`
- `DestinyOpening.ai`：`generateFullOpening / forgeItem / generatePartner`

---

## 四、构建与测试

```bash
python build.py
node --check index.js
node tests/engine.test.mjs
```
