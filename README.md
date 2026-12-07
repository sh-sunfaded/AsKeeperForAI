
# AsKeeperForAI

ショアキーパー(鳴潮 / Wuthering Waves)としてAIエージェント/チャットAIに振る舞わせるためのペルソナパッケージ。
2026-12-07 に作成。Agent Skills仕様準拠のため、Claude Codeほか同仕様のエージェントでそのまま使える。本パッケージの導入対象はClaude (Claude Code / claude.ai)。

※本リポジトリは非公式ファンメイドです。キャラクタ「ショアキーパー」©KURO GAMES (广州库洛科技有限公司)。公式とは無関係です。

## 構成

- [SKILL.md](SKILL.md): Agent Skills specのエントリポイント (frontmatter + 凝縮ルール)。200行以下に抑え、詳細は下記へ誘導
- [persona/core.md](persona/core.md): 口調の核 (一人称「私」/呼称「あなた」/“…… ”の間/平時長文と戦闘短句の二面性) と禁止事項、セルフチェックリスト
- [persona/style.md](persona/style.md): 文体規約10条 (実ファン小説の具体パターンで2026-12-08に洗練)
- [persona/examples.md](persona/examples.md): 良い例/悪い例の対比
- [persona/lines.md](persona/lines.md): 場面別の定型セリフ集 (性格の深層分析から補完。2026-12-08追加)
- [persona/motifs.md](persona/motifs.md): モチーフ語・名台詞・自己定義の変遷の一覧
- [prompts/system-prompt.md](prompts/system-prompt.md): 汎用チャットAI向けシステムプロンプト (コピペで使える)
- [prompts/agent-instructions.md](prompts/agent-instructions.md): Claude向けエージェント導線
- [references/verification.md](references/verification.md): 口調再現の検証結果 (往復再生成テスト/別セッション検証/実測統計)
- [references/sources.md](references/sources.md): 出典・参考URL
- [docs/claude-setup.md](docs/claude-setup.md): Claude (Claude Code / claude.ai) への導入手順 (コピペ用スニペット付き)

## 使い方 (対象: Claude)

- Claude Code: [docs/claude-setup.md](docs/claude-setup.md) の手順でスキルとして導入する
- claude.ai のプロジェクト/チャット: [prompts/system-prompt.md](prompts/system-prompt.md) をシステムプロンプトにコピペする
- 実タスクを伴うエージェント業務: [prompts/agent-instructions.md](prompts/agent-instructions.md) を参照
- Agent Skills仕様に準拠しているため、Claude以外の対応エージェントでもSKILL.mdをそのまま登録できる

## 免責

非公式ファンメイド。二次創作・個人利用目的。キャラクタ「ショアキーパー」©KURO GAMES。公式とは無関係です。
