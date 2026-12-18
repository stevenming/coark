# 共智方舟 CoArk · Codex 技能合集

**明宗钊**　|　[MIT License](LICENSE)　|　[github.com/stevenming/coark](https://github.com/stevenming/coark)

每个 Skill 存放在 `skills/` 下的独立目录中，可以按需安装，单独使用。

## 技能目录

| Skill | 用途 | 示例 |
| --- | --- | --- |
| [`coark-project-init`](skills/coark-project-init/SKILL.md) | 根据项目需要规划工作目录，确认后生成目录和协作说明 | [会员需求调研](#会员需求调研) |

## 在 Codex 中安装

把下面这行发给 Codex，即可安装项目初始化技能。

```text
$skill-installer 请从 stevenming/coark 安装 skills/coark-project-init
```

也可以手动[下载仓库](https://github.com/stevenming/coark/archive/refs/heads/main.zip)，将 [coark-project-init 文件夹](skills/coark-project-init/) 复制到以下两个位置之一。已有同名 Skill 时，先比较版本，保留自己的修改。

| 使用范围 | 安装后的文件位置 |
| --- | --- |
| 个人使用 | `~/.agents/skills/coark-project-init/SKILL.md` |
| 仅当前项目 | `<项目根目录>/.agents/skills/coark-project-init/SKILL.md` |

在新会话中输入 `$coark-project-init` 即可调用。如果没有看到新技能，重启 Codex 后再试。详见 [Codex 技能文档](https://developers.openai.com/codex/skills/)。

## 会员需求调研

给 Codex 一段项目介绍，让它帮你规划工作目录。它会先列出建议保留和省略的目录，等你确认后再创建文件，并把每个目录的用途写进说明文档。

假设你要为一家行业协会做会员需求调研。在 Codex 中输入下面这段话。

```text
$coark-project-init 在当前目录下新建一个名为 member-research 的项目。
我们有访谈原稿和问卷数据，要整理会员需求、复用分析步骤，最后交一份调研报告。
我一个人做，不写代码，不需要排期和长期记忆，不初始化 Git。先给我看目录方案。
```

这时，一套够用的目录可能是这样。

```text
member-research/
├── inputs/
│   ├── interviews/      访谈原稿
│   └── data/            问卷数据
├── knowledge/           会员需求分类及判断依据
├── skills/              下次调研还能用的分析步骤
├── deliverables/
│   └── reports/         对外交付的报告
├── README.md            项目导航
├── AGENTS.md            人与 AI 的协作约定
└── .gitignore           Git 忽略规则
```

如果后来有三个人分工、每周需要对进度，就可以在确认方案时加上 `ops/project_management/`。如果只是写一篇短文，也可以只留素材和稿件两个目录。各模块都按实际需要选用。

### 项目初始化技能的适用范围

- **新项目**　说明项目目标、已有材料、交付物和协作方式即可。代码项目也可以按需选择 `src/`、`tests/` 和 `docs/`。
- **已有资料**　先检查目标位置，遇到同名文件就停下来确认。整理旧仓库、迁移文件和自动提交不在默认流程中。
- **交付检查**　建好后核对目录、说明文档和相对链接。只想看建议时，明确写上“只给方案，不写文件”。

## 许可

Copyright © 2026 明宗钊 · 共智方舟 CoArk

采用 [MIT 许可证](LICENSE)。允许使用、修改、分发和商用。分发副本或实质性部分时，请保留版权声明和许可文本。
