# motion-skill

スペースやWebアプリで、操作に対する反応と状態の変化を揃えるためのエージェント用スキルです。素のCSSを基本に、必要な箇所だけJavaScriptやReactの例を添えています。

## エージェントに読ませる

このリポジトリを参照できる環境で、対象画面と操作を指定します。

> motion-skill の SKILL.md と参照先を読んで、設定画面のタブ切替とダイアログの開閉を調整してください。通常時と動きを減らす設定で、実測値と合否を報告してください。

## スキルとして配置する

ディレクトリへのシンボリックリンクを読み込める環境では、リポジトリ直下から次を実行します。例ではユーザー用のスキル検索先を `~/.agents/skills` としています。環境に合わせて変更してください。

```sh
mkdir -p "$HOME/.agents/skills"
ln -sT "$PWD" "$HOME/.agents/skills/motion-skill"
```

上記はGNU版の `ln` の例です。既存の同名エントリは上書きしません。スキル一覧を再読み込みし、`$motion-skill` を指定します。更新はこのリポジトリだけで行います。

## アプリに適用する

1. [SKILL.md](SKILL.md) で用途別の時間・曲線と禁止事項を確認します。
2. [references/tokens.css](references/tokens.css) の必須部分を共通CSSに一度だけ取り込み、`<html data-motion="motion-skill">` で動きを減らす設定を有効にします。任意の配色も使う場合は、同じ要素に `data-theme="dark" data-palette="ai"` などを追加します。
3. [references/patterns.md](references/patterns.md) から対象の操作に必要なスタイルと状態の切り替えを実装します。
4. [references/checklist.md](references/checklist.md) に沿って、入力方法ごとに通常時と動きを減らした時の挙動を確認します。
