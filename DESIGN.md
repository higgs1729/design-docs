---
version: 1.0
name: unified-app-design-system
description: "Linear・Vercel・Stripe・Notion のデザイン分析から共通項を合成した『モダンSaaSミニマル』のアプリUIデザインシステム。純ニュートラル基調（ライト: 白キャンバス / ダーク: 近黒 #0a0a0a、真っ黒禁止）に、業界コンセンサスのインディゴ（Linear #5e6ad2 / Stripe #533afd / Notion #5645d4 の収束点）を唯一のアクセントとして置く。階層は影ではなく1pxヘアラインボーダーとサーフェス段差で表現し、タイポグラフィは Inter + Noto Sans JP、見出し600/本文400、大見出しほど負の字間。実装土台は React + Tailwind CSS + shadcn/ui（Webの場合）。トークンはプラットフォーム非依存で定義され、モバイル等にも流用可能。"

colors:
  # === Light mode ===
  # 正本は tokens.css の oklch 値。hex は他プラットフォーム向け近似値。
  primary: "#4e56c9"            # oklch(0.51 0.17 277) インディゴ。CTA・アクティブ状態・フォーカス専用
  primary-hover: "#3c43a6"      # oklch(0.43 0.17 277) ΔL0.08暗く（有彩色ボタンのホバー規則は本文Buttons参照）
  on-primary: "#fafafa"
  canvas: "#ffffff"             # ページ背景
  ink: "#0a0a0a"                # 基本テキスト oklch(0.145 0 0)
  ink-muted: "#737373"          # 二次テキスト oklch(0.556 0 0)
  card: "#ffffff"               # カード面（ライトでは canvas と同色、境界はヘアラインが担う）
  surface-muted: "#f5f5f5"      # ヘアラインで区切られた静的な帯・secondaryボタン地 oklch(0.97 0 0)。ホバー/Skeletonには使わない
  hairline: "#e5e5e5"           # 1pxボーダー oklch(0.922 0 0)
  ring: "#4e56c9"               # フォーカスリング = primary
  destructive: "#dc2626"        # 危険操作のみ oklch(0.577 0.245 27.3)
  destructive-button: "#dc2626" # 塗りの破壊的ボタン背景。ライトでは destructive と同値
  destructive-button-hover: "#b01c1c" # oklch(0.49 0.20 27.3) 塗りの破壊的ボタンホバー（ΔL0.087暗く）
  success: "#16a34a"            # 成功ステータスのみ oklch(0.627 0.17 149.2)
  warning: "#f59e0b"            # 警告ステータスのみ oklch(0.769 0.161 70.1)
  # --- インタラクション/区分け面（用途は本文Colorsの対応表を参照） ---
  accent: "#ebebeb"             # oklch(0.94 0 0) 白面上のホバー背景 ※「アクセントカラー」ではない（本文の用語注意参照）
  accent-foreground: "#171717"  # oklch(0.205 0 0) accent上の文字色（中立バッジ等）
  sidebar: "#fafafa"            # oklch(0.985 0 0) canvas上のナビの地色
  sidebar-accent: "#e4e4e4"     # oklch(0.92 0 0) サイドバー面上のホバー / 無彩色小型フィル（アバター等）
  secondary-hover: "#dedede"    # oklch(0.90 0 0) 副ボタンのホバー / muted面上のホバー
  selected-bg: "#e4e7fb"          # 選択・現在地の専用背景。primary透過ではなく固定色

colors-dark:
  # === Dark mode（.dark クラスで切替） ===
  primary: "#474eb8"            # oklch(0.48 0.17 276) 白文字≈6.4:1。hover(+0.08)でもAAを維持できる暗さに設定
  primary-hover: "#5c64dd"      # oklch(0.56 0.17 276) ΔL0.08明るく（ダークのホバーは地色から遠ざける=明るく）。白文字≈4.8:1
  on-primary: "#fafafa"
  canvas: "#0a0a0a"             # 近黒。真っ黒 #000000 は禁止 oklch(0.145 0 0)
  ink: "#fafafa"
  ink-muted: "#a3a3a3"          # oklch(0.708 0 0)
  card: "#121212"               # canvas より一段リフト oklch(0.185 0 0)
  surface-muted: "#262626"      # oklch(0.269 0 0)
  hairline: "rgba(255,255,255,0.10)"  # 白10%のヘアライン
  ring: "#474eb8"
  destructive: "#ef5350"        # エラー文字・枠線用。暗背景上でAAを満たす oklch(0.704 0.191 22.2)
  destructive-button: "#b02c26" # oklch(0.50 0.19 27) 塗りの破壊的ボタン背景。白文字≈5.9:1（hoverでもAA維持できる暗さ）
  destructive-button-hover: "#d33f3a" # oklch(0.58 0.19 27) ΔL0.08明るく。白文字≈4.6:1
  success: "#34d399"            # oklch(0.696 0.17 162.5)
  warning: "#fbbf24"            # oklch(0.828 0.189 84.4)
  # --- インタラクション/区分け面 ---
  accent: "#262626"             # oklch(0.269 0 0) 白面(canvas/card)上のホバー背景
  accent-foreground: "#fafafa"  # oklch(0.985 0 0) accent上の文字色
  sidebar: "#121212"            # oklch(0.185 0 0) canvas上のナビの地色（cardと同値のためcanvas上専用）
  sidebar-accent: "#262626"     # oklch(0.269 0 0) サイドバー面上のホバー / 無彩色小型フィル
  secondary-hover: "#303030"    # oklch(0.32 0 0) 副ボタンのホバー / muted面上のホバー
  selected-bg: "#1d2038"          # 選択・現在地の専用背景。card面との差をライトと近い強さに揃える

