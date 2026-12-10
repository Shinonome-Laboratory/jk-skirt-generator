<div align="center">

<h1>🎀 JK SKIRT GENERATOR <code>JK 格裙生成器</code></h1>

<p><b>Random pleated plaid skirt generator</b> — weaves a twill tartan from a mirrored sett and drapes it into a JK-style pleated skirt, in Chinese, Japanese and English</p>

<p><img src="https://img.shields.io/badge/build-none%20·%20single%20HTML-e34f26" alt="single HTML"> <img src="https://img.shields.io/badge/frontend-Vanilla%20JS-c9a400" alt="frontend Vanilla JS"> <img src="https://img.shields.io/badge/render-Canvas%202D-6e6597" alt="render Canvas 2D"> <img src="https://img.shields.io/badge/deploy-GitHub%20Pages-222222" alt="deploy GitHub Pages"> <img src="https://img.shields.io/badge/i18n-中文%20%7C%20日本語%20%7C%20English-2ea44f" alt="i18n 中文 | 日本語 | English"> <img src="https://img.shields.io/badge/dependencies-0-b3263e" alt="dependencies 0"></p>

<p><a href="https://github.com/Shinonome-Laboratory/jk-skirt-generator/actions/workflows/deploy.yml"><img src="https://github.com/Shinonome-Laboratory/jk-skirt-generator/actions/workflows/deploy.yml/badge.svg" alt="deploy"></a>
<a href="https://shinonome-laboratory.github.io/jk-skirt-generator/"><img src="https://img.shields.io/badge/live-shinonome--laboratory.github.io%2Fjk--skirt--generator-ff4d6d" alt="live page"></a></p>

<img src="docs/preview.jpg" alt="JK 格裙生成器 screenshot" width="820">

</div>

<details open>
<summary><h3>🇨🇳 中文</h3></summary>

### 简介

JK 格裙生成器会随机织出一条百褶格裙：先按色序织一块斜纹格布，再裁成百褶裙画出来，并起一个名字。每条裙子都可以继续调整，喜欢的收进衣柜，或下载成图片、无缝布样和 JSON。

- **一键随机**：配色、色序、褶数、裙长和名字一起随机。按空格键也可以。
- **随机配色**：除了 8 组预设，还能随时生成一组新配色，按深底或浅底的思路搭出底色、辅色、深色、浅色线和点缀线。
- **逐根纱线织出来**：色序镜像成对称格，经纬纱按 2/2 斜纹交织，不是贴现成图片。
- **全部可调**：8 组预设配色加随机配色、色序逐条编辑、褶数、裙长、格子大小、斜纹 / 平纹。
- **三种语言**：右上角切换中文、日本語、English，名字和配色名也跟着换。
- **可下载**：图片、无缝布样、单条裙子 JSON、整个衣柜 JSON，JSON 可以导回来。
- **零依赖**：整个应用是一个 `index.html`，没有构建步骤。

### 页面模块

| 模块 | 内容 |
|---|---|
| 预览 | 大幅百褶裙预览，左上角吊牌显示名字、裙长、褶数和用到的颜色 |
| 操作 | 随机一条、同配色换格子、上一条（最多撤回 30 步）、收进衣柜 |
| 名字 | 自动起名或自己改，自动名字在三种语言下各有译名 |
| 配色 | 预设：奶青、藏青、酒红、樱粉、抹茶、焦糖、雾紫、灰调；“随机配色”每点一次生成一组新配色。下方开关打开时，“随机一条”约七成概率使用新生成的配色 |
| 色序 | 每条线的颜色和线数（1–48），可增删，最多 24 条；可复制成文字 |
| 版型 | 褶数 12–32，裙长 39 / 42 / 45 / 48 cm，格子大小 50%–180%，斜纹开关 |
| 下载 | 图片 PNG、无缝布样 PNG、这条裙子 JSON |
| 我的衣柜 | 收藏的裙子按裙摆叠放，点击换上；导出 / 导入 JSON |

### 织布与绘制

