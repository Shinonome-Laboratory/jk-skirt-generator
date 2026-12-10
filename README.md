# JK 格裙生成器

[![deploy](https://github.com/Shinonome-Laboratory/jk-skirt-generator/actions/workflows/deploy.yml/badge.svg)](https://github.com/Shinonome-Laboratory/jk-skirt-generator/actions/workflows/deploy.yml)

**在线使用：https://shinonome-laboratory.github.io/jk-skirt-generator/**

随机织一条 JK 百褶格裙。每条裙子都有自己的名字、配色和色序，可以继续调整，喜欢的收进衣柜。

[中文](#中文) · [English](#english) · [日本語](#日本語)

## 中文

### 功能

- **随机一条**：随机配色、色序、褶数和裙长，再起一个名字。按空格键也可以。
- **同配色换格子**：保留配色，只换格子的排列。
- **配色**：8 组预设（奶青、藏青、酒红、樱粉、抹茶、焦糖、雾紫、灰调）。
- **色序编辑**：逐条改颜色和线数，可以增删。色序是半个循环，会自动镜像成对称格。
- **版型**：褶数 12–32，裙长 39 / 42 / 45 / 48 cm，格子大小 50%–180%，斜纹或平纹。
- **复制色序**：把色序复制成文字，方便分享或记下来。
- **衣柜**：收藏喜欢的裙子，点一下换上。衣柜保存在当前浏览器的 localStorage 里，换设备或清缓存会丢。
- **生成图片**：生成带名字的竖版图片，长按或右键保存。
- **上一条**：撤回到之前的裙子。

### 怎么画出来的

1. 色序先镜像成一个完整循环，展开成逐根纱线的颜色。
2. 经纱和纬纱按 2/2 斜纹交织（平纹模式为 1/1），逐像素织出一块布样，加一点纱线噪点。
3. 布样平铺到每一道褶上，每道褶按裙摆张开的方向倾斜，并错开一点相位，模拟褶子折进去的布。
4. 再叠加褶子明暗、整体圆柱明暗、腰头和裙摆弧线。

全部是一个 `index.html`，没有依赖，也不需要构建。

### 部署

推送到 `main` 后，`.github/workflows/deploy.yml` 会自动部署到 GitHub Pages。

第一次使用需要在 **Settings → Pages → Source** 选择 **GitHub Actions**。

本地预览直接用浏览器打开 `index.html` 即可。

### 说明

内置的配色和名字都是随机组合的原创内容，与任何品牌的格裙款式无关。

## English

A random generator for JK-style pleated plaid skirts. Each skirt gets its own name, palette and thread count (sett), and you can keep tweaking it and save favourites to a closet.

**Live:** https://shinonome-laboratory.github.io/jk-skirt-generator/

- Random skirt (or press Space), reshuffle the plaid within the same palette, 8 preset palettes.
- Sett editor: change each stripe's colour and thread count; the half-sett is mirrored into a symmetric tartan.
- Pleats 12–32, length 39 / 42 / 45 / 48 cm, plaid scale, twill or plain weave.
- Copy the sett as text, save to a closet (browser localStorage), export a portrait image, undo.

The fabric is woven per pixel in a 2/2 twill from the sett, tiled onto each pleat with a skew that follows the flare, then shaded. Everything lives in a single dependency-free `index.html`. Pushing to `main` deploys to GitHub Pages via `.github/workflows/deploy.yml` (set **Settings → Pages → Source** to **GitHub Actions** once).

## 日本語

JK 風プリーツチェックスカートのランダムジェネレーターです。スカートごとに名前・配色・スレッドカウント（セット）があり、調整してクローゼットに保存できます。

**公開ページ：** https://shinonome-laboratory.github.io/jk-skirt-generator/

- ランダム生成（スペースキーでも可）、同じ配色で柄だけ変更、プリセット配色 8 種。
- セット編集：各ラインの色と本数を変更。半セットは自動でミラーされ、左右対称のタータンになります。
- プリーツ数 12–32、丈 39 / 42 / 45 / 48 cm、柄の大きさ、綾織り／平織り。
- セットのコピー、クローゼット保存（ブラウザの localStorage）、縦長画像の書き出し、元に戻す。

`index.html` 一枚で動作し、依存ライブラリやビルドは不要です。`main` に push すると `.github/workflows/deploy.yml` で GitHub Pages に自動デプロイされます（初回のみ **Settings → Pages → Source** を **GitHub Actions** に設定）。
