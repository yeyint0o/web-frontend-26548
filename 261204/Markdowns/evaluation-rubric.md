# Evaluation Rubric / 評価基準

> The images describe this as a 100-point evaluation. The point values visible in the provided images add up to 75 (30 + 25 + 15 + 5).
>
> 画像では100点満点とされていますが、提供された画像に表示されている配点の合計は75点（30 + 25 + 15 + 5）です。

## 1. Coding Rules / 規約 — 30 points / 30点

| Criterion / 項目 | Points / 点 |
|---|---:|
| JavaScript is not used. / JavaScriptを使っていない | 4 |
| No external files or images are loaded. / 外部ファイル・画像を読み込んでいない | 4 |
| The `style` attribute, `!important`, and `<br>` are not used. / `style`属性・`!important`・`<br>`を使っていない | 3 |
| Colors are organized as CSS variables in `:root`. / 色は`:root`のCSS変数にまとめている | 4 |
| Each selector uses only one class. / セレクタはclass 1つで書いている | 5 |
| All classes follow BEM. / classが全部BEMの形 | 3 |
| The current page's navigation item has `--current`. / 今いるページのナビに`--current`が付いている | 3 |
| Headings are not hidden behind the header when navigating (for example, use `scroll-padding-top`). / 見出しがヘッダーに隠れない（`scroll-padding-top`など） | 2 |
| Layouts wrap on narrow screens (for example, use `flex-wrap`). / 狭いときに折り返す（`flex-wrap`など） | 2 |

## 2. Requested Content / 依頼書の内容 — 25 points / 25点

| Criterion / 項目 | Points / 点 |
|---|---:|
| Both pages have navigation for “Top,” “Popular Breads,” “About the Shop,” and “Reservations.” / ナビが「トップ・人気のパン・お店について・ご予約」の4つ（2ページとも） | 5 |
| No phone number is included. / 電話番号をのせていない | 5 |
| “Croissant” is included in the popular breads. / 「人気」に「クロワッサン」が付いている | 5 |
| Bread class pricing includes “Monthly (4 sessions).” / パン教室の料金に「マンスリー（月4回）」がある | 5 |
| Notices are ordered newest first. / お知らせが新しい順 | 5 |

## 3. Requested Content Details / 依頼書の内容 — 25 points / 25点

| Criterion / 項目 | Points / 点 |
|---|---:|
| The `<title>` matches the request on both pages. / `<title>`が依頼書のとおり（2ページ） | 2 |
| Both pages load `css/style.css` and use `lang="ja"`. / 2ページとも`css/style.css`を読み込み、`lang="ja"` | 2 |
| The header stays at the top, and a button moves to the form. / ヘッダーが上に残り、ボタンでフォームへ移動する | 3 |
| Popular breads: 3 items, text as requested; “Popular” is a Modifier positioned absolutely. / 人気のパン：3枚・文言どおり。「人気」はModifierとし、`position: absolute` | 3 |
| Customer voices: 3 entries, with text as requested. / お客様の声：3つ・文言どおり | 2 |
| Notices: 3 entries using `<time datetime>`. / お知らせ：3つ・`<time datetime>`の形 | 3 |
| FAQ: 3 entries using `<details>` and `<summary>`. / よくある質問：`<details>`と`<summary>`で3つ | 3 |
| Form has an email field, a select with 3 options, a message field, and a send button; each label matches its input `id`. / フォーム：メール欄・選択欄（3つ）・メッセージ・送信。labelとidが合っている | 3 |
| About the shop includes an introduction, price table, staff, and access table. / お店について：紹介文・料金の表・スタッフ・アクセスの表 | 3 |
| Footer includes address, nearest station, and © on both pages. / フッター：住所・最寄り駅・©（2ページとも） | 1 |

## 4. Design Matching / デザインカンプどおり — 15 points / 15点

| Criterion / 項目 | Points / 点 |
|---|---:|
| Header: shop name on the left, navigation on the right, and only the last item styled as a button. / ヘッダー：店名が左・ナビが右、最後の1つだけボタンの形 | 2 |
| Main visual: two columns, left-aligned text on the left, and a colored square on the right. / メインビジュアル：2列、左に文字（左寄せ）・右に色の四角 | 2 |
| “Popular” badge is at the top-left of each card. / 「人気」のバッジがカードの左上 | 2 |
| Customer voices use 3 columns, with each speaker's name at the bottom-right. / お客様の声：3列、だれの声かが右下 | 2 |
| Notices and FAQ are side by side in 2 columns, with dates on the left. / お知らせとよくある質問が横に2列、日付が左 | 2 |
| Footer: 3 columns, with © centered at the bottom. / フッター：3列＋いちばん下に©（中央） | 2 |
| About the shop: page-title band aligned left, prices aligned right, and staff arranged in 3 columns. / お店について：ページ名の帯（左寄せ）、値段が右寄せ、スタッフが3列 | 3 |

## 5. Submission / 提出 — 5 points / 5点

| Criterion / 項目 | Points / 点 |
|---|---:|
| The dated folder contains `index.html`, `about.html`, and `css/style.css`. / 日付フォルダに`index.html`・`about.html`・`css/style.css`がある | 2 |
| There are at least 3 commits per section in the Git history. / 区切りごとのコミットが3回以上ある（GitHubの履歴） | 3 |

## Scoring Note / 配点について

The introductory note says the score is out of 100 and that each item receives full points when done and 0 when not done. However, the visible category totals are 30, 25, 15, and 5, which sum to 75. Confirm whether any criteria worth the remaining 25 points are missing from the images.

冒頭には100点満点とあり、各項目はできていれば満点、できていなければ0点で採点すると説明されています。一方、画像に表示されたカテゴリの合計は30・25・15・5点で、合計75点です。残り25点分の項目が画像から抜けていないか確認してください。
