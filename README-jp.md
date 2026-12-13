# Minecraft Mod Skill

**Minecraft Mod 開発アシスタント**

[English](README.md) · [简体中文](README-zh.md) · [日本語](README-jp.md)

## 概要

`minecraft-mod-skill` は、**Minecraft Java Edition の Mod 開発**を支援する Agent Skill です。Forge、Fabric、NeoForge に対応し、必要情報の確認、Minecraft バージョンとローダーのドキュメント調査、Mod 設計、ソースコード、ビルド設定、リソース構成の生成を行います。

Java Edition 専用であり、Bedrock Edition のアドオンには対応していません。

## 主な機能

- Minecraft バージョン、Mod Loader、Mod 名、作者名、要件を確認。
- Minecraft Wiki と各ローダーの公式ドキュメントでバージョンと API を確認。
- 無効、古い、または未検証の組み合わせに警告を表示。
- 対象バージョンとローダーの規約に沿ったコード、メタデータ、ビルドファイル、リソース構成を生成。
- クライアント／サーバー境界、レジストリ、イベント、通信、依存関係に配慮。
- テクスチャ、音声、モデル、パーティクルなどにはプレースホルダーを使用。
- 置換が必要な素材のパス、形式、サイズ、用途を回答末尾に一覧化。
- ユーザーの会話言語に自動的に合わせる。

## ファイル構成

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

## 使い方

明示的な Skill 呼び出しに対応するクライアントでは `$minecraft-mod-skill` を選択するか、各クライアントの Skill メニューから呼び出します。開始後、次の項目を入力してください。

```text
1. Minecraft バージョン：
2. Mod Loader（Forge / Fabric / NeoForge）：
3. Mod 名：
4. 作者名：
5. 要件：
```

最初のリクエストに5項目がすべて含まれている場合、重複した質問を行わず、確認と設計を開始します。

## クライアントへのインストール

| クライアント | インストール／インポート方法 |
| --- | --- |
| Doubao Work | Skill 管理からフォルダー全体をインポートするか、ワークスペースの `.user_skills/` に配置。 |
| [Claude Code](https://docs.anthropic.com/en/docs/agents-and-tools/agent-skills) | `~/.claude/skills/` またはプロジェクトの `.claude/skills/` に配置。 |
| [Claude.ai](https://docs.anthropic.com/en/docs/agents-and-tools/agent-skills) | フォルダーを ZIP 化し、「設定 → 機能」からカスタム Skill としてアップロード。 |
| [Cursor](https://cursor.com/docs/skills) | プロジェクトの `.cursor/skills/` に配置。`.agents/skills/` と一部の Claude／Codex ディレクトリにも対応。 |
| [OpenAI Codex CLI](https://learn.microsoft.com/en-us/training/support/agent-skills) | `~/.codex/skills/` またはプロジェクトの `.codex/skills/` に配置。 |
| [GitHub Copilot（VS Code）](https://learn.microsoft.com/en-us/training/support/agent-skills) | プロジェクトの `.github/skills/` または `~/.copilot/skills/` に配置。 |
| [Gemini CLI](https://learn.microsoft.com/en-us/training/support/agent-skills) | プロジェクトの `.gemini/skills/` に配置。 |
| [Antigravity IDE](https://learn.microsoft.com/en-us/training/support/agent-skills) | プロジェクトの `.agent/skills/` に配置。 |
| [OpenCode](https://opencode.ai/docs/skills.md) | プロジェクトの `.opencode/skills/` または `~/.config/opencode/skills/` に配置。 |
| [DSH](https://dshx.dev/docs/internals/skills/) | プロジェクトの `.dsh/skills/` に配置。Skill コンポーネントの設定が必要で、DSH は開発者プレビュー段階です。 |
| [ZCode](https://zcode.z.ai/cn/docs/skill) | 「設定 → スキル」からインポートするか、`~/.zcode/skills/` またはプロジェクトの `.zcode/skills/` に配置。 |
| [Kimi Code](https://www.kimi.com/zh-cn/help/agent/use-skills-in-code) | `~/.config/agents/skills/` への配置を推奨。`/skill:minecraft-mod-skill` でも呼び出し可能。 |
| [WorkBuddy](https://www.workbuddy.cn/docs/workbuddy/From-Beginner-to-Expert-Guide/Function-Description/Skills-Market) | デスクトップ版で「スキル → スキルを追加 → スキルをアップロード」からインポート。 |
| [WorkBuddy Code CLI](https://www.workbuddy.ai/docs/cli/skills) | プロジェクトの `.codebuddy/skills/` または `~/.codebuddy/skills/` に配置。 |
| [Qoder IDE / CLI](https://docs.qoder.com/cli/Skills) | `~/.qoder/skills/` またはプロジェクトの `.qoder/skills/` に配置。CLI では `/skills reload` を実行可能。 |

Doubao での有効化は確認済みですが、その他のクライアントは公開ドキュメントに基づく対応情報であり、個別には検証していません。Wiki とローダーの公式資料をリアルタイムで確認するには、ネットワークまたは Web 読み取り機能が必要です。

## 開発資料

- Minecraft Wiki：https://minecraft.wiki/
- Forge：https://docs.minecraftforge.net/latest/
- Fabric：https://docs.fabricmc.net/develop/
- NeoForge：https://docs.neoforged.net/docs/

NeoForge 選択時は、中国本土から公式ドキュメントサイトへアクセスできない可能性がある旨を通知します。

## 注意事項

- Bedrock Edition アドオンは生成しません。
- 著作権で保護されたゲーム素材の生成や、海賊版リソースの提供は行いません。
- ドキュメントにアクセスできない場合は、確認済みと見せかけず、前提と未検証 API を明示します。
- 外部素材はプレースホルダーのみ使用するため、実際の利用前に置き換えてください。
- クライアントが `display_name` を認識できない場合は、そのクライアント用コピーで `SKILL.md` 上部の該当行を削除できます。Doubao の表示名設定は保持してください。
