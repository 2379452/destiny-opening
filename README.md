# 🜁 命定开局生成器 Destiny Opening Forge v2.6.0

面向《命定之诗与黄昏之歌 v4.3》的**全能开局工作台（手机端优先设计 · 全面融合原版自定义开局界面）**：
- **世界书自动挑选（v2.6.0）**：生成完整开局 / 主角设定 / 造物时，按任务与当前掷骰自动挑选绑定角色卡里**已启用**的世界书条目（本地规则匹配，**不额外调用模型**）；未启用条目直接排除。手动勾选只作为补充，自动命中可在「世界书」页逐条排除纠错。
- **世界书预算调高（v2.6.0）**：默认字数预算 `24000 → 60000`，可在世界书页自行调整（0 = 不截断）；自动挑选按预算从上往下装，溢出会明确提示截断条数。
- **五维原版加点（v2.6.0）**：造物页五维改为原版自定义开局的「基础点 + 升级点」方式——基础点总和 = 天赋点数（每项 0-6）、升级点总和 = 等级 - 1，实时显示剩余点数、层级加成与最终值，并同步重算 HP / MP / SP；支持「剩余点自动分配」。
- **已选造物折叠（v2.6.0）**：已选装备 / 技能 / 道具改为可折叠条目：点名称展开对应内容，效果按条数逐行显示与编辑（每行「效果名: 说明」），不再挤在一行里。
- **登神长阶独立收藏栏（v2.6.0）**：造物界面的登神长阶栏常驻展开，内置「登神长阶收藏库」，可整套收藏 / 载入 / 拼入要素、权能、法则、神国、神位。
- **一键生成范围（v2.6.0）**：AI 一键开局可逐项勾选装备 / 技能 / 道具 / 资产 / 伙伴 / 剧情 / 登神长阶；未勾选的类别不生成、不入库，`background` 输出 `null`，`character` 不输出登神长阶。
- **同名与手动编辑安全（v2.6.0）**：同名造物自动生成「· 2」「· 3」唯一键，不再互相覆盖；手动改名 / 改效果会保留品质、费用、标签等原字段，效果按行解析为对象。
- **费用表（v2.6.0）**：装备 / 道具 / 技能 / 资产 / 伙伴统一按最低档计费：普通（第一层级）5、优良（第二层级）20、稀有（第三层级）35、史诗（第四层级）80、传说（第五层级）150、神话（第六层级）300、唯一（第七层级）666。拼入开局与导出到造物库时都会落回最低档，不会把库里的旧费用带进新开局。
- **AI 参考当前已选内容（v2.6.0）**：一键开局可勾选「把当前已选的装备 / 技能 / 道具 / 资产 / 伙伴 / 剧情 / 登神长阶作为参考」；勾选后会作为「当前开局设定上下文」发给模型，仅用于保持风格与避免冲突，不原样复制，且范围外类别不参与。
- **新增 ⚙ 设置（v2.5.0）**：顶部设置图标集中管理「模型接口 / 内置提示词 / 数据出口 / 界面配色」；原「接口」页只保留世界书勾选，并正式更名为「**世界书**」页。
- **界面配色可调（v2.5.0）**：设置里可切换「跟随酒馆 / 深色 / 浅色」、自选强调色（附 6 套预设色）、自定义面板底色与文字色；只作用于本扩展面板、实时预览、存本机，不影响酒馆整体主题。
- **一键合规第七层级（v2.5.0）**：在「开局拼接」点 **✦ 一键第七层级**，自动把等级设为 Lv.25、五维按世界书硬顶 **20** 收口（天赋点守恒 + 24 点升级点均摊），补足转生点预算，并按「新晋神明 / 巩固神格 / 开辟神国」三阶段填好严格 MVU Zod 的 `登神长阶`（神位 / 法则 / 神国）。
- **第七层级生成与注入补全（v2.5.0）**：新增 **⚡ 只注入登神长阶**（保留世界 / 任务 / 新闻 / 关系，只改 `stat_data.主角.登神长阶`）、**🕒 踏上旅程后自动补写**（原版 `ia()` 会把登神长阶写空，本功能在 Lv.25 建角后自动合并，只认新追加消息或状态栏变化，避免误伤旧楼层）与 **💾 存为原版第七层级预设**；原版顶部「👑 七阶」按钮已在 v2.6.0 移除，统一改用面板「⚡ 只注入登神长阶」；新增 `DestinyOpening.seventhTier` API（`forge / buildAscension / audit / injectAscension / createPreset / savePreset`）。
- **自定义开局界面内嵌「✨ AI 自助生成」工作台（v2.4.0 全面融合）**：直接在自定义开局顶部栏及 Step 1~3（基础设定、自定义装备/道具/资产/技能表单、自定义伙伴表单、【自定义开局】剧情、自定义类列表）唤起 AI 生成，支持「完整开局」「单项生成」「接口与世界书」一站操作。
- **生成产物先存入自定义类 + 同品质最低档转生点消耗**：AI 生成的装备/道具/资产/技能/伙伴/开局剧情会先按原版 `custom_start` 同品质最低档（如普通物品 `5` 点、普通资产 `100` 点、第一层级伙伴 `100` 点）自动定费并存入角色卡自定义类，再由你一键选中、填入表单微调或回填整套开局。
- **支持单独单项生成 & 原版内置开局预设学习**：可单独用 API 生成主角基础设定、装备、道具、资产、技能、伙伴或开局剧情；生成时支持自动读取或挑选原版自定义开局内置的开局预设（`backgrounds.json`）、基础设定表（`baseInfo.json`）及造物范例供 AI 学习。
- **「造物」为核心首页（移除掷骰与钩子）**：外置工作台保留历史 `start_presets` 开局库、造物库拼接、MVU 状态栏主题自适应收藏与提示词模板编辑。
- **酒馆连接预设直连**：支持直接调用酒馆（SillyTavern / TauriTavern）已保存的连接预设（`ConnectionManagerRequestService`），无需重复填写 API Key / URL，同时保留酒馆主 API（`generateRaw`）与独立 OpenAI 兼容接口。
- **Lv.25 / 第七层级「登神长阶」严格 MVU Zod 规范与修复**：在「造物」内置 `登神长阶`（开启/神位/神国/要素/权能/法则）可视化编辑与 `start_presets` 无损透传，注入时自动将中英文混杂或嵌套字段规整为严格格式，并提供「🛠 修复当前聊天登神长阶」一键修复功能。
- **MVU 状态栏收藏按钮主题自适应**：状态栏浮窗按钮及收藏弹窗实时跟随当前状态栏主题配色设置（支持明暗模式与自定义强调色）。
- **接入命定「自定义开局 1.2.5」 & 分世界书前缀勾选**：直接读写角色卡 `start_presets`、6 类造物库 + 登神长阶独立收藏实时挂载，并支持严格绑定角色卡的分世界书前缀分类勾选与方案快照。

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
   - 在扩展面板「造物」页可直接按 6 类管理条目、调用 AI 单件造物，或重新加载/导出/解除开局模板；
   - 开局拼接页的「已选」区按上方的分类按钮过滤：点装备只显示已选装备，点技能只显示已选技能，其余类别（含登神长阶）隐藏；
   - 开局拼接页的「登神长阶」单独一栏：展开即可编辑要素 / 权能 / 法则 / 神国 / 神位，并在同一栏的收藏库中整套收藏、载入或拼入开局。
