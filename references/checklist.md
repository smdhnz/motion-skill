# 完成判定の手順

操作ごとに「画面・対象 / 入力方法 / 期待値 / 実測値 / 合否」を記録する。該当する全項目を通過したら完了。実行できなかった項目は未確認と記す。

## 1. ホバー禁止事項のスキャン

プロジェクト直下で次を実行する。1本目はホバーの入口、2本目は複数行を含むCSSの違反候補を探す。

```sh
rg -n -g '!node_modules/**' -g '!dist/**' '(:hover|hover:|whileHover|on(Mouse|Pointer)(Enter|Over|Move)|mouseenter|pointerenter|data-hover|group-hover|peer-hover|transition-all|transition:\s*all)'
rg -n -U -g '*.{css,scss,sass,less,vue,svelte,tsx,jsx,ts,js}' ':hover[^{}]*\{[^{}]*(transform|translate|scale|rotate|width|height|padding|margin|inset|top|left|right|bottom|shadow|filter|animation|font-size|border-width|zoom)'
```

- [ ] ヒットごとに親子、疑似要素、ネスト、変数の参照先、JSで切り替えるクラスとキーフレームまで追う。押下とホバーは別に判定する。検索結果ゼロでも実画面で確認する。
- [ ] 開発者ツールで :hover だけを強制し、前後の計算済みスタイルと矩形を比較する。位置・幅・高さの差は0px、影・変形・フィルターは不変。対象の色と不透明度だけが変わり、選択部品の親や隣は暗くならない。途中だけ浮く動きも低速再生で確認する。
- [ ] ホバー規則は hover: hover かつ pointer: fine で有効。タッチ操作後に残らない。

## 2. 通常時の目視と計測

開発者ツールのアニメーション表示で通常速度と低速を比較する。対象を要素パネルで選び、動作中に次を実行する。時間の単位はms。反転時は短縮され得るため、規定値は静止状態から測る。

```js
console.table($0.getAnimations({subtree: true}).map(a => {
  const {duration, delay, iterations, easing} = a.effect.getComputedTiming()
  const curves = a.effect.getKeyframes().slice(0, -1).map(frame => frame.easing)
  return {name: a.transitionProperty || a.animationName, duration, delay, iterations, easing, curves}
}))
```

- [ ] [トークン表](../SKILL.md) と照合する。移動は cubic-bezier(.45,.75,.25,1)、弾みは cubic-bezier(.3,1.45,.55,1)。キーフレームごとの曲線は curves で確認する。装飾だけのアニメーションは0件。
- [ ] 通常のホバー210/345、ボタン背景345/345、押下127.5、解放330。マウスを押したまま外しても縮小が残らない。無効時は反応しない。
- [ ] Tabで枠が即時に見え、Enter・Space・矢印・Escapeが各操作の仕様どおり働く。タッチ領域は44×44 CSS px以上。ライト・ダークで選択印や文字が読める。
- [ ] ダイアログ420/255、背景420/420、シート600/420。閉じ切るまで背面をスクロールできない。途中で開き直しても消えず、閉じ終わるとフォーカスが戻る。
- [ ] カード675、中身615、項目差60。タブ初回とリサイズ時にピルが左端から走らず、切替時は420で幅と位置が揃う。ページを戻ると方向が逆になる。
- [ ] アコーディオンは開閉とも420で、閉じた内容はTabで選べない。トグルを連打してもつまみの位置が値と一致する。チェック線は97.5後に描き始める。行を追加・削除・並べ替えしても既存行の入場が再生されず、隙間が残らない。汎用行は420で入り、255で消えてから300で詰まる。
- [ ] 100msの処理ではスピナーが出ず、400msの処理では開始300ms後に現れ、表示が500ms以上続く。通信失敗でも待機を解除する。トーストは540/420で、退場完了後に対象だけが消える。

## 3. 動きを減らす設定

- [ ] OSまたは開発者ツールで prefers-reduced-motion を reduce にし、`matchMedia("(prefers-reduced-motion: reduce)").matches` が true になることを確認。再読み込み後と画面を開いたままの変更の両方を試す。
- [ ] 同じ操作を繰り返す。`getComputedStyle($0)` の animationDuration と transitionDuration は秒に換算して0.0001s（1e-4s）、両 delay は0s、animationIterationCount は1。ポータル、::before、::after、::backdrop も確認。明示的に停止した動きは再生なしで合格。
- [ ] 行の再配置補間、滑らかなスクロール、回転ループが止まる。選択印・処理中の文字・最終位置は残る。ダイアログを閉じた後に操作不能な背景やスクロールロックが残らない。
- [ ] no-preference に戻し、通常の動作が復帰する。
