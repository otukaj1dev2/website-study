CSS⑧ 基本方針を更新します。

---

# CSS 講座 ⑧ CSS Grid 基礎 基本方針（第 3 次改訂版）

**注意：この基本方針は、実際の講座作成過程で内容や順序を変更する可能性があります。**

---

## 講座概要

### 位置づけ

- **Stage 7**: CSS Grid 基礎
- CSS 講座 ⑧ として実施
- Flexbox 応用（CSS⑦）の後、CSS Grid 応用（CSS⑨）の前に学習

### 目的

2 次元レイアウトシステムである CSS Grid の基礎を理解し、サイト全体の構造とセクションレイアウトを実装する。grid-template-areas、grid-template-columns、repeat()、minmax()、auto-fit を習得する。

---

## 到達目標

### 必須習得項目

1. **CSS Grid の基本概念**

   - 2 次元レイアウトシステムの理解
   - Flexbox と Grid の使い分け

2. **サイト全体の Grid 構造**

   - grid-template-areas
   - grid-template-rows
   - grid-area
   - 視覚的な構造理解

3. **2 カラムレイアウト**

   - grid-template-columns（固定幅 + 可変幅）
   - gap
   - align-items

4. **レスポンシブなカードグリッド**

   - repeat()関数の段階的理解
   - auto-fit
   - minmax()

5. **flex: 1 の効果確認**

   - 横並びでのカード高さ揃え
   - Flexbox と Grid の組み合わせ

6. **レスポンシブデザインの試行錯誤**
   - minmax()の最大値を固定した時の問題
   - 1fr の重要性
   - カード幅が揃わない根本原因の発見
   - 構造とサイズの統一

---

## ファイル構成

```
css/
├── reset.css          # 既存ファイル
├── variables.css      # 既存ファイル
├── flexbox.css        # 既存ファイル（CSS⑧で一部修正・追加）
├── grid.css           # 今回新規作成
└── (その他既存CSS)

index.html             # 既存ファイル（構造変更）
```

---

## 講座構成

### 【準備】環境構築（5 分）

#### ① grid.css 作成

css フォルダ内に`grid.css`を作成

#### ② index.html に読み込み追加

```html
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>ポートフォリオ</title>
  <link rel="stylesheet" href="./css/reset.css" />
  <link rel="stylesheet" href="./css/variables.css" />
  <link rel="stylesheet" href="./css/grid.css" />
  <!-- 追加 -->
  <link rel="stylesheet" href="./css/flexbox.css" />
</head>
```

---

### 【Part 1】CSS Grid とは？（導入・10 分）

#### ① Flexbox との違い

**Flexbox:**

- 1 次元レイアウト（横 or 縦）
- CSS⑥⑦ で学習済み
- ナビゲーション、フッターで使用

**CSS Grid:**

- 2 次元レイアウト（横 and 縦）
- より複雑なレイアウトを簡単に
- ページ全体、カードレイアウトで使用

#### ② 視覚的説明

**Flexbox の例:**

```
[要素] [要素] [要素]  ← 1列に並べる
```

**Grid の例:**

```
[要素] [要素] [要素]  ← 行と列を同時に制御
[要素] [要素] [要素]
```

#### ③ 使い分けの基準

**Flexbox:**

- 1 方向の並び（横 or 縦）
- ナビゲーション、フッター
- 要素間の間隔調整

**Grid:**

- 2 方向の制御（横 and 縦）
- ページ全体の構造
- カードレイアウト

**重要:**
Flexbox と Grid は対立するものではなく、組み合わせて使います。

---

### 【Part 2】サイト全体の Grid 構造（20 分）

#### ① HTML の構造変更

index.html の`<body>`直下を`.site-grid`で囲みます。

**変更前:**

```html
<body>
  <header>
    <nav class="main-navigation">...</nav>
    ...
  </header>

  <main>
    <section id="about">...</section>
    ...
  </main>

  <footer>...</footer>
</body>
```

**変更後:**

```html
<body>
  <div class="site-grid">
    <header class="site-header">
      <nav class="main-navigation">...</nav>
      ...
    </header>

    <main class="site-main">
      <section id="about">...</section>
      ...
    </main>

    <footer class="site-footer">...</footer>
  </div>
</body>
```

**変更点:**

- `<div class="site-grid">`で全体を囲む
- `<header>`に`.site-header`クラス追加
- `<main>`に`.site-main`クラス追加
- `<footer>`に`.site-footer`クラス追加

#### ② 視覚効果付きの CSS 実装（ステップ 1）

grid.css に以下を記述：

#### ② 視覚効果の追加

まず、3 つのエリアを見やすくするために背景色を追加します。

grid.css に以下を記述：

```css
/* === CSS GRID LAYOUT (Stage 7: Grid基礎) === */
/* 2次元レイアウトシステム */

.site-header {
  background: #e3f2fd; /* 薄い青 */
}

.site-main {
  background: #f1f8e9; /* 薄い緑 */
}

.site-footer {
  background: #fce4ec; /* 薄いピンク */
}
```

**確認:**
ブラウザで見てください。3 つのエリアが色分けされています。

#### ③ Grid コンテナの作成

grid.css に追加：

```css
/* Site Grid: メインページ構造 */
.site-grid {
  display: grid;
}
```

**確認:**
見た目は変わりません。しかし、これで`.site-grid`が Grid コンテナになりました。

#### ④ コンテンツの削減

Grid の効果を分かりやすく見るために、main の内容を一時的に減らします。

index.html で About、Skills、Projects セクションを一時的にコメントアウト：

```html
<main class="site-main">
  <!-- <section id="about">...</section> -->
  <!-- <section id="skills">...</section> -->
  <!-- <section id="projects">...</section> -->
  <section id="contacts">...</section>
</main>
```

**確認:**
コンテンツが少なくなりました。

#### ⑤ grid-template-rows: 固定値で実験（ステップ 1）

grid.css の`.site-grid`に追加：

```css
.site-grid {
  display: grid;
  grid-template-rows: 100px 100px 100px;
}
```

**確認:**

- header: 100px
- main: 100px（**main が溢れています！**）
- footer: 100px

**問題:**
main のコンテンツが 100px では足りません。

#### ⑥ main の高さを調整

DevTools を開いて、2 行目の値を変更してみましょう：

```css
grid-template-rows: 100px 200px 100px; /* まだ足りない */
grid-template-rows: 100px 400px 100px; /* もう少し */
grid-template-rows: 100px 600px 100px; /* ちょうどいい！ */
grid-template-rows: 100px 700px 100px; /* 少し余る */
```