1. **色序展开**：色序是半个循环，例如 `A 32 / B 4 / C 16`。程序把它镜像成 `A B C B`，展开成逐根纱线的颜色，得到左右对称的格子。
2. **交织**：经纱和纬纱逐像素交织。斜纹为 2/2，`(x + y) mod 4 < 2` 时露出经纱，否则露出纬纱；平纹为 1/1。每根纱线边缘略暗，并加一点噪点，看起来像布。
3. **裁成百褶**：布样平铺到每一道褶上。每道褶按裙摆张开的方向倾斜，并错开一点相位，模拟折进去的布。
4. **明暗**：每道褶从左到右叠加明暗，整条裙子叠加圆柱明暗，再画腰头、侧扣、裙摆弧线和地面阴影。

### 下载与导入

| 按钮 | 文件 | 内容 |
|---|---|---|
| 图片 PNG | `jk-skirt-<名字>.png` | 900 × 1125 竖版图，带名字、裙长、褶数 |
| 无缝布样 PNG | `jk-skirt-<名字>.swatch.png` | 一个完整循环的布样（至少 512 px），四边可无缝拼接，可当壁纸或 3D 材质 |
| 这条裙子 JSON | `jk-skirt-<名字>.json` | 当前裙子的全部参数 |
| 导出衣柜 | `jk-skirt-closet.json` | 衣柜里的全部裙子 |
| 导入 JSON | — | 接受以上两种 JSON，导入的裙子放在衣柜最前面 |

图片和布样会先在弹窗里预览，点“下载”保存；手机上也可以长按图片保存。

JSON 格式：

```json
{
  "app": "jk-skirt-generator",
  "version": 2,
  "skirt": {
    "name": "",
    "nk": [11, 5],
    "title": "可可书签",
    "pal": "navy",
    "sett": [{ "c": "#1f2a44", "w": 36 }, { "c": "#c9a14a", "w": 3 }],
    "pleats": 16,
    "len": 42,
    "scale": 1.13,
    "twill": true
  }
}
```

- `name` 是自己改过的名字，留空则用 `nk` 指向的自动名字，切换语言时会跟着翻译。`title` 只是导出时显示的名字，导入时不读取。
- `pal` 是预设配色的 id，随机配色为 `rand`，此时 `cust` 保存那 5 个颜色。
- `sett` 是半个循环的色序，`c` 为颜色，`w` 为线数。
- 导入时逐项校验：颜色必须是 `#rrggbb`，线数限制在 1–48，其他数值超出范围会被截断。

### 快速开始

**在线使用**：https://shinonome-laboratory.github.io/jk-skirt-generator/

**部署自己的一份**

1. Fork 本仓库（免费版 GitHub Pages 需要公开仓库）。
2. **Settings → Pages → Source** 选择 **GitHub Actions**。
3. 推送到 `main`，或在 **Actions → deploy → Run workflow** 手动运行。

**本地运行**：直接用浏览器打开 `index.html`。下载功能需要浏览器允许下载；也可以起一个本地服务器：

```bash
python3 -m http.server 8000   # 打开 http://localhost:8000
```

### 自定义

都在 `index.html` 的 `<script>` 开头：

| 常量 | 内容 |
|---|---|
| `PAL` | 预设配色：每组 5 个颜色，依次是底色、辅色、深色、浅色线、点缀线，加三种语言的名字 |
| `randPal()` | 随机配色的生成规则：随机主色相，约 45% 深底、55% 浅底，点缀色取对比色或邻近色 |
| `NA` / `NB` | 名字的前半和后半，每项是 `[中文, 日本語, English]` |
| `LENS` | 可选裙长（cm） |
| `T` | 界面文案，每项是 `[中文, 日本語, English]` |

### 目录结构

```
index.html                    整个应用：文案、配色、织布、绘制、衣柜、下载
docs/preview.jpg              README 截图
.github/workflows/deploy.yml  推送到 main 后部署到 GitHub Pages
.nojekyll                     让 Pages 原样发布文件
```

### 局限与声明

- 绘制是正面的示意图，不是布料物理模拟：格子不会随裙摆真正展开，褶子之间的错位是近似的。
- 衣柜保存在浏览器的 localStorage 里，换浏览器、换设备或清除网站数据会丢失。需要备份请用“导出衣柜”。
- 屏幕颜色和实际布料会有差异。
- 配色和名字都是随机组合的原创内容，与任何品牌的格裙款式无关。

