# 操作別の実装例

[tokens.css](tokens.css) を先に読み、html に `data-motion="motion-skill"` を付ける。以下は動きに必要な部分。カラー・余白・角丸・部品の形はアプリ側のデザインに従う。例に出る寸法や色変数は動きを示すための仮置きで、指定ではない。接頭辞 `msk-` は既存の名前に合わせてよい。時間は倍率1.5での値。各例の状態属性はHTMLでもReactでも同じ。

## ホバーと押下

通常のリンクは210msで入り345msで戻す。ボタンは背景を往復345ms、押して127.5ms、離して330ms。ホバー中も押下の時間を変えない。

```css
.msk-link { transition: color var(--motion-hover-out) var(--ease) }
.msk-action {
  --down: var(--motion-press-scale);
  background-color: var(--primary-bg);
  color: var(--primary-text);
  transition: background-color var(--motion-hover-out),
              transform var(--motion-release) var(--ease);
}
.msk-action[data-icon] { --down: var(--motion-press-scale-icon) }
@media (hover: hover) and (pointer: fine) {
  :root:not([data-touch]) .msk-link[href]:hover { color: var(--accent); transition-duration: var(--motion-hover-in) }
  :root:not([data-touch]) .msk-action:enabled:hover:not([aria-disabled="true"]) { background-color: var(--primary-hover) }
}
.msk-action:enabled:active:not([aria-disabled="true"]) {
  transform: scale(var(--down));
  transition-duration: var(--motion-hover-out), var(--motion-press);
}
```

React例は `<button className="msk-action" disabled={busy} onClick={save}>保存</button>`。フォーカス枠は標準の表示を保つ。ハイブリッド端末では次の処理を一度登録し、タッチ後のホバーを抑える。

```js
function trackPointer(event) {
  document.documentElement.toggleAttribute("data-touch", event.pointerType === "touch")
}
document.addEventListener("pointerdown", trackPointer, true)
document.addEventListener("pointermove", trackPointer, true)
```

## ダイアログと下端シート

`<dialog class="msk-modal" aria-labelledby="title"><section>…</section></dialog>` の中に見出しと閉じるボタンを置く。シートだけ dialog に `data-sheet` を付ける。背景は往復420ms、暗さ42%、ぼかし6px、彩度1.2。本体は .96 と下8pxから420ms、戻り255ms。シートは下105%から600ms、戻り420ms。

```css
.msk-modal {
  --time: var(--motion-overlay-exit);
  --rest: scale(.96) translateY(8px);
  margin: auto; padding: 0; border: 0; background: transparent;
  overflow: visible;
}
.msk-modal[data-sheet] {
  --time: var(--motion-sheet-exit);
  --rest: translateY(105%);
  margin-bottom: 0;
}
.msk-modal[data-open] { --time: var(--motion-overlay-enter) }
.msk-modal[data-sheet][data-open] { --time: var(--motion-sheet-enter) }
.msk-modal > section {
  background: var(--surface);
  max-height: 90dvh; overflow: auto;
  transform: var(--rest); opacity: 0;
  transition: transform var(--time) var(--ease), opacity var(--time) var(--ease);
}
.msk-modal[data-open] > section { transform: none }
.msk-modal:is([data-sheet], [data-open]) > section { opacity: 1 }
.msk-modal::backdrop {
  background: rgb(0 0 0 / 0);
  backdrop-filter: blur(0) saturate(1);
  transition: background-color var(--duration-fast) var(--ease),
              backdrop-filter var(--duration-fast) var(--ease);
}
.msk-modal[data-open]::backdrop {
  background: rgb(0 0 0 / .42);
  backdrop-filter: blur(6px) saturate(1.2);
}
html:has(.msk-modal[open]) { overflow: hidden }
```

```js
function showModal(el) {
  if (!el.open) el.showModal()
  el.getBoundingClientRect() // 初回の閉位置を確定
  el.setAttribute("data-open", "")
}
async function dismiss(el) {
  if (!el.open) return
  el.removeAttribute("data-open")
  const effects = el.getAnimations({subtree: true})
    .filter(a => [el, el.firstElementChild].includes(a.effect?.target)
      && ["transform", "opacity", "background-color", "backdrop-filter"].includes(a.transitionProperty))
  await Promise.allSettled(effects.map(a => a.finished))
  if (!el.hasAttribute("data-open") && el.open) el.close()
}
```

