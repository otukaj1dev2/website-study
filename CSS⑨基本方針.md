以下、`.contact-content`を`.contact-grid`に修正した文章です。

---

# CSS 講座 ⑨ レスポンシブデザインの完成とコンテナ幅の統一 基本方針(改訂版)

## 講座概要

### 位置づけ

- **Stage 8**: CSS Grid 応用
- CSS 講座 ⑨ として実施
- CSS Grid 基礎(CSS⑧)の後、コンポーネント(CSS⑩)の前に学習

### 目的

レスポンシブデザインの基礎を理解し、サイト全体のコンテナ幅を統一する。Contact Section の 2 カラム Grid レイアウトを実装し、メディアクエリでモバイル対応を完成させる。

---

## 到達目標

### 必須習得項目

1. **Contact Section の 2 カラム Grid**

   - `.contact-grid`の実装
   - 説明文とフォームの横並び配置
   - `grid-template-columns: 1fr 1fr`の理解

2. **コンテナ幅の統一**

   - `--container-width`変数の定義と活用
   - `.section-container`の作成
   - `max-width`と`margin: 0 auto`で中央配置

3. **カード幅の最適化**

   - 学習者環境(13 インチ Chromebook、1360px)に合わせた設計
   - Skills/Projects のカード最小幅を 360px に統一
   - 3 カラム表示の最適化

4. **Hero Section の構造追加**

   - `.hero-section`と`.hero-content`の構造
   - "Hero"の意味と役割の理解
   - レイアウト用コンテナの設定

5. **メディアクエリの実装**

   - `@media (max-width: 768px)`の使い方
   - About/Contact セクションの 1 カラム化
   - padding のモバイル調整
   - Navigation の簡易対応

6. **レスポンシブデザインの理解**
   - ブレークポイント(768px)の根拠
   - デバイスサイズと表示の関係
   - ファイル管理の原則

---

## ファイル構成

```
css/
├── reset.css          # 既存ファイル
├── variables.css      # 既存ファイル(xs, xl, container-width追加)
├── grid.css           # 既存ファイル(Contact Grid、メディアクエリ追加)
├── flexbox.css        # 既存ファイル(max-width追加、メディアクエリ追加)
└── (その他既存CSS)

index.html             # 既存ファイル(構造変更)
```

---

## 講座構成

### 【準備】環境確認(5 分)

- CSS⑧ までの実装確認
- 現在のファイル構成確認

---

### 【Part 1】Contact Section の Grid(20 分)

#### ① 現状の確認

現在の Contact Section の HTML 構造を確認:

- 説明文とフォームが縦に並んでいる
- 横に 2 カラムで並べたい

**CSS⑧ の復習:**

- About Section: 2 カラム Grid(画像+テキスト)
- Skills Section: レスポンシブカードグリッド
- Projects Section: レスポンシブカードグリッド

「Contact Section も同じように、Grid で 2 カラムにしましょう。」

#### ② HTML 構造の変更

**変更前(現在の状態):**

```html
<section id="contact">
  <h2 class="section-title">Contact</h2>

  <h3>お気軽にご連絡ください</h3>
  <p>プロジェクトのご相談や...</p>

  <div class="contact-methods">
    <!-- ... -->
  </div>

  <h3>お問い合わせホーム</h3>
  <form class="contact-form">
    <!-- ... -->
  </form>
</section>
```

**変更後:**

```html
<section id="contact">
  <h2 class="section-title">Contact</h2>
  <div class="contact-grid">
    <div class="contact-info">
      <h3>お気軽にご連絡ください</h3>
      <p>プロジェクトのご相談や...</p>

      <div class="contact-methods">
        <div class="contact-method">
          <h3>学校経由でのお問い合わせ</h3>
          <p>学校の先生を通じて...</p>
        </div>

        <div class="contact-method">
          <h3>プロジェクト協業</h3>
          <p>同世代の方との...</p>
        </div>
      </div>
    </div>

    <form class="contact-form">
      <h3>お問い合わせホーム</h3>
      <div class="form-group">
        <label for="name">お名前</label>
        <input type="text" id="name" name="name" required />
      </div>
      <!-- ... -->
    </form>
  </div>
</section>
```

**変更点:**

- `.contact-grid`で全体を囲む
- 左側:`.contact-info`(説明文エリア)
- 右側:`.contact-form`(フォームエリア)
- `<h3>お問い合わせホーム</h3>`は form タグの中に配置

**重要ポイント:**

- `.contact-grid`の直接の子要素は 2 つ
  1. `.contact-info` → Grid Item 1(左カラム)
  2. `<form class="contact-form">` → Grid Item 2(右カラム)
- form タグは通常の HTML 要素なので、Grid Item になれる

#### ③ grid.css に追加

```css
/* Contact Section Grid */
.contact-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: var(--spacing-xl);
  align-items: start;
}
```

**確認:**
ブラウザで見てください。

- 左側:説明文
- 右側:フォーム
- 2 カラムで横並び

#### ④ grid-template-columns: 1fr 1fr の説明

```css
grid-template-columns: 1fr 1fr;
```

**意味:**

- 1 列目:1fr(左側・説明文エリア)
- 2 列目:1fr(右側・フォームエリア)
- 両方とも 1fr なので**均等に 2 分割**

**CSS⑧ の About Section との違い:**

```css
/* About Section */
.about-grid {
  grid-template-columns: 300px 1fr; /* 左:固定、右:可変 */
}

/* Contact Section */
.contact-grid {
  grid-template-columns: 1fr 1fr; /* 両方均等 */
}
```

**なぜ Contact Section は均等にするのか?**

- 説明文とフォームは同じくらいの重要度
- どちらも可変幅が必要
- バランスの取れたレイアウト

#### ⑤ gap: var(--spacing-xl) の説明

```css
gap: var(--spacing-xl);
```

この gap は、**`.contact-info`と`.contact-form`の間の横方向の間隔**を空けます。

**var(--spacing-xl)の値:**

- まだ未定義(次の Part で追加)
- 4rem = 64px になる予定

**なぜ`--spacing-xl`なのか?**

- Contact Section の要素は大きい(フォーム全体)
- より広い間隔が必要
- About Section(`--spacing-lg` = 3rem)より広め

#### ⑥ align-items: start の復習

```css
align-items: start;
```

**CSS⑧ の About Section で学習済み:**

- 縦方向の配置を上揃え
- フォームの高さが説明文より高い場合、上から揃える

**実験してみよう:**

DevTools で値を変更:

```css
align-items: stretch; /* デフォルト:縦方向に伸ばす */
```

→ 説明文エリアがフォームの高さまで伸びる(変な見た目)

```css
align-items: center; /* 中央揃え */
```

→ 説明文エリアが縦方向で中央に配置

元に戻す:

```css
align-items: start; /* 上揃え */
```

---

### 【Part 2】コンテナ幅の統一(20 分)

#### ① 問題提起:画面幅が広すぎて読みにくい

**現状を確認しましょう。**

ブラウザで画面幅を広げてください(1400px 以上)。

**問題点:**

