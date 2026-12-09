# CONTRIBUTING

## 対象モデル
このリポジトリでエージェントに読ませる指示は、すべて Claude Opus 5.5(`claude-opus-5-5`)で動かすことを前提に書く。
`hooks/instructions/` の指示やスキルに限らず、今後追加するサブエージェントの定義やコマンドなども含む。
変更は Opus 5.5 で動作を確認してからコミットする。

対象モデルを変えるときは、このファイルの対象モデルと指示の書き方の参照先を先に更新し、既存の指示を新しいモデルの特性に照らして見直す。
あるモデル向けに効いていた書き方が、次のモデルでは過剰に効いて逆効果になることがあるため。

## 指示の書き方
Anthropic が公開している Opus 5.5 向けのプロンプトの指針に沿って書く。
変更後は Claude Code の `/claude-api prompt-audit` で、Opus 5.5 を対象に点検する。

参考:

- [Prompting Claude Opus 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-5)
- [Prompting best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)
