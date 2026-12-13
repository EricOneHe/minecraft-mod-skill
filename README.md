# Minecraft Mod Skill

[English](README.md) · [简体中文](README-zh.md) · [日本語](README-jp.md)

**Minecraft Mod Development Assistant**

## Overview

`minecraft-mod-skill` is an Agent Skill for developing **Minecraft Java Edition mods** with Forge, Fabric, or NeoForge. It collects the target information, checks Minecraft and loader documentation, and then generates a mod plan, source code, build configuration, and resource structure.

It supports Java Edition mods only and does not generate Minecraft Bedrock Edition add-ons.

## Features

- Collect the Minecraft version, mod loader, mod name, author name, and requirements.
- Check versions and APIs against Minecraft Wiki and official loader documentation.
- Warn about invalid, outdated, or unverified version-loader combinations.
- Generate code, metadata, build files, and resources for the selected version and loader.
- Account for client/server boundaries, registries, events, networking, and dependencies.
- Use placeholders for textures, sounds, models, particles, and other external assets.
- End the response with a replacement list containing asset paths, formats, dimensions, and purposes.
- Respond in the user's conversation language.

## File structure

```text
minecraft-mod-skill/
|-- SKILL.md
|-- README.md
|-- README-zh.md
|-- README-jp.md
`-- agents/
    |-- doubao.yaml
    `-- openai.yaml
```

## Usage

Select `$minecraft-mod-skill` in clients that support explicit skill invocation, or invoke it from the client's skill menu. Then provide:

```text
1. Minecraft Version:
2. Mod Loader (Forge / Fabric / NeoForge):
3. Mod Name:
4. Author Name:
5. Requirements:
```

If the initial request already contains all five fields, the skill proceeds directly without repeating the intake form.

## Client installation

| Client | Installation or import method |
| --- | --- |
| Doubao Work | Import the complete folder through skill management, or place it in the workspace `.user_skills/` directory. |
| [Claude Code](https://docs.anthropic.com/en/docs/agents-and-tools/agent-skills) | Place it in `~/.claude/skills/` or the project `.claude/skills/` directory. |
| [Claude.ai](https://docs.anthropic.com/en/docs/agents-and-tools/agent-skills) | Compress the folder as ZIP and upload it as a custom Skill under Settings → Features. |
| [Cursor](https://cursor.com/docs/skills) | Place it in the project `.cursor/skills/` directory; `.agents/skills/` and selected Claude/Codex directories are also supported. |
| [OpenAI Codex CLI](https://learn.microsoft.com/en-us/training/support/agent-skills) | Place it in `~/.codex/skills/` or the project `.codex/skills/` directory. |
| [GitHub Copilot for VS Code](https://learn.microsoft.com/en-us/training/support/agent-skills) | Place it in the project `.github/skills/` directory or `~/.copilot/skills/`. |
| [Gemini CLI](https://learn.microsoft.com/en-us/training/support/agent-skills) | Place it in the project `.gemini/skills/` directory. |
| [Antigravity IDE](https://learn.microsoft.com/en-us/training/support/agent-skills) | Place it in the project `.agent/skills/` directory. |
| [OpenCode](https://opencode.ai/docs/skills.md) | Place it in the project `.opencode/skills/` directory or `~/.config/opencode/skills/`. |
| [DSH](https://dshx.dev/docs/internals/skills/) | Place it in the project `.dsh/skills/` directory. Skill components must be configured, and DSH remains in developer preview. |
| [ZCode](https://zcode.z.ai/cn/docs/skill) | Import it through Settings → Skills, or use `~/.zcode/skills/` or the project `.zcode/skills/` directory. |
| [Kimi Code](https://www.kimi.com/zh-cn/help/agent/use-skills-in-code) | Recommended location: `~/.config/agents/skills/`. It can also be invoked with `/skill:minecraft-mod-skill`. |
| [WorkBuddy](https://www.workbuddy.cn/docs/workbuddy/From-Beginner-to-Expert-Guide/Function-Description/Skills-Market) | In the desktop app, use Skills → Add Skill → Upload Skill. |
| [WorkBuddy Code CLI](https://www.workbuddy.ai/docs/cli/skills) | Place it in the project `.codebuddy/skills/` directory or `~/.codebuddy/skills/`. |
| [Qoder IDE / CLI](https://docs.qoder.com/cli/Skills) | Place it in `~/.qoder/skills/` or the project `.qoder/skills/` directory; use `/skills reload` in the CLI. |

Activation has been confirmed in Doubao. The other clients are listed from their published documentation and have not been individually tested. Network or web-reading access is required for real-time Wiki and loader documentation checks.

## Development references

- Minecraft Wiki: https://minecraft.wiki/
- Forge: https://docs.minecraftforge.net/latest/
- Fabric: https://docs.fabricmc.net/develop/
- NeoForge: https://docs.neoforged.net/docs/

When NeoForge is selected, the skill notes that its documentation site may be inaccessible from mainland China.

## Notes

- Do not use this skill to generate Bedrock Edition add-ons.
- It does not generate copyrighted game assets or provide pirated resource downloads.
- If documentation cannot be accessed, the skill identifies assumptions and unverified APIs instead of claiming that verification succeeded.
- External assets are placeholders and must be replaced before production use.
- If a client rejects the `display_name` field, remove that line from the copy of `SKILL.md` used with that client. Keep the Doubao display-name configuration when using Doubao.
