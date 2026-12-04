# Coding Rules / コーディングルール

## English

1. Do not use JavaScript.
2. Do not use external files (such as Google Fonts or CDNs) or images.
3. Do not use the `style` attribute, `!important`, or `<br>`.
4. Define colors with CSS variables in `:root`. Put color codes only inside `:root`; elsewhere, use variables such as `var(--main)`.
5. Use only one class in each selector. Selectors such as `.card h3` and `header` are not allowed. Exceptions: `:hover`, `*`, `html`, `body`, and `:root` are allowed.
6. Write all class names using BEM.
7. Mark the navigation item for the current page with `--current`.
8. When navigating to a section, make sure its heading is not hidden behind the header.
9. On narrow screens, wrap horizontal layouts onto multiple lines.

## 日本語

1. JavaScriptは使わない。
2. 外部ファイル（Google Fonts・CDNなど）と画像は使わない。
3. `style`属性・`!important`・`<br>`は使わない。
4. 色は`:root`のCSS変数で指定する。色コードは`:root`の中だけで使い、それ以外では`var(--main)`のような変数を使う。
5. セレクタはclassを1つだけ使う。`.card h3`や`header`は不可。ただし、`:hover`・`*`・`html`・`body`・`:root`は可。
6. class名はすべてBEMで書く。
7. 今いるページのナビには`--current`を付ける。
8. 移動したとき、見出しがヘッダーに隠れないようにする。
9. 狭い画面では横並びを折り返す。
