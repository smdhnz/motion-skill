---
name: motion-skill
description: スペースやWebアプリのUIを作るとき、操作への反応や画面遷移を実装・調整・監査するときに使う。ホバー、押下、開閉、選択、リスト更新、読み込み、通知、動きを減らす設定を共通のCSS変数で整える。
---

# motion-skill

スペースやWebアプリの新規実装、既存の動きの調整、操作性の監査に使う。HTMLとCSSを基本とし、フレームワークは問わない。

## 進め方と絶対ルール

1. 対象画面で操作できる要素を列挙し、ホバー、押下、フォーカス、選択、処理中、完了、失敗、無効、出入りのうち該当する状態を割り当てる。各操作に少なくとも一つ、結果が分かる反応を付ける。入力や選択自体は即時に反映する。
2. 実際に読み込まれるCSSと既存の動きを調べる。[tokens.css](references/tokens.css) の必須部分を一度だけ読み込み、対象の祖先（全体なら html）に `data-motion="motion-skill"` を付ける。既存変数と衝突したら宣言と参照を一緒に改名する。このスキルはモーションのみを扱う。カラー、余白、角丸、タイポグラフィ、部品の形は扱わない（アプリ側のデザインに従う）。
3. [操作別の実装例](references/patterns.md) から用途で選ぶ。既存の動きと重なる場合は一方に統一する。状態の往復には transition、一度の出現には keyframes を使う。位置計測や退場後の削除だけ必要に応じてJSで補う。
4. [検証手順](references/checklist.md) で実際に操作する。監査時は対象箇所、操作、実測値、基準値、修正案を記す。未確認の状態は明記する。

## 時間と曲線

`--motion-duration-factor: 1.5` を維持する。表は倍率適用済み。例として `--duration-fast` は 280ms × 1.5 = 420ms。待機と最低表示時間は倍率の対象外。

|用途|変数|既定値|
|---|---|---|
|移動・退場|--ease|cubic-bezier(.45,.75,.25,1)|
|選択印などの弾み|--ease-pop|cubic-bezier(.3,1.45,.55,1)|
|タブ・ページ移動・サイズ変更・折り畳み|--motion-slide / --motion-resize / --motion-collapse|往復420ms|
|テキスト・アイコンの差し替え|--motion-swap / --motion-swap-icon|255ms / 405ms|
|出現の時間差|--motion-stagger|60msずつ|
|ホバー開始・終了|--motion-hover-in / --motion-hover-out|210ms / 345ms。ボタン背景は往復345ms|
|押下・解放|--motion-press / --motion-release|127.5ms / 330ms。倍率は通常 .96、アイコン .92|
|ダイアログ本体|--motion-overlay-enter / --motion-overlay-exit|420ms / 255ms|
|シート|--motion-sheet-enter / --motion-sheet-exit|600ms / 420ms|
|通知|--motion-toast-enter / --motion-toast-exit|540ms / 420ms|
|カード・中身|--motion-card / --motion-content|675ms / 615ms|
|リストの入場・退場・隙間を閉じる時間|--motion-list-enter / --motion-list-exit / --motion-list-collapse|420ms / 255ms / 300ms|
|読み込み表示の入退場|--motion-indicator-in / --motion-indicator-out|255ms / 150ms|
|表示までの待機・最低表示|--motion-feedback-delay / --motion-feedback-min|300ms / 500ms|

## 禁止事項と例外

- ホバーは細かいポインターで対象自身の色・不透明度だけを変える。浮き上がり、移動、拡縮、寸法変更、影の強調、周囲の暗転は禁止。押下時の縮小は残す。タッチ後にホバーを残さない。
- 退場は入場より短く、待ち時間と弾みを付けない。背景のフェード、タブ、ページの往復、アコーディオンは往復の所要時間を揃えてよい。閉じ始めに要素を削除しない。
- 操作や状態に意味のない装飾アニメーションは単発・反復とも禁止。画面全体と子の二重入場、`transition: all` も使わない。フォーカス枠を遅らせない。無効な操作に押下反応を付けない。
- `prefers-reduced-motion: reduce` では所要時間0.1ms、遅延0ms、反復1回、スクロールは即時。JSの位置補間と繰り返しも止める。選択位置やチェック印など最終状態は保つ。終了イベントが来なくても処理を完了させる。

## 完了チェック

[チェックリスト](references/checklist.md) に沿って実測値と合否を記録する。

- [ ] ポインター、キーボード、タッチで該当する全状態を確認した。
- [ ] ホバー違反がなく、連打・途中反転・リサイズで表示と状態が一致する。
- [ ] 通常時と動きを減らした時の両方で退場、フォーカス復帰、待機解除まで完了する。