</details>

<details>
<summary><h3>🇬🇧 English</h3></summary>

### Overview

JK Skirt Generator weaves a random pleated plaid skirt: it first weaves a twill plaid from a sett, then cuts it into a pleated skirt, draws it and gives it a name. You can keep tweaking any skirt, save the ones you like to a closet, or download them as an image, a seamless swatch or JSON.

- **One-click random**: palette, sett, pleats, length and name are randomised together. Space works too.
- **Random palettes**: besides the 8 presets, generate a fresh palette at any time, built as a dark-ground or light-ground scheme of ground, support, dark, light line and accent line.
- **Woven thread by thread**: the sett is mirrored into a symmetric plaid and warp and weft are interlaced in a 2/2 twill. No stock images.
- **Everything adjustable**: 8 preset palettes plus random palettes, per-stripe sett editing, pleats, length, plaid scale, twill or plain weave.
- **Three languages**: switch between 中文, 日本語 and English at the top right; skirt names and palette names switch too.
- **Downloads**: image, seamless swatch, single-skirt JSON and whole-closet JSON. JSON can be imported back.
- **Zero dependencies**: the whole app is one `index.html` with no build step.

### Page sections

| Section | Contents |
|---|---|
| Preview | Large pleated skirt; the tag at top left shows the name, length, pleats and colours used |
| Actions | Random, new plaid with the same colours, undo (up to 30 steps), save to closet |
| Name | Auto-generated or your own; auto names have a translation in each language |
| Palette | Presets: Milk blue, Navy, Wine, Sakura, Matcha, Caramel, Lilac, Grey. “Random palette” makes a new one on every click. With the switch below on, “Random” uses a newly generated palette about 70% of the time |
| Sett | Colour and thread count (1–48) per stripe, add or remove, up to 24 stripes; copy as text |
| Cut | Pleats 12–32, length 39 / 42 / 45 / 48 cm, plaid scale 50%–180%, twill toggle |
| Download | Image PNG, seamless swatch PNG, this skirt as JSON |
| My closet | Saved skirts stacked by their hems; tap to put one on; export / import JSON |

### Weaving and drawing

1. **Expand the sett**: the sett is a half repeat, e.g. `A 32 / B 4 / C 16`. It is mirrored into `A B C B` and expanded into one colour per thread, giving a symmetric plaid.
2. **Interlace**: warp and weft are interlaced per pixel. In 2/2 twill the warp shows when `(x + y) mod 4 < 2`, otherwise the weft; plain weave is 1/1. Thread edges are slightly darker and a little noise is added so it reads as cloth.
3. **Cut into pleats**: the swatch is tiled onto each pleat, skewed along the flare of the hem and shifted in phase to suggest the fabric folded inside.
4. **Shade**: each pleat gets a left-to-right shade, the whole skirt a cylindrical shade, then the waistband, side button, curved hem and floor shadow are drawn.

### Downloads and import

| Button | File | Contents |
|---|---|---|
| Image PNG | `jk-skirt-<name>.png` | 900 × 1125 portrait with the name, length and pleats |
| Seamless swatch PNG | `jk-skirt-<name>.swatch.png` | One full repeat (at least 512 px) that tiles seamlessly; use it as a wallpaper or 3D texture |
| This skirt JSON | `jk-skirt-<name>.json` | Every parameter of the current skirt |
| Export closet | `jk-skirt-closet.json` | Every skirt in the closet |
| Import JSON | — | Accepts both JSON files above; imported skirts go to the front of the closet |

Images and swatches open in a preview first; press Download to save, or long-press the image on a phone.

In the JSON, `name` is a name you typed; when it is empty the auto name at `nk` is used and follows the language. `title` is only the displayed name at export time and is ignored on import. `pal` is a preset id, or `rand` for a random palette, in which case `cust` holds its 5 colours. `sett` is the half repeat, `c` the colour and `w` the thread count. Import validates every field: colours must be `#rrggbb`, thread counts are clamped to 1–48 and other out-of-range values are clamped.

### Getting started

**Live**: https://shinonome-laboratory.github.io/jk-skirt-generator/

**Deploy your own copy**