Escape の cancel を preventDefault して dismiss に渡す。背景まで終わってから close し、呼び出し元にフォーカスを戻す。ドラッグ中はシートの transform の補間を止め、指に追従させる。解放後にインライン指定を外し、閉じるか元へ戻す。

```jsx
const modal = useRef(null)
return <>
  <button onClick={() => showModal(modal.current)}>設定を開く</button>
  <dialog ref={modal} className="msk-modal" aria-labelledby="settings"
    onCancel={e => { e.preventDefault(); dismiss(e.currentTarget) }}>
    <section><h2 id="settings">設定</h2>
      <button onClick={() => dismiss(modal.current)}>閉じる</button>
    </section>
  </dialog>
</>
```

## アコーディオン

開閉とも420ms。見出しのボタンに `aria-controls="details"` を付け、閉じる前に中のフォーカスをボタンへ戻す。高さを測らず、内側の最小高さを0にして折り畳む。

```css
.msk-fold {
  display: grid;
  grid-template-rows: 0fr;
  transition: grid-template-rows var(--motion-collapse) var(--ease);
}
.msk-fold > div { min-height: 0; overflow: hidden }
.msk-fold[data-open] { grid-template-rows: 1fr }
```

```jsx
<>
<button type="button" aria-controls="details" aria-expanded={open}
  onClick={() => setOpen(v => !v)}>詳細</button>
<div id="details" className="msk-fold" data-open={open || undefined} inert={!open}>
  <div>{children}</div>
</div>
</>
```

## カードの出現とスタッガー

外側675ms、中身615ms。見出しは即時、説明は67.5ms後、各項目は112.5msから60ms差。長い列は先頭数件で遅延を打ち切る。操作で追加した項目には初回の待ち時間を付けない。

```css
@keyframes msk-card-in {
  from { opacity: 0; transform: translateY(28px) scale(.985); filter: blur(3px) }
}
@keyframes msk-rise {
  from { opacity: 0; transform: translateY(16px); filter: blur(3px) }
}
.msk-card[data-enter] { animation: msk-card-in var(--motion-card) var(--ease) backwards }
.msk-card[data-enter] > :is(.heading, .summary, .item) { animation: msk-rise var(--motion-content) var(--ease) backwards }
.msk-card[data-enter] > .summary { animation-delay: calc(45ms * var(--motion-duration-factor)) }
.msk-card[data-enter] > .item {
  animation-delay: calc((75ms + min(3, var(--i, 0)) * 40ms) * var(--motion-duration-factor));
}
```

見出しには `.heading`、説明には `.summary`、初回の項目には `.item` を付ける。初回だけカードに `data-enter` を付ける。上の例では4件目以降の遅延を292.5msで固定する。操作で追加する行には `.item` を付けず、リストのパターンを使う。

Reactでは `<div className="item" key={row.id} style={{"--i": i}}>{row.title}</div>` のように0始まりの添字を遅延だけに使う。TypeScriptではカスタムプロパティを含む style を `as React.CSSProperties` で指定できる。

## タブのピルとパネル

選択背景を1枚だけタブ列の直下に置く。位置と幅を420msで同期。パネルは下5px、ぼかし2pxから同じ420msで出す。子の入場は重ねない。

```css
.msk-tabs { position: relative; display: flex; isolation: isolate }
.msk-pill {
  position: absolute; inset: 0 auto 0 0; pointer-events: none; z-index: -1;
  border-radius: 999px; background: var(--surface-pressed);
  transition: transform var(--motion-slide) var(--ease), width var(--motion-slide) var(--ease);
}
@keyframes msk-panel-in {
  from { opacity: 0; transform: translateY(5px); filter: blur(2px) }
}
.msk-panel:not([hidden]) { animation: msk-panel-in var(--motion-slide) var(--ease) }
```

```js
function alignPill(bar, instant = false) {
  const tab = bar.querySelector('[aria-selected="true"]')
  const pill = bar.querySelector(".msk-pill")
  if (!tab || !pill) return
  if (instant) pill.style.transition = "none"
  pill.style.width = tab.offsetWidth + "px"
  pill.style.transform = "translateX(" + tab.offsetLeft + "px)"
  if (instant) { void pill.offsetWidth; pill.style.removeProperty("transition") }
}
```