**600px くらいでちょうどいいですね。**

**でも、問題があります:**

- 画面サイズが変わったら?
- コンテンツが増えたら?
- 毎回調整するの?

#### ⑦ 1fr の導入（ステップ 2）

grid.css を以下に変更：

```css
.site-grid {
  display: grid;
  grid-template-rows: 100px 1fr 100px;
}
```

**確認:**

- main がちょうどいい高さになっています
- **1fr = 残りスペース全部**

**1fr の意味:**

- header（100px）と footer（100px）を引いた残り全部
- 画面サイズが変わっても自動調整
- コンテンツに応じて伸び縮み

#### ⑧ header と footer の値を変更して実験

DevTools で値を変更してみましょう：

```css
grid-template-rows: 200px 1fr 100px; /* headerを大きく */
```

**確認:**
main の高さが変わりましたね！

```css
grid-template-rows: 100px 1fr 200px; /* footerを大きく */
```

**確認:**
また main の高さが変わりました。

**これが 1fr の力です:**
header や footer が変わると、main が自動で調整されます。

元に戻します：

```css
grid-template-rows: 100px 1fr 100px;
```

#### ⑨ auto の導入（ステップ 3）

実は、header と footer は「内容に応じた高さ」にしたいので、固定値ではなく`auto`を使います。

grid.css を以下に変更：

```css
.site-grid {
  display: grid;
  grid-template-rows: auto 1fr auto;
}
```

**確認:**

- header: 内容に応じた高さ（ナビゲーションの高さ）
- main: 残りスペース全部
- footer: 内容に応じた高さ

**auto の意味:**

- 要素の内容に必要な高さだけ
- 内容が増えれば高くなる
- 内容が減れば低くなる

#### ⑩ min-height: 100vh の追加（ステップ 4）

今、footer の位置を確認してください。コンテンツが少ないので、footer が画面の途中にありますね。

grid.css に`min-height: 100vh;`を追加：

```css
.site-grid {
  display: grid;
  grid-template-rows: auto 1fr auto;
  min-height: 100vh;
}
```

**確認:**
footer が画面下部に移動しました！

**min-height: 100vh の意味:**

- **100vh**: 画面の高さ（Viewport Height）
- **min-height**: 最低でもこの高さ
- コンテンツが少なくても、画面いっぱいに
- コンテンツが多い時は、それ以上に伸びる

**効果:**

- コンテンツが少ない時: footer が画面下部に
- コンテンツが多い時: 自動的に伸びる

#### ⑪ コンテンツを元に戻す

index.html のコメントアウトを解除して、元のコンテンツに戻します。

**確認:**

- コンテンツが多くなっても、レイアウトは崩れていません
- Grid が自動的に調整しています

**重要:**
今、`min-height: 100vh`があってもなくても見た目は同じです。これについては、後の【コラム】で説明します。

#### ⑫ DevTools で構造確認

**説明:**
「DevTools を開いて、Grid の構造をもっと詳しく確認しましょう。」

**手順:**

1. F12 キーで DevTools を開く
2. Elements タブで.site-grid を選択
3. Layout タブを開く
4. Grid 表示を ON

**確認:**

- auto、1fr、auto の領域が表示される
- 各エリアの高さが分かる
- Grid の構造が視覚化される

**これが DevTools の便利な使い方です！**

**説明:**
「Grid の効果をもっと分かりやすく見るために、main の内容を一時的に減らしてみましょう。」

**実験:**

1. About セクションの内容を一時的にコメントアウト
2. ブラウザで確認

**変化:**

- footer が画面下部に残る
- main が伸びてスペースを埋める

**これが Grid の力です！**

元に戻します。

---

### 【Part 3】About Section の Grid（15 分）

#### ① 現状の確認

About セクションを見てください。

**現在の問題:**

- 画像とテキストが縦に並んでいる
- 横に並べたい

#### ② HTML の構造変更

index.html の About セクションを以下のように変更：

**変更前（現在の状態）:**

```html
<section id="about">
  <h2 class="section-title">About Me</h2>
  <img src="./images/profile.jpg" alt="プロフィール画像" />
  <h3>学習の軌跡</h3>
  <p>...</p>
  <!-- テーブル等 -->
</section>
```

**変更後:**

```html
<section id="about">
  <h2 class="section-title">About Me</h2>
  <div class="about-grid">
    <div class="about-image">
      <img src="./images/profile.jpg" alt="プロフィール画像" />
    </div>
    <div class="about-content">
      <h3>学習の軌跡</h3>
      <p>...</p>
      <!-- テーブル等 -->
    </div>
  </div>
</section>
```

**変更点:**

- `.about-grid`で画像とテキストを囲む
- `.about-image`で画像を囲む
- `.about-content`でテキスト部分を囲む

**`.about-image`の役割:**

- HTML の構造を整理するための div
- Grid Item として機能：`.about-grid`のグリッドアイテムになる
- 構造の明確化：「画像エリア」と「コンテンツエリア」を明確に分ける

#### ③ .about-grid の CSS 実装

grid.css に追加：

```css
/* About Section Grid */
.about-grid {
  display: grid;
  grid-template-columns: 300px 1fr;
  gap: var(--spacing-lg);
  align-items: start;
}
```

**確認:**

- 画像が左、テキストが右
- 2 カラムレイアウト完成！

#### ④ grid-template-columns の詳細説明

```css
grid-template-columns: 300px 1fr;
```

**意味:**

- **1 列目**: 300px（固定幅）
- **2 列目**: 1fr（残りスペース全て）

**効果:**

- 画像エリアは常に 300px
- テキストエリアが残りスペースを使う
- 画面幅に応じてテキストエリアが伸び縮み

#### ⑤ gap の復習

```css
gap: var(--spacing-lg);
```

- Grid/Flexbox の両方で使える
- 要素間の間隔を設定
- var(--spacing-lg)は 3rem（48px）

#### ⑥ align-items: start の説明

```css
align-items: start;
```

**意味:**

- 縦方向の配置を上揃え
- start = 上揃え

**デフォルトは stretch:**

- 縦方向に要素を伸ばす
- 今回は上揃えにしたい

#### ⑦ 実験：align-items の値を変更

DevTools で試してみましょう：

```css
align-items: stretch; /* デフォルト */
```

変化を確認してください。

```css
align-items: center; /* 中央揃え */
```

```css
align-items: end; /* 下揃え */
```

元に戻します：

```css
align-items: start;
```

---

### 【Part 4】Skills Section の Grid（20 分）

#### ① 現状の確認

Skills セクションを見てください。

**現在の問題:**

- 画像、h3、p が直接 section 内に並んでいる
- カードとして横に並べたい
- 画面幅に応じて自動調整したい

#### ② HTML の構造変更

index.html の Skills セクションを以下のように変更：

**変更前（現在の状態）:**

```html
<section id="skills">
  <h2 class="section-title">Skills</h2>
  <!-- 既に追加済み -->
  <img src="./images/skill-3d.png" alt="3Dデザイン作品" />
  <h3>3Dデザイン</h3>
  <p>...</p>

  <img src="./images/skill-programming.png" alt="プログラミング画面" />
  <h3>プログラミング</h3>
  <p>...</p>

  <img src="./images/skill-web.png" alt="Web開発画面" />
  <h3>Web開発</h3>
  <p>...</p>
</section>
```

**変更後:**

```html
<section id="skills">
  <h2 class="section-title">Skills</h2>
  <div class="skills-grid">
    <div class="skill-card">
      <img src="./images/skill-3d.png" alt="3Dデザイン作品" />
      <h3>3Dデザイン</h3>
      <p>...</p>
    </div>

    <div class="skill-card">
      <img src="./images/skill-programming.png" alt="プログラミング画面" />
      <h3>プログラミング</h3>
      <p>...</p>
    </div>

    <div class="skill-card">
      <img src="./images/skill-web.png" alt="Web開発画面" />
      <h3>Web開発</h3>
      <p>...</p>
    </div>
  </div>
</section>
```

**変更点:**

- `.skills-grid`で全体を囲む
- 各スキル（画像・h3・p）を`.skill-card`で囲む

**なぜ`.skill-card`で囲むのか？**

`.skills-grid`に`display: grid`を適用すると、**直接の子要素**が Grid Item になります。

もし囲まないと：

- img、h3、p がバラバラに Grid Item になる（9 個の Grid Item）
- 意図しないレイアウトになる

`.skill-card`で囲むと：

- 3 つのカードが Grid Item になる
- カードとして横に並べられる

#### ③ .skills-grid の CSS 実装（ステップ 1：固定 3 列）

grid.css に追加：

```css
/* Skills Grid */
.skills-grid {
  display: grid;
  grid-template-columns: 1fr 1fr 1fr;
  gap: var(--spacing-md);
}
```

**確認:**

- 3 枚のカードが横並び
- 均等に配置されている

**説明:**
「1fr 1fr 1fr は、3 つの列を均等に分割します。」

#### ④ repeat()関数の導入（ステップ 2）

grid.css の`.skills-grid`を以下に変更：

```css
.skills-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: var(--spacing-md);
}
```

**確認:**

- 見た目は変わらない
- でも、コードが簡潔になった

**repeat()の説明:**

```css
repeat(3, 1fr)
```

これは以下と同じ：

```css
1fr 1fr 1fr
```

**repeat()の構文:**

```css
repeat(繰り返し回数, 列の幅)
```

#### ⑤ 問題の提起

**実験:**
画面幅を狭めてみてください。

**問題:**

- カードが小さくなりすぎる
- 読みにくい
- はみ出す可能性も

**解決したいこと:**

- 画面幅に応じて列数を自動調整
- 1 列、2 列、3 列と変化させたい

#### ⑥ auto-fit の導入（ステップ 3）

grid.css の`.skills-grid`を以下に変更：

```css
.skills-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, 350px);
  gap: var(--spacing-md);
}
```

**確認:**

- 画面幅を変えてみてください
- 自動で列数が調整される！

**auto-fit の説明:**

```css
repeat(auto-fit, 350px)
```

**意味:**

- 画面幅に応じて自動で列数を調整
- 350px のカードが入る分だけ横に並べる
- 入らなくなったら次の行へ

**例:**

**画面幅が広い時（1200px 以上）:**

```
[カード] [カード] [カード]  ← 3列
```

**画面幅が狭い時（800px 程度）:**

```
[カード] [カード]  ← 2列
[カード]
```

**更に狭い時（500px 以下）:**

```
[カード]  ← 1列
[カード]
[カード]
```

#### ⑦ 問題の提起（再び）

**現在の問題:**

- カードの横幅が 350px 固定
- 画面幅が広い時、右側に余白ができる
- カードが伸びて余白を埋めてほしい

#### ⑧ minmax()の導入（ステップ 4）

grid.css の`.skills-grid`を以下に変更：

```css
.skills-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
  gap: var(--spacing-md);
}
```

**確認:**

- 画面幅を広げてください
- カードが伸びて余白を埋める！

**minmax()の説明:**

```css
minmax(350px, 1fr)
```

**意味:**

- **最小値**: 350px
- **最大値**: 1fr（等分）

**効果:**

- カードの幅は最低 350px
- 余裕があれば 1fr で等分
- 画面幅に応じて柔軟に調整

#### ⑨ 全体の仕組みのまとめ

```css
grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
```

**動作:**

1. 画面幅を確認
2. 350px 以上のカードが何枚入るか計算
3. 入る分だけ横に並べる
4. 残りスペースを等分（1fr）
5. 入らなくなったら次の行へ

**これがレスポンシブデザインの基本！**

#### ⑩ 実験：minmax の値を変更

DevTools で試してみましょう：

```css
minmax(500px, 1fr)  /* 最小値を大きく */
```

- カードが 2 列になる（1 列に 2 枚しか入らない）

```css
minmax(200px, 1fr)  /* 最小値を小さく */
```

- カードが 4 列以上になる可能性

元に戻します：

```css
minmax(350px, 1fr)
```

---

### 【Part 5】Projects Section の Grid（30 分）

#### ① 現状の確認

Projects セクションを見てください。

**現在の問題:**

- 3 枚のカードが縦に並んでいる
- 横に並べたい

#### ② HTML の構造変更

index.html の Projects セクションを以下のように変更：

**変更前（現在の状態）:**

```html
<section id="projects">
  <h2 class="section-title">Projects</h2>

  <article class="project-card">
    <video controls poster="./images/gas-game-poster.jpg">
      <source src="./video/gas-game-demo.mp4" type="video/mp4" />
      お使いのブラウザでは、この動画を再生できません。
    </video>
    <div class="project-info">
      <h3>GASミニゲーム</h3>
      <p>...</p>
      <div class="project-tech">
        <span class="tech-tag">Gemini AI</span>
        <span class="tech-tag">Google Apps Script</span>
        <span class="tech-tag">JavaScript</span>
      </div>
    </div>
  </article>

  <article class="project-card">
    <img src="./images/project-3d-keychain.png" alt="3Dキーホルダー" />
    <div class="project-info">
      <h3>3Dキーホルダー</h3>
      <p>...</p>
      <div class="project-tech">
        <span class="tech-tag">thinkerCAD</span>
        <span class="tech-tag">BambuStudio</span>
        <span class="tech-tag">3D printer</span>
      </div>
    </div>
  </article>

  <article class="project-card">
    <img
      src="./images/projects-sites.png"
      alt="成果物まとめサイトのスクリーンショット"
    />
    <div class="project-info">
      <h3>成果物まとめサイト</h3>
      <p>...</p>
      <div class="project-tech">
        <span class="tech-tag">Google Sites</span>
        <span class="tech-tag">Web Publishing</span>
      </div>
    </div>
  </article>
</section>
```

**変更後:**

```html
<section id="projects">
  <h2 class="section-title">Projects</h2>
  <div class="projects-grid">
    <article class="project-card">
      <video controls poster="./images/gas-game-poster.jpg">
        <source src="./video/gas-game-demo.mp4" type="video/mp4" />
        お使いのブラウザでは、この動画を再生できません。
      </video>
      <div class="project-info">
        <h3>GASミニゲーム</h3>
        <p>...</p>
        <div class="project-tech">
          <span class="tech-tag">Gemini AI</span>
          <span class="tech-tag">Google Apps Script</span>
          <span class="tech-tag">JavaScript</span>
        </div>
      </div>
    </article>

    <article class="project-card">
      <img src="./images/project-3d-keychain.png" alt="3Dキーホルダー" />
      <div class="project-info">
        <h3>3Dキーホルダー</h3>
        <p>...</p>
        <div class="project-tech">
          <span class="tech-tag">thinkerCAD</span>
          <span class="tech-tag">BambuStudio</span>
          <span class="tech-tag">3D printer</span>
        </div>
      </div>
    </article>

    <article class="project-card">
      <img
        src="./images/projects-sites.png"
        alt="成果物まとめサイトのスクリーンショット"
      />
      <div class="project-info">
        <h3>成果物まとめサイト</h3>
        <p>...</p>
        <div class="project-tech">
          <span class="tech-tag">Google Sites</span>
          <span class="tech-tag">Web Publishing</span>
        </div>
      </div>
    </article>
  </div>
</section>
```

**変更点:**

- `.projects-grid`で 3 つの article を囲む

#### ③ grid.css に追加

grid.css に以下を追加：

```css
/* Projects Grid */
.projects-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(400px, 1fr));
  gap: var(--spacing-md);
}
```

**確認:**

- 3 枚のカードが横並び
- でも、カードの高さが揃っていない

**問題:**

- カード 1（GAS ミニゲーム）：説明文が長い → カード全体が高い
- カード 2（3D キーホルダー）：説明文が長い → カード全体が高い
- カード 3（まとめサイト）：説明文が短い → カード全体が低い

#### ④ 問題の確認：カードの高さが揃わない

**なぜ高さが揃わないのか？**

CSS⑦ で`.project-info p`に`flex: 1`を付けませんでした。

**理由を思い出しましょう:**

CSS⑦ の時点では、カードは縦に並んでいました。
縦に並んでいる時は、flex: 1 の効果が分かりにくかったのです。

でも今、カードが横並びになりました。
横並びにすると、flex: 1 の効果が明確になります。

#### ⑤ flex: 1 の追加

flexbox.css を開いて、`.project-info p`を修正します：

**変更前（CSS⑦ の状態）:**

```css
.project-info p {
  margin-bottom: var(--spacing-sm);
}
```

**変更後:**

```css
.project-info p {
  flex: 1;
  margin-bottom: var(--spacing-sm);
}
```

**確認:**

- カードの高さが揃いました！

これが CSS⑦ で学んだ`flex: 1`の効果が、横並びで明確に見える瞬間です！

#### ⑥ flex: 1 の効果の詳細説明

**CSS⑦ での状態（縦並び）:**

```
カード1（説明文：長い）
┌─────────────┐
│ 画像         │
│ h3          │
│ p（長い）    │
│ p（長い）    │
│ .tech       │
└─────────────┘

カード2（説明文：短い）
┌─────────────┐
│ 画像         │
│ h3          │
│ p（短い）    │
│ .tech       │
└─────────────┘
```

高さがバラバラ。でも縦並びなので問題なし。

**CSS⑧ での状態（横並び + flex: 1）:**

```
カード1（説明文：長い）    カード2（説明文：短い）
┌─────────────┐        ┌─────────────┐
│ 画像         │        │ 画像         │
│ h3          │        │ h3          │
│ p（長い）    │        │ p（短い）    │
│ p（長い）    │        │ 　          │ ← 伸びる
│ .tech       │        │ .tech       │
└─────────────┘        └─────────────┘
```

説明文(.project-info p)が残りスペースを埋めるので、カード全体の高さが揃う。

#### ⑦ なぜ CSS⑦ で flex: 1 を使わなかったのか

**理由:**

1. **縦並びでは効果が分かりにくい**

   - カードが縦に並んでいる時は、高さが揃っていなくても目立たない

2. **学習の焦点を明確にするため**

   - CSS⑦: Flexbox の応用（flex-wrap, flex-direction, flex: 1 の構造化）
   - CSS⑧: Grid でカードを横並び → flex: 1 の効果を実感

3. **Flexbox と Grid の組み合わせ**
   - Grid で横並びにする（2 次元レイアウト）
   - Flexbox で内部を制御する（1 次元レイアウト）
   - この組み合わせが現代 Web の基本

#### ⑧ 新たな問題の発見：Skills と Projects のカード幅が揃わない

**実験してみましょう:**

画面幅を変えながら、Skills セクションと Projects セクションを見比べてください。

**気づき:**

- カードの幅が微妙に違う
- 特に 3 列表示になった時に顕著

**原因:**

```css
.skills-grid {
  grid-template-columns: repeat(auto-fit, minmax(350px, 1fr)); /* 最小350px */
}

.projects-grid {
  grid-template-columns: repeat(auto-fit, minmax(400px, 1fr)); /* 最小400px */
}
```

最小幅が違うので、カード幅が揃いません。

#### ⑨ 試行錯誤 1：最大幅を固定してみる

**試してみた解決策:**

DevTools で`.skills-grid`と`.projects-grid`を以下に変更：

```css
.skills-grid {
  grid-template-columns: repeat(
    auto-fit,
    minmax(350px, 400px)
  ); /* 最大400pxに固定 */
}

.projects-grid {
  grid-template-columns: repeat(
    auto-fit,
    minmax(400px, 400px)
  ); /* 最大400pxに固定 */
}
```

**確認:**
画面幅を広げてみてください。

**結果：NG**

- カードが 400px で止まる
- 右側に余白ができる
- レスポンシブ性が失われる

**これが 1fr を切ったことの弊害です。**

元に戻します（minmax(350px, 1fr)と minmax(400px, 1fr)）。

#### ⑩ 試行錯誤 2：最小幅を統一してみる

**試してみた解決策:**

DevTools で`.skills-grid`を以下に変更：

```css
.skills-grid {
  grid-template-columns: repeat(auto-fit, minmax(400px, 1fr)); /* 400pxに統一 */
}
```

**確認:**
画面幅を変えてみてください。

**結果：少し改善、でも完璧ではない**

- 2 列以下では良い
- でも 3 列表示になると、まだ微妙にズレる

なぜでしょうか？

元に戻します（minmax(350px, 1fr)）。

#### ⑪ 根本原因の発見

DevTools で画像のサイズを確認してみましょう。

**確認方法:**

1. Skills の画像を選択 → Computed タブでサイズを確認
2. Projects の画像を選択 → Computed タブでサイズを確認

**発見:**

- Skills の画像：約 360×200px
- Projects の画像：約 491×273px

**根本原因:**

1. `.project-card`には`display: flex; flex-direction: column;`がある（CSS⑦ で追加）
2. `.skill-card`には Flex がない
3. 画像/動画の元のサイズが異なる
4. 結果：カード全体のサイズが変わってしまう

#### ⑫ 解決策 1：Skills にも Flex を適用

grid.css に一時的に追加：

```css
/* Skill Card - 一時的に追加（この講座の最後にflexbox.cssへ移動） */
.skill-card {
  display: flex;
  flex-direction: column;
}
```

**確認:**
少し改善しました。

**効果:**

- Skills と Projects の挙動が統一される

#### ⑬ 解決策 2：画像/動画のサイズを統一

grid.css に一時的に追加：

```css
/* Project Card Media - 一時的に追加（CSS⑩でcomponents.cssへ移動） */
.project-card video,
.project-card img {
  width: 100%;
  height: 250px;
  object-fit: cover;
}
```

**確認:**

- カードのサイズが揃いました！

**object-fit: cover の説明:**

- 画像のアスペクト比を保ちながら、指定した領域を埋める
- はみ出た部分はトリミングされる

#### ⑭ 整理：適切なファイルへ移動

**現在、grid.css に一時的に追加したスタイル:**

1. `.skill-card { display: flex; flex-direction: column; }`
2. `.project-card video, .project-card img { ... }`

**整理:**

flexbox.css を開いて、`.nav-menu`の直下、`.project-tech`の直上に追加：

```css
/* CSS⑧で追加：Skills Card */
.skill-card {
  display: flex;
  flex-direction: column;
}
```

grid.css から`.skill-card`を削除します。

**grid.css に残す（CSS⑩ まで）:**

```css
/* Project Card Media - 一時的に追加（CSS⑩でcomponents.cssへ移動） */
.project-card video,
.project-card img {
  width: 100%;
  height: 250px;
  object-fit: cover;
}
```

これは CSS⑩（components.css 講座）で components.css へ移動します。

---

## 完成時のコード全体

### grid.css（最終版）

```css
/* === CSS GRID LAYOUT (Stage 7: Grid基礎) === */
/* 2次元レイアウトシステム */

/* Site Grid: メインページ構造 */
.site-grid {
  display: grid;
  grid-template-rows: auto 1fr auto;
  min-height: 100vh;
  grid-template-areas:
    "header"
    "main"
    "footer";
}

.site-header {
  grid-area: header;
}

.site-main {
  grid-area: main;
}

.site-footer {
  grid-area: footer;
}

/* About Section Grid */
.about-grid {
  display: grid;
  grid-template-columns: 300px 1fr;
  gap: var(--spacing-lg);
  align-items: start;
}

/* Skills Grid */
.skills-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
  gap: var(--spacing-md);
}

/* Projects Grid */
.projects-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(400px, 1fr));
  gap: var(--spacing-md);
}

/* Project Card Media - 一時的に追加（CSS⑩でcomponents.cssへ移動） */
.project-card video,
.project-card img {
  width: 100%;
  height: 250px;
  object-fit: cover;
}
```

### flexbox.css（CSS⑧ での追加・修正箇所）

`.nav-menu`の直下、`.project-tech`の直上に追加：

```css
/* CSS⑧で追加：Skills Card */
.skill-card {
  display: flex;
  flex-direction: column;
}
```

既存の`.project-info p`を修正：

```css
/* CSS⑧で修正：flex: 1追加 */
.project-info p {
  flex: 1;
  margin-bottom: var(--spacing-sm);
}
```

---

## 教え方のポイント

### 実践重視

- DevTools で値を変更しながら確認
- Before/After の比較を明確に
- 画面幅を変えて動作確認

### 視覚的理解

- 一時的な背景色と隙間で Grid 構造を可視化
- DevTools の Grid 表示機能を活用
- カードの高さ揃えのビフォーアフター
- flex: 1 の効果を視覚的に確認

### つまずきポイントの先回り

- **grid-template-areas**：視覚的で分かりやすいことを強調
- **repeat()の段階的導入**：固定 → repeat() → auto-fit → minmax()
- **flex: 1 の効果**：縦並びでは分かりにくい、横並びで明確
- **minmax()の最大値**：1fr を切ると余白ができる
- **カード幅が揃わない原因**：構造とサイズの違い

### 試行錯誤の重要性

- **最大幅固定の失敗**：レスポンシブ性が失われる
- **最小幅統一の限界**：完全には解決しない
- **根本原因の発見**：DevTools で画像サイズを確認
- **段階的な解決**：Flex を追加 → サイズを統一

---

## 練習問題

### 問題 1（基本）

.about-grid の grid-template-columns を変更して、画像エリアの幅を変えてみよう

**例:**

```css
grid-template-columns: 400px 1fr; /* 画像エリアを広く */
```

### 問題 2（応用）

.skills-grid の minmax()の最小値を変更して、カードの並び方がどう変わるか確認しよう

**例:**

```css
minmax(500px, 1fr)  /* 最小値を大きく */
```

### 問題 3（発展）

.about-grid の align-items を変更して、画像とテキストの縦位置がどう変わるか確認しよう

---

## 成功指標

### 理解度チェックポイント

- [ ] CSS Grid と Flexbox の違いを説明できる
- [ ] grid-template-areas でレイアウトを表現できる
- [ ] grid-template-columns で列幅を制御できる
- [ ] repeat()、auto-fit、minmax()を段階的に理解している
- [ ] レスポンシブなカードグリッドを作れる
- [ ] flex: 1 でカードの高さを揃えられる
- [ ] Flexbox と Grid の組み合わせを理解している
- [ ] DevTools で Grid の構造を確認できる
- [ ] minmax()の最大値に 1fr を使う重要性を理解している
- [ ] カード幅が揃わない根本原因を発見できる
- [ ] 構造とサイズを統一して問題を解決できる

### 次回（CSS⑨ CSS Grid 応用）への準備完了度

- [ ] CSS Grid の基礎を理解している
- [ ] レスポンシブなレイアウトを作れる
- [ ] Flexbox と Grid を組み合わせて使える
- [ ] より複雑なレイアウトへの期待

---

## 時間配分（目安 100 分）

1. 準備: 5 分
2. Part 1（導入）: 10 分
3. Part 2（サイト全体 Grid）: 20 分
4. Part 3（About Grid）: 15 分
5. Part 4（Skills Grid）: 20 分
6. Part 5（Projects Grid）: 30 分
7. 練習問題・まとめ: 10 分

**注意：各 Part 間で適宜休憩を挟む**

---

## 注意事項

### やらないこと（次回 CSS⑨ 以降へ）

- Contact Section の Grid（CSS⑨ へ）
- メディアクエリの詳細実装（CSS⑨ へ）
- max-width、margin: 0 auto（CSS⑨ で--container-width 定義後に追加）
- grid-auto-flow（中級へ）
- grid-column / grid-row（中級へ）
- 複雑な grid-template-areas（中級へ）

### 強調すること

- **Flexbox と Grid の使い分け**：1 次元 vs 2 次元
- **視覚的な理解**：一時的な背景色と DevTools の活用
- **repeat()の段階的導入**：固定 → repeat() → auto-fit → minmax()
- **grid-template-areas の視覚的分かりやすさ**
- **Flexbox と Grid の組み合わせ**：現代 Web の基本パターン
- **試行錯誤の価値**：失敗から学ぶレスポンシブデザイン
- **minmax()の 1fr の重要性**：レスポンシブ性を維持
- **根本原因の発見力**：DevTools で問題を特定
- **次回への期待**：Contact Section の Grid、メディアクエリ

---

## 次回（CSS⑨）への接続

CSS⑧ で学んだ CSS Grid の基礎を踏まえ、CSS⑨ では以下を学習します：

- Contact Section の Grid（2 カラムレイアウト）
- --container-width 変数の定義
- max-width と margin: 0 auto の追加
- メディアクエリの詳細実装
- レスポンシブデザインの完成

---

## 改定履歴

### 第 3 次改訂版（2025 年 11 月 9 日）

**主な変更点:**

1. **Part 2 の大幅改訂（維持）**

   - 一時的な背景色と隙間を追加（視覚効果）
   - 背景色を#f0f0f0 から#000000（黒）に変更
   - DevTools での構造確認を追加
   - 視覚効果の削除プロセスを明示
   - main の内容削減実験を追加

2. **Part 4 の段階的導入（維持）**

   - ステップ 1: 固定 3 列（1fr 1fr 1fr）
   - ステップ 2: repeat()関数
   - ステップ 3: auto-fit
   - ステップ 4: minmax()
   - 各ステップで問題提起 → 解決の流れ

3. **Part 5 の大幅拡充（新規）**

   - flex: 1 の追加とその効果確認
   - Skills と Projects のカード幅が揃わない問題の発見
   - 試行錯誤 1：最大幅を固定（minmax(350px, 400px)）→ NG
   - 試行錯誤 2：最小幅を統一（minmax(400px, 1fr)）→ 改善不十分
   - 根本原因の発見：Flex の有無と画像サイズの違い
   - 解決策 1：.skill-card に Flex を適用
   - 解決策 2：画像/動画のサイズを統一（object-fit: cover）
   - 適切なファイルへの整理（flexbox.css へ移動）

4. **HTML の現状反映**

   - Part 3：About セクションの変更前の状態を実際の HTML に合わせて修正
   - Part 4：Skills セクションの変更前の状態を実際の HTML に合わせて修正
   - Part 5：Projects セクションの変更前の状態を実際の HTML に合わせて修正

5. **到達目標の追加**

   - レスポンシブデザインの試行錯誤
   - minmax()の最大値を固定した時の問題
   - 1fr の重要性
   - カード幅が揃わない根本原因の発見
   - 構造とサイズの統一

6. **成功指標の追加**

   - minmax()の最大値に 1fr を使う重要性を理解している
   - カード幅が揃わない根本原因を発見できる
   - 構造とサイズを統一して問題を解決できる

7. **時間配分の調整**

   - Part 5: 20 分 → 30 分（試行錯誤の追加により）
   - 合計: 90 分 → 100 分

8. **教え方のポイントの追加**
   - 試行錯誤の重要性セクションを新規追加
   - 失敗から学ぶプロセスの重視

**メモ事項:**

1. **Part 3：.about-image の役割説明**

   - HTML の構造を整理するための div
   - Grid Item として機能
   - 構造の明確化

2. **Part 4：.skill-card で囲む理由**

   - Grid Item として機能させるため
   - 直接の子要素が Grid Item になる仕組み
   - 9 個のバラバラなアイテムではなく、3 つのカードとして扱う

3. **Part 5：HTML の現状**

   - CSS⑦ の構造と異なる点を明記
   - `<video>`と`<img>`が`.project-media`で囲まれていない

4. **ファイル移動の計画**

   - `.skill-card`：CSS⑧ の最後に flexbox.css へ移動
   - `.project-card video, .project-card img`：CSS⑩ で components.css へ移動

