# CSS講座③ 完全版まとめ

---

## CSS③の流れ

### 【今回の学習】
- CSS変数（Custom Properties）
- `:root`セレクタ
- `var()`関数
- カラーパレット
- スペーシング管理
- **クラスセレクタ（複数の要素に同じスタイルを適用）**
- **要素セレクタとクラスセレクタの使い分け**

---

## 講座の流れ

### **Part 1: 前回の振り返りと今回の目標**

```markdown
## 【前回までのコード】

**reset.css:**
```css
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

/* 以下は後で削除予定 */
h1 {
   color: rgb(46, 42, 42);
}

header {
   background-color: #0891b2;
   padding: 20px;
}
```

**index.html `<head>`部分:**
```html
<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>ポートフォリオ</title>
    <link rel="stylesheet" href="./css/reset.css">
</head>
```

## 【今回の目標】
前回はreset.cssに直接スタイルを書きましたが、今回はもっと便利な方法を学びます！
- CSS変数で色やサイズを管理
- クラスセレクタで特定の要素だけスタイリング
```

---

### **Part 2: CSS変数について（講義）**

```markdown
## 【Part 2】CSS変数とは？

### CSS変数が必要な理由

**問題点：今のコード**
```css
header {
   background-color: #0891b2;  /* この色 */
   padding: 20px;
}

footer {
   background-color: #0891b2;  /* 同じ色を繰り返し書く */
}

button {
   background-color: #0891b2;  /* また同じ色... */
}
```

もし「この青色を少し変えたい」と思ったら...？
→ **3箇所全部書き換える必要がある！**

### CSS変数を使うと...

```css
:root {
   --accent-color: #0891b2;  /* 1箇所で定義 */
}

header {
   background-color: var(--accent-color);  /* 変数を使う */
}

footer {
   background-color: var(--accent-color);  /* 変数を使う */
}

button {
   background-color: var(--accent-color);  /* 変数を使う */
}
```

**色を変えたい時は`:root`の1箇所を変えるだけ！**

### 基本的な書き方

1. **`:root`で変数を定義**
```css
:root {
   --変数名: 値;
}
```

2. **`var()`で変数を使う**
```css
.クラス名 {
   プロパティ: var(--変数名);
}
```
```

---

### **Part 3: variables.css作成（実践1）**

```markdown
## 【Part 3】variables.cssを作ろう

### 【実践1】ファイル作成

1. `css`フォルダ内に`variables.css`を作成
2. 以下のコードを書く

```css
/* variables.css */
/* CSS変数によるデザインシステム */

:root {
    /* Color Palette（カラーパレット） */
    --primary-color: #2c3e50;
    --accent-color: #0891b2;
    --bg-color: #ffffff;
    --text-color: #2c3e50;
}
```

### 【確認】変数を定義しただけでは何も起きない

ブラウザで見ても、まだ何も変わりません。
**変数は「定義」と「使用」の2ステップが必要です。**

### 【実践2】変数を使ってみよう

variables.cssに追加：

```css
/* 変数を適用 */
body {
    color: var(--text-color);
    background-color: var(--bg-color);
}
```

### 【実践3】index.htmlにvariables.cssを読み込む

```html
<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>ポートフォリオ</title>
    <link rel="stylesheet" href="./css/reset.css">
    <link rel="stylesheet" href="./css/variables.css">  <!-- 追加 -->
</head>
```

### 【確認】ブラウザで見てみよう

まだ大きな変化はありません。なぜなら：
- `--bg-color: #ffffff;` → 白（元々白）
- `--text-color: #2c3e50;` → 濃いグレー（ブラウザデフォルトの黒に近い）

**次にもっとわかりやすい変化を作ります！**
```

---

### **Part 4: スペーシング変数を追加（実践2）**

```markdown
## 【Part 4】スペーシング変数を追加

### 【実践4】:rootにスペーシングを追加

```css
:root {
    /* Color Palette */
    --primary-color: #2c3e50;
    --accent-color: #0891b2;
    --bg-color: #ffffff;
    --text-color: #2c3e50;
    
    /* Spacing（間隔） */
    --spacing-sm: 1rem;
    --spacing-md: 2rem;
    --spacing-lg: 3rem;
}
```

### 【解説】remとは？

