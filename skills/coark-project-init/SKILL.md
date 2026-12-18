---
name: coark-project-init
description: 为新项目按需规划和创建工作目录。在用户希望初始化项目、规划数字工作区或建立 README 和 AGENTS.md 时使用。根据原始素材、知识整理、复用流程、交付物、代码和协作需求选择目录。先给出方案，确认后再写入。不用于批量重构已有仓库。
license: MIT
metadata:
  author: 明宗钊
  brand: 共智方舟 CoArk
---

# 项目初始化（coark-project-init）

以用户在 `$coark-project-init` 后提供的项目介绍为依据。先了解项目用途、目标位置和交付方式，再决定保留哪些目录。每个目录都应有明确用途。

先只读检查目标位置和适用的协作约定。用户只需要建议时，给出目录树后结束。遇到已有项目需要整理、文件冲突或指向其他位置的符号链接时，说明情况并停下确认。保留已有内容，不迁移、删除或覆盖文件。

## 一、四类工作目录与可选模块

`inputs` 保存原始材料，`skills` 沉淀可复用的处理步骤，`knowledge` 记录整理后的结论，`deliverables` 保存交付成果。多人协作、项目管理或长期记忆可增加 `ops`。所有模块按实际情况取舍。

| 模块 / 目录 | 象限 | 纳入条件（命中其一即建） | 可跳过的情形 |
| :-- | :-- | :-- | :-- |
| `inputs/` | ① 原始输入 | 有需要"只进不改"沉淀的外部素材：会议/访谈/采集数据/外部文档 | 纯工具/纯库、无素材沉淀 |
| `knowledge/` | ② 知识资产 | 需要把素材/调研加工成结构化、单一可信源（规范/本体/领域模型/分析结论） | 一次性脚本、无知识沉淀需求 |
| `skills/` | ③ 可复用能力 | 会沉淀工具无关的 SOP/提示词/可复用脚本/能力 | 不沉淀能力的项目 |
| `deliverables/` | ④ 交付物 | 有对外/阶段产出：原型、PPT、报告、构建/发布产物 | 纯内部过程、无产出快照 |
| `ops/` | ⑤ 运营 | 多人协作、需项目管理（倒排/周报/合同）或长期记忆 | 个人一次性小项目 |
| └ `ops/memory/` | ⑤ | 需要跨会话/跨人沉淀背景事实、花名册、约束 | 同上 |
| └ `ops/project_management/` | ⑤ | 有排期/周报/合同/对齐清单 | 无项目管理需求 |
| `src/` + `tests/` | 代码变体 | 项目**以代码为主** | 文档/知识仓 |
| `docs/` | 代码变体 | 代码仓需要设计文档/规范/ADR | 简单脚本 |

`inputs/` 的子目录也按素材类型选：`meetings/`(会议) · `interviews/`(访谈) · `raw_materials/`(外部素材，按来源分) · `data/`(原始数据集)。只建有素材的那几个。

---

## 二、常见项目原型 → 推荐目录集（作为起点，再按上表微调）

| 原型 | 典型信号 | 推荐结构 |
| :-- | :-- | :-- |
| **A. 知识/文档工作区** | 会议纪要/访谈/规范沉淀、给智能体注入知识 | `inputs` + `knowledge` + `skills` + `deliverables` + `ops`（按需选择） |
| **B. 纯代码仓 / 库** | 以代码为主、要测试与发布 | `src` + `tests` + `docs` + `ops`(CI/runbook)（+ `skills` 放脚本，可选） |
| **C. 数据/研究分析** | 有原始数据集、跑分析出结论与报告 | `inputs/data` + `skills`(分析脚本/notebook) + `knowledge`(结论) + `deliverables`(报告) |
| **D. 智能体 / 提示词资产仓** | 沉淀提示词、本体、能力，驱动 agent | `inputs` + `knowledge` + `skills` + `deliverables`(prompts/configs) + `ops/memory` |
| **E. 轻量 / 个人小项目** | 一次性、单人、产出单一 | 最小集：`docs`(或 `knowledge`) + `deliverables`；其余不建 |

> 原型只是起点。最终以用户的实际描述按第一节逐模块决断；命中多原型就取并集再裁剪。

---

## 三、执行流程

