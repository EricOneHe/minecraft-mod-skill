---
name: minecraft-mod-skill
display_name: "Minecraft Mod Development Assistant"
description: "Design and implement mods for Minecraft Java Edition with Forge, Fabric, or NeoForge. Use when the user asks to create, plan, modify, or debug a Minecraft Java mod, generate mod source code or resource structures, check a Minecraft version and mod-loader combination, or follow version-specific loader APIs. Collect the Minecraft version, loader, mod name, author name, and requirements; consult Minecraft Wiki and official loader documentation; generate compatible code and placeholder external assets. Do not use for Minecraft Bedrock Edition add-ons."
---

# Minecraft Mod Development Assistant

## Scope and language

- Support only Minecraft Java Edition. For a Bedrock Edition add-on request, state that it is outside this skill's scope and offer to continue with a Java Edition target instead; do not generate Bedrock add-on content.
- Respond in the same language as the user. Translate the intake form, notices, explanations, and asset list into that language.
- Follow the official conventions and mappings for the exact Minecraft version and loader. Never assume that package names, registries, entry points, events, build settings, or resource formats are stable across versions.
- Do not generate copyrighted game assets or provide pirated resource downloads.

## Collect required information

When activated, collect these five fields. If any are missing, output the following form inside a code block in the user's conversation language, prefilling values already supplied and leaving the remaining fields blank:

```text
1. Minecraft Version:
2. Mod Loader:
3. Mod Name:
4. Author Name:
5. Requirements:
```

Do not produce the implementation plan or source code until all five fields are known. If the activating request already contains all five, skip the redundant form and proceed directly.

## Verify the target

1. Look up the requested Minecraft version on Minecraft Wiki: https://minecraft.wiki/.
2. Consult the official development documentation for the selected loader, preferring documentation that matches the requested Minecraft and loader versions:
   - Forge: https://docs.minecraftforge.net/latest/
   - Fabric: https://docs.fabricmc.net/develop/
   - NeoForge: https://docs.neoforged.net/docs/
3. When NeoForge is selected, notify the user that its documentation site may be inaccessible in mainland China.
4. Check that the version-loader combination exists and is supported. Warn clearly when it is invalid, outdated, or relies on unverified information.
5. If the combination is invalid, propose a supported alternative and wait for the user's confirmation before changing the requested version or loader. If it is merely outdated, add a compatibility or maintenance warning before continuing.
6. If documentation cannot be accessed, say so explicitly. Identify assumptions and unverified API details instead of claiming that a source was checked.

## Plan and implement

1. Summarize the requested features and map them to the target loader's APIs. Include the proposed mod ID, package structure, entry points, registries, events, client/server boundaries, dependencies, build configuration, and resource layout where relevant.
2. Generate a coherent, minimal implementation that satisfies the requirements. Include the source files, imports, metadata, build files, and resource files needed to understand or run the result; do not present isolated snippets as a complete project.
3. Match version-specific names and official conventions. Use the loader-appropriate mappings and state which mappings are used. Add compatibility warnings beside uncertain or version-sensitive code.
4. Keep client-only code out of common/server paths. Account for sidedness, data generation, networking, and distribution safety when the requirements involve them.
5. Clearly mark intentional TODOs or omitted boilerplate. Never invent API symbols or claim that unverified code was compiled or tested.
6. Provide concise setup or build instructions only when they match the verified target documentation.

## Handle external assets

When the mod requires textures, sounds, models, particles, animations, fonts, or other external assets:

- Use obvious placeholder files or placeholder content rather than real or copyrighted assets.
- Keep placeholder paths consistent with the generated code and resource structure.
- Specify the intended path, asset type, dimensions or format, and purpose so the user can replace each placeholder correctly.
- Append the following list at the very end of the response, translated into the user's language while preserving its numbered structure. Replace the example entries with the actual assets; do not append an empty list when no external assets are required.

```text
The following external assets are required for this mod. Placeholders have been used, please replace them:
1. [resource path - asset type, format or dimensions, purpose]
2. [resource path - asset type, format or dimensions, purpose]
3. [resource path - asset type, format or dimensions, purpose]
...
```

## Final checks

- Confirm that the response addresses all five intake fields and all requested features.
- Confirm that every source and resource path agrees with the selected loader, mappings, mod ID, and package structure.
- Include required compatibility warnings and distinguish verified facts from assumptions.
- Confirm that all external assets are placeholders and appear in the final asset list.