1. Fork this repository (GitHub Pages on the free plan needs a public repository).
2. Set **Settings → Pages → Source** to **GitHub Actions**.
3. Push to `main`, or run **Actions → deploy → Run workflow**.

**Run locally**: open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000   # then open http://localhost:8000
```

### Customising

All at the top of the `<script>` in `index.html`:

| Constant | Contents |
|---|---|
| `PAL` | Preset palettes: 5 colours each (ground, support, dark, light line, accent line) plus names in three languages |
| `randPal()` | Random palette rules: random base hue, about 45% dark ground and 55% light ground, accent from a contrasting or neighbouring hue |
| `NA` / `NB` | First and second halves of names, each `[中文, 日本語, English]` |
| `LENS` | Available lengths (cm) |
| `T` | UI strings, each `[中文, 日本語, English]` |

### Project layout

```
index.html                    The whole app: strings, palettes, weaving, drawing, closet, downloads
docs/preview.jpg              README screenshot
.github/workflows/deploy.yml  Deploys to GitHub Pages on push to main
.nojekyll                     Publishes files as they are
```

### Limitations and disclaimer

- The drawing is a front-view illustration, not a cloth simulation: the plaid does not truly spread with the hem and the offset between pleats is approximate.
- The closet lives in the browser's localStorage and is lost when you switch browser or device or clear site data. Use Export closet to back it up.
- On-screen colours differ from real fabric.
- Palettes and names are original random combinations and are not tied to any brand's skirt designs.

</details>

<details>
<summary><h3>🇯🇵 日本語</h3></summary>

### 概要

JK チェックスカートメーカーは、ランダムにプリーツのチェックスカートを織ります。まずセットから綾織りのチェック生地を織り、それをプリーツスカートに仕立てて描き、名前を付けます。どのスカートもさらに調整でき、気に入ったものはクローゼットに保存したり、画像・シームレスな生地タイル・JSON としてダウンロードしたりできます。

- **ワンクリックでランダム**：配色・セット・プリーツ・丈・名前をまとめてランダムに。スペースキーでも可。
- **ランダム配色**：プリセット 8 種のほか、いつでも新しい配色を作れます。濃い地色か淡い地色の方針で、地色・サブ・濃色・淡色ライン・アクセントラインを組み合わせます。
- **糸 1 本ずつ織る**：セットをミラーして左右対称にし、経糸と緯糸を 2/2 綾織りで交差させます。既製画像は使いません。
- **すべて調整可能**：プリセット配色 8 種とランダム配色、ラインごとのセット編集、プリーツ数、丈、柄の大きさ、綾織り／平織り。
- **3 言語**：右上で中文・日本語・English を切り替え。スカート名と配色名も切り替わります。
- **ダウンロード**：画像、生地タイル、スカート 1 枚の JSON、クローゼット全体の JSON。JSON は読み込み直せます。
- **依存ゼロ**：アプリ全体が `index.html` 1 枚で、ビルド不要です。

### 画面構成

| セクション | 内容 |
|---|---|
| プレビュー | 大きなプリーツスカート。左上のタグに名前・丈・プリーツ数・使った色 |
| 操作 | ランダム、同じ配色で柄替え、戻る（最大 30 手）、クローゼットへ |
| 名前 | 自動命名または自由入力。自動の名前は各言語に訳があります |
| 配色 | プリセット：ミルクブルー、紺、ワインレッド、桜ピンク、抹茶、キャラメル、霞むらさき、グレー。「ランダム配色」は押すたびに新しい配色を作ります。下のスイッチがオンのとき、「ランダム」は約 7 割の確率で新しく作った配色を使います |
| セット | ラインごとの色と本数（1–48）、追加・削除、最大 24 本。テキストでコピー可 |
| 型 | プリーツ 12–32、丈 39 / 42 / 45 / 48 cm、柄の大きさ 50%–180%、綾織りの切り替え |
| ダウンロード | 画像 PNG、生地タイル PNG、このスカートの JSON |
| マイクローゼット | 保存したスカートを裾で重ねて表示。タップで着替え、JSON の書き出し・読み込み |

### 織りと描画

1. **セットの展開**：セットは半リピート（例 `A 32 / B 4 / C 16`）。`A B C B` にミラーして糸 1 本ごとの色に展開し、左右対称のチェックにします。
2. **交差**：経糸と緯糸をピクセル単位で交差させます。2/2 綾織りでは `(x + y) mod 4 < 2` のとき経糸、それ以外は緯糸が見えます。平織りは 1/1。糸の境目をわずかに暗くし、ノイズを少し加えて布らしくします。
3. **プリーツに仕立てる**：生地を各プリーツに敷き詰め、裾の広がりに沿って傾け、位相を少しずらして折り込まれた布を表現します。
4. **陰影**：プリーツごとに左右の陰影、スカート全体に円柱状の陰影を重ね、ウエスト、サイドボタン、裾のカーブ、床の影を描きます。

### ダウンロードと読み込み

| ボタン | ファイル | 内容 |
|---|---|---|
| 画像 PNG | `jk-skirt-<名前>.png` | 900 × 1125 の縦長画像。名前・丈・プリーツ数入り |
| 生地タイル PNG | `jk-skirt-<名前>.swatch.png` | 1 リピート分（512 px 以上）、継ぎ目なく並べられます。壁紙や 3D テクスチャに |
| このスカート JSON | `jk-skirt-<名前>.json` | 現在のスカートの全パラメータ |
| クローゼットを書き出す | `jk-skirt-closet.json` | クローゼット内の全スカート |
| JSON を読み込む | — | 上記 2 種の JSON に対応。読み込んだスカートはクローゼットの先頭へ |

画像と生地タイルはまずプレビューを表示し、「ダウンロード」で保存します。スマートフォンでは画像の長押しでも保存できます。

JSON の `name` は自分で付けた名前で、空のときは `nk` が指す自動の名前を使い、言語に合わせて切り替わります。`title` は書き出し時の表示名で、読み込み時には使いません。`pal` はプリセットの ID で、ランダム配色は `rand`、その 5 色は `cust` に入ります。`sett` は半リピートで、`c` が色、`w` が本数です。読み込み時は全項目を検証します：色は `#rrggbb` 形式のみ、本数は 1–48 に収め、その他の範囲外の値も切り詰めます。

