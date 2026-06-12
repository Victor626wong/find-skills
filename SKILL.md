---
name: find-skills
description: 智能工具搜索器 — 搜索 skill + MCP Server + 一切能解决问题的工具。本地+联网多级搜索+评分排序。当用户需要找工具、搜索技能、发现新能力、问"有没有XX"时使用。
category: discovery
---

# find-skills — 智能工具搜索器

定位：帮用户找到最合适的工具来解决问题。不只搜 skill，也搜 MCP Server、插件、一切能扩展 Claude Code 能力的东西。先查本地，再搜全网（Context7 → GitHub → SkillsMP → Tavily），最终按匹配度评分输出 Top 5。

## 搜索工具全景

搜索时可用的工具，按优先级排列：

| # | 工具 | 定位 | 搜索方式 | 覆盖 |
|---|------|------|---------|------|
| 1 | **本地文件** | 已安装的 skill | Glob + Grep SKILL.md | 项目级 + 用户级 |
| 2 | **Context7** | 开源库文档 | MCP 或 WebSearch `site:context7.com` | 主流开源库 |
| 3 | **GitHub** | 代码仓库 | MCP 或 WebSearch `site:github.com` | 全球开源 |
| 4 | **SkillsMP** | Agent Skill 市场 | WebSearch `site:skillsmp.com` 或直接 URL | 170万+ skill |
| 5 | **Tavily** | LLM 优化全网搜索 | WebSearch 或 `tvly search` CLI | 全网 |
| 6 | **Agent Reach** | 17平台路由器 | 按需调用（社交媒体/视频/招聘等） | 小红书/B站/Reddit/YouTube 等 |

> **tvly = Tavily**：`tvly` 是 Tavily 的 CLI 工具名（就像 `gh` 是 GitHub CLI），同一个服务，两种调用方式。

## 触发条件

用户说以下任意时激活：
- "有没有XX的skill"
- "有没有XX的MCP"
- "有没有XX工具/插件"
- "帮我找XX"
- "搜一下XX"
- "怎么实现XX功能"（当问题涉及扩展 Claude Code 能力时）
- 任何需要发现/查找工具的场景

## 核心原则

1. **全阶段搜索**：所有可用来源都搜，不提前退出
2. **项目级优先**：同名工具，项目级覆盖用户级
3. **Skill + MCP 都搜**：不只搜 skill，MCP Server 也是有效结果
4. **客观评分**：按统一标准打分，不主观过滤
5. **Top 5 输出**：只展示评分最高的5个
6. **降级容错**：某个来源不可用就跳过，不报错

---

## 搜索流程

### 阶段0：关键词生成 + 类型判断

从用户的任务描述中提取多维度关键词。同时判断用户要找的是什么类型：

| 用户说 | 搜索类型 |
|------|---------|
| "skill" / "技能" | 仅搜 skill |
| "MCP" / "MCP Server" | 仅搜 MCP Server |
| "工具" / "插件" / "有没有XX" / 未指定 | **两者都搜** |

关键词生成规则：
- 提取核心名词和动作
- 生成 3-5 个中英文变体
- 分别拼接 `skill` 和 `MCP server` 后缀
- 中文输入需翻译成英文查询，反之亦然

**示例**：
```
输入："有没有浏览器自动化的工具"
  → 类型：两者都搜
  → skill 查询：["browser automation skill", "playwright puppeteer claude skill", "浏览器自动化 技能"]
  → MCP 查询：["browser automation MCP server", "playwright MCP", "puppeteer MCP server"]
```

**在继续搜索之前，先读取当前项目的 CLAUDE.md（如果存在），了解项目技术栈、语言、框架，用于后续的"项目适配度"评分。**

---

### 阶段1：本地搜索

按以下顺序搜索：

```
① 项目级：.claude/skills/ 下所有 SKILL.md 的 name + description
② 用户级：~/.claude/skills/ 下所有 SKILL.md 的 name + description
```

**去重规则**：如果项目级和用户级有同名 skill，只保留项目级（项目级更具体，优先级更高）。

**匹配规则**：名称或描述中包含阶段0生成的任一关键词，即视为命中。

搜索方法：用 Glob 列出所有 SKILL.md 文件，然后用 Grep 读取每个文件的 frontmatter，提取 name 和 description，与关键词匹配。

注意：本地只搜 skill，MCP Server 不在本地安装（由 Claude Code 框架管理）。

---

### 阶段2：Context7 搜索

用 WebSearch 代理搜索开源库文档：

```
site:context7.com [关键词] library
site:context7.com [关键词] SDK
```

提取结果中的库名、描述、链接。

