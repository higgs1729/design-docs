# Design Docs — AIエージェント向けエントリポイント

このリポジトリは、アプリ開発時にAIエージェントが参照する**統一UI/デザインシステム文書**である。
UIを実装・生成するときは、必ず以下のルールと文書に従うこと。

## 絶対ルール（要約）

1. **土台は React + Tailwind CSS + shadcn/ui。** UIコンポーネントは自作せず、まず shadcn/ui のコンポーネントを使う。
2. **色はセマンティックトークンのみ使用する。** `bg-primary` `text-muted-foreground` など。`bg-blue-500` のような直接色指定は禁止（唯一の例外は DESIGN.md のステータスバッジ定型）。トークン定義は [tokens.css](tokens.css)。
3. **アクセントカラーはインディゴ1色。** 装飾目的で第2のアクセント色を追加しない。
4. **階層は影ではなくボーダーとサーフェスで表現する。** 大きなドロップシャドウ禁止。1pxの `border` とサーフェス段差（canvas / card / sidebar 等、DESIGN.mdの対応表参照）で奥行きを出す。
5. **ライト/ダークモード両対応が必須。** テーマ既定値は、ブラウザ/OS設定を取得できる場合は「システム」、取得できない場合はダーク。
6. **選択・現在地の背景は `--selected-bg` 専用色を使う。** `bg-primary/10` 等のprimary透過に戻さない。primaryは左インジケータに使う。
7. **説明は必要最低限。** 見て推測できる説明文は置かず、色・状態・アイコン・短いラベルで伝える。意味が曖昧な短語だけツールチップで補う。
8. **浮遊UIは欠けさせない。** Tooltip / DropdownMenu / Popover / SelectContent / Toast 等は表示領域内に収める。長いリストは内部スクロール可。
9. **禁止事項は [DESIGN.md](DESIGN.md) の Do/Don't を参照。** 迷ったら「削る」方を選ぶ。

## 文書構成

| ファイル | 内容 | いつ読むか |
|---|---|---|
| [DESIGN.md](DESIGN.md) | デザイン原則・トークン・コンポーネント規約・Do/Don't | UIを作る前に必ず |
| [tokens.css](tokens.css) | コピペ可能なCSS変数（shadcn/ui形式、light+dark） | プロジェクト初期設定時 |
| [patterns.md](patterns.md) | 画面パターン（フォーム、一覧、ダッシュボード、空状態、エラー等） | 該当する画面を作るとき |
| [writing.md](writing.md) | UIテキストのトーン・日本語表記ルール | ラベルや文言を書くとき |


---

# 以下このシステムの背景
# このシステムの出自

Linear・Vercel・Stripe・Notion という、業界で評価されているプロダクトUIの共通項を合成したもの。
「ミニマル・ニュートラル基調・インディゴアクセント・ヘアラインボーダー・タイトなタイポグラフィ」が核。
判断に迷ったときの基準は常に本体文書（DESIGN.md）であり、外部プロダクトの原典ルールをそのまま採用しないこと。

# 対象プラットフォーム

現在は Web（React + Tailwind + shadcn/ui）が対象。
トークン（色・余白・角丸・タイポスケール）はプラットフォーム非依存で定義してあるため、
将来モバイル（React Native / Expo 等）に展開する際も DESIGN.md の値をそのまま流用すること。

---
# 新規プロジェクトへの導入テンプレート（AIでなくユーザーへの指示）

新しいアプリのプロジェクトを作るときは、そのプロジェクトの CLAUDE.md に以下を貼る。
「参照しろ」だけでは tokens.css の反映などの作業手順が曖昧になるため、手順まで明記してある。

## React + Tailwind + shadcn/ui のプロジェクト（標準）

```markdown
## デザインシステム（必須）

UIは C:\Users\tomoy\Desktop\design-docs の統一デザインシステムに従う。
（以下、design-docs = C:\Users\tomoy\Desktop\design-docs。設置場所を変えた場合はこの1行を書き換える）

1. UI実装の前に必ず design-docs\CLAUDE.md と design-docs\DESIGN.md を読むこと
2. プロジェクト初期化時（shadcn init 後）:
   - design-docs\tokens.css の :root / .dark ブロックで globals.css の同ブロックを上書き
   - design-docs\tokens.css 末尾コメントの7行を globals.css の @theme inline 内に追記
3. 画面を作るときは design-docs\patterns.md の該当パターン、
   文言は design-docs\writing.md に従うこと
4. 文書に規定がない・曖昧な場合は、独自判断で埋めず
   「規定がないため○○と解釈した」と報告すること（DESIGN.md Iteration Guide 7・8）
```

## shadcn/ui を使わないプロジェクト（素のHTML/CSS、Vue、React Native 等）

```markdown
## デザインシステム（必須）

UIは C:\Users\tomoy\Desktop\design-docs の統一デザインシステムに従う。
（以下、design-docs = C:\Users\tomoy\Desktop\design-docs。設置場所を変えた場合はこの1行を書き換える）

1. UI実装の前に必ず design-docs\DESIGN.md を読むこと
2. 見た目は DESIGN.md フロントマターの colors / typography / rounded / spacing /
   components の数値仕様に従って実装する
   - Web系: design-docs\tokens.css の CSS変数をそのまま取り込む
   - 非Web(React Native等): DESIGN.md フロントマターの hex 近似値を使う
3. shadcn/ui が無い環境なので、コンポーネントの挙動（キーボード操作・フォーカス・
   ARIA・Escで閉じる等）も DESIGN.md の Accessibility 節を満たすよう自前で実装すること
4. 画面パターンは design-docs\patterns.md、文言は design-docs\writing.md、
   規定がない場合は解釈を明示報告（DESIGN.md Iteration Guide 7・8）
```
