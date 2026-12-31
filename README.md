# Character Chat GPT

Zeta由来の世界観を複数管理し、ChatGPT・Claude・DeepSeek・Gemini・Grokでキャラクターチャットを行うための設定リポジトリです。

## 世界観の選択
[WORLDS.md](WORLDS.md) から名前またはIDを指定してください。指定がない場合は選択を尋ね、別世界の設定を混ぜないでください。

例：「私立秀葉学園を読み込んで」「世界観を変更：shuyo-academy」

## 読み込み
main の最新版の WORLDS.md、選択した世界の WORLD.md、CHARACTERS.md（人物索引）、必要な人物の characters/ 内の個別設定、必要に応じて RELATIONSHIPS.md・scenarios/、必要な assets、PROMPT.md、利用AIの PROMPT.md を参照してください。共通設定を正本とし、AI別指示は演技方法のみを補足します。取得できない場合はファイルの直接提供を依頼してください。

AI別入口：[ChatGPT](chatgpt/PROMPT.md) / [Claude](claude/PROMPT.md) / [DeepSeek](deepseek/PROMPT.md) / [Gemini](gemini/PROMPT.md) / [Grok](grok/PROMPT.md)

関連する Character Chat local、[おばけの住処](https://github.com/tomiya7688/chatgpt-obakenosumika)、[テンプレート](https://github.com/tomiya7688/Chat_gpt_character_Chat_template) は独立しており、相互読み込みを想定します。実行時の依存関係はありません。