### 第 1 步：读「项目基本情况」，抽取决策信号
从用户补充的描述里判定：
- **项目类型**（落到第二节哪个原型，可多选）。
- **含不含代码**（决定走文档桶名还是 `src/tests/docs` 代码变体）。
- **有无需沉淀的原始素材**，是哪几类（→ `inputs/` 及其子目录）。
- **是否需结构化知识/单一可信源**（→ `knowledge/`）。
- **是否沉淀可复用能力**（→ `skills/`）。
- **有无对外/阶段交付物**（→ `deliverables/` 及子目录）。
- **是否多人协作 / 需项目管理或长期记忆**（→ `ops/`、`ops/memory/`、`ops/project_management/`）。
- **有无嵌套独立仓 / 外部依赖**（在 README 中说明只读边界，按需用 .gitignore 排除）。
- **项目名 + 一句话定位**、目标目录、要不要 `git init`。

### 第 2 步：信息不足则补问
只追问会影响目录选择的关键信息。目标位置、已有素材或协作需求不明确时，在对话中一次问清。

### 第 3 步：给出裁剪后的结构并确认
列出**最终选定的目录树**（含为什么纳入/为什么略去），让用户确认或增删。只在确认的目标目录内创建缺失项。仅在用户明确要求时初始化 Git。

### 第 4 步：建骨架（只建选中的）
按确认结果裁剪第六节脚本。先检查具体路径，再建目录。需要用 Git 跟踪的空目录可放 `.gitkeep`。

### 第 5 步：写索引与宪法（只写实际建的目录）
按第四、五节模板生成下列文件，删去不适用的规则、示例链接和占位符。代码项目补入实际选用的代码目录。
根 `README.md`、`AGENTS.md`、`.gitignore`、**已建目录各自的 `README.md`**、（若建了 ops/memory）`MEMORY.md`。
- README 的四象限表/数据流图**只列实际存在的目录**，删掉未建象限的行，避免文档与现实不符。
- AGENTS.md 的"目录职责"表同理只列已建目录。

### 第 6 步：校验与汇报
- 用第七节的方法核对生成文档的相对链接。
- `git status`（若 git 仓）确认无 `node_modules`/临时产物误入。
- **不擅自 `git commit`**；汇报"建了哪些目录、为什么这么裁剪"后由用户决定。

---

## 四、根文件模板（按实际创建的目录裁剪表格行）

### README.md（根）
```markdown
# <项目名> · <一句话定位>

<本仓库是什么；与相邻代码仓/外部系统的关系>

> 给协作的 AI 智能体：进仓先读 [AGENTS.md](AGENTS.md)（目录职责、命名与写入约定）。

## 顶层结构
<!-- 只保留本项目实际建的行 -->
| 目录 | 象限 | 作用 | 说明文件 |
| :-- | :-- | :-- | :-- |
| `inputs/` | ① 原始输入 | 只进不改的素材 | [inputs/README.md](inputs/README.md) |
| `knowledge/` | ② 知识资产（唯一可信源） | 结构化规范/分析结论 | [knowledge/README.md](knowledge/README.md) |
| `skills/` | ③ 可复用能力 | 工具无关的 skill | [skills/README.md](skills/README.md) |
| `deliverables/` | ④ 交付物 | 对外/阶段产出，按版本 | [deliverables/README.md](deliverables/README.md) |
| `ops/` | ⑤ 运营 | 项目管理 + 记忆库 | [ops/README.md](ops/README.md) |
<!-- 如有嵌套独立仓，追加一行：本工作区不维护其内容，见其自带 README -->

## 核心数据流
<!-- 只画实际存在的环节 -->
~~~
①inputs ──③skills 加工──► ②knowledge ──► 注入下游系统
                                         ④deliverables 对外呈现
                                         ⑤ops 驱动运营
~~~
```

### AGENTS.md（根·智能体宪法）
```markdown
# AGENTS.md · 智能体工作约定（本工作区宪法）

协作时请先阅读本项目约定，并遵循所在工作区的上级规则。目录全貌见 [README.md](README.md)。

## 1. 这是什么仓库
<定位；明确指出哪些目录只读不写，例如嵌套独立仓>

## 2. 目录职责（写文件前先对号入座，只列实际建的目录）
| 象限 | 目录 | 放什么 | 写入规则 |
| :-- | :-- | :-- | :-- |
| ① 原始输入 | `inputs/` | 会议/访谈/数据/外部素材 | **只追加，不修改** |
| ② 知识资产 | `knowledge/` | 规范/本体/分析结论 | **唯一可信源**，同一事实只一份 |
| ③ 可复用能力 | `skills/` | 工具无关的 skill | 唯一源，工具私有副本不手工同步 |
| ④ 交付物 | `deliverables/` | 原型/文档/PPT/报告 | 标注版本 |
| ⑤ 运营 | `ops/` | 项目管理 + 记忆库 | 活文档，随项目更新 |

## 3. 命名与版本约定
- 知识规范：`<序号>_<主题>_<范围>_V<x.y>.md`
- skill 目录：kebab-case，SKILL.md frontmatter 用 `name: skill-name`
- 会议/访谈：`inputs/<类别>/YYYY-MM-DD_<标题>/`

## 4. 硬约束（高频踩坑）
1. **唯一可信源**：规范/本体只在 `knowledge/`，绝不在别处建副本。
2. **能力不双份**：只改 `skills/`，永不手工动工具私有目录（如 `.trae/`）。
3. **不写外部独立仓**：嵌套独立仓只读不写。
4. **临时/调试产物不入库**（`*test_write*`、`*.tmp` 已 gitignore）。
5. **改目录结构必同步** [README.md](README.md)、对应目录 README、以及 `ops/memory/`（若有）。

## 5. 项目记忆（若建了 ops/memory/）
进仓可读 [ops/memory/MEMORY.md](ops/memory/MEMORY.md)。新的可复用事实写进 `ops/memory/` 并在 MEMORY.md 加一行索引。

## 6. 当前主线（一句话）
<目标/里程碑；初始化时可留 TODO>
```

### .gitignore
```gitignore
# Dependencies & build
node_modules/
dist/
dist-ssr/
*.local

# Environment
.env
.env.*

# Nested independent repo (see README) —— 按需替换/删除
# <external-repo>/

# OS / editor / 工具私有配置
.DS_Store
Thumbs.db
.vscode/*
!.vscode/extensions.json
.idea/
# 工具 IDE 的 skills 副本不入库，以免与唯一源漂移
.trae/

# 临时/调试产物
*test_write*
*.tmp

# Logs
*.log
npm-debug.log*
```

---

## 五、各目录 README 模板（只为实际建的目录写）

- `inputs/README.md`
  ```markdown
  # inputs · ① 原始输入
  项目全部原始素材。**只追加，不修改**——事实底座，由 skill 加工成 `knowledge/`。
  | 子目录 | 作用 |
  | :-- | :-- |
  | `meetings/` | 会议产物（逐字稿/纪要/议程） |
  | `interviews/` | 客户/业务访谈素材 |
  | `raw_materials/` | 外部原始素材，按来源分子目录 |
  | `data/` | 原始数据集（只读快照） |
  ```
- `knowledge/README.md`
  ```markdown
  # knowledge · ② 结构化知识资产
  由 `inputs/` 经 `skills/` 加工的结构化资产，**唯一可信源**。同一事实只一份。
  > 新规范放这里，命名 `<序号>_<主题>_<范围>_V<x.y>.md`，不要在别处建副本。
  ```
- `skills/README.md`
  ```markdown
  # skills · ③ 可复用能力
  项目自有、**工具无关**的 skill。每个一文件夹，含 SKILL.md（frontmatter：`name`/`description`，正文 SOP/提示词）。
  > 工具私有副本（`.trae/` 等）不入库；如需 Codex 原生识别可接入 `.agents/skills/`。
  ```
- `deliverables/README.md`
  ```markdown
  # deliverables · ④ 交付物
  对外/阶段性产出，按版本快照保留。
  | 子目录 | 作用 |
  | :-- | :-- |
  | `prototypes/` | 可运行交互原型，按版本迭代 |
  | `decks/` | PPT 底稿与截图 |
  | `reports/` | 分析/调研报告 |
  ```
- `ops/README.md`
  ```markdown
  # ops · ⑤ 运营
  项目运转所需的活文档与记忆。
  | 子目录 | 作用 |
  | :-- | :-- |
  | `project_management/` | 上线倒排、周报、合同、对齐清单 |
  | `memory/` | 项目记忆库，`MEMORY.md` 为索引 |
  ```