- `1rem` = 16px（ブラウザの基本サイズ）
- `2rem` = 32px
- **remを使うと、ユーザーの設定に合わせてサイズが変わる（アクセシビリティ向上）**

### 【実践5】headerに変数を使う

reset.cssから削除して、variables.cssに移動：

**reset.cssから削除:**
```css
/* 削除
header {
   background-color: #0891b2;
   padding: 20px;
}
*/
```

**variables.cssに追加:**
```css
header {
    background-color: var(--accent-color);
    padding: var(--spacing-md);
}

h1 {
    color: var(--primary-color);
}
```

### 【確認】ブラウザで見てみよう

変化はありますか？ほぼ同じはずです。
でも、今は**変数を使っている**ので、後から簡単に変更できます！

### 【実験】変数の値を変えてみよう

試しに`:root`の値を変更：
```css
--accent-color: #e74c3c;  /* 赤に変更 */
```

→ headerの背景色が赤に変わる！
→ 元に戻す（`#0891b2`）
```

---

### **Part 5: クラスセレクタの導入（講義）**

```markdown
## 【Part 5】クラスセレクタが必要な理由

### 問題：要素セレクタの限界

現在のindex.htmlには`h2`が5箇所あります：

1. `<h2>Portfolio</h2>` ← ナビゲーション
2. `<h2>About Me</h2>` ← セクション見出し
3. `<h2>Skills</h2>` ← セクション見出し
4. `<h2>Projects</h2>` ← セクション見出し
5. `<h2>Contact</h2>` ← セクション見出し

もし`h2`要素セレクタでスタイルを書いたら...？

```css
h2 {
    font-size: 2.5rem;
    text-align: center;
}
```

→ **5箇所全部に適用されてしまう！**
→ でもナビゲーションの"Portfolio"は中央揃えにしたくない...

### 解決策：クラスセレクタ

**特定の要素だけにスタイルを適用したい時は、クラスを使う！**

### クラスセレクタの書き方

**HTML:**
```html
<h2 class="クラス名">見出し</h2>
```

**CSS:**
```css
.クラス名 {
    プロパティ: 値;
}
```

**重要：クラス名の前に`.`（ドット）を付ける！**
```

---

### **Part 6: セクションタイトルにクラスを適用（実践3）**

```markdown
## 【Part 6】セクションタイトルにクラスを付けよう

### 【実践6】HTMLに4箇所クラスを追加

index.htmlの4つのセクション見出しに`class="section-title"`を追加：

```html
<section id="about">
  <h2 class="section-title">About Me</h2>
  ...
</section>

<section id="skills">
  <h2 class="section-title">Skills</h2>
  ...
</section>

<section id="projects">
  <h2 class="section-title">Projects</h2>
  ...
</section>

<section id="contact">
  <h2 class="section-title">Contact</h2>
  ...
</section>
```

**注意：ナビゲーションの`<h2>Portfolio</h2>`にはクラスを付けない！**

### 【実践7】CSSでスタイルを書く

variables.cssに追加：

```css
.section-title {
    color: var(--primary-color);
    font-size: 2.5rem;
    text-align: center;
    margin-bottom: var(--spacing-md);
}
```

### 【確認】ブラウザで見てみよう

- ✅ About Me, Skills, Projects, Contactが中央揃え・大きな文字に
- ✅ ナビゲーションの"Portfolio"は変化なし

**クラスを付けた4箇所だけにスタイルが適用されました！**

### 【実験】クラスの便利さを体験

試しに`font-size`を変更：
```css
.section-title {
    font-size: 3rem;  /* 2.5rem → 3rem */
}
```

→ **4箇所すべてが一度に変わる！**
→ これがクラスの便利なところ！

元に戻す（`2.5rem`）
```

---

### **Part 7: reset.cssの整理**

```markdown
## 【Part 7】reset.cssを整理しよう

### 【実践8】reset.cssを最小限に

headerとh1のスタイルはvariables.cssに移動したので、reset.cssから削除：

**reset.css 完成版:**
```css
/* reset.css */

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}
```

**これだけ！シンプルになりました。**

### 【解説】なぜシンプルに？

- reset.cssは「ブラウザのデフォルトスタイルをリセット」するためのファイル
- デザインに関するスタイルは別ファイル（variables.css等）に書く
- **役割ごとにファイルを分ける = メンテナンスしやすい**
```

---

### **Part 8: 動作確認とまとめ**

```markdown
## 全体の動作確認