### はじめかた

**公開ページ**：https://shinonome-laboratory.github.io/jk-skirt-generator/

**自分の環境にデプロイ**

1. このリポジトリを Fork します（無料プランの GitHub Pages は公開リポジトリが必要です）。
2. **Settings → Pages → Source** を **GitHub Actions** にします。
3. `main` に push するか、**Actions → deploy → Run workflow** を手動で実行します。

**ローカルで動かす**：`index.html` をブラウザで開くか、フォルダを配信します。

```bash
python3 -m http.server 8000   # http://localhost:8000 を開く
```

### カスタマイズ

すべて `index.html` の `<script>` の冒頭にあります。

| 定数 | 内容 |
|---|---|
| `PAL` | プリセット配色：各 5 色（地色、サブ、濃色、淡色ライン、アクセントライン）と 3 言語の名前 |
| `randPal()` | ランダム配色のルール：基本の色相はランダム、約 45% が濃い地色・55% が淡い地色、アクセントは補色系か近い色相 |
| `NA` / `NB` | 名前の前半と後半。各項目は `[中文, 日本語, English]` |
| `LENS` | 選べる丈（cm） |
| `T` | UI の文言。各項目は `[中文, 日本語, English]` |

### ディレクトリ構成

```
index.html                    アプリ本体：文言、配色、織り、描画、クローゼット、ダウンロード
docs/preview.jpg              README 用スクリーンショット
.github/workflows/deploy.yml  main への push で GitHub Pages にデプロイ
.nojekyll                     Pages でファイルをそのまま公開
```

### 制約と免責

- 描画は正面からのイラストで、布の物理シミュレーションではありません。チェックは裾に合わせて実際に広がらず、プリーツ間のずれも近似です。
- クローゼットはブラウザの localStorage に保存され、ブラウザや端末の変更、サイトデータの削除で消えます。バックアップには「クローゼットを書き出す」を使ってください。
- 画面の色と実際の生地の色は異なります。
- 配色と名前はランダムに組み合わせたオリジナルで、特定ブランドのスカートの柄とは関係ありません。

</details>