- コンテンツが画面幅いっぱいに広がる
- テキストの行が長すぎて読みにくい
- 画像やカードが横に広がりすぎる
- デザインがぼやけた印象になる

**解決したいこと:**

- コンテンツに適切な最大幅を設定
- 画面が広くても読みやすい幅に制限
- コンテンツを中央に配置

#### ② variables.css に変数を追加

variables.css を開いて、`:root`に追加します:

```css
:root {
  /*Color Pallet(カラ－パレット)*/
  --primary-color: #2c3e50;
  --accent-color: #0891b2;
  --bg-color: #ffffff;
  --text-color: #2c3e50;

  /* Spacing(間隔) */
  --spacing-xs: 0.5rem; /* 追加 */
  --spacing-sm: 1rem;
  --spacing-md: 2rem;
  --spacing-lg: 3rem;
  --spacing-xl: 4rem; /* 追加 */

  /* Container */
  --container-width: 1280px; /* 追加 */
}
```

**`--spacing-xs`と`--spacing-xl`の追加理由:**

**xs(0.5rem):**

- 完成版設計図で使用されている
- CSS⑦ の`.project-tech`で`var(--spacing-sm)`を使用していたが、本来は`var(--spacing-xs)`が適切
- CSS⑩ で`.project-tech`の gap を修正予定

**xl(4rem):**

- Contact Section の gap で使用(Part 1 で既に使用)
- より広い間隔が必要な場所で使用

**確認:**
Part 1 で追加した`.contact-grid`の`gap: var(--spacing-xl);`が機能するようになりました。

#### ③ なぜ 1280px なのか?

コンテンツの最大幅として 1280px が選ばれる理由:

**1. 学習者環境に合わせた設計**

- 想定デバイス: 13 インチ Chromebook(タブレット)
- 画面幅: 約 1360px
- 1280px なら余裕を持って表示できる

**2. カードレイアウトとの相性**

- カード最小幅: 360px
- 3 カラム時: 360px × 3 = 1080px
- gap: 32px × 2 = 64px
- padding 左右: 32px × 2 = 64px
- **合計: 1080 + 64 + 64 = 1208px**
- 1280px で余裕を持って収まる

**3. 業界標準に近い**

- 1200px: 最も一般的
- 1280px: 少し広めで、余裕がある
- 1920px(フル HD)の画面で左右に適度な余白

#### ④ HTML 構造の変更

各セクションに`.section-container`を追加します。

**About Section:**

```html
<section id="about">
  <div class="section-container">
    <h2 class="section-title">About Me</h2>
    <div class="about-grid">
      <!-- 既存の内容 -->
    </div>
  </div>
</section>
```

**同様に:**

- Skills Section
- Projects Section
- Contact Section

全てのセクションに`.section-container`を追加。

#### ⑤ `.section-container`の作成

grid.css に追加します:

```css
/* Section Container */
.section-container {
  max-width: var(--container-width);
  margin: 0 auto;
  padding: var(--spacing-xl) var(--spacing-md);
}
```

**確認:**
ブラウザで見てください。

- コンテンツが中央に配置されている
- 画面幅を広げても 1280px で止まる

#### ⑥ 各プロパティの説明

**1. max-width: var(--container-width);**

```css
max-width: 1280px;
```

- 最大幅を 1280px に制限
- 画面幅が 1280px 以下:要素は画面幅いっぱい(100%)
- 画面幅が 1280px 以上:要素は 1280px で止まる

**2. margin: 0 auto;**

```css
margin: 0 auto;
```

- 上下:0
- 左右:auto(自動)
- 左右を auto にすると、要素が**中央に配置**される

**仕組み:**

```
画面幅が1400pxの場合:
├─60px─┤ ├────1280px────┤ ├─60px─┤
 左余白    コンテンツ      右余白
 (auto)                   (auto)
```

左右の余白が自動で均等になるので、中央に配置されます。

**3. padding: var(--spacing-xl) var(--spacing-md);**

```css
padding: 4rem 2rem;
```

- 上下:4rem(64px)
- 左右:2rem(32px)
- セクション内の余白を確保

#### ⑦ カード幅の統一

CSS⑧ で設定した Skills/Projects のカード最小幅を変更します。

**grid.css を修正:**

**変更前(CSS⑧ の状態):**

```css
.skills-grid {
  grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
}

.projects-grid {
  grid-template-columns: repeat(auto-fit, minmax(400px, 1fr));
}
```

**変更後:**

```css
.skills-grid {
  grid-template-columns: repeat(auto-fit, minmax(360px, 1fr));
}

.projects-grid {
  grid-template-columns: repeat(auto-fit, minmax(360px, 1fr));
}
```

**変更理由:**

- Skills/Projects のカード幅を統一(360px)
- 1280px のコンテナ内で 3 カラムが綺麗に収まる
- 計算がシンプルになる

**確認:**
画面幅を 1280px 以上にして、カードが 3 枚綺麗に並んでいることを確認。

#### ⑧ Hero Section の構造追加

**"Hero Section"とは?**

**Hero Section(ヒーローセクション)** = Web サイトの最初に表示される大きな目立つエリア

**語源と意味:**

- 英語の"Hero" = 主人公、英雄
- Web デザインでは「最も重要な、目立つ」という意味

**Hero Section の役割:**

1. 第一印象を決める(サイトを開いた瞬間に目に入る)
2. サイトの目的を伝える(何のサイトか一目で分かる)
3. 視覚的インパクト(大きな文字、背景画像や色)

**なぜ"hero"と名付けるのか:**
このセクションが「サイトの顔」「主役」だから、"Hero"という名前がついています。

**index.html のヘッダー部分を変更:**

**変更前(現在の状態):**

```html
<header class="site-header">
  <nav class="main-navigation">
    <h2>Portfolio</h2>
    <ul class="nav-menu">
      <li><a href="#about">About</a></li>
      <li><a href="#skills">Skills</a></li>
      <li><a href="#projects">Projects</a></li>
      <li><a href="#contact">Contact</a></li>
    </ul>
  </nav>
  <h1>デジタルクリエイター</h1>
</header>
```

**変更後:**

```html
<header class="site-header">
  <nav class="main-navigation">
    <h2>Portfolio</h2>
    <ul class="nav-menu">
      <li><a href="#about">About</a></li>
      <li><a href="#skills">Skills</a></li>
      <li><a href="#projects">Projects</a></li>
      <li><a href="#contact">Contact</a></li>
    </ul>
  </nav>

  <div class="hero-section">
    <div class="hero-content">
      <h1>デジタルクリエイター</h1>
      <p>3D設計からWeb開発まで、テクノロジーで未来を創造</p>
    </div>
  </div>
</header>
```

**変更点:**

1. `.hero-section`と`.hero-content`を追加
2. `<h1>`を`.hero-content`内に配置
3. サブタイトル`<p>`を追加

**grid.css に追加:**

```css
/* Hero Content Container */
.hero-content {
  max-width: var(--container-width);
  margin: 0 auto;
  padding: var(--spacing-xl) var(--spacing-md);
}
```

**重要:**

- ここでは`max-width`と`margin`、`padding`のみ(レイアウト目的)
- Hero Section のデザインスタイル(背景色、文字色、フォントサイズ等)は**CSS⑩ で追加予定**
- CSS⑨ ではレイアウトに関する設定のみ行う

**説明:**
「Hero Section のデザインスタイル(背景色、文字色、フォントサイズ等)は、CSS⑩(コンポーネント講座)で追加します。CSS⑨ では、レイアウトに関する調整(コンテナ幅の統一)のみ行います。」

#### ⑨ Navigation と Footer の調整

Navigation と Footer も幅を統一します。

**flexbox.css を修正:**

**変更前:**

```css
.main-navigation {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: var(--spacing-sm) var(--spacing-md);
}
```

**変更後:**

```css
.main-navigation {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: var(--spacing-sm) var(--spacing-md);
  max-width: var(--container-width); /* 追加 */
  margin: 0 auto; /* 追加 */
}
```

**変更前:**

```css
.footer-content {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0 var(--spacing-md);
}
```

**変更後:**

```css
.footer-content {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0 var(--spacing-md);
  max-width: var(--container-width); /* 追加 */
  margin: 0 auto; /* 追加 */
}
```

**確認:**
サイト全体の幅が統一されました。

**デスクトップ表示が完成しました!**

---

### 【Part 3】メディアクエリの導入と実装(30 分)

#### ① 問題の発見:画面幅を狭めてみよう

**確認してみましょう。**

DevTools のレスポンシブモードを開いて、画面幅を 768px 以下にしてください。

**何が起きましたか?**

**問題点:**

1. **About Section**

   - 画像とテキストが 2 カラムのまま
   - 300px の画像 + テキストが窮屈
   - 画面が狭いと読みにくい

2. **Contact Section**

   - 説明文とフォームが 2 カラムのまま
   - フォームが小さくて入力しにくい
   - 横幅が足りない

3. **Navigation**
   - メニューが横並びのまま
   - 画面幅が足りず、メニューが重なる可能性

**解決したいこと:**

- 2 カラムレイアウトを 1 カラムに変更
- モバイルで読みやすいレイアウト
- 画面サイズに応じて自動でレイアウト変更

#### ② メディアクエリとは?

**この問題を解決する仕組みがあります。それが「メディアクエリ」です。**

**メディアクエリ = 特定の画面幅で明示的にスタイルを変更する仕組み**

**基本構文:**

```css
@media (条件) {
  /* 条件が真の時に適用されるスタイル */
}
```

**例:**

```css
@media (max-width: 768px) {
  /* 画面幅が768px以下の時に適用されるスタイル */
  .about-grid {
    grid-template-columns: 1fr; /* 2カラム → 1カラム */
  }
}
```

**動作:**

- 画面幅が 769px 以上:通常のスタイル(2 カラム)
- 画面幅が 768px 以下:メディアクエリ内のスタイル(1 カラム)

#### ③ 768px という数字の根拠

**なぜ 768px なのでしょうか?**

**768px が選ばれる理由:**

**1. iPad の縦幅**

- iPad(最も普及しているタブレット)の縦幅が 768px
- この数値を境界にするのが一般的

**2. 業界標準**

- Bootstrap(世界中で使われている CSS フレームワーク)のブレークポイント
  - sm: 576px 以上
  - **md: 768px 以上** ← 多くのサイトで採用
  - lg: 992px 以上
  - xl: 1200px 以上

**3. 実用的な分類**

- **768px 以下**: スマートフォン・小型タブレット → 1 カラムレイアウト
- **769px 以上**: タブレット(横持ち)・デスクトップ → 2 カラム以上

**代表的なデバイスサイズ:**

- スマートフォン(縦持ち): 360px〜428px
- **タブレット(縦持ち): 768px 前後** ← この境界
- タブレット(横持ち): 1024px〜
- デスクトップ: 1280px〜

「768px は、モバイルとデスクトップを分ける最も一般的な基準です。」

#### ④ レスポンシブデザインの 3 つのアプローチ

**復習として、レスポンシブデザインの 3 つのアプローチを確認しましょう。**

**1. 自動調整(CSS⑧ で実装済み)**

```css
grid-template-columns: repeat(auto-fit, minmax(360px, 1fr));
```

- Skills/Projects で既に実装
- 画面幅に応じて自動で列数が変わる
- メディアクエリ不要

**2. メディアクエリ(今回学習)**

```css
@media (max-width: 768px) {
  /* 特定の画面幅でスタイル変更 */
}
```

- 特定の画面幅で明示的にスタイル変更
- About/Contact で使用予定

**3. フレキシブル単位(CSS⑥⑦⑧ で実装済み)**

```css
max-width: 1280px;
width: 100%;
```

- %、fr、vw/vh 等の相対単位
- Part 2 のコンテナ幅で使用済み

**今回の方針:**

- モバイル向け: `@media (max-width: 768px)`のみ使用
- シンプルに保つ

#### ⑤ About Section のレスポンシブ対応

**現在の About Section:**

```css
.about-grid {
  display: grid;
  grid-template-columns: 300px 1fr;
  gap: var(--spacing-lg);
  align-items: start;
}
```

**問題:**

- 画面幅が狭いと、300px の画像 + テキストが収まらない
- 2 カラムのままでは読みにくい

**解決策:**

grid.css に追加:

```css
/* Responsive Design */
@media (max-width: 768px) {
  .about-grid {
    grid-template-columns: 1fr;
    gap: var(--spacing-md);
  }
}
```

**効果:**

- 768px 以下: 1 カラム(画像が上、テキストが下)
- 769px 以上: 2 カラム(画像が左、テキストが右)

**確認:**
ブラウザで画面幅を変えてみてください。
768px を境に、レイアウトが切り替わります。

**grid-template-columns: 1fr の説明:**

```css
grid-template-columns: 1fr;
```

**意味:**

- 列が 1 つだけ
- その 1 列が画面幅いっぱい(1fr)

**Before(768px 以上):**

```
┌────────┐ ┌──────────────┐
│  画像  │ │  テキスト    │
│ 300px  │ │   1fr        │
└────────┘ └──────────────┘
```

**After(768px 以下):**

```
┌──────────────────────┐
│       画像           │
│       1fr            │
└──────────────────────┘
┌──────────────────────┐
│      テキスト        │
│       1fr            │
└──────────────────────┘
```

**gap の変更理由:**

- デスクトップ: `var(--spacing-lg)` (3rem = 48px) - 横の間隔なので広め
- モバイル: `var(--spacing-md)` (2rem = 32px) - 縦の間隔なので適度に

#### ⑥ Contact Section のレスポンシブ対応

**現在の Contact Section:**

```css
.contact-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: var(--spacing-xl);
  align-items: start;
}
```

**問題:**

- 画面幅が狭いと、説明文とフォームが 2 カラムで窮屈
- フォームが小さくて入力しにくい

**解決策:**

grid.css の`@media`セクションに追加:

```css
@media (max-width: 768px) {
  .about-grid {
    grid-template-columns: 1fr;
    gap: var(--spacing-md);
  }

  .contact-grid {
    grid-template-columns: 1fr;
    gap: var(--spacing-md);
  }
}
```

**確認:**
画面幅を 768px 以下にすると、説明文が上、フォームが下になります。

#### ⑦ Skills/Projects Grid の確認

**現在の設定:**

```css
.skills-grid {
  grid-template-columns: repeat(auto-fit, minmax(360px, 1fr));
}

.projects-grid {
  grid-template-columns: repeat(auto-fit, minmax(360px, 1fr));
}
```

**確認してみましょう:**

画面幅を変えながら確認:

- 1280px 以上: 3 カラム
- 800px 程度: 2 カラム
- 500px 以下: 1 カラム

**重要:**
`auto-fit`と`minmax()`のおかげで、**メディアクエリ不要で自動調整**されます。

これが CSS⑧ で学んだレスポンシブ Grid の強みです。

#### ⑧ Navigation のレスポンシブ対応(簡易版)

**なぜ`.nav-menu`のメディアクエリだけ flexbox.css に追加するのか?**

**原則:各セレクタに関するスタイルは、元々定義されているファイルにまとめる**

`.nav-menu`は flexbox.css で定義されています:

```css
.nav-menu {
  display: flex;
  gap: var(--spacing-md);
}
```

だから、`.nav-menu`のレスポンシブ対応(メディアクエリ)も flexbox.css に書きます。

**同様に:**

- `.about-grid` → grid.css で定義 → メディアクエリも grid.css
- `.contact-grid` → grid.css で定義 → メディアクエリも grid.css
- `.section-container` → grid.css で定義 → メディアクエリも grid.css

**ファイル管理の基本:**
「関連するスタイルは同じファイルにまとめる」ことで、メンテナンスしやすくなります。

**現在の問題:**

- 画面幅が狭いと、メニューが横に収まらない

**今回の対応:**

- メニューを非表示にする(簡易版)
- 本格的なハンバーガーメニューは JavaScript 講座で実装

**flexbox.css に追加:**

```css
@media (max-width: 768px) {
  .nav-menu {
    display: none;
  }
}
```

**確認:**
768px 以下でメニューが非表示になります。

**説明:**
「本格的なモバイルメニュー(ハンバーガーメニュー)は、JavaScript 講座で実装します。今回は簡易的に非表示にするだけです。」

#### ⑨ .section-container の padding 調整

**デスクトップ:**

```css
.section-container {
  padding: var(--spacing-xl) var(--spacing-md);
  /* 上下: 4rem, 左右: 2rem */
}
```

**モバイル:**
画面が狭いので、padding を少し減らします。

grid.css の`@media`セクションに追加:

```css
@media (max-width: 768px) {
  .about-grid {
    grid-template-columns: 1fr;
    gap: var(--spacing-md);
  }

  .contact-grid {
    grid-template-columns: 1fr;
    gap: var(--spacing-md);
  }

  .section-container {
    padding: var(--spacing-md) var(--spacing-sm);
    /* 上下: 2rem, 左右: 1rem */
  }
}
```

**確認:**
モバイルで余白が適度になります。

#### ⑩ Hero Content のレスポンシブ対応

**Hero Content の padding 調整**

grid.css の`@media`セクションに追加:

```css
@media (max-width: 768px) {
  .about-grid {
    grid-template-columns: 1fr;
    gap: var(--spacing-md);
  }

  .contact-grid {
    grid-template-columns: 1fr;
    gap: var(--spacing-md);
  }

  .section-container {
    padding: var(--spacing-md) var(--spacing-sm);
  }

  .hero-content {
    padding: var(--spacing-md) var(--spacing-sm);
  }
}
```

**重要:**

- Hero Section のデザインスタイル(背景色、文字色、フォントサイズ等)は**CSS⑩ で追加予定**
- CSS⑨ ではレイアウト関連(padding)のみ調整
- フォントサイズの調整は CSS⑩ で行う

**説明:**
「Hero Section のデザインスタイル(背景色、文字色、フォントサイズ等)は、CSS⑩(コンポーネント講座)で追加します。CSS⑨ では、レイアウトに関する調整(padding)のみ行います。」

#### ⑪ 全体の動作確認

**確認手順:**

1. **画面幅を広げる(1280px 以上):**

   - About: 2 カラム
   - Skills/Projects: 3 カラム
   - Contact: 2 カラム
   - Navigation: メニュー表示

2. **画面幅を中程度(800px 程度):**

   - About: 2 カラム
   - Skills/Projects: 2 カラム
   - Contact: 2 カラム
   - Navigation: メニュー表示

3. **画面幅を狭める(768px 以下):**
   - About: 1 カラム
   - Skills/Projects: 1〜2 カラム(画面幅による)
   - Contact: 1 カラム
   - Navigation: メニュー非表示
   - padding が小さくなる

**DevTools のレスポンシブモードを使って確認:**

1. F12 で DevTools を開く
2. デバイスツールバーを表示(Ctrl+Shift+M)
3. 画面幅を変えながら確認

---

### 【Part 4】最終調整とテスト(20 分)

#### ① CSS⑨ で実装した内容の確認

**振り返り:**

**Part 1: Contact Section の Grid**

- `.contact-grid`で 2 カラムレイアウト実装
- CSS⑧ の直接的な続き

**Part 2: コンテナ幅の統一**

- `--container-width: 1280px`定義
- `.section-container`作成
- Skills/Projects のカード幅を 360px に統一
- Hero Section 構造追加
- デスクトップ表示完成

**Part 3: メディアクエリの実装**

- 問題発見:画面幅を狭めると 2 カラムが窮屈
- メディアクエリで解決
- About/Contact を 768px 以下で 1 カラムに
- Navigation を 768px 以下で非表示
- padding の調整

#### ② ブレークポイントでの表示確認

**確認する画面幅:**

1. **デスクトップ(1280px 以上)**
2. **タブレット横持ち(1024px)**
3. **タブレット縦持ち(768px)**
4. **スマートフォン(375px)**

#### ③ デスクトップ表示の確認(1280px 以上)

**確認手順:**

ブラウザの画面幅を 1400px にしてください。

**チェックポイント:**

**全体:**

- [ ] コンテンツが中央に配置されている
- [ ] 最大幅が 1280px で止まっている
- [ ] 左右に適度な余白がある

**Navigation:**

- [ ] Portfolio とメニューが両端に配置
- [ ] メニューが横並び
- [ ] 幅が 1280px で中央寄せ

**Hero Section:**

- [ ] 背景色が画面幅いっぱい
- [ ] コンテンツが中央寄せ(1280px)

**About Section:**

- [ ] 画像(左)とテキスト(右)の 2 カラム
- [ ] 画像が 300px、テキストが残りスペース

**Skills Section:**

- [ ] カード 3 枚が横並び
- [ ] 各カード幅が均等(約 360px〜)

**Projects Section:**

- [ ] カード 3 枚が横並び
- [ ] 各カード幅が均等(約 360px〜)
- [ ] カードの高さが揃っている

**Contact Section:**

- [ ] 説明文(左)とフォーム(右)の 2 カラム
- [ ] 均等な幅

**Footer:**

- [ ] 左右の内容が両端に配置
- [ ] 幅が 1280px で中央寄せ

#### ④ タブレット横持ちの確認(1024px)

**確認手順:**

DevTools のレスポンシブモードで 1024px に設定。

**チェックポイント:**

**Skills/Projects:**

- [ ] カードが 2〜3 枚横並び
- [ ] 自動調整されている(`auto-fit`の効果)

**その他:**

- [ ] デスクトップと同じレイアウト
- [ ] コンテンツが画面幅いっぱい(1024px < 1280px)
- [ ] 左右の padding(2rem)が効いている

#### ⑤ タブレット縦持ちの確認(768px)

**確認手順:**

DevTools のレスポンシブモードで 768px に設定。

**チェックポイント:**

**About Section:**

- [ ] 1 カラムに変更
- [ ] 画像が上、テキストが下
- [ ] gap が 2rem(var(--spacing-md))

**Skills/Projects:**

- [ ] カードが 2 枚横並び
- [ ] 自動調整されている

**Contact Section:**

- [ ] 1 カラムに変更
- [ ] 説明文が上、フォームが下
- [ ] gap が 2rem

**Navigation:**

- [ ] メニューが表示されている(768px ちょうど)

**padding:**

- [ ] `.section-container`の padding がまだ変わっていない
- [ ] 767px 以下で変わる

#### ⑥ スマートフォンの確認(375px)

**確認手順:**

DevTools のレスポンシブモードで 375px に設定(iPhone サイズ)。

**チェックポイント:**

**Navigation:**

- [ ] メニューが非表示
- [ ] "Portfolio"のみ表示

**Hero Section:**

- [ ] テキストが中央寄せ
- [ ] padding が小さくなっている

**About Section:**

- [ ] 1 カラム
- [ ] 画像が画面幅いっぱい
- [ ] テキストが読みやすい

**Skills/Projects:**

- [ ] カードが 1 枚ずつ縦並び
- [ ] 各カードが画面幅いっぱい(360px < 375px)

**Contact Section:**

- [ ] 1 カラム
- [ ] フォームが使いやすい幅

**padding:**

- [ ] `.section-container`: 上下 2rem、左右 1rem
- [ ] 画面端からの余白が適度

#### ⑦ よくある問題のチェック

**問題 1: コンテンツが左に寄っている**

**原因:**

- `margin: 0 auto;`が適用されていない

**確認:**

```css
.section-container {
  max-width: var(--container-width);
  margin: 0 auto; /* これがあるか? */
}
```

**問題 2: 768px 以下でレイアウトが変わらない**

**原因:**

- メディアクエリが適用されていない
- ブラウザのキャッシュ

**確認:**

1. DevTools の Network タブでキャッシュ無効化
2. CSS ファイルを再読み込み(Ctrl+F5)
3. メディアクエリの構文を確認

**問題 3: Skills/Projects のカードが 3 枚並ばない**

**原因:**

- `--container-width`が 1280px より小さい
- カードの最小幅が 360px より大きい

**確認:**

```css
--container-width: 1280px; /* 確認 */
```

```css
.skills-grid {
  grid-template-columns: repeat(auto-fit, minmax(360px, 1fr));
}
```

#### ⑧ 画面幅を連続的に変えてテスト

**手順:**

1. DevTools のレスポンシブモードを開く
2. 画面幅をドラッグして 1400px → 320px まで連続的に変化
3. レイアウトの変化を観察

**確認ポイント:**

- [ ] スムーズにレイアウトが切り替わる
- [ ] 不自然な余白や重なりがない
- [ ] すべてのブレークポイントで読みやすい

#### ⑨ CSS⑨ 完成の確認

**最終チェックリスト:**

**Part 1:**

- [ ] Contact Section が 2 カラムレイアウト

**Part 2:**

- [ ] `--container-width: 1280px`定義済み
- [ ] `--spacing-xs`と`--spacing-xl`定義済み
- [ ] `.section-container`が全セクションに適用
- [ ] Skills/Projects が 360px × 3 カラム
- [ ] Hero Section 構造追加
- [ ] Navigation/Footer が中央寄せ

**Part 3:**

- [ ] About/Contact が 768px 以下で 1 カラム
- [ ] Navigation が 768px 以下でメニュー非表示
- [ ] padding がモバイルで調整

**動作確認:**

- [ ] デスクトップ表示(1280px 以上)OK
- [ ] タブレット表示(768px〜1024px)OK
- [ ] スマートフォン表示(375px)OK
- [ ] 画面幅を変えてもレイアウトが崩れない

---

## 完成時のコード全体

### variables.css(追加部分)

```css
/* Spacing(間隔) */
--spacing-xs: 0.5rem; /* 追加 */
--spacing-sm: 1rem;
--spacing-md: 2rem;
--spacing-lg: 3rem;
--spacing-xl: 4rem; /* 追加 */

/* Container */
--container-width: 1280px; /* 追加 */
```

### grid.css(追加・修正部分)

```css
/* Contact Section Grid */
.contact-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: var(--spacing-xl);
  align-items: start;
}

/* Section Container */
.section-container {
  max-width: var(--container-width);
  margin: 0 auto;
  padding: var(--spacing-xl) var(--spacing-md);
}

/* Skills Grid(CSS⑧から変更) */
.skills-grid {
  display: grid;
  grid-template-columns: repeat(
    auto-fit,
    minmax(360px, 1fr)
  ); /* 350px → 360px */
  gap: var(--spacing-md);
}

/* Projects Grid(CSS⑧から変更) */
.projects-grid {
  display: grid;
  grid-template-columns: repeat(
    auto-fit,
    minmax(360px, 1fr)
  ); /* 400px → 360px */
  gap: var(--spacing-md);
}

/* Hero Content Container */
.hero-content {
  max-width: var(--container-width);
  margin: 0 auto;
  padding: var(--spacing-xl) var(--spacing-md);
}

/* Responsive Design */
@media (max-width: 768px) {
  .about-grid {
    grid-template-columns: 1fr;
    gap: var(--spacing-md);
  }

  .contact-grid {
    grid-template-columns: 1fr;
    gap: var(--spacing-md);
  }

  .section-container {
    padding: var(--spacing-md) var(--spacing-sm);
  }

  .hero-content {
    padding: var(--spacing-md) var(--spacing-sm);
  }
}
```

### flexbox.css(追加部分)

```css
.main-navigation {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: var(--spacing-sm) var(--spacing-md);
  max-width: var(--container-width); /* 追加 */
  margin: 0 auto; /* 追加 */
}

.footer-content {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0 var(--spacing-md);
  max-width: var(--container-width); /* 追加 */
  margin: 0 auto; /* 追加 */
}

/* Responsive */
@media (max-width: 768px) {
  .nav-menu {
    display: none;
  }
}
```

### index.html(変更箇所)

**ヘッダー部分:**