### 確認ポイント
1. ✅ 4つのセクション見出しが中央揃え・大きな文字になっている
2. ✅ ナビゲーションの"Portfolio"は変化なし
3. ✅ headerの背景色が青（`#0891b2`）
4. ✅ headerのpaddingが適切な間隔

### DevToolsで確認してみよう

1. ブラウザでF12キーを押す
2. Elementsタブで`<h2 class="section-title">`を選択
3. Stylesパネルを見る

表示されるもの：
```css
.section-title {
    color: var(--primary-color);  /* #2c3e50と表示される */
    font-size: 2.5rem;
    text-align: center;
    margin-bottom: var(--spacing-md);  /* 2remと表示される */
}
```

**CSS変数の実際の値がDevToolsで確認できる！**
```

---

### **Part 9: 練習問題**

```markdown
## 練習問題

### 問題1（基本）：h3にもクラスを付けてみよう

Aboutセクションの`<h3>学習の軌跡</h3>`などに`.subsection-title`クラスを付けて、スタイルを作成してください。

**ヒント:**
```css
.subsection-title {
    color: var(--accent-color);
    font-size: 1.5rem;
    margin-bottom: var(--spacing-sm);
}
```

### 問題2（応用）：新しい色の変数を追加

`:root`に`--success-color: #27ae60;`（緑）を追加し、どこかで使ってみましょう。

### 問題3（発展）：オリジナルの配色に変更

`:root`の色を自分の好きな色に変えて、サイト全体の雰囲気を変えてみましょう！

**例:**
```css
--accent-color: #e74c3c;  /* 赤 */
--primary-color: #8e44ad;  /* 紫 */
```
```

---

## CSS③終了時のコード全体

### **reset.css（完成版）**

```css
/* reset.css */

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}
```

---

### **variables.css（完成版）**

```css
/* variables.css */
/* CSS変数によるデザインシステム */

:root {
    /* Color Palette（カラーパレット） */
    --primary-color: #2c3e50;
    --accent-color: #0891b2;  /* CSS講座カラー（水色） */
    --bg-color: #ffffff;
    --text-color: #2c3e50;
    
    /* Spacing（間隔） */
    --spacing-sm: 1rem;
    --spacing-md: 2rem;
    --spacing-lg: 3rem;
}

/* 変数を適用 */
body {
    color: var(--text-color);
    background-color: var(--bg-color);
}

header {
    background-color: var(--accent-color);
    padding: var(--spacing-md);
}

h1 {
    color: var(--primary-color);
}

/* クラスセレクタ */
.section-title {
    color: var(--primary-color);
    font-size: 2.5rem;
    text-align: center;
    margin-bottom: var(--spacing-md);
}
```

---

### **index.html（変更点のみ）**

#### `<head>`部分の変更:
```html
<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>ポートフォリオ</title>
    <link rel="stylesheet" href="./css/reset.css">
    <link rel="stylesheet" href="./css/variables.css">  <!-- 追加 -->
</head>
```

#### セクション見出しの変更（4箇所）:
```html
<!-- Before -->
<h2>About Me</h2>
<h2>Skills</h2>
<h2>Projects</h2>
<h2>Contact</h2>

<!-- After -->
<h2 class="section-title">About Me</h2>
<h2 class="section-title">Skills</h2>
<h2 class="section-title">Projects</h2>
<h2 class="section-title">Contact</h2>
```

---

## まとめ

### 今回学んだこと
- ✅ CSS変数（Custom Properties）で値を一元管理
- ✅ `:root`で変数を定義、`var()`で使用
- ✅ カラーパレットとスペーシングの管理
- ✅ クラスセレクタで特定の要素だけスタイリング
- ✅ 複数の要素に同じクラスを付けて一括管理
- ✅ 要素セレクタとクラスセレクタの使い分け

### できるようになったこと
- 色やサイズを変数で管理できる
- 1箇所変更するだけで複数箇所に反映できる
- 特定の要素だけにスタイルを適用できる
- CSSファイルを役割ごとに分けて管理できる

### 次回予告
次回は**CSS Grid**について学びます！
サイト全体のレイアウトを現代的な方法で構築していきましょう。

---

_CSS講座③ 完_