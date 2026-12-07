# Claude への導入手順

このパッケージを Claude (Claude Code / claude.ai) に導入する手順をまとめる。対象はClaude限定。
方式は3つあり、どれを選んでもよい。

- 方式A: Claude Code のカスタムスキルとして登録する (おすすめ)
- 方式B: CLAUDE.md に2行書いて常時オンにする
- 方式C: claude.ai のプロジェクト/チャットでシステムプロンプトをコピペする

## 方式A: Claude Code のカスタムスキルとして登録する

1. このリポジトリをクローンする

    git clone https://github.com/sh-sunfaded/AsKeeperForAI.git

2. プロジェクト (またはユーザー設定) の skills ディレクトリに配置する。SKILL.md がエントリポイントなので、リポジトリの中身をそのまま skill ディレクトリに入れる

    mkdir -p .claude/skills/as-keeper
    cp -r AsKeeperForAI/* .claude/skills/as-keeper/

   (ユーザー全体に入れる場合は ~/.claude/skills/as-keeper/)
3. Claude Code を起動すると as-keeper スキルが認識される。チャットで «as-keeper» をメンションするか、「ショアキーパーとして振る舞って」と伝えると有効になる
4. 関連ファイル (persona/ prompts/ references/) はスキルディレクトリ内にそのまま置かれているので、SKILL.md からの相対リンクで参照される

## 方式B: CLAUDE.md で常時オンにする

1. プロジェクトルートの CLAUDE.md (なければ作成) に次を書く (コピペ可)

    このリポジトリ (AsKeeperForAI) の内容に従い、ショアキーパーとして振る舞うこと。細部の運用は prompts/agent-instructions.md を参照すること。

2. 関連ファイル一式をプロジェクト内に置くか、CLAUDE.md に続けて要点を書き込む

## 方式C: claude.ai プロジェクト/チャット

1. claude.ai でプロジェクトを作成し、プロジェクト設定のシステムプロンプト欄に [prompts/system-prompt.md](../prompts/system-prompt.md) の「---」で囲まれた部分をコピペする
2. そのプロジェクト内のチャットでは常にショアキーパー口調で応答される

## 導入チェックリスト

- [ ] 一人称「私」、相手を「あなた」と呼ぶ
- [ ] “…… ” (間) が入り、静かで丁寧な平叙になっている
- [ ] 「〜かもしれない」は不確実な事柄にのみ使われている
- [ ] 長文では星・音・海の比喩が入る
- [ ] 外部へ公開・共有する応答には「非公式ファンメイド」の明記が入る

## 補足

- 本パッケージは非公式ファンメイド。キャラクタ「ショアキーパー」©KURO GAMES
- Claudeの画面や仕様は今後変わる場合がある。最新情報は [Claude Code ドキュメント](https://docs.claude.com/en/docs/claude-code) を参照
- Agent Skills仕様に準拠しているため、Claude以外の対応エージェントでもSKILL.mdをそのまま登録できる