```html
<header class="site-header">
  <nav class="main-navigation">
    <h2>Portfolio</h2>
    <ul class="nav-menu">
      <li><a href="#about">About</a></li>
      <li><a href="#skills">Skills</a></li>
      <li><a href="#projects">Projects</a></li>
      <li><a href="#contact">Contact</a></li>
    </ul>
  </nav>

  <div class="hero-section">
    <div class="hero-content">
      <h1>デジタルクリエイター</h1>
      <p>3D設計からWeb開発まで、テクノロジーで未来を創造</p>
    </div>
  </div>
</header>
```

**各セクション:**
全てのセクション(About, Skills, Projects, Contact)に`.section-container`を追加

**Contact Section:**
`.contact-grid`、`.contact-info`、`.contact-form`の構造に変更

---

## 教え方のポイント

### 実践重視

- DevTools で値を変更しながら確認
- Before/After の比較を明確に
- 画面幅を変えて動作確認

### 視覚的理解

- ブレークポイントでの表示変化を確認
- DevTools のレスポンシブモードを活用
- 各デバイスサイズでの表示を確認

### つまずきポイントの先回り

- **Part 順序の意味**:問題発見 → 解決という自然な流れ
- **768px の根拠**:業界標準、iPad サイズ、実用性を説明
- **ファイル管理の原則**:関連スタイルを同じファイルに
- **Hero Section の扱い**:レイアウトのみ CSS⑨、デザインは CSS⑩
- **1280px の選定理由**:学習者環境とカード幅の計算

### 学習の流れを重視

- Part 1-2: デスクトップ表示完成(達成感)
- Part 3: 問題発見 → メディアクエリで解決(必然性)
- Part 4: 全体確認(完成実感)

---

## 練習問題

### 問題 1(基本)

`.section-container`の padding を変更して、余白の変化を確認しよう

### 問題 2(応用)

メディアクエリのブレークポイントを 600px に変更して、動作を確認しよう

### 問題 3(発展)

Contact Section の`grid-template-columns`を`1fr 2fr`に変更して、フォーム側を広くしてみよう

---

## 成功指標

### 理解度チェックポイント

- [ ] Contact Section の 2 カラム Grid を実装できる
- [ ] `--container-width`でサイト幅を統一できる
- [ ] `max-width`と`margin: 0 auto`で中央配置できる
- [ ] メディアクエリで 2 カラム →1 カラムに変更できる
- [ ] 768px ブレークポイントの根拠を説明できる
- [ ] Hero Section の役割を理解している
- [ ] ファイル管理の原則を理解している
- [ ] DevTools でレスポンシブテストができる
- [ ] 問題発見 → 解決の流れを理解している

### 次回(CSS⑩ コンポーネント)への準備完了度

- [ ] レイアウトが完成している
- [ ] レスポンシブ対応が完了している
- [ ] コンポーネントのデザインスタイリング準備 OK
- [ ] Hero Section、フォーム、カード等の装飾への期待

---

## 時間配分(目安 95 分)

1. 準備: 5 分
2. Part 1(Contact Grid): 20 分
3. Part 2(コンテナ幅統一): 20 分
4. Part 3(メディアクエリ): 30 分
5. Part 4(最終調整とテスト): 20 分

**注意:各 Part 間で適宜休憩を挟む**

---

## 注意事項

### やらないこと(次回 CSS⑩ 以降へ)

- Hero Section のデザインスタイル(背景色、フォントサイズ等)
- フォーム要素の詳細スタイリング
- カードの詳細デザイン
- border-radius 等の装飾
- ハンバーガーメニュー(JavaScript 講座へ)
- 複雑なメディアクエリ(中級へ)

### 強調すること

- **学習の流れの重要性**:問題発見 → 解決という自然な流れ
- **コンテナ幅統一の重要性**:サイト全体の一貫性
- **1280px の選定理由**:学習者環境とカード幅の計算
- **768px の根拠**:業界標準、実用性
- **ファイル管理の原則**:関連スタイルを同じファイルに
- **Hero Section の役割**:サイトの顔、第一印象
- **レスポンシブの 3 つのアプローチ**:自動調整、メディアクエリ、フレキシブル単位
- **次回への期待**:コンポーネントのデザインスタイリング

---

## 次回(CSS⑩)への接続

CSS⑨ で学んだレスポンシブデザインとコンテナ幅の統一を踏まえ、CSS⑩ では以下を学習します:

- Hero Section のデザインスタイル(背景色、フォントサイズ等)
- フォーム要素の詳細スタイリング
- カードコンポーネントのデザイン
- `.project-tech`の gap 修正(`var(--spacing-sm)` → `var(--spacing-xs)`)
- border-radius 等の装飾
- components.css への整理

---

## CSS⑩ での修正予定(メモ)

1. **`.project-tech`の gap 修正**

   - 現在:`gap: var(--spacing-sm);` (1rem)
   - 修正後:`gap: var(--spacing-xs);` (0.5rem)
   - 理由:CSS⑦ の時点では`--spacing-xs`が未定義だった

2. **Hero Section のデザインスタイル追加**

   - `.hero-section`の背景色、文字色
   - `.hero-content h1`のフォントサイズ(デスクトップ・モバイル)
   - `.hero-content p`のフォントサイズ(デスクトップ・モバイル)
   - text-align 等のデザイン要素

3. **components.css への整理**
   - 各種コンポーネントスタイルの整理
   - grid.css から移動すべきスタイルの整理

---

## 改定履歴

### 改訂版作成(2025 年 11 月 22 日)

**主な変更点:**

**Part 順序の変更:**

- 旧: Part 1(メディアクエリ導入)→ Part 2(Contact Grid)→ Part 3(コンテナ幅統一)→ Part 4(メディアクエリ実装)
- 新: Part 1(Contact Grid)→ Part 2(コンテナ幅統一)→ Part 3(メディアクエリ導入と実装)→ Part 4(最終調整)

**変更理由:**

1. **学習の自然な流れ**:問題を体験してから解決策を提示
2. **CSS⑧ からの連続性**:Grid で Contact → 全体統一 → レスポンシブ
3. **モチベーション維持**:「なぜ学ぶのか」が明確
4. **実践的**:実際の Web 開発の流れに近い

**Part 3 の統合:**

- 旧 Part 1(メディアクエリ導入)と旧 Part 4(メディアクエリ実装)を統合
- 問題発見 → 解決策提示 → 実装という流れに再構成

**重要な設計判断(維持):**

- 学習者環境(13 インチ Chromebook、1360px)を考慮
- カード 3 枚表示のための最適な幅計算
- 768px ブレークポイントの採用根拠を明確化
- ファイル管理の原則の明示
- Hero Section のデザインスタイルを CSS⑩ へ延期

---

CSS⑨ 基本方針への追記事項
Part 2: ⑧ と ⑨ の統合
現在の基本方針:

⑧ Hero Section の構造追加
⑨ Navigation と Footer の調整

実際の執筆順序（より自然）:

⑧ Header と Footer の幅を統一

Navigation の調整
Footer の調整

⑨ Hero Section の構造追加