5. **背景色の変更**
   - gap の背景色は灰色(#f0f0f0)より黒(#000000)の方が視覚的に分かりやすい

---

_第 3 次改訂版作成日: 2025 年 11 月 9 日_  
_対象: 高校生・CSS 初学者_  
_前提: CSS 講座 ①②③④⑤⑥⑦ 修了_

---

追記分。最後に必ず確認

#### 【コラム】なぜ min-height: 100vh を書くのか?

講座内では「全画面レイアウトを作る時の一般的な書き方」として紹介しましたが、もう少し詳しく説明します。

**コンテンツ量による違い:**

今回のポートフォリオサイトのように、コンテンツが多い場合、`min-height: 100vh`があっても、なくても見た目は同じです。画面に違いは出ません。

では、なぜ書くのでしょうか?

**理由 1: コミュニケーションツールとしてのコード**

```css
.site-grid {
  display: grid;
  grid-template-rows: auto 1fr auto;
  min-height: 100vh; /* これがあることで... */
}
```

CSS Grid で全画面レイアウト(header/main/footer 構造)を作る時、`min-height: 100vh`を使うのは**業界標準のパターン**です。多くのチュートリアル、技術記事、実際のプロジェクトで使われています。

つまり、この 1 行があることで:

- 他の開発者が見た時に「ああ、全画面 Grid レイアウトだ」と**即座に理解できる**
- わざわざコメントを書かなくても、**コード自体が設計意図を説明**している
- 「この Grid は全画面ベースの設計です」というメッセージになる

プログラミングでは、コードは**機械に命令するだけでなく、人間に意図を伝えるもの**でもあります。

**理由 2: 保守性・拡張性**

将来、誰かが(または自分が):

- セクションを削除してコンテンツを減らした
- 新しいページを追加して、コンテンツが少ないページができた

こんな時でも、`min-height: 100vh`があれば:

- レイアウトが崩れない
- footer が画面の途中に浮かない
- 追加の調整が不要

**まとめ:**

`min-height: 100vh`は:

- **今すぐ必要ではないけれど**
- **他の開発者に設計意図を伝えるために書く**(業界標準パターンとして)
- **将来の変更に備えて書く**(保守性のために)

プログラミングでは、「動けばいい」だけでなく、「読みやすく、保守しやすいコード」も大切です。そして、**広く使われているパターンを使うことで、コード自体がコミュニケーションツールになる**のです。

CSS⑧ 基本方針への追記分を整理して作成します。

---

## Part 2 の追記・修正内容

### ⑥ main の高さを調整

**grid-template-rows とは?**

```css
grid-template-rows: 100px 100px 100px;
```

このプロパティは、Grid の**行(row)の高さ**を決めます。

- **1 つ目の値(100px)**: 1 行目(header)の高さ
- **2 つ目の値(100px)**: 2 行目(main)の高さ
- **3 つ目の値(100px)**: 3 行目(footer)の高さ

つまり、3 つの値で 3 つの行の高さを指定しています。

100px で指定しているので、header、main、footer の表示領域の高さが 100px になっているんです。その領域で足りない部分が下側にあふれていて表示が壊れたんです。

**実際に値を変更して確認してみましょう。**

grid.css の`.site-grid`を以下のように変更してください:

```css
.site-grid {
  display: grid;
  grid-template-rows: 200px 100px 100px;
}
```

ブラウザで確認してください。
header の高さが増えて、「デジタルクリエイター」の文字までちゃんと表示されましたか?
header 部分の表示は padding が 32px、コンテンツ部分が 136px になってちょうどいい感じですかね?

**ちょっと、自由に 3 つの数値を変更してみてください。ちょうどいいところを探してみましょう。**

(数分、自由に試してもらう)

見つかりましたか?

画像は次の数値にしたときです。

```css
grid-template-rows: 200px 600px 50px;
```

この辺りがちょうど良いですか?

**しかし、これを毎回行うのは大変ですよね。この問題を解決していきます。**

---

### ⑦ 1fr の導入(ステップ 2)

**1fr とは?**

毎回、ピクセル値を調整するのは大変です。
そこで、CSS には便利な単位があります。それが**1fr**です。

**fr = fraction(フラクション = 分数・比率)**

1fr を使うには、まず**全体の高さ**を決める必要があります。

grid.css の`.site-grid`を以下のように変更してください:

```css
.site-grid {
  display: grid;
  grid-template-rows: 100px 1fr 100px;
  height: 100vh;
}
```

ブラウザで確認してください。

**何が起きましたか?**

- footer が画面の下部に移動しました!
- main が残りスペースを全部使っています

**height: 100vh の意味:**

まず、**vh**という単位について説明します。

- **vh** = **V**iewport **H**eight(ビューポート ハイト)
- **Viewport** = ブラウザの表示領域(画面に見えている部分)
- **Height** = 高さ

**100vh** = ブラウザの表示領域の高さの 100%

つまり:

- 1vh = 画面の高さの 1%
- 100vh = 画面の高さの 100%(画面いっぱい)

例えば:

- 画面の高さが 800px なら → 100vh = 800px
- 画面の高さが 1000px なら → 100vh = 1000px

**height: 100vh**と書くと、「この要素の高さを画面の高さいっぱいにする」という意味になります。

これで、`.site-grid`が画面全体の高さになり、その中で 1fr が「残りスペース」を計算できるようになります。

**1fr とは**

先ほどの「下の余白をなくす」という問題を解決したのが、この**1fr**という新しい単位です。

**fr**は**fraction(フラクション)**の略で、「分数」や「比率」を意味します。これは「スペースの分け方」を指定する単位です。

しっくりこないと思うので少し詳しく説明していきます。

**①「残りスペース」をまず見つける**

まず、Grid コンテナ全体で確保されている高さ(今回の場合は 100vh)から、固定サイズや auto で使われた高さを差し引きます。

```
残りのスペース = 100vh - (headerの高さ + footerの高さ)
```

今回なら 100vh(900px) - (header 177px + footer 45px) = 678px が残りのスペースです。fr 以外の所で決まっている高さを除くんです。

**②「残りスペース」を比率で分ける**

もし`grid-template-rows: auto 1fr auto;`のように、fr が 1 つだけ(1fr)使われていたら、その 1fr が「残りスペース」の 100%(または 1/1)を占めることになります。

```
mainの高さ = 残りのスペース × (1/1) = 残りのスペース全部
```

この計算をするので**1fr を「残りスペース全部」**と説明しても間違いではないのです。

もし、main の下にさらに別のセクションを追加して、高さを分けたいと思ったとしましょう。例えば、`grid-template-rows: auto 2fr 1fr auto;`と書いた場合、main の 2fr と新しいセクションの 1fr で、合計 3fr になります。main は残りスペースの 2/3 を使い、新しいセクションは 1/3 を使います。

このように、**fr は「残りスペースを、指定した数値の比率で分けなさい」という指示**なんです。今回は 1fr だけだったので、「残りスペース全部」になったんです。

---

### ⑧ height から min-height への変更

**現在の問題点**

今のコードを確認してください。
このコードには 1 つ問題があります。

**実験してみましょう。**

index.html のコメントアウトを解除して、About、Skills、Projects の各セクションを元に戻してください。

```html
<main class="site-main">
  <section id="about">...</section>
  <section id="skills">...</section>
  <section id="projects">...</section>
  <section id="contacts">...</section>
</main>
```

ブラウザで確認しましょう。

コンテンツの量が増えたので、スクロールできるようになりました。問題がないようにみえませんか?

**しかし、見えない問題があるんです。**

今の状況を説明しましょう。`height: 100vh;`で画面の高さを固定したにもかかわらず、コンテンツの量が 100vh(900px)では収まらなくなっています。その結果、Grid コンテナの底を突き破ってコンテンツがあふれ出している状況なんです。footer も押し流されて下にいき、結果的に一番下に来ました。これをオーバーフローといいます。

つまり、**今は Grid コンテナが壊れているんです。**

\*正確にはコンテナが高さを固定したにも関わらず強制的に伸びている状態です。

この状況を**「技術負債」**といいます。

「今すぐは問題ないけど、将来必ず修正が必要になる設計上の欠陥」という意味です。

つまり、「今は大丈夫」でも、この固定された高さという欠陥のせいで、将来的にサイトのデザインを変えたり、新しいコンテンツを追加したりしたときに、意図しない問題が発生するリスクを抱えているんです。

**解決策**

Grid の高さが固定されているのでコンテナの底を突き破っています。この高さを柔軟にすればいいんです。

「必ず 100vh にする」という固定の指示(`height: 100vh`)をやめて、「最低でも 100vh にしてね、でも必要ならいくらでも伸びていいよ」という指示に変えましょう。

grid.css の`.site-grid`を以下のように変更してください。

```css
.site-grid {
  display: grid;
  grid-template-rows: auto 1fr auto;
  min-height: 100vh;
}
```

`min-height: 100vh;`は「最低でも画面の高さは 100vh は確保してね。でも必要なら伸びて OK」という、どんな量のコンテンツでも対応できる、柔軟なレイアウトを作るための指示です。

ブラウザで確認してみましょう。

何も変わっていません。

---

### ⑨ DevTools で確認(参考)

**参考までに、DevTools で確認してみましょう。**

F12 キーで DevTools を開いてください。
Elements タブで`main.site-main`を選択してください。

画像のように、右側に表示されているボックスモデルを見てください。

**main の高さを確認:**

- 639.429 × **3934.230**と表示されています
- main の高さが 3934px です

これは 100vh(900px)をはるかに超えています。

**重要なポイント:**

`min-height: 100vh`にしているので:

- コンテンツが少ない時: 最低でも 900px 確保
- コンテンツが多い時: 必要なだけ伸びる(今回は 3934px)
- **オーバーフロー(突き破って溢れる)が起きていない**

これで、柔軟で壊れないレイアウトが完成しました!

---

以上が Part 2 の追記・修正内容です。

### 【Part 5】Projects Section の Grid（30 分）

#### ① 現状の確認

（既存の内容）

#### ② HTML の構造変更

（既存の内容）

#### ③ grid.css に追加

（既存の内容）

#### ④ flex: 1 の追加

（既存の内容）

#### ⑤ flex: 1 の効果の詳細説明

（既存の内容）

#### ⑥ なぜ CSS⑦ で flex: 1 を書かなかったのか

（既存の内容）

#### ⑦ 背景色の削除

（既存の内容）

---

### 【Part 6】Skills と Projects の構造統一（20 分）

#### ① 問題の発見：Skills の画像サイズが揃っていない

画面を少し引いて、Skills セクションと Projects セクションを見比べる。
Skills の画像に右側の余白がある。

#### ② 解決策 1：画像サイズの統一（object-fit: cover）

flexbox.css を修正：

```css
/* 変更前 */
.project-card video,
.project-card img {
  width: 100%;
  height: 250px;
  object-fit: cover;
}

/* 変更後 */
.project-card video,
.project-card img,
.skill-card img {
  width: 100%;
  height: 250px;
  object-fit: cover;
}
```

**説明内容：**

- 複数セレクタのカンマ区切り（初出）
- object-fit: cover の詳細説明（初出）

**確認：**
Skills の画像サイズが揃った。でもテキストが画像にくっついている。

#### ③ 解決策 2：構造の統一（.skill-info の追加）

**HTML の変更：**

3 枚のスキルカードすべてで、h3 と p を`<div class="skill-info">`で囲む。

```html
<div class="skill-card">
  <img src="..." alt="..." />
  <div class="skill-info">
    <h3>3Dデザイン</h3>
    <p>...</p>
  </div>
</div>
```

**CSS の追加（flexbox.css、.nav-menu の直下）：**

```css
.skill-card {
  display: flex;
  flex-direction: column;
}

.skill-info {
  padding: var(--spacing-md);
}
```

**確認：**
Skills のテキストに適切な余白ができた。
Skills と Projects の構造が統一され、保守性が向上。

#### ④ 技術負債の回避

Part 2 で学んだ技術負債の概念を実践。
今正しく実装することで、将来の拡張が容易になる。

---

### Part 6 完了時のコード

**flexbox.css（追加部分）：**

```css
.skill-card {
  display: flex;
  flex-direction: column;
}

.skill-info {
  padding: var(--spacing-md);
}

/* 既存の.project-card video, .project-card imgを修正 */
.project-card video,
.project-card img,
.skill-card img {
  width: 100%;
  height: 250px;
  object-fit: cover;
}
```

**index.html（Skills Section）：**

```html
<div class="skill-card">
  <img src="..." alt="..." />
  <div class="skill-info">
    <h3>...</h3>
    <p>...</p>
  </div>
</div>
```

---

## 改定履歴

### 第 4 次改訂（2025 年 11 月 20 日）

**Part 5 と Part 6 の内容変更：**

**削除された内容：**

- ⑧ 新たな問題の発見（カード幅が揃わない）
- ⑨ 試行錯誤 1：最大幅を固定
- ⑩ 試行錯誤 2：最小幅を統一
- ⑪ 根本原因の発見
- ⑫ 解決策 1：Skills にも Flex を適用
- ⑬ 解決策 2：画像/動画のサイズを統一
- ⑭ 整理：適切なファイルへ移動

**新しい内容：**

- Part 6 として独立：Skills と Projects の構造統一
- HTML の構造変更（.skill-info の追加）
- 複数セレクタのカンマ区切り説明
- object-fit: cover の詳細説明
- 技術負債回避の実践

**変更理由：**

- 「試行錯誤」が不自然（画像サイズの問題は直接解決すべき）
- 保守性を重視した構造統一を優先
- 技術負債を回避する実装を教育的に示す