タブの offsetParent は列に揃える。選択変更後に alignPill(bar)、初回・リサイズ時に alignPill(bar, true)。Reactでは列の ref を使い、次の順で設定する。ピルは aria-hidden、各タブの aria-selected と対応パネルの hidden を同時に更新する。矢印キーでも選択できるようにする。

```jsx
useLayoutEffect(() => {
  const bar = tabsRef.current
  alignPill(bar, true)
  const observer = new ResizeObserver(() => alignPill(bar, true))
  observer.observe(bar)
  bar.querySelectorAll('[role="tab"]').forEach(tab => observer.observe(tab))
  return () => observer.disconnect()
}, [])
useLayoutEffect(() => { alignPill(tabsRef.current) }, [selected])
```

## トグルとチェック

トグルは `<button type="button" role="switch" aria-checked="false" class="msk-switch"><span class="msk-track"></span>通知</button>`。直径22pxのつまみを480msで18px移動する。背景は420ms、幅は255msで切り替える。押下中は幅を7px伸ばし、オン側の移動量を7px減らす。周囲は暗くしない。

```css
.msk-track {
  display: inline-block; width: 46px; height: 28px; border-radius: 999px;
  background: var(--surface-pressed); transition: background-color var(--duration-fast);
}
.msk-track::before {
  content: ""; display: block; margin: 3px; border-radius: 999px;
  width: 22px; height: 22px; background: white;
  transition: transform calc(320ms * var(--motion-duration-factor)) var(--ease-pop),
              width var(--duration-quick) var(--ease);
}
.msk-switch[aria-checked="true"] .msk-track { background: var(--switch-on) }
.msk-switch[aria-checked="true"] .msk-track::before { transform: translateX(18px) }
.msk-switch:enabled:active .msk-track::before { width: 29px }
.msk-switch:enabled:active[aria-checked="true"] .msk-track::before { transform: translateX(11px) }
```

Reactでは `aria-checked={on} onClick={() => setOn(v => !v)}`。チェックは label 内の input の直後に SVG を置く。枠と背景405ms、チェック時465msの40%地点で1.18倍・−4度。線は97.5ms後から420msで描く。元の破線長26、開始オフセット27に合わせて pathLength を正規化する。

```jsx
<label className="msk-check">
  <input type="checkbox" checked={ok} onChange={e => setOk(e.target.checked)} />
  <svg aria-hidden="true" viewBox="0 0 24 24" width="22" height="22">
    <path pathLength="25" d="M4 12L10 18L20 6" fill="none" stroke="currentColor" strokeWidth="3"/>
  </svg>
  同意する
</label>
```

```css
.msk-check input { position: absolute; clip-path: inset(50%) }
.msk-check input:focus-visible + svg { outline: 2px solid var(--accent); outline-offset: 3px }
.msk-check svg {
  border: 1px solid currentColor;
  transition: background-color var(--motion-shadow), border-color var(--motion-shadow);
}
.msk-check input:checked + svg {
  background: var(--primary-bg); border-color: var(--primary-bg); color: var(--primary-text);
  animation: msk-check-in calc(310ms * var(--motion-duration-factor)) var(--ease-pop);
}
.msk-check path {
  stroke-dasharray: 26; stroke-dashoffset: 27;
  transition: stroke-dashoffset var(--duration-fast) var(--ease) var(--motion-draw-delay);
}
.msk-check input:checked + svg path { stroke-dashoffset: 0 }
@keyframes msk-check-in { 40% { transform: scale(1.18) rotate(-4deg) } }
```

## リストの追加・削除・移動

行の形は上6px、ぼかし2px。表の行は480ms（320ms × 1.5）、汎用の行は420ms。以下は汎用例。削除は255msで消してから300msで隙間を閉じる。外側に余白を置かず、内側にまとめる。

```css
.msk-row {
  display: grid; grid-template-rows: 1fr;
  transition: grid-template-rows var(--motion-list-collapse) var(--ease);
}
.msk-row > div { min-height: 0; overflow: hidden }
.msk-row[data-new] > div { animation: msk-row-in var(--motion-list-enter) var(--ease) }
@keyframes msk-row-in { from { opacity: 0; transform: translateY(-6px); filter: blur(2px) } }
.msk-row[data-out] {
  opacity: 0; grid-template-rows: 0fr;
  transition: opacity var(--motion-list-exit) var(--ease),
              grid-template-rows var(--motion-list-collapse) var(--ease) var(--motion-list-exit);
}
```