typography:
  display-xl:                   # ランディング/マーケティングのヒーロー見出し
    fontFamily: Inter, Noto Sans JP
    fontSize: 48px
    fontWeight: 600
    lineHeight: 1.1
    letterSpacing: -0.025em
  display-lg:                   # ランディングのセクション見出し
    fontFamily: Inter, Noto Sans JP
    fontSize: 32px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: -0.02em
  page-title:                   # アプリ画面のページタイトル
    fontFamily: Inter, Noto Sans JP
    fontSize: 24px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: -0.02em
  section-title:                # 画面内セクション見出し
    fontFamily: Inter, Noto Sans JP
    fontSize: 18px
    fontWeight: 600
    lineHeight: 1.3
    letterSpacing: -0.01em
  card-title:                   # カードタイトル
    fontFamily: Inter, Noto Sans JP
    fontSize: 16px
    fontWeight: 500
    lineHeight: 1.4
    letterSpacing: 0
  body:                         # アプリUIの基準本文
    fontFamily: Inter, Noto Sans JP
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0
  body-lg:                      # マーケティングページの本文
    fontFamily: Inter, Noto Sans JP
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.6
    letterSpacing: 0
  body-secondary:               # メタ情報・補助説明
    fontFamily: Inter, Noto Sans JP
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0
  caption:                      # ラベル・テーブルヘッダ・タブ
    fontFamily: Inter, Noto Sans JP
    fontSize: 12px
    fontWeight: 500
    lineHeight: 1.3
    letterSpacing: 0
  button:                       # 全ボタンラベル
    fontFamily: Inter, Noto Sans JP
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.2
    letterSpacing: 0
  kpi-value:                    # ダッシュボードの数値
    fontFamily: Inter, Noto Sans JP
    fontSize: 24px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: -0.01em
    fontFeature: tnum           # 必ず tabular-nums
  code:                         # コード・ID・技術的トークン
    fontFamily: JetBrains Mono, ui-monospace
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0

rounded:
  xs: 4px                       # 小チップ、インラインタグ
  sm: 6px                       # バッジ
  md: 8px                       # ボタン、入力欄、Select、タブ
  lg: 12px                      # カード、パネル、ポップオーバー
  xl: 16px                      # モーダル、大型パネル
  full: 9999px                  # アバター、ピルトグル（ボタンには使用禁止）

spacing:
  xxs: 4px
  xs: 8px
  sm: 12px
  md: 16px
  lg: 24px
  xl: 32px
  xxl: 48px
  section: 64px                 # アプリ内の大セクション間（マーケティングページは96px）

