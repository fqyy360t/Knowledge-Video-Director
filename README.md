# Knowledge Video Director
**一个给 Codex 用的 Agent Skill：在动手做视频之前，把知识主题约束成一份可执行、可验收的导演 Brief。**

[![Knowledge Video Director 全景图：输入主题与素材 → SKILL.md 四段导演框架 → 可粘贴的 Production Brief，底部标出能力边界](overview.png)](SKILL.md)

**建议先看这张图**：输入 → 导演框架 → 输出，一层看完它管什么、不管什么。

[技能正文](SKILL.md) · [怎么装](#怎么装) · [案例模式](references/case-patterns.md) · [Brief 模板](templates/production-brief.md) · [示例](examples/) · [能力边界](#边界) · [看样片](#样片)

---
## 从哪里开始阅读
| 你的目的 | 建议路线 |
|---|---|
| 3 分钟判断它值不值得用 | [全景图](overview.png) → [三个核心设计](#三个核心设计) → [能力边界](#边界) |
| 装进 Codex 直接用 | [怎么装](#怎么装) → [常见问题](#常见问题) → [Brief 模板](templates/production-brief.md) |
| 审这套导演方法站不站得住 | [叙事脊柱](#一条视频的叙事脊柱) → [SKILL.md](SKILL.md) → [案例模式](references/case-patterns.md) |
| 改流程 / 加自己的案例 | [仓库结构](#仓库结构) → [references/](references/case-patterns.md) → [templates/](templates/production-brief.md) |

---
## 样片
[![点击播放在线样片《Paper Bridge》：一本厚书压在一张折成瓦楞的纸上](demo/paperbridge-poster.jpg)](https://github.com/fqyy360t/Knowledge-Video-Director/raw/main/demo/paperbridge-film.mp4)

**《Paper Bridge》· 一张折过的纸，如何托起一本厚书**（109 秒 / 1080p / 中文字幕）—— 从厚书下的折纸出发，剖开瓦楞结构、取截面微元、找到中性轴，再回到那张纸。点击封面播放，或[下载 MP4](demo/paperbridge-film.mp4)。

## 这是什么问题
让视频 Agent 做“知识讲解”，最常见的翻车不是画质，而是没有导演：一屏屏 PPT 式罗列、镜头与讲解各说各话、把推测讲成事实。这个技能不产出视频，它在开工前把创作收敛成一份可执行的 Brief。

| 常见做法 | 本技能的处理 |
|---|---|
| 直接说“帮我做一条 XX 视频” | 先判定知识故事类型，再选定一个主导格式 |
| 一上来就压逐镜分镜和时间轴 | 只约束“观众要懂什么 + 必须展示什么证据”，机位交给视频 Agent |
| 用“100x 震撼”当授权，最后堆满特效 | 把高自主授权翻译成概念原创、证据链、连续性等工艺要求 |
| 事实、假设、艺术重建混在一起 | 四类分开标注；没有依据就标“示意 / schematic” |

## 功能是什么
**方法层（[SKILL.md](SKILL.md)，12 节）**

- **八类知识故事格式**：机制/工程、建筑/基础设施、科学/数学、历史/文化重建、游戏/数字系统、工艺/制造、自然现象、软硬一体产品片。
- **叙事原则**：3 秒钩子必须具体、可视化且诚实；用一条因果链而非事实清单；结尾先收束再留一个主题相关的余问。
- **视觉与声音语法**：爆炸图保持装配轴线与相对位置、剖切只去掉必要表面、分层揭示按外部→结构→子系统排序、流线仅用于真实过程；机械声、按键声、提示音须对应真实动作。
- **交付前质量门**：知识、视觉、导演、交付四类检查，不过线就不交付。

**物料层（[references/](references/case-patterns.md) · [templates/](templates/production-brief.md) · [examples/](examples/)）**

- **14 类案例模式**：历史复原、敦煌乐器、都江堰/斗拱、EV 拆解、径向航发、3D 打印、汽车制造、超高层建筑、过山车、高端 AI 硬件产品片等，每条附“注意”提醒回原始来源核实。
- **高端产品片语法 + 三件套模板 + 四份示例**：从触感开场到回归英雄的七段语法；填完模板即可直接贴给视频 Agent。

## 三个核心设计
### 1. 委派镜头，约束结果
只写清观众必须理解什么、需要什么视觉证据、叙事如何推进、验收标准是什么；分镜、时间码、运镜交给视频 Agent。除非用户明确要求分镜表，否则不强行输出。[SKILL.md §3](SKILL.md)

**没做什么**：不替视频 Agent 排逐镜分镜表和时间轴，也不把“给足创作自由”写成一句空泛的“随便发挥”。

### 2. 事实四分，不做事实背书
所有陈述分进四类：**已验证事实**（有可靠来源）、**模型假设**（明确说明的简化）、**示意重建**（解释用，不等于原物如此）、**未知/有争议**（省略或标注不确定性）。数据不确定就省略数字或标“示意”。[SKILL.md §7](SKILL.md)

**没做什么**：本仓库不内置任何学科事实数据库，也不联网做研究；`references/` 里的案例是创作模式，不是可直接引用的事实档案。

### 3. 把“100x”翻译成手艺
遇到“用全力 / 做震撼 / 100 倍好”这类高自主授权，先拆分交付物（做产品还是做片子）、确认真实能力、内部比较几个创意方向再选一个，然后把野心落到概念原创性、镜头意图、材质光感、UI 可读性、连续性、声音与完成度上。[SKILL.md §3](SKILL.md)

**没做什么**：不把“100x”当字面指标，不因授权而堆特效、加霓虹或加快剪辑，更不编造产品能力、兼容性或内部结构。

### 一条视频的叙事脊柱
![知识视频六段叙事脊柱：熟悉的对象 → 隐藏的机制 → 最小必要原理 → 原理产生结果 → 检验与约束 → 回答与余问](narrative-spine.png)

## 怎么装
```bash
# 1. 克隆到 Codex 个人技能目录（Windows：C:\Users\<用户名>\.agents\skills\Knowledge-Video-Director）
git clone https://github.com/fqyy360t/Knowledge-Video-Director.git "$HOME/.agents/skills/Knowledge-Video-Director"
# 2. 确认入口在根目录
ls "$HOME/.agents/skills/Knowledge-Video-Director/SKILL.md"
# 3. 重启或刷新 Codex，然后让它调用 knowledge-video-director
```

| 入口 | 用途 |
|---|---|
| [SKILL.md](SKILL.md) | 完整导演框架（日常由 Codex 自动读取） |
| [templates/production-brief.md](templates/production-brief.md) | 空白 Brief 模板，填完即可贴给视频 Agent |
| [examples/](examples/) | 四份写好的示例，照着填最快 |
| [references/premium-product-film-language.md](references/premium-product-film-language.md) | 硬件 / 软件产品片专用视觉与声音语法 |

## 验证结果
这是纯 Markdown 技能，没有可执行代码与自动评测，因此**不提供任何效果分数或“提升百分比”**。下表只记录文件层面的现状（六分类状态词）：

| 项 | 状态 | 证据 |
|---|---|---|
| 框架 12 节、案例 14 条、模板 3 份、示例 4 份 | `代码已有` | [SKILL.md](SKILL.md) · [references/](references/case-patterns.md) · [templates/](templates/production-brief.md) · [examples/](examples/) |
| 两张 README 配图 | `局部实测` | 本地 Chrome 渲染并逐张肉眼检查，无裁切、无重叠 |
| 样片《Paper Bridge》与封面 | `局部实测` | 本地转码 1080p、抽帧核对主题，109 秒完整可播放 |
| Codex 内实机调用、产出真实视频 | `未见实现` | 依赖外部视频 Agent，本仓库不包含生成能力 |

## 边界
- **不做的**：不生成、不剪辑、不渲染视频；不检索或下载素材；不自动安装自身。
- **不背书的**：不替任何主题的事实背书。`references/` 的模式与示例里的产品/历史描述都要回原始来源核实。
- **会崩的**：主题没有任何一手材料时，只能产出通用叙事骨架；素材缺失却要求“实景呈现”时，Brief 只能降级为标注“示意”。
- **未实测的**：安装路径按 Codex 约定写作；其他宿主（如其他 Agent 框架的 skill 目录）需自行映射，本仓库未逐一验证。
- **授权误区**：“用全力 / 100x”只放大创作要求，不扩大事实边界与能力声明。

## 仓库结构
```
Knowledge-Video-Director/
├── README.md                 项目门面
├── overview.svg / overview.png、narrative-spine.svg / narrative-spine.png  配图源文件与 PNG
├── SKILL.md                  导演框架正文：12 节，从题型判定到返修协议
├── references/  case-patterns.md（14 类案例模式）· premium-product-film-language.md（产品片语法）
├── templates/   production-brief.md · asset-manifest.md · revision-note.md
├── demo/        paperbridge-film.mp4（13 MB 样片）· paperbridge-poster.jpg（封面）
└── examples/    四份示例 Brief（EV、Minecraft、历史绘画、产品片）
```

## 常见问题
| 现象 | 检查顺序 |
|---|---|
| 装完在 Codex 里看不到这个 skill | 确认目录是 `~/.agents/skills/Knowledge-Video-Director/` 且根目录有 `SKILL.md` → 重启或刷新 Codex |
| 调用后没有逐镜分镜表 | 正常：默认委派镜头；明确说“给我 shot list / storyboard”才会输出 |
| Brief 里出现资料里没有的数字 | 对照 §7：不确定就省略或标“示意 / schematic”，并回原始来源核实 |

---
**继续扩展**：新的创作模式写进 [references/case-patterns.md](references/case-patterns.md)（保留“模式而非事实档案”的声明），新模板放 `templates/`，新示例放 `examples/`。本仓库已公开，未附 License，转载或商用前请先确认授权。