4. **世界书自动挑选与手动补充（「世界书」页）**：
   - 默认开启 **🤖 自动挑选**：生成时按任务与当前掷骰/构想匹配条目；只读取绑定卡里**已启用**的条目，未启用条目在读库阶段即被排除；
   - 点 **🔍 预演本次挑选** 查看命中条目与理由（必备 / 主题 / 势力 / 种族 / DLC…），逐条「排除」即纠错，可随时恢复；
   - 手动勾选与 **✨ 建角推荐(DLC优先)** 作为补充叠加；每次生成会自动记录当轮快照（含自动命中），可 **💾 存为方案** 随时切回；
   - 字数预算默认 **60000**（0 = 不截断），超出预算的命中条目会提示截断条数。
5. **右上角 ⚙ 设置（接口 / 提示词 / 数据出口 / 界面配色）**：
   - **接口**：酒馆连接预设直连、酒馆主 API、或独立 OpenAI 兼容接口（Base URL / Key / Model / 温度 / tokens），支持保存与测试连接；
   - **提示词**：编辑 5 套内置场景提示词的 System / User 模板，可一键恢复默认；
   - **数据出口**：复制 stat_data YAML、复制世界书条目、下载 JSON、写入当前聊天变量、修复登神长阶；
   - **界面配色**：跟随酒馆 / 深色 / 浅色、强调色与色板、面板底色、文字颜色，改动即时预览并可恢复默认。
