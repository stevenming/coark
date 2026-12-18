# coark-project-init

**共智方舟 CoArk · 明宗钊**　|　[MIT License](LICENSE)　|　[查看 Skill 原文](skills/coark-project-init/SKILL.md)

给 Codex 一段项目介绍，让它帮你规划工作目录。它会先列出建议保留和省略的目录，等你确认后再创建文件，并把每个目录的用途写进说明文档。

## 先看一个例子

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

## 在 Codex 中安装

在 Codex 对话框中发送下面这行指令。

```text
$skill-installer 请安装 https://github.com/stevenming/coark-project-init/tree/main/skills/coark-project-init
```

也可以手动下载仓库，将 [coark-project-init 文件夹](skills/coark-project-init/) 复制到以下两个位置之一。已有同名 Skill 时，先比较版本，保留自己的修改。

| 使用范围 | 安装后的文件位置 |
| --- | --- |
| 个人使用 | `~/.agents/skills/coark-project-init/SKILL.md` |
| 仅当前项目 | `<项目根目录>/.agents/skills/coark-project-init/SKILL.md` |

在新会话中输入 `$coark-project-init` 即可调用。如果没有看到新技能，重启 Codex 后再试。详见 [Codex 技能文档](https://developers.openai.com/codex/skills/)。

## 适用范围

- **新项目**　说明项目目标、已有材料、交付物和协作方式即可。代码项目也可以按需选择 `src/`、`tests/` 和 `docs/`。
- **已有资料**　先检查目标位置，遇到同名文件就停下来确认。整理旧仓库、迁移文件和自动提交不在默认流程中。
- **交付检查**　建好后核对目录、说明文档和相对链接。只想看建议时，明确写上“只给方案，不写文件”。

## 许可

Copyright © 2026 明宗钊 · 共智方舟 CoArk

采用 [MIT 许可证](LICENSE)。允许使用、修改、分发和商用。分发副本或实质性部分时，请保留版权声明和许可文本。
