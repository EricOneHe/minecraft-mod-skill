# Minecraft Mod Skill

**模组开发助手**

[English](README.md) · [简体中文](README-zh.md) · [日本語](README-jp.md)

## 简介

`minecraft-mod-skill` 是一个用于辅助开发 **Minecraft Java 版模组**的 Agent Skill，支持 Forge、Fabric 和 NeoForge。它会先收集目标信息，核查 Minecraft 版本与加载器文档，再生成模组方案、源代码、构建配置和资源结构。

本技能仅处理 Java 版模组，不支持 Minecraft 基岩版 Add-on。

## 功能

- 收集 Minecraft 版本、Mod Loader、模组名称、作者名称和功能需求。
- 通过 Minecraft Wiki 与加载器官方文档核查版本和 API。
- 提示无效、过时或未经验证的版本组合。
- 按目标版本与加载器规范生成源码、元数据、构建文件和资源目录。
- 处理客户端与服务端边界、注册表、事件、网络及依赖关系。
- 使用占位素材代替实际纹理、声音、模型、粒子等外部资源。
- 在回答末尾列出需要替换的素材路径、格式、尺寸和用途。
- 自动使用用户的对话语言。

## 文件结构

```text
minecraft-mod-skill/
├── SKILL.md
├── README.md
├── README-zh.md
├── README-jp.md
└── agents/
    ├── doubao.yaml
    └── openai.yaml
```

## 使用方法

在支持显式技能调用的客户端中选择 `$minecraft-mod-skill`，或直接从对应客户端的技能菜单调用。启动后填写：

```text
1. Minecraft 版本：
2. Mod Loader（Forge / Fabric / NeoForge）：
3. 模组名称：
4. 作者名称：
5. 功能需求：
```

如果首次请求已经包含全部五项信息，技能会直接开始核查和设计，不重复询问。

## 客户端安装

| 客户端 | 安装或导入方式 |
| --- | --- |
| 豆包办公／工作模式 | 通过技能管理导入整个文件夹，或放入当前工作区的 `.user_skills/` 目录。 |
| [Claude Code](https://docs.anthropic.com/en/docs/agents-and-tools/agent-skills) | 放入 `~/.claude/skills/` 或项目 `.claude/skills/`。 |
| [Claude.ai](https://docs.anthropic.com/en/docs/agents-and-tools/agent-skills) | 将文件夹压缩为 ZIP，通过“设置 → 功能”上传自定义 Skill。 |
| [Cursor](https://cursor.com/docs/skills) | 放入项目 `.cursor/skills/`；也支持 `.agents/skills/` 及部分 Claude、Codex 目录。 |
| [OpenAI Codex CLI](https://learn.microsoft.com/en-us/training/support/agent-skills) | 放入 `~/.codex/skills/` 或项目 `.codex/skills/`。 |
| [GitHub Copilot（VS Code）](https://learn.microsoft.com/en-us/training/support/agent-skills) | 放入项目 `.github/skills/` 或用户级 `~/.copilot/skills/`。 |
| [Gemini CLI](https://learn.microsoft.com/en-us/training/support/agent-skills) | 放入项目 `.gemini/skills/`。 |
| [Antigravity IDE](https://learn.microsoft.com/en-us/training/support/agent-skills) | 放入项目 `.agent/skills/`。 |
| [OpenCode](https://opencode.ai/docs/skills.md) | 放入项目 `.opencode/skills/` 或全局 `~/.config/opencode/skills/`。 |
| [DSH](https://dshx.dev/docs/internals/skills/) | 放入项目 `.dsh/skills/`；需正确配置技能组件。DSH 仍处于开发者预览阶段。 |
| [ZCode](https://zcode.z.ai/cn/docs/skill) | 通过“设置 → 技能”导入，或放入 `~/.zcode/skills/`、项目 `.zcode/skills/`。 |
| [Kimi Code](https://www.kimi.com/zh-cn/help/agent/use-skills-in-code) | 推荐放入 `~/.config/agents/skills/`，也可使用 `/skill:minecraft-mod-skill` 调用。 |
| [WorkBuddy](https://www.workbuddy.cn/docs/workbuddy/From-Beginner-to-Expert-Guide/Function-Description/Skills-Market) | 桌面端通过“技能 → 添加技能 → 上传技能”导入。 |
| [WorkBuddy Code CLI](https://www.workbuddy.ai/docs/cli/skills) | 放入项目 `.codebuddy/skills/` 或用户级 `~/.codebuddy/skills/`。 |
| [Qoder IDE / CLI](https://docs.qoder.com/cli/Skills) | 放入 `~/.qoder/skills/` 或项目 `.qoder/skills/`；CLI 可执行 `/skills reload`。 |

除豆包已确认启用外，其余客户端依据公开文档列出，尚未逐一实测。客户端还需具备联网或网页读取能力，才能实时核查 Wiki 和加载器文档。

## 开发资料

- Minecraft Wiki：https://minecraft.wiki/
- Forge：https://docs.minecraftforge.net/latest/
- Fabric：https://docs.fabricmc.net/develop/
- NeoForge：https://docs.neoforged.net/docs/

选择 NeoForge 时，技能会提示其文档网站可能无法在中国大陆直接访问。

## 注意事项

- 不生成基岩版 Add-on。
- 不生成受版权保护的游戏素材，不提供盗版资源下载。
- 无法访问文档时，会明确标记假设和未验证的 API，而不会声称已经核查。
- 外部素材仅使用占位内容，实际使用前需要自行替换。
- 如果客户端无法识别 `display_name` 字段，可在该客户端使用的副本中删除 `SKILL.md` 顶部的对应行；豆包显示名称配置请保留。