新規行だけ data-new を付け、入場後に外す。削除時はフォーカスを次の操作へ移し、行を inert にする。並べ替えでは既存行を再入場させない。更新前後の矩形の差を外側の translate に与え、420msで0に戻す。動きを減らす場合は計測から省く。仮想スクロールの再利用行にも入場を付けない。

```js
async function retire(el, remove) {
  el.inert = true
  el.setAttribute("data-out", "")
  await Promise.allSettled(el.getAnimations().filter(a =>
    a.transitionProperty || a.animationName === "msk-toast-out"
  ).map(a => a.finished))
  if (el.hasAttribute("data-out")) remove()
}
```

Reactでは `key={row.id}` を維持し、`retire(rowRef.current, () => setRows(old => old.filter(r => r.id !== row.id)))`。再表示時は data-out と inert を外す。

## ページ遷移

横移動8px、ぼかし3px、往復420msを組み合わせた例。固定ヘッダーは動かさない。戻る時だけ符号を反転する。

```css
.msk-page { animation: msk-page-in var(--motion-slide) var(--ease) }
.msk-page[data-back] { --direction: -1 }
@keyframes msk-page-in {
  from {
    opacity: 0; filter: blur(var(--blur-medium));
    transform: translateX(calc(var(--direction, 1) * var(--distance-base)));
  }
}
```

Reactでは `<main key={pageId} className="msk-page" data-back={back || undefined}>{content}</main>`。入力値は切替領域の外に保持し、遷移後は新しい見出しへフォーカスを移す。

## ローディング

処理開始で aria-busy を直ちに更新する。300ms未満なら表示しない。表示は255ms。一度出したら500ms以上保ち、処理完了後に150msで消す。表示時間のためにデータ反映を遅らせない。単独スピナーは825msで1回転、ボタン内なら787.5ms。回転を止めても「読み込み中」が伝わるようにする。

```css
.msk-wait {
  opacity: 0; visibility: hidden;
  transition: opacity var(--motion-indicator-out), visibility var(--motion-indicator-out);
}
.msk-wait[data-show] {
  opacity: 1; visibility: visible; transition-duration: var(--motion-indicator-in);
}
.msk-wait[data-show]::before {
  content: ""; display: inline-block; width: 1em; height: 1em;
  border: .15em solid currentColor; border-right-color: transparent; border-radius: 50%;
  animation: msk-spin calc(550ms * var(--motion-duration-factor)) linear infinite;
}
@keyframes msk-spin { to { transform: rotate(1turn) } }
```

Reactでの表示制御例。タイマーは処理の再開時とアンマウント時に解除する。表示位置は常に確保する。

```jsx
const [shown, setShown] = useState(false)
const since = useRef(0)
useEffect(() => {
  if (busy === shown) return
  const style = getComputedStyle(document.documentElement)
  const ms = name => {
    const value = style.getPropertyValue(name).trim()
    return parseFloat(value) * (value.endsWith("ms") ? 1 : 1000)
  }
  const timer = setTimeout(() => {
    if (busy) since.current = performance.now()
    setShown(busy)
  }, busy ? ms("--motion-feedback-delay") : Math.max(0, ms("--motion-feedback-min") - (performance.now() - since.current)))
  return () => clearTimeout(timer)
}, [busy, shown])
return <span role="status" className="msk-wait" data-show={shown || undefined}>読み込み中</span>
```

## トースト

下16pxから540msで入り、下8pxへ420msで退場。両端は .97倍、ぼかし2px。途中で閉じる場合も入場を待たない。

```css
.msk-toast { animation: msk-toast-in var(--motion-toast-enter) var(--ease) }
.msk-toast[data-out] { animation: msk-toast-out var(--motion-toast-exit) var(--ease) forwards }
@keyframes msk-toast-in {
  from { opacity: 0; transform: translateY(16px) scale(.97); filter: blur(2px) }
}
@keyframes msk-toast-out {
  to { opacity: 0; transform: translateY(8px) scale(.97); filter: blur(2px) }
}
```

Reactでは `<div role="status" className="msk-toast" ref={toastRef}>{message}</div>`。上の retire に要素と削除関数を渡す。複数なら各通知に固有IDと個別のタイマーを持たせる。表示例は最大3件、4300ms後に退場開始。操作が必要ならフォーカス中は自動退場を止める。