components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button}"
    rounded: "{rounded.md}"
    height: 32px                # アプリ内標準(sm)。フォーム送信は36px
    padding: 0 12px
    border: none
  button-primary-hover:
    backgroundColor: "{colors.primary-hover}"
  button-primary-pressed:
    backgroundColor: "{colors.primary}"      # 押下(:active)中は通常色に戻す（ホバーで暗く→押すと戻る、で押した感を作る。Linear原典のpressed≈通常色と同じ文法）
  button-secondary:
    backgroundColor: "{colors.surface-muted}"
    textColor: "{colors.ink}"
    border: "1px solid {colors.hairline}"     # 必須。塗りだけでは白面と区別がつかない
    hover: "background: {colors.secondary-hover}"
    typography: "{typography.button}"
    rounded: "{rounded.md}"
    height: 32px
    padding: 0 12px
  button-outline:
    backgroundColor: transparent
    textColor: "{colors.ink}"
    border: "1px solid {colors.hairline}"
    typography: "{typography.button}"
    rounded: "{rounded.md}"
    height: 32px
    padding: 0 12px
  button-ghost:
    backgroundColor: transparent
    textColor: "{colors.ink}"
    typography: "{typography.button}"
    rounded: "{rounded.md}"
    height: 32px
    padding: 0 12px
    hover: "background: 置かれる面に応じた無彩色ホバー（canvas/card上は {colors.accent}、muted面上は {colors.secondary-hover}、sidebar面上は {colors.sidebar-accent}）"
  button-destructive:
    backgroundColor: "{colors.destructive-button}"
    textColor: "#ffffff"
    hover: "background: {colors.destructive-button-hover}"
    pressed: "background: {colors.destructive-button}（押下中は通常色に戻す）"
    typography: "{typography.button}"
    rounded: "{rounded.md}"
    height: 32px
    padding: 0 12px
  icon-button:
    size: 32px                  # 正方形。アイコンは16px(size-4)
    rounded: "{rounded.md}"
    ariaLabel: required
  text-input:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    border: "1px solid {colors.hairline}"
    typography: "{typography.body}"
    rounded: "{rounded.md}"
    height: 36px
    padding: 0 12px
  text-input-focused:
    outline: "2px solid {colors.ring}, offset 2px"
  text-input-error:
    border: "1px solid {colors.destructive}"
    message: "{typography.body-secondary} / {colors.destructive} を直下に"
  card:
    backgroundColor: "{colors.card}"
    border: "1px solid {colors.hairline}"
    rounded: "{rounded.lg}"
    padding: 24px               # コンパクト用途は16px
    shadow: none                # カードに影は使わない
  card-interactive-hover:
    backgroundColor: "{colors.accent}（ベタ。surface-mutedや50%透過は白面と同化する）"  # 影は追加しない
  kpi-card:
    base: "{components.card}"
    label: "{typography.body-secondary} / {colors.ink-muted}"
    value: "{typography.kpi-value}"
    delta: "badge-status 形式（増減 + 矢印アイコン）"
  table-header-cell:
    typography: "{typography.caption}"
    textColor: "{colors.ink-muted}"
    padding: 10px 12px
    borderBottom: "1px solid {colors.hairline}"
  table-row:
    height: 48px
    borderBottom: "1px solid {colors.hairline}"
    hover: "background: {colors.accent}（ベタ。muted50%は白面と差0.015で見えない）"
    selected: "background: {colors.selected-bg} + 内側左2px {colors.primary} インジケータ"
    zebra: forbidden            # ゼブラ縞は使わない
  badge-status:
    typography: "{typography.caption}"
    rounded: "{rounded.sm}"
    padding: 2px 8px
    pattern: "淡い背景(該当色の10-15%透過) + 濃い文字(該当色)"
  segmented-control:
    track: "背景 {colors.accent}。ホバーで変化しない静的要素のため、初期状態で面との明度差0.06以上を確保する（mutedは不可）"
    item: "高さ28px、rounded {rounded.sm}、非選択文字 {colors.ink-muted}"
    itemActive: "背景 {colors.card} + 文字 {colors.ink}"
  avatar:
    size: 24px(リスト・ナビ内) / 32〜40px(詳細・設定画面)
    rounded: "{rounded.full}"
    fill: "{colors.sidebar-accent} + 文字 {colors.ink-muted}"
    note: "muted(0.97)は白面ともサイドバー面とも明度差が不足し円が見えない。無彩色の小型フィル(アバター/Lvチップ等)は置かれる面との明度差0.06以上を確保する"
  dialog:
    backgroundColor: "{colors.card}"
    border: "1px solid {colors.hairline}"
    rounded: "{rounded.xl}"
    padding: 24px
    shadow: lg                  # フローティング要素のみ影を許可
    maxWidth: 480px             # フォーム含む場合は560px
    sizing: パネル/タブ切替を含む場合は高さ固定（内容量で外形を変えない）
  dialog-settings:              # 設定など複数セクションを持つモーダル
    size: 640px x 480px         # 基準値（内容に応じて調整可）。ただし定数指定とし、セクション切替で外形を変えない
    structure: "左ナビ + 右コンテンツ + 右ヘアライン区切り。ナビ幅の基準は180px。ナビ地色はライト --muted / ダーク --sidebar、コンテンツ面はライト --card / ダーク --background（ダークはコンテンツを沈めてナビを浮かせ、メイン画面のサイドバーと同じ関係にする）。ナビ内ホバーはライト --secondary-hover / ダーク --sidebar-accent"
    nav-item: "高さ32px、アイコン16px。現在地は {colors.selected-bg} + 500 + 内側左2px {colors.primary} インジケータ"
    scroll: 右コンテンツ側のみ overflow-y auto
    rounded: "{rounded.xl}"
    shadow: lg
    closeButton: "icon-button（右上）。ホバーで destructive 12%透過の背景 + foreground のアイコン色（アイコン自体は赤くしない）"
  popover:
    backgroundColor: "{colors.card}"
    border: "1px solid {colors.hairline}"
    rounded: "{rounded.lg}"
    shadow: sm
  sidebar:
    width: 240px                # 基準値。リサイズ可能にする場合は200〜320pxの範囲でドラッグ調整+保存
    backgroundColor: "{colors.sidebar}"
    borderRight: "1px solid {colors.hairline}"
    itemHeight: 36px
    itemHover: "background: {colors.sidebar-accent}"
    itemActive: "background: {colors.selected-bg} + 文字 {colors.ink} + 内側左2px {colors.primary} インジケータ（標準・省略しない）"
    itemActiveNote: "ホバー=無彩色、選択・現在地=selected-bg専用色、primary=左インジケータのみ、の役割分担。無彩色を使う場合も面との明度差0.06以上が必須（surface-muted 0.97はライトのサイドバー背景0.985と同化する）"
    itemOverflow: "ellipsis + title属性（ホバーで全文をツールチップ表示）"
  scrollbar:
    width: 8px                  # OSデフォルトの太いバーを露出させない
    track: transparent
    thumb: "{colors.hairline} / rounded-full / hover時 {colors.ink-muted}"
  page-header:
    height: 64px
    title: "{typography.page-title}"
    borderBottom: "1px solid {colors.hairline}"
    primaryAction: 右端に button-primary を1つ
  toast:
    position: bottom-right
    backgroundColor: "{colors.card}"
    border: "1px solid {colors.hairline}"
    rounded: "{rounded.lg}"
  skeleton:
    backgroundColor: "{colors.accent}（surface-mutedは白面と差0.03でほぼ見えない）"
    rounded: "{rounded.md}"
    animation: "pulse 1.5s ease-in-out infinite（塗りを {colors.accent} ⇄ {colors.secondary-hover} で明滅）"
---

# DESIGN.md — 統一デザインシステム（完全仕様）

AIエージェントがUIを実装する際の唯一の参照文書。フロントマターのトークン値が正本であり、本文はその使い方と判断基準を定める。
Webでは [tokens.css](tokens.css)（shadcn/ui形式・oklch）が実装用の正本。フロントマターのhexは他プラットフォーム向け近似値。

**数値の正本ルール: 具体的な数値を定義してよいのはフロントマターと tokens.css だけ。**
本文・patterns.md に登場する数値はすべて正本の「写し（参考表示）」であり、原則トークン名（`{colors.x}` / `--x`）で参照する。
値を変更するときは必ず「フロントマター + tokens.css → 本文/patterns.md の写し」の順で全箇所を同時に更新すること。
片方だけ更新された場合は正本（フロントマター/tokens.css）が正しい。

## Overview

このシステムは Linear・Vercel・Stripe・Notion の共通項を合成した「モダンSaaSミニマル」である。