6. **第七层级（Lv.25）**：
   - **面板内**：造物 → 开局拼接 → **✦ 一键第七层级**（或登神长阶卡片里的三阶段按钮）→ 「⚡ 回填自定义开局」；
   - **原版界面内**：原版顶部「👑 七阶」按钮已移除。到 Lv.25 建角后，回生成器面板点「⚡ 只注入登神长阶」，只写 `stat_data.主角.登神长阶`，保留世界 / 任务 / 新闻 / 关系。
   - 回填/建角之后在原版点「踏上旅程」时，本扩展也可以自动把登神长阶合并进 `stat_data.主角`，不会再被原版写空；也可随时用「⚡ 只注入登神长阶」手动补写。

---

## 三、主要 API（`window.DestinyOpening`）

- `DestinyOpening.rollCharacterProfile` / `rollReincarnationPoints` / `calcCustomStartCost` / `resolveTalentSpec`：严格对齐原版自定义开局与 DLC 公式 Roll 属性、设定与转生点
- `DestinyOpening.presets`：`list / get / save / rename / duplicate / remove / fromBundle / toBundle / capture / applyToUI / exportJson / importJson`
- `DestinyOpening.seventhTier`：`forge(bundle, opts) / buildAscension(stage, opts) / audit(bundle) / injectAscension(asc, opts) / createPreset(opts) / savePreset(opts)`；`stage` 取 `new / consolidated / kingdom`
- `DestinyOpening.ascension.injectOnly(asc, opts)`：只写 `stat_data.主角.登神长阶`，不动世界 / 任务 / 新闻 / 关系
- `DestinyOpening.zaowu`：在原有模板 API 基础上新增 `library.{list, add, remove, update, merge, match, pick}`、`ascension.{list, add, update, remove, splice, removeFromBundle, has, normalize, validate}`、`mvu.{statData, list, collect, collectCategory, isCollected}` 与 `runtime.{start, stop, status, activeEnhancer}`
- `DestinyOpening.lore`：`list / info / text / selected / setSelection / toggleEntry / setGroupSelection / setManual / setBudget / setAuto / route / preview / effective / exclude / restore / clearExcluded / excluded / recommend / parsePrefix / binding.{get, bind, unbind, listChars} / profiles.{list, save, load, remove} / rounds.{list, record, load, remove, clear}`；`route({ task, idea, bundle, raceName, faction, level, dlc })` 只算不写入，`preview(task, opts)` 返回最终原文与摘要
- `DestinyOpening.prompts`：`list / get / render / setOverride / reset`
- `DestinyOpening.ai`：`generateFullOpening / forgeItem / generatePartner`
- `DestinyOpening.openSettings(sub)`：直接打开设置页（`api` / `prompts` / `export` / `appearance`）
- `DestinyOpening.theme`：`get / set / reset / apply`，读写面板配色（如 `theme.set({ mode: 'light', accent: '#8f6bd8' })`）

---

## 四、构建与测试

```bash
python build.py
node --check index.js
node tests/engine.test.mjs
```
