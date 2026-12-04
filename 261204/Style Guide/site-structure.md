# Website Structure / Webサイト構成

This document describes the structure shown in the supplied wireframes for the two-page site. The customer’s latest email takes precedence where the wireframe labels differ: use the navigation labels “トップ”, “人気のパン”, “お店について”, and “ご予約”; the reservation item links to the form; do not show a phone number.

このドキュメントは、提供されたワイヤーフレームをもとに2ページのサイト構成をまとめたものです。ワイヤーフレームの表記と異なる場合は、お客様の最新メールを優先し、ナビは「トップ」「人気のパン」「お店について」「ご予約」とします。「ご予約」はフォームへ移動させ、電話番号は表示しません。

## Shared Structure / 共通構成

### Header / ヘッダー

- Shop name at the left; navigation at the right. / 左に店名、右にナビ。
- Keep the header fixed at the top. / ヘッダーを上部に固定。
- Navigation: Top, Popular Breads, About the Shop, Reservations. / ナビ：「トップ」「人気のパン」「お店について」「ご予約」。
- Style the Reservations item as a button linking to the reservation form. / 「ご予約」はボタン風にして予約フォームへリンク。
- Mark the current page’s navigation link with `--current` and a different color. / 現在のページのナビに`--current`を付け、色を変える。

### Footer / フッター

- Use the same footer on both pages. / 2ページで同じフッターを使う。
- Arrange it in 3 columns: shop name, shop information, and page links. / 3列に配置：店名・店舗情報・ページリンク。
- Put the copyright line centered at the bottom. / 最下部中央に著作権表記。
- Do not include a phone number, following the customer’s latest email. / お客様の最新メールに従い、電話番号は掲載しない。

## Home Page: `index.html` / トップページ

Use this section order:

1. **Main visual / メインビジュアル** — two columns: left-aligned heading, description, and button on the left; a colored square or block on the right. / 2列構成：左に左寄せの見出し・説明・ボタン、右に色の四角またはブロック。
2. **Popular breads / 人気のパン** — section heading and 3 cards. Put the “人気” badge at the top-left of the croissant card and use the accent-colored frame for that card. / 見出しとカード3枚。「人気」バッジはクロワッサンの左上に配置し、そのカードにアクセント色の枠を付ける。
3. **Customer voices / お客様の声** — 3 columns; place each speaker’s attribution at the lower right. / 3列で配置し、各コメントの話者表記を右下に置く。
4. **Notices and FAQ / お知らせ・よくある質問** — side-by-side 2-column layout. Show 3 notices with dates on the left, newest first; show 3 expandable FAQ items. / 横並びの2列。お知らせは日付を左にして3件を新しい順に表示し、FAQは開閉式で3件表示。
5. **Reservation form / 予約フォーム** — name, email, purpose selector, message, and submit button. The header’s Reservations button moves to this section. / お名前・メール・用件の選択欄・メッセージ・送信ボタンを配置。ヘッダーの「ご予約」からこのセクションへ移動。

## About Page: `about.html` / お店についてページ

Use this section order:

1. **Page title band / ページ名の帯** — left-aligned “お店について” title and a short introduction. Match the shared header and footer used on the home page. / 左寄せの「お店について」と短い紹介文を帯状の領域に配置。ヘッダーとフッターはトップページと共通。
2. **Bread class prices / パン教室の料金** — centered section heading and a table with item names on the left and prices aligned right. Include the monthly plan as the last row. / 中央に見出しを置き、左に項目名、右に料金を揃えた表を配置。マンスリープランを最後の行に追加。
3. **Staff / スタッフ** — 2-column layout with text-only staff cards; do not use portraits or other images. / 2列のテキスト中心のスタッフカード。人物写真などの画像は使わない。
4. **Access / アクセス** — centered section heading and a table for address, nearest station, business hours, and closed day. / 中央に見出しを置き、住所・最寄り駅・営業時間・定休日を表で表示。
5. **Shared footer / 共通フッター** — use the same three-column footer and centered copyright line as the home page. / トップページと同じ3列のフッターと、中央の著作権表記。

## Responsive Behavior / レスポンシブ対応

- Keep multi-column sections side by side on wide screens and wrap them into fewer columns on narrow screens. / 広い画面では複数列、狭い画面では列数を減らして折り返す。
- Ensure headings reached by in-page navigation are not hidden behind the fixed header. / ページ内リンクで移動した見出しが固定ヘッダーに隠れないようにする。