追記内容:
markdown#### ⑧ Header と Footer の幅を統一

コンテンツ（About/Skills/Projects/Contact）の幅は統一できました。次は、サイト全体を囲む **Header と Footer** も同じように調整しましょう。

**Header の構造確認:**

- Navigation（`<nav class="main-navigation">`）
- タイトル（`<h1>デジタルクリエイター</h1>`）

**重要な概念:**
max-width と margin: 0 auto による中央寄せのロジックは、Grid や Flexbox といった内側のレイアウト手法に関係なく機能する。

**flexbox.css の修正:**

1. `.main-navigation`に`max-width`と`margin: 0 auto`追加
2. `.footer-content`に`max-width`と`margin: 0 auto`追加

**確認:**
Navigation と Footer が中央に配置され、幅が 1280px に制限された。

#### ⑨ Hero Section の構造追加

残された`<h1>デジタルクリエイター</h1>`は、実は **Hero Section** という重要なエリアの一部。

**"Hero Section"とは？**

- Web サイトの最初に表示される大きな目立つエリア
- 語源：英語の"Hero" = 主人公、英雄
- 役割：第一印象、サイト目的の伝達、視覚的インパクト

**HTML 構造の変更:**

- `.hero-section`と`.hero-content`を追加
- `<h1>`を`.hero-content`内に配置
- サブタイトル`<p>`を追加

**grid.css への追加:**

- `.hero-content`（`.section-container`の直後に配置）
- レイアウトのみ（デザインスタイルは CSS⑩ へ）

**完成:**
サイト全体のコンテンツ幅が統一され、デスクトップ表示が完成。

grid.css の配置について
現在の基本方針:
css.site-grid {
grid-template-areas: ... /_ 記載あり _/
}
実際の実装:
css.site-grid {
display: grid;
grid-template-rows: auto 1fr auto;
min-height: 100vh;
/_ grid-template-areas なし _/
}
追記内容:
markdown**注意:**
CSS⑧ で実装した`.site-grid`には`grid-template-areas`を使用していません。
シンプルな 3 行構造（header/main/footer）のため、`grid-template-rows: auto 1fr auto`のみで十分です。
基本方針の「完成時のコード」に記載されている`grid-template-areas`は理想形として提示していますが、実際の講座では使用しません。

以下、パート３の追記分です。こちらを採用しています。
CSS⑨ 基本方針への追記文章を作成します。

---

## 追記箇所：【Part 3】メディアクエリの導入と実装

以下の文章を、現在の「### ⑤ About Section のレスポンシブ対応」の前に挿入してください。

---

### ⑤ 問題の確認：Navigation がはみ出している（2 分）

**480px 画面でヘッダー部分を見てください。**

DevTools のレスポンシブモードで画面幅を 480px にして、ページの上部（ヘッダー）を確認しましょう。

**問題:**

- Navigation メニュー（About、Skills、Projects、Contact）が横一列に並んでいる
- 画面幅が足りず、メニューが画面からはみ出している
- 全体のレイアウトが崩れている

**原因:**
`.nav-menu`が`display: flex`で、子要素（`<li>`）が横並びになっています。しかし、4 つのメニュー項目が 480px の画面幅に収まらないため、親要素を押し広げてしまっています。

**Flexbox の特性:**

- 子要素は基本的に縮まない
- 横並びの要素が画面幅を超えると、親要素を押し広げる
- その結果、画面全体がはみ出す

**この根本原因を先に解決してから、他のセクションを調整していきましょう。**

---

### ⑥ Navigation のレスポンシブ対応（5 分）

#### ① 解決策の説明

**Navigation を折り返せるようにします。**

メニューが画面幅に収まらない時は、自動で折り返して次の行に配置されるようにします。

**flexbox.css にメディアクエリを追加:**

```css
@media (max-width: 768px) {
  .nav-menu {
    flex-wrap: wrap; /* 折り返しを許可 */
    justify-content: center; /* 中央揃え */
    gap: var(--spacing-xs); /* 間隔を狭める */
  }
}
```

#### ② 各プロパティの説明

**flex-wrap: wrap;**

- Flexbox のデフォルトは`nowrap`（折り返さない）
- `wrap`にすると、子要素が画面幅を超えた時に次の行へ折り返す

**justify-content: center;**

- 折り返したメニューを中央寄せ
- モバイルで見やすくなる

**gap: var(--spacing-xs);**

- `var(--spacing-xs)` = 0.5rem = 8px
- デスクトップの`var(--spacing-md)`（2rem = 32px）より狭い
- モバイルでは間隔を詰めて、より多くの項目を 1 行に収める

#### ③ 確認

ブラウザで 480px 画面を見てください。

**変化:**

- メニューが折り返して表示される
- 画面幅に収まっている
- 中央寄せで見やすい

**これで画面全体が正しい幅に収まりました。次に、各セクションを 1 カラムに変更していきます。**

---

### ⑦ About Section のレスポンシブ対応（3 分）

（既存の「⑤ About Section のレスポンシブ対応」の内容をそのまま使用、番号を ⑦ に変更）

---

### ⑧ Contact Section のレスポンシブ対応（2 分）

（既存の「⑥ Contact Section のレスポンシブ対応」の内容をそのまま使用、番号を ⑧ に変更）

---

### ⑨ Skills/Projects Grid の確認と注意点（3 分）

（既存の「⑦ Skills/Projects Grid の確認」の内容に、以下の「注意点」セクションを追加）

**【注意点】770px〜830px 程度での挙動**

画面幅を 770px〜830px 程度にすると、1 カラムになる場合があります。

**なぜこうなるのか:**

`minmax(360px, 1fr)`の計算:

- 画面幅 785px → `.skills-grid`の幅約 706px
- 706px ÷ 2 = 353px
- **353px < 360px（最小幅）** → 2 カラム NG
- 706px ÷ 1 = 706px → 1 カラム OK

つまり、CSS Grid が「360px を確保できないなら 1 カラムにする」と判断しているのです。

**これは`auto-fit`の正常な動作です。**

**解決策（参考）:**

もし、この範囲でも 2 カラムにしたい場合は、以下のようなメディアクエリを追加できます:

```css
@media (min-width: 769px) and (max-width: 1024px) {
  .skills-grid {
    grid-template-columns: repeat(2, 1fr); /* 強制的に2カラム */
  }

  .projects-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}
```

ただし、今回の講座では**この中途半端な範囲での 1 カラム表示を許容**します。

**理由:**

1. 360px という設計根拠（1280px 画面で 3 カラム）を守るため
2. CSS Grid の`auto-fit`の自然な動作を尊重
3. 講座をシンプルに保つため
4. 実用上、770px〜830px で 1 カラムでも問題ない

「CSS Grid の`auto-fit`は、最小幅を確保できる範囲で自動調整します。770px〜830px 程度では 1 カラムになる場合がありますが、これは正常な動作です。」

---

### ⑩ .section-container と hero-content の padding 調整（2 分）

（既存の内容をそのまま使用、番号を ⑩ に変更）

---

### ⑪ 全体の動作確認（2 分）