**Key Characteristics:**
- **純ニュートラル基調** — ライトは白キャンバス、ダークは近黒 `{colors-dark.canvas}` (#0a0a0a)。真っ黒 #000000 は使わない（Linearの流儀）。
- **インディゴ単一アクセント** `{colors.primary}` — Linear #5e6ad2 / Stripe #533afd / Notion #5645d4 が収束する業界コンセンサス色。CTA・アクティブ状態・フォーカスにのみ使用し、装飾には使わない。
- **ヘアラインボーダー階層** — 奥行きは影ではなく 1px `{colors.hairline}` とサーフェス段差（canvas → card → surface-muted）で表現。影はフローティング要素専用。
- **タイトなタイポグラフィ** — Inter + Noto Sans JP。見出し600 / 本文400、大見出しほど負の字間。700以上は使わない。
- **4pxグリッド** — 余白は 4/8/12/16/24/32/48/64 のみ。
- **説明は必要最低限** — 見て推測できる説明文は置かない。必要な場合も短く、できるだけ1行内に収める。意味はまずレイアウト、色、状態、アイコン、短いラベルで伝え、文章は最後の補助にする。
- **補助が必要な短語はツールチップで補う** — 「システム」など、UI上は短く保ちたいが人によって意味が曖昧な語は、常時説明を置かずホバー/フォーカス時の短いツールチップで補足する。
- **浮遊UIは表示領域から切れてはならない** — ツールチップ、ドロップダウン、ポップオーバー、Select/DatePickerのリスト、Toast、チャートの詳細表示などは、モーダル・スクロール領域・ビューポート端で欠けないように配置を補正する。長いリストやメニューは内部スクロール可能にしてよいが、浮遊UIコンテナ自体と現在見えている範囲は表示領域内に収める。端に近いトリガーでは中央揃えに固執せず、右端/左端を内側へ揃える。
- **ライト/ダーク両対応必須** — セマンティックトークン経由なら自動で成立する。
- **テーマ既定値** — ユーザー側のブラウザ/OS設定を取得できる場合は「システムに合わせる」をデフォルトにする。取得できない場合はダークをデフォルトにする。設定画面を持つWeb UIでは「ライト / ダーク / システム」の三択を用意する。

**実装土台（Web）:** React + Tailwind CSS + shadcn/ui。コンポーネントの挙動（キーボード操作、開閉、ARIA）は shadcn/ui のデフォルトが正であり、この文書は**見た目と使い方**の正である。shadcn/ui が使えない環境（モバイル等）では、フロントマターの `components:` 仕様に従って同等物を実装する。

## Colors

### 使い方の原則

- **【用語注意】トークン名 `--accent` は「アクセントカラー」ではない。** `--accent` はshadcn/ui由来の命名で、ホバーに使う**無彩色グレーの背景**を指す。ブランドのアクセントカラー（インディゴ）は **`--primary`**。この文書で「アクセント色」と書かれていたら primary（インディゴ）のこと、`--accent` と書かれていたらグレー背景のこと。
- **【名称対応表】** フロントマター（プラットフォーム非依存の正本）と tokens.css / Tailwind（Web実装）では一部の名前が異なる。本文で `--x` 形式が出てきたら以下で読み替える:

| フロントマター名 | tokens.css変数 | Tailwindクラス例 |
|---|---|---|
| canvas | `--background` | `bg-background` |
| ink | `--foreground` | `text-foreground` |
| ink-muted | `--muted-foreground` | `text-muted-foreground` |
| surface-muted | `--muted` | `bg-muted` |
| hairline | `--border` | `border-border` |
| selected-bg | `--selected-bg` | `bg-selected-bg` |
| card / accent / sidebar / sidebar-accent / primary / primary-hover / secondary-hover / ring / destructive / destructive-button / destructive-button-hover / success / warning | 同名（`--card` 等） | `bg-card` 等 |
- **色はセマンティックトークン経由でのみ使用する。** Tailwindでは `bg-primary` `text-muted-foreground` `border-border` 等。`bg-blue-500` のような直接指定は禁止（唯一の例外は下記ステータスバッジの定型）。
- **primary は「今ここを見ろ/押せ」の合図。** 1画面(1ビュー)での使用箇所: 主ボタン、アクティブなナビ項目、フォーカスリング、選択状態。これ以外に使ったら設計ミス。
- **セマンティック色は状態表示のみ。** `{colors.success}`=完了/稼働、`{colors.warning}`=注意/保留、`{colors.destructive}`=エラー文字・枠線、`{colors.destructive-button}`=削除など破壊的な塗りボタン。装飾やブランド表現に使わない。ダークモードでは、白文字の塗りボタンと暗背景上のエラーテキストを同じ赤で両立できないため、`destructive` と `destructive-button` を分ける。
- **第2のアクセント色は存在しない。** オレンジ・ピンク・ティール等を独自判断で追加しない（Linear: "Don't introduce a second chromatic accent"）。
- チャートのみ `--chart-1`〜`--chart-5`（tokens.css）を使用順に使う。
- **インタラクション背景（ホバー・選択・現在地）は、置かれる面との明度差0.06以上を確保する。** 面と同系の明度の塗りを重ねると「見えないUI」になる。どの面の上でどの色を使うかは次の対応表に従う:

| 置かれる面 | 明度（ライト/ダーク） | ホバーに使う色 | 明度（ライト/ダーク） |
|---|---|---|---|
| 白面（canvas / card / popover） | 1.0 / 0.145〜0.205 | `--accent` | 0.94 / 0.269 |
| サイドバー面（sidebar） | 0.985 / 0.185 | `--sidebar-accent` | 0.92 / 0.269 |
| muted面（固定テーブルヘッダの帯・secondaryボタン等） | 0.97 / 0.269 | `--secondary-hover` | 0.90 / 0.32 |

  ※表中の明度値は正本（フロントマター/tokens.css）の写し。変更時は正本から更新する。

- **muted系の面の上に置かれた ghost / icon ボタンのホバーも上表に従い `--secondary-hover` を使う**（`--accent` はダークでmuted面と同値のため無反応になる）。
- **静的な区分け面（テーブルヘッダの帯等）は、ヘアラインボーダーで区切られていれば muted のままでよい。** 境界線を持たない塗りだけの要素には0.06ルールを適用する。
- **区分け面（ナビ）の原理: ナビとコンテンツは必ず1段（明度0.03〜0.04）ずらす。方向はモードで固定 — ライトはナビが暗く、ダークはナビが明るい。画面種別（メイン/モーダル）で方向を変えない。**
  - 端に当たって1段ずらせない場合は**コンテンツ側をずらす**: ダークのモーダルではコンテンツ面を card(0.185) ではなく `--background`(0.145) へ沈め、ナビに `--sidebar`(0.185) を与える（メイン画面のサイドバー/コンテンツと同じ関係になる）。
  - ライトで逆（ナビを白く・コンテンツを灰色に）にするClaude/GitHub式は**採用しない** — 白キャンバス不可侵のNotion/Linear式を貫く（canvasを灰色にするとホバー対応表全体が崩れる）。

| 場所 | ナビの地色 | コンテンツの地色 | 関係 |
|---|---|---|---|
| メイン画面 | `--sidebar`（0.985 / 0.185） | `--background`（1.0 / 0.145） | ライト:ナビ暗 / ダーク:ナビ明 |
| 設定モーダル | ライト `--muted`(0.97) / ダーク `--sidebar`(0.185) | ライト `--card`(1.0) / ダーク `--background`(0.145) | ライト:ナビ暗 / ダーク:ナビ明 |

  注意: モーダル内でナビに `--sidebar` を使うのは「コンテンツ=`--background`」とのセット時のみ。コンテンツが card(0.185) のままナビに sidebar を使うと同値になり区分けが消える。
  ※表中の明度値は正本（フロントマター/tokens.css）の写し。変更時は正本から更新する。

  `--sidebar` は **canvas上専用**（card上ではダークで同値0.185になり区分けが消える）。`--muted`(ダーク0.269) をcard上のナビに使うのも不可 — cardの2段上に浮き、メイン画面(段差0.04)に対してモーダルだけ段差0.084と不揃いになる。
- **ホバー色は「そのモードでの面の実際の明度」で上表から選び直す。** セマンティックトークンはモードによって面ラダー上の位置が変わることがある。例: 設定モーダルのナビはライトでは0.97のmuted面（→ホバー `--secondary-hover`）、ダークでは0.185のsidebar相当面（→ホバー `--sidebar-accent`）。
- **選択・現在地の背景は `--selected-bg` 専用色**: ライト `{colors.selected-bg}` / ダーク `{colors-dark.selected-bg}`。`--primary` の透過色にはしない。primary本体のAA調整に選択背景が巻き込まれるためであり、ライト/ダークは「置かれる面から同じくらい浮く」ように専用色で揃える。primary は背景ではなく左インジケータに使う。
  - インジケータは選択背景の**内側**に置く。左6px、上下8px、幅2px、`rounded-full` を基準とし、コンテナ外縁に貼り付けない。
  - **適用範囲: ナビの現在地（サイドバー・設定ナビ）とリスト/テーブルの選択行。** セグメントコントロールのアクティブ（card持ち上げ）とタブのアクティブ（下線）はこのルールの対象外で、各コンポーネント仕様が正 — 「切替のどれが選ばれているか」は `--selected-bg` やprimary透過背景を使わずに表現する。
- **役割分担: ホバー=無彩色の面変化（上表）、選択・現在地=`--selected-bg`専用色 + primary左インジケータ。** 選択とホバーが同色になることは仕組み上起こらない。

### サーフェスの段差（エレベーションの土台）

| 段 | ライト | ダーク | 用途 |
|---|---|---|---|
| canvas | #ffffff | #0a0a0a | ページ背景 |
| card | #ffffff + hairline | #121212 + hairline | カード・パネル（ライトでは境界をボーダーが担う） |
| surface-muted | #f5f5f5 | #262626 | ヘアラインで区切られた静的な帯・secondaryボタン地。**ホバーやSkeletonには使わない（`--accent` を使う）** |

ダークモードでは card が canvas より明るい（リフト）。段を飛ばさない。ナビの地色は `{colors.sidebar}`（区分け面の対応表参照）。

### テキストの階調

| トークン | ライト | ダーク | 用途 |
|---|---|---|---|
| ink | #0a0a0a | #fafafa | 見出し・本文・値 |
| ink-muted | #737373 | #a3a3a3 | 補助説明・メタ・ラベル・非選択タブ |

強調は「ink-muted → ink」「400 → 500」の変化で行う。色を変えて強調しない。

## Typography

### フォントファミリー

```css
--font-sans: "Inter", "Noto Sans JP", system-ui, -apple-system, sans-serif;
--font-mono: "JetBrains Mono", ui-monospace, "SF Mono", Menlo, monospace;
```

- Inter は Linear/Vercel/Notion の実質的代替（references の各文書が代替フォントとして名指しする業界標準）。日本語は Noto Sans JP。
- mono はコード・ID・トークン表示のみ。UIの地の文に使わない。

### 階層（フロントマター `typography:` が正本）

| トークン | サイズ | ウェイト | 行高 | 字間 | 用途 |
|---|---|---|---|---|---|
| `{typography.display-xl}` | 48px | 600 | 1.1 | -0.025em | LPヒーロー見出し |
| `{typography.display-lg}` | 32px | 600 | 1.2 | -0.02em | LPセクション見出し |
| `{typography.page-title}` | 24px | 600 | 1.2 | -0.02em | アプリのページタイトル |
| `{typography.section-title}` | 18px | 600 | 1.3 | -0.01em | 画面内セクション |
| `{typography.card-title}` | 16px | 500 | 1.4 | 0 | カードタイトル |
| `{typography.body}` | 14px | 400 | 1.5 | 0 | **アプリUIの基準本文** |
| `{typography.body-lg}` | 16px | 400 | 1.6 | 0 | LP・読み物の本文 |
| `{typography.body-secondary}` | 13px | 400 | 1.4 | 0 | メタ情報・補助説明 |
| `{typography.caption}` | 12px | 500 | 1.3 | 0 | ラベル・テーブルヘッダ |
| `{typography.button}` | 14px | 500 | 1.2 | 0 | 全ボタンラベル |
| `{typography.kpi-value}` | 24px | 600 | 1.2 | -0.01em | KPI数値（tnum必須） |
| `{typography.code}` | 13px | 400 | 1.5 | 0 | コード・ID |

### 原則

- **アプリUIの本文は14px。** 16pxはマーケティング/読み物用。12px未満は使わない。
- **ウェイトは 400 / 500 / 600 の3つだけ。** 700以上・300以下・イタリックは使わない。
- **大きい見出しほど負の字間**（Linear/Vercelの共通則）。14px以下は字間0。
- **数値が並ぶ場所（金額・統計・日付列）は必ず `tabular-nums`**（Stripeの流儀）。
- 日本語見出しでは字間 -0.02em を上限とする（詰めすぎると和文が破綻する）。

## Layout

### スペーシング

- **基本単位4px。** 使用可能な値: `{spacing.xxs}` 4 / `{spacing.xs}` 8 / `{spacing.sm}` 12 / `{spacing.md}` 16 / `{spacing.lg}` 24 / `{spacing.xl}` 32 / `{spacing.xxl}` 48 / `{spacing.section}` 64。
- カード内: 標準 24px、コンパクト（KPIカード・リスト密集時）16px。
- フォームのフィールド間: 24px（同一グループ内 16px）。
- ページ外周: 24〜32px。セクション間: 32〜64px。
- **近接の原則**: 関連要素同士の間隔 < グループ間の間隔。ラベルと入力欄は6px、入力欄と次のラベルは24px。

### グリッドとコンテナ

- 一覧・ダッシュボード: `max-w-7xl`（1280px）中央寄せ。
- フォーム・設定: `max-w-2xl`（672px）。
- 読み物: `max-w-prose`。
- カードグリッド: デスクトップ3列 → タブレット2列 → モバイル1列、gap 16px。
- アプリシェル: 左サイドバー `{components.sidebar}` 240px 固定 + メイン可変。

## Elevation & Depth

| レベル | 表現 | 用途 |
|---|---|---|
| 0 | なし | ページ背景上のテキスト・区切り |
| 1 | 1px `{colors.hairline}` + `{colors.card}` | カード・パネル（デフォルト） |
| 2 | 1px hairline + shadow-sm | ドロップダウン・ポップオーバー・ツールチップ |
| 3 | 1px hairline + shadow-lg + 背景スクリム | モーダル・コマンドパレット・Sheet |

- **カード（レベル1）に影を使わない。** ホバーで浮かせたい場合も背景色変化のみ（`{components.card-interactive-hover}`）。
- グラデーション・グロー・二重ボーダー・2px以上のボーダーは禁止。
- フォーカスは常に `2px {colors.ring}` のリング + 2px オフセット。**フォーカスリングの削除は禁止。**

## Shapes

| トークン | 値 | 用途 |
|---|---|---|
| `{rounded.xs}` | 4px | 小チップ、インラインコード背景 |
| `{rounded.sm}` | 6px | バッジ |
| `{rounded.md}` | 8px | **ボタン・入力欄・Select・タブ（UI操作要素の基準）** |
| `{rounded.lg}` | 12px | カード・パネル・ポップオーバー・トースト |
| `{rounded.xl}` | 16px | モーダル・大型パネル |
| `{rounded.full}` | 9999px | アバター・ピル型トグル |

- **ボタンをピル型（rounded-full）にしない**（Linear: "Don't pill-round CTAs"）。full はアバターとトグルスイッチのみ。
- 内側の要素の角丸は外側より小さくする（カード12px内のボタンは8px）。

## Components

挙動は shadcn/ui デフォルトに従い、見た目は以下に従う。フロントマター `components:` に正確な数値がある。

### Buttons

- **`{components.button-primary}`** — インディゴのCTA。**1画面(1ビュー)に原則1つ。** 高さ32px（アプリ内標準）/ 36px（フォーム送信）。shadcn: `<Button size="sm">`。
- **`{components.button-secondary}`** — 灰色背景 + **1pxヘアラインボーダー**の副ボタン。主ボタンの隣に置く第2アクション。ボーダーは必須 — 塗り（0.97）だけではライトモードで白面と区別がつかない。ホバーは `--secondary-hover`（ダークでは `--accent` がsecondaryと同値のため専用トークンを使う。ホバーで必ず1段変化させる）。
- **`{components.button-outline}`** — 枠線のみ。ツールバー・フィルタ行のアクション。
- **`{components.button-ghost}`** — 背景なし。キャンセル、テーブル行内、ナビ項目。ホバー背景は置かれる面で選び直す（canvas/card上は `--accent`、muted面上は `--secondary-hover`、sidebar面上は `--sidebar-accent`）。
- **`{components.button-destructive}`** — 削除等の取り消し不能操作のみ。確認ダイアログの主ボタンにも使用。塗りは `--destructive-button` / ホバーは `--destructive-button-hover`、文字は白（`--destructive` はダークで明るい赤=白文字AA不適合のため、塗りボタンに使わない）。
- **`{components.icon-button}`** — 32px正方形、アイコン16px、`aria-label` 必須。
- 送信中は disabled + スピナー（ラベルは維持または「保存中…」）。
- ボタン内アイコンは16px、ラベルとの間隔6px、左置き。
- **ラベルは折り返さない**（`whitespace-nowrap` を全ボタンに適用）。狭くて収まらない場合はラベルを短くするか配置を変える。
- **有彩色の塗りボタン（primary / destructive-button）のホバーは「ΔL 0.08以上・モードの地色から遠ざける方向」— ライトは暗く、ダークは明るく。** 無彩色ホバー・区分け面と同じモード対称の原理で、ダークだけ逆方向にしない。ダークで明るくしても白文字AA(4.5:1)を守れるよう、**ダークのbase色はhover(+0.08)後もAAを満たす暗さに設定してある**（この制約がbaseの値を決めている。baseを明るくしたくなったらhover後のコントラストを必ず再計算すること）。
- **有彩色の塗りボタンの押下(:active)中は、背景を通常色（`--primary` / `--destructive-button`）に戻す。** 「ホバーで暗く → 押した瞬間戻る」の往復が押下フィードバックになる（Linear原典の pressed ≈ 通常色と同じ文法。新しい色トークンは不要）。

### Inputs & Forms

- **`{components.text-input}`** — 高さ36px、角丸8px、枠 `{colors.hairline}`。フォーカスで `{components.text-input-focused}`。
- ラベルは**上置き** `{typography.body}` 500。必須は末尾 `*`。プレースホルダをラベル代わりにしない。
- 補助説明は、見て推測できる場合は置かない。必要な場合だけラベル下に `{typography.body-secondary}` / `{colors.ink-muted}` で最小限に書き、できるだけ1行内に収める。
- 2〜3択のコントロールは、短いラベルだけでは意味が弱い場合に各選択肢へ16px以下のlucideアイコンを添える。説明文を増やす前に、アイコン + 短い語で伝えられないかを優先する。
- それでも語の意味が曖昧な選択肢（例: 「システム」）は、ホバー/フォーカス時だけ短いツールチップを出す。常時表示の説明文に戻さない。
- ツールチップやSelectのリストなど、設定内の浮遊UIがモーダル・スクロール領域・ビューポート端で切れないよう、トリガー位置に応じて配置を補正する。
- エラーは `{components.text-input-error}`: 枠を destructive に + 直下に13pxの赤メッセージ。
- Select・DatePicker・Textarea も同じ高さ・角丸・枠線ルールに従う。

### Cards & Containers

- **`{components.card}`** — 角丸12px、1px hairline、影なし、padding 24px。
- **`{components.kpi-card}`** — ラベル(13px muted) → 値(24px 600 tnum) → 増減バッジ、の縦積み。
- クリック可能なカードは hover で `{components.card-interactive-hover}`（`--accent` ベタ。50%透過は白面と同化するので使わない）。カーソルは pointer、全域クリック可能に。

### Table

- ヘッダ: `{components.table-header-cell}` — 12px 500 muted、下ヘアライン。**背景は塗らない（面の色のまま）** — ヘアラインとmuted文字で十分区別できる。例外は固定ヘッダ（スクロールで本文と重なる場合）のみで、そのときは surface-muted を敷く。
- 行: `{components.table-row}` — 高さ48px、下ヘアラインのみ、ホバーは `--accent` ベタ（muted 50%は白面と差0.015で見えない）。選択行は `bg-selected-bg` + 内側左2pxのprimaryインジケータ。**ゼブラ縞禁止。**
- 数値・金額・日付カラムは右寄せ + `tabular-nums`。
- 行アクションは右端の `…`（DropdownMenu）に集約。行に露出するボタンは最大1つ。

### Badge（ステータス）

- **`{components.badge-status}`** — 「淡い背景 + 濃い文字」の定型。例（Tailwind直接色を許可する唯一の場面）:
  - 成功: `bg-emerald-500/10 text-emerald-600 dark:text-emerald-400`
  - 警告: `bg-amber-500/15 text-amber-600 dark:text-amber-400`
  - エラー: `bg-red-500/10 text-red-600 dark:text-red-400`
  - 中立: `bg-accent text-accent-foreground`（bg-mutedは白面と差0.03でチップの輪郭が消える）
- ベタ塗りバッジ（濃背景+白文字）は使わない。
- **`{components.avatar}`** — イニシャル表示のプレースホルダやLv.等の無彩色チップは、`muted` ではなく **`{colors.sidebar-accent}`** で塗る。muted(0.97)は白面・サイドバー面のどちらとも明度差が足りず輪郭が消える。原則: **無彩色の小型フィルは置かれる面との明度差0.06以上**。

### Overlay（Dialog / Popover / Toast）

- **`{components.dialog}`** — 角丸16px、shadow-lg、最大幅480px。ボタンは右端が主アクション。破壊確認は主ボタンを destructive に。
- モーダル右上の閉じるボタンは icon-button とし、**ホバーで destructive の淡色（12%透過背景）** にする。アイコン色は foreground を維持し、赤くしない — 「閉じる=編集内容が失われうる」ことは背景色で示し、アイコン自体は通常の閉じる操作として扱う。
- **パネル・タブ切替を含むダイアログは高さを固定する。** 切替のたびに外形サイズが変わるレイアウトは禁止（内容が短いパネルでも外枠を維持し、スクロールはコンテンツ側で行う）。
- **`{components.dialog-settings}`** — 設定など複数セクションを持つモーダルの専用仕様。左にセクションナビ（縦積み・アイコン付き）+ 右にコンテンツ。セクション切替を横並びセグメントタブで行わない。サイズは640×480px・ナビ180pxを基準に内容へ合わせて調整してよいが、定数で指定し切替で外形を変えないこと。詳細は [patterns.md](patterns.md) 12。
- **`{components.popover}`** — 角丸12px、shadow-sm。
- **`{components.toast}`** — 右下。成功は簡潔、エラーは対処法か再試行を含める。
- **浮遊UIの欠け禁止** — Tooltip / DropdownMenu / Popover / SelectContent / DatePicker / Toast / chart tooltip など、通常フローから浮いて表示されるUIは、コンテナ外枠を表示領域内に完全に収める。候補数が多いリストは `max-height` と内部スクロールで閲覧させてよい。端に近い場合は `align="start|end"`、side offset、collision padding、Portal等で内側へ逃がす。モーダル内・スクロール領域内で実装する場合は、親の `overflow` によるクリップを必ず確認する。

### Navigation

- **`{components.sidebar}`** — 幅240px基準、地色 `{colors.sidebar}`、右ヘアライン。項目は ghost ボタン風36px。**ホバーの背景は `--sidebar-accent`**（サイドバーの地色はmuted系のため `--accent` では同化する。ライト0.92/ダーク0.269）。**現在地の背景は `--selected-bg` + ink 文字 + 内側左2pxのprimaryインジケータ**（標準・省略しない）。設定モーダルの左ナビ等、サイドバー型のナビ全てに同じ現在地表現を適用する。
- インジケータは選択背景の内側に置き、コンテナの左端に密着させない。基準は left 6px / top 8px / bottom 8px / width 2px / rounded-full。
- 項目が多い場合（目安10件超）はカテゴリ折りたたみグループにする（開閉chevron・開状態の見出しは `text-foreground`・子項目8pxインデント・状態保存・検索中は全展開）。詳細は [patterns.md](patterns.md) 1。
- ラベルが幅を超える場合は ellipsis で切り、`title` 属性でホバー時に全文を表示する。
- リサイズ可能にする場合は右端にドラッグハンドル（当たり判定4px以上、ホバーで primary の細線表示）を置き、200〜320pxにクランプして保存する。

### スクロールバー

- **`{components.scrollbar}`** — OSデフォルトの太いスクロールバーをアプリ内に露出させない。全スクロール領域に細軸スタイルを適用する:
  - 太さ8px、トラック透明、つまみは `{colors.hairline}` の rounded-full、ホバーで `{colors.ink-muted}`。
  - CSS: `scrollbar-width: thin; scrollbar-color: var(--border) transparent;`（Firefox）+ `::-webkit-scrollbar` 系（Chromium/Safari）の両方を定義する。
- **`{components.page-header}`** — ページタイトル左、主アクション右、下ヘアライン。
- タブの使い分け（役割で固定・混在させない）:
  - **画面・ページレベルの切替**（詳細画面の「概要/履歴/設定」等）→ **下線式**（アクティブ=ink文字+2px下線）
  - **コンテンツ内の表示切替**（2〜4択のビュー切替・期間切替等）→ `{components.segmented-control}` の**セグメント式**
  - セグメントのトラック背景は `--accent`（mutedでは面と同化して見えない）。**ホバーで変化しない静的コントロールの塗りも、面との明度差0.06以上を初期状態で満たすこと。**

### Feedback

- **`{components.skeleton}`** — ローディングの第一選択。実コンテンツと同形状。
- アイコンは **lucide-react**、16px（`size-4`）基準、ストローク幅デフォルト。絵文字をアイコン代用しない。

## Do's and Don'ts

### Do

- shadcn/ui のコンポーネントとセマンティッククラスだけでまず組む
- primary は1画面1主ボタン + 現在地/選択行（淡色+インジケータ） + フォーカスのみ
- 1px ヘアライン + サーフェス段差で階層を作る
- 見出し600/tracking-tight、本文400/14px、数値はtabular-nums
- ライト・ダーク両モードで確認する
- 空状態・ローディング・エラーを必ず実装する（[patterns.md](patterns.md) 7〜9）
- 迷ったら削る（出自となったプロダクトの原典ルールよりも、本文書の規定を優先する）

### Don't

- `bg-blue-500` 等の直接色指定（ステータスバッジの定型を除く）
- 第2のアクセント色、グラデーション、装飾目的のカラフルなアイコン
- カードへのドロップシャドウ、二重ボーダー、2px以上のボーダー
- ピル型ボタン、700以上のウェイト、イタリック、12px未満の文字
- 真っ黒 #000000 の背景
- ゼブラ縞テーブル、プレースホルダのラベル代用、絵文字アイコン
- フォーカスリングの削除
- 「OK/はい」ボタン（[writing.md](writing.md)）
- タブ・パネルの**切替**によって外形サイズが変わるモーダル/カード（切替を持つ要素はサイズを定数指定する。項目の追加・削除などデータの増減で高さが伸縮するのは正常な挙動であり、この禁止の対象外）
- **文書の指定と異なる実装を黙って行うこと**（逸脱する場合は必ず理由を明示して報告する）

## Responsive Behavior

### ブレークポイント

| 名前 | 幅 | 主な変化 |
|---|---|---|
| (base) | 〜639px | 1カラム、サイドバーはSheet、テーブルはカードリスト化 |
| `sm` | 640px | カード 1→2列 |
| `md` | 768px | サイドバー常設表示、テーブル復帰 |
| `lg` | 1024px | カード 2→3列、詳細画面2カラム化 |
| `xl` | 1280px | コンテンツ最大幅到達 |

### 原則

- **モバイルファースト**で書く（ベース=モバイル、`md:` 以降で拡張）。
- タッチターゲット最低40px、モバイルでは44px。
- 複雑なテーブルはモバイルでカードリストに畳む。横スクロールは最終手段。
- ページタイトルはモバイルで 24px → 20px に縮小可。display系は 48px → 32px。
- モーダルはモバイルで全幅（下端シート化も可）。

## Motion

- トランジション **150–200ms / ease-out** 統一。対象は opacity / transform / background-color のみ。
- レイアウトが動く（高さ・幅が変わる）アニメーションは避ける。
- 2回目以降のデータ更新で画面を消さない（既存表示を保って差し替え）。
- `prefers-reduced-motion` を尊重。

## Accessibility（最低ライン）

- テキストコントラスト 4.5:1 以上。ink-muted を本文に使う場合も確保する。
- 全操作がキーボード到達可能。フォーカス順は視覚順。
- アイコンのみのボタンに `aria-label` 必須。
- 色だけで状態を伝えない（アイコンかテキストを併記）。
- 画像に `alt`、フォームコントロールに `<label>` の関連付け。

## Iteration Guide（AIエージェント向け作業手順）

1. 画面を作る前に [patterns.md](patterns.md) で該当パターンを確認する。
2. コンポーネントはフロントマターの `components:` トークン名で参照・実装する。
3. 新しい色・サイズ・角丸が必要に感じたら、まず既存トークンで代替できないか検討する。できない場合のみ tokens.css とこの文書の両方に追加する。
4. 文言は [writing.md](writing.md) の用語集・定型に従う。
5. 実装後、ライト/ダーク両モード + モバイル幅(375px)で確認する。
6. この文書と実装が矛盾したら、この文書が正。文書側が実情に合わない場合は文書を更新してから実装する。
7. **裁量で埋めない。** 文書に該当する規定がない・複数の選択肢が併記されている・仕様同士が矛盾しているように見える場合は、(a) 最も近い既存パターンの構造を流用し、(b) 「文書に規定がないため○○と解釈した」と実装報告で必ず明示する。黙って独自判断で埋めることを禁止する。
8. **「〜に従い」と報告してよいのは、文書の記述どおりに実装した場合のみ。** 一部でも変えた場合は「従った」と書かず、変更点と理由を書く。

## Known Gaps

- チャートの詳細スタイル（軸・凡例・ツールチップ）は最小限の指定のみ。使用色順は tokens.css の `--chart-1`〜`--chart-5`。
- メール・PDF等の非アプリ面のデザインは未定義。
- ネイティブモバイル（React Native等）のコンポーネント対応表は未作成。フロントマターの数値仕様を正として個別に実装する。
- イラスト・写真・ブランドロゴの運用ルールは未定義（必要になった時点で追加）。