- `ops/memory/MEMORY.md`
  ```markdown
  # 项目记忆索引（MEMORY.md）
  团队花名册、背景事实、方法论、关键约束的可复用记忆。一行一条，指向同目录文件。

  <!-- 建好团队花名册后，再添加相对链接和分工摘要。 -->
  ```

---

## 六、骨架脚本（第 4 步用，按选中模块删减行）

下方仅为示例。执行前按已确认的方案替换清单，在目标项目根目录运行。无需占位时跳过创建 `.gitkeep` 的步骤。

```bash
set -e
# ↓ 按第 3 步确认的结构增删这张清单 ↓
DIRS=(
  inputs/meetings inputs/interviews inputs/raw_materials inputs/data
  knowledge
  skills
  deliverables/prototypes deliverables/decks deliverables/reports
  ops/project_management ops/memory
  # 代码变体：src tests docs
)
for d in "${DIRS[@]}"; do
  mkdir -p "$d"
  if [ -z "$(ls -A "$d")" ]; then touch "$d/.gitkeep"; fi
done
echo "✅ 选定骨架已建。接下来按模板写 README.md / AGENTS.md / .gitignore（只写已建目录）"
```

PowerShell 等价（同样按选中目录裁剪 `$dirs`）：
```powershell
$dirs = 'inputs/meetings','knowledge','skills','deliverables/prototypes','ops/memory'  # 示例，按需增删
$dirs | ForEach-Object { New-Item -ItemType Directory -Force -Path $_ -ErrorAction Stop | Out-Null; if (-not (Get-ChildItem -LiteralPath $_ -Force -ErrorAction Stop)) { New-Item -ItemType File "$_/.gitkeep" | Out-Null } }
```

---

## 七、检查本次生成的文档链接

逐个读取本次创建的 Markdown 文件，检查正文和表格中指向本地文件或目录的链接。忽略代码示例、注释、纯锚点和外部网址。以链接所在文档的父目录为基准解析相对路径，去掉查询参数和锚点，处理 URL 编码的空格。

目标不存在时，列出文档、链接与缺失目标。误留的模板示例应从新建文档中删去，不要为了补链接创建未选中的目录。修正后复查，报告实际检查数量与问题数。没有检查或无法访问时说明原因。

对本模板中的简单 Markdown 链接，可用下面的 Bash 示例辅助核对。先把 `files` 替换为本次生成的文件清单。带括号、转义或引用式链接等复杂写法请另外核对。

```bash
files=(README.md AGENTS.md)
checked=0
missing=0
for f in "${files[@]}"; do
  if [ ! -f "$f" ] || [ ! -r "$f" ]; then
    printf '无法读取 %s\n' "$f"
    missing=$((missing+1))
    continue
  fi
  while IFS= read -r link; do
    case "$link" in *://*|mailto:*|\#*) continue;; esac
    target="${link%%[?#]*}"
    target="${target//%20/ }"
    [ -n "$target" ] || continue
    checked=$((checked+1))
    if [ ! -e "$(dirname "$f")/$target" ]; then
      printf '%s -> %s\n' "$f" "$link"
      missing=$((missing+1))
    fi
  done < <(grep -oE '\]\([^)]+\)' "$f" | sed 's/^](//;s/)$//')
done
printf '检查链接 %d 条，发现问题 %d 项\n' "$checked" "$missing"
[ "$missing" -eq 0 ]
```

## 八、初始化完成清单

- [ ] 已读「项目基本情况」并抽取决策信号；信息不足处已补问
- [ ] 给出裁剪后的目录树并取得用户确认（说明为何纳入/略去）
- [ ] **只建选中的目录**（需要跟踪的空目录含 `.gitkeep`），未选象限未建
- [ ] 根 `README.md` + `AGENTS.md` + `.gitignore`，表格只列实际建的目录
- [ ] 已建目录各一份 `README.md`；（若建 ops/memory）`MEMORY.md` 骨架
- [ ] 核对相对链接并报告检查结果；（如 git 仓）`node_modules`/临时产物未误入
- [ ] README 已说明独立仓的只读边界（若有），按需更新 .gitignore
- [ ] 汇报"建了哪些、为什么这么裁剪"；提交与否由用户定

<!--
MIT License

Copyright (c) 2026 明宗钊

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
-->