（既存の内容に以下の修正を加える）

**確認手順:**

1. **画面幅を広げる（1280px 以上）:**

   - About: 2 カラム
   - Skills/Projects: 3 カラム
   - Contact: 2 カラム
   - Navigation: メニュー表示（折り返しあり）

2. **画面幅を中程度（800px 程度）:**

   - About: 2 カラム
   - Skills/Projects: 2 カラム
   - Contact: 2 カラム
   - Navigation: メニュー表示（折り返しあり）

3. **画面幅を狭める（480px）:**
   - About: 1 カラム
   - Skills/Projects: 1 カラム
   - Contact: 1 カラム
   - Navigation: メニュー表示（折り返して中央寄せ）
   - padding が小さくなる

**DevTools のレスポンシブモードを使って確認:**

1. F12 で DevTools を開く
2. デバイスツールバーを表示（Ctrl+Shift+M）
3. 画面幅を変えながら確認

---

## ファイル管理の原則（新規追加）

**重要なポイント:**

各セレクタに関するメディアクエリは、元々定義されているファイルに記述します。

- `.nav-menu` → flexbox.css で定義 → メディアクエリも flexbox.css
- `.about-grid` → grid.css で定義 → メディアクエリも grid.css
- `.contact-grid` → grid.css で定義 → メディアクエリも grid.css
- `.section-container` → grid.css で定義 → メディアクエリも grid.css

**理由:**
「関連するスタイルは同じファイルにまとめる」ことで、メンテナンスしやすくなります。

---

## 時間配分の修正

現在の「時間配分（目安 95 分）」を以下に修正:

```
1. 準備: 5分
2. Part 1（Contact Grid）: 20分
3. Part 2（コンテナ幅統一）: 20分
4. Part 3（メディアクエリ）: 30分
   - ①問題の発見: 5分
   - ②メディアクエリとは: 5分
   - ③768pxの根拠: 3分
   - ④レスポンシブの3つのアプローチ: 3分
   - ⑤問題の確認（Navigation）: 2分
   - ⑥Navigation対応: 5分
   - ⑦About対応: 3分
   - ⑧Contact対応: 2分
   - ⑨Skills/Projects確認: 3分
   - ⑩padding調整: 2分
   - ⑪全体確認: 2分
5. Part 4（最終調整とテスト）: 20分
```

**了解です！実装順にコードを出します。**

---

## 必須 CSS - 実装順

### **①Navigation と Footer（flexbox.css）**

```css
/* Responsive Design */
@media (max-width: 768px) {
  .main-navigation {
    flex-direction: column;
    gap: var(--spacing-md);
    padding: var(--spacing-sm) var(--spacing-md);
  }

  .nav-menu {
    flex-wrap: wrap;
    justify-content: center;
    gap: var(--spacing-md);
  }

  .footer-links {
    flex-wrap: wrap;
    justify-content: center;
    gap: var(--spacing-xs);
  }
}
```

---

### **②About（grid.css）**

```css
/* Responsive Design */
@media (max-width: 768px) {
  .about-grid {
    grid-template-columns: 1fr;
    gap: var(--spacing-md);
  }
}
```

---

### **③Contact（grid.css - 追加）**

```css
/* Responsive Design */
@media (max-width: 768px) {
  .about-grid {
    grid-template-columns: 1fr;
    gap: var(--spacing-md);
  }

  .contact-grid {
    grid-template-columns: 1fr;
    gap: var(--spacing-md);
  }
}
```

---

### **④Skills/Projects（grid.css - 追加）**

```css
/* Responsive Design */
@media (max-width: 768px) {
  .about-grid {
    grid-template-columns: 1fr;
    gap: var(--spacing-md);
  }

  .contact-grid {
    grid-template-columns: 1fr;
    gap: var(--spacing-md);
  }

  .skills-grid {
    grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  }

  .projects-grid {
    grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  }
}
```

---

### **⑤padding 調整 - Section Container（grid.css - 追加）**

```css
/* Responsive Design */
@media (max-width: 768px) {
  .about-grid {
    grid-template-columns: 1fr;
    gap: var(--spacing-md);
  }

  .contact-grid {
    grid-template-columns: 1fr;
    gap: var(--spacing-md);
  }

  .skills-grid {
    grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  }

  .projects-grid {
    grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  }

  .section-container {
    padding: var(--spacing-md) var(--spacing-sm);
  }

  .hero-content {
    padding: var(--spacing-md) var(--spacing-sm);
  }
}
```

---

### **⑥padding 調整 - Card Info（flexbox.css - 追加）**

```css
/* Responsive Design */
@media (max-width: 768px) {
  .main-navigation {
    flex-direction: column;
    gap: var(--spacing-md);
    padding: var(--spacing-sm) var(--spacing-md);
  }

  .nav-menu {
    flex-wrap: wrap;
    justify-content: center;
    gap: var(--spacing-md);
  }

  .footer-links {
    flex-wrap: wrap;
    justify-content: center;
    gap: var(--spacing-xs);
  }

  .skill-info {
    padding: var(--spacing-sm);
  }

  .project-info {
    padding: var(--spacing-sm);
  }
}
```

---

### **⑦ 画像・動画対応（grid.css - 追加）**

```css
/* Responsive Design */
@media (max-width: 768px) {
  .about-grid {
    grid-template-columns: 1fr;
    gap: var(--spacing-md);
  }

  .contact-grid {
    grid-template-columns: 1fr;
    gap: var(--spacing-md);
  }

  .skills-grid {
    grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  }

  .projects-grid {
    grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  }

  .section-container {
    padding: var(--spacing-md) var(--spacing-sm);
  }

  .hero-content {
    padding: var(--spacing-md) var(--spacing-sm);
  }

  img,
  video {
    max-width: 100%;
    height: auto;
  }
}
```

---

## オプション CSS - 実装順

### **オプション 1: Navigation 非表示（flexbox.css）**

```css
/* オプション1: Navigationを非表示（JavaScript講座で実装予定） */
@media (max-width: 768px) {
  .nav-menu {
    display: none;
  }
}
```

※既存の`.nav-menu`設定（`flex-wrap`等）を削除または上書き

---

### **オプション 2: Footer Navigation 非表示（flexbox.css）**

```css
/* オプション2: Footer Navigationを非表示 */
@media (max-width: 768px) {
  .footer-links {
    display: none;
  }
}
```

※既存の`.footer-links`設定を削除または上書き

---

### **オプション 3: Table 非表示（grid.css）**

**HTML 構造変更:**

```html
<h3 class="learning-history-title">学習履歴</h3>
<table class="learning-history">
  <!-- ... -->
</table>
```

**CSS:**

```css
/* オプション3: Tableを非表示（小画面対応） */
@media (max-width: 768px) {
  .learning-history-title,
  .learning-history {
    display: none;
  }
}


---

以上が追記内容です。

_改訂版作成日: 2025 年 11 月 22 日_
_対象: 高校生・CSS 初学者_
_前提: CSS 講座 ①②③④⑤⑥⑦⑧ 修了_
```