**如果搜索无结果 → 静默跳过，进入阶段3。**

---

### 阶段3：GitHub 搜索

用 WebSearch 代理搜索 GitHub（`site:github.com`）。

**搜索策略**（同时搜 skill 和 MCP）：

skill 搜索：
```
site:github.com claude skill [关键词] SKILL.md
site:github.com claude-code-skills [关键词]
```

MCP 搜索：
```
site:github.com MCP server [关键词] modelcontextprotocol
site:github.com "mcp" "[关键词]" server
```

提取结果中的仓库名、描述、星标数、更新时间。标注每个结果是 skill 还是 MCP Server。

---

### 阶段4：SkillsMP 搜索（新增）

SkillsMP 是 Agent Skill 市场，收录 170万+ 个 SKILL.md 格式的 skill，兼容 Claude Code / Codex CLI / ChatGPT。

**搜索策略**：

```
site:skillsmp.com [关键词] skill
site:skillsmp.com [关键词] claude
```

也可以直接构造搜索 URL：
```
https://skillsmp.com/search?q=[关键词]
```

提取结果中的 skill 名称、描述、作者、分类。

**评分优势**：SkillsMP 是专门的 skill 市场，结果比 GitHub 更聚焦（不会搜到无关代码仓库），可信度评分 +1 vs 普通 Tavily 结果。

---

### 阶段5：Tavily 全网兜底

用 Tavily（WebSearch 或 `tvly search` CLI）搜索全网，作为最后的补充来源：

```
"claude code skill for [任务]"
"claude code MCP server [任务]"
"best claude [任务] tool plugin"
```

提取搜索结果中的名称、描述、URL，标注类型。

**如果 Tavily 也不可用 → 只返回前面阶段的结果。**

---

## 评分体系（10分制）

| 维度 | 满分 | 评分标准 |
|------|------|---------|
| **关键词匹配度** | 4 | 0=不相关, 1=弱相关, 2=部分匹配, 3=强匹配, 4=精确命中 |
| **项目适配度** | 4 | 0=不适用, 1=勉强可用, 2=部分适配, 3=良好适配, 4=完美适配 |
| **来源可信度** | 2 | 0=Tavily随机结果, 1=GitHub/SkillsMP, 2=本地/Context7官方库 |

### 评分细则

**关键词匹配度（0-4）**：
- 名称精确包含任务关键词 → +2
- 描述中频繁出现关键词 → +1
- 功能覆盖用户需求的核心场景 → +1

**项目适配度（0-4）**：
- 技术栈匹配（语言/框架一致）→ +2
- 领域匹配（同类型项目/场景）→ +1
- 无需额外配置/依赖即可使用 → +1

评分时需结合阶段0中读取的 CLAUDE.md 项目信息来判断。

**来源可信度（0-2）**：
- 本地项目级 → 2
- 本地用户级 → 2
- Context7 官方库 → 2
- SkillsMP 市场 → 1
- GitHub 仓库（⭐≥50，半年内更新）→ 1
- GitHub 仓库（⭐<50，或超过半年未更新）→ 0.5
- Tavily 搜索结果 → 0

---

## 输出格式

每个结果标注类型：`[Skill]` 或 `[MCP]`。

```
🔍 搜索："[用户原始任务描述]" | 共找到 N 个结果

🏆 X.X/10 | [名称] [类型标签]
   来源：[本地项目级/本地用户级/Context7/GitHub ⭐XX/SkillsMP/Tavily]
   匹配：[简要说明匹配点]
   描述：[简短描述]
   建议：[一句话推荐理由]

🥈 X.X/10 | [名称] [类型标签]
   ...

🥉 X.X/10 | [名称] [类型标签]
   ...

4. X.X/10 | [名称] [类型标签]
   ...

5. X.X/10 | [名称] [类型标签]
   ...

---
💡 推荐使用第1个：[名称]。如需安装/配置帮助，请告诉我。
```

如果结果为0：
```
🔍 搜索："[用户原始任务描述]" | 未找到匹配的工具

建议：
1. 尝试用更通用的关键词重新搜索
2. 用 skill-creator 自己创建一个 skill
3. 在 SkillsMP (skillsmp.com) 或 GitHub 上搜索 "claude-skill" topic
```

---

## 注意事项

- **不要**自动安装任何 skill 或 MCP，只做推荐
- **不要**执行推荐的工具，只告诉用户有哪些
- 如果用户对结果不满意，询问是否需要调整关键词重新搜索
- 评分要诚实 — 不相关的就是低分，不要强行拉高
- Skill 和 MCP Server 混合排序，按评分决定，不分开
