CSS 講座 ⑫ Part 1: ナビゲーションの仕上げ（改訂版）
目標
ヘッダーに白背景と影を追加し、ロゴを装飾する。ナビゲーションリンクのスタイルを整え、業界標準に沿った実装を行う。
所要時間: 15 分

実装内容の全体像
修正するファイル

index.html - ロゴ要素の変更、body 要素に id 追加
variables.css - header の不適切なスタイルを削除
components.css - ヘッダーとナビゲーションのスタイル追加
flexbox.css - タブレット時の余白調整

Step 1: index.html の修正
① body 要素に id 追加
変更箇所（HTML 冒頭）:
html<body id="top"> <!-- id="top" を追加 -->

  <div class="site-grid">
    ...
理由:
ロゴクリック時にページトップに戻る際、フォーカスの移動先を明示することでアクセシビリティが向上します。

② ロゴ要素の変更
変更前:
html<nav class="main-navigation">

  <h2>Portfolio</h2>
  <ul class="nav-menu">
    ...
  </ul>
</nav>
変更後:
html<nav class="main-navigation">
  <a class="logo" href="#top">Portfolio</a>
  <ul class="nav-menu">
    ...
  </ul>
</nav>

学習ポイント
なぜ<h2>ではなく<a>タグを使うのか:
ロゴは「見出し」ではなく「ナビゲーション要素」です。ほぼすべての Web サイトで、ロゴをクリックするとトップページに戻ります。これは業界標準であり、ユーザーが期待する動作です。
なぜクラス名を.logo にするのか:
将来的にこの部分は画像ロゴやファビコンに変更される可能性があります。.logo という名前にしておくことで、その際の HTML・CSS 変更を最小限にできます。
html<!-- 現在: テキストロゴ -->
<a class="logo" href="#top">Portfolio</a>

<!-- 将来: 画像ロゴ -->
<a class="logo" href="/">
  <img src="./images/logo.svg" alt="Portfolio">
</a>
href="#top"と<body id="top">の関係:
この組み合わせにより、ロゴクリック時にページ最上部へ確実に戻ります。これはアクセシビリティのベストプラクティスで、スクリーンリーダーを使うユーザーにも優しい設計です。

Step 2: variables.css の修正
削除するコード（47-50 行目）
cssheader{
background-color: var(--accent-color);
padding: var(--spacing-md);
}
理由:

header 要素に直接スタイルを書くのは適切でない
クラスセレクタ（.site-header）を使うべき
components.css で実装する

作業:

css/variables.css を開く
47-50 行目を削除
保存

Step 3: components.css に追加
追加する場所
ファイルの最初（既存のコメントの下）
追加するコード
css/_ === COMPONENTS (Stage 5: コンポーネント) === _/
/_ 個別パーツのデザイン - カード・フォーム・ボタン・テーブル _/

/_ Header & Navigation _/
.site-header {
background: var(--bg-color);
box-shadow: var(--shadow-sm);
}

.logo {
font-size: 1.5rem;
font-weight: bold;
color: var(--accent-color);
text-decoration: none;
}

.nav-menu a {
color: var(--text-color);
text-decoration: none;
font-weight: 500;
transition: var(--transition);
}

.nav-menu a:hover {
color: var(--accent-color);
}

/_ ↓ 以下、既存のコード（.section-title 等）が続く _/

学習ポイント
なぜ white ではなく var(--bg-color)を使うのか:
CSS 変数を使うことで、将来的にダークテーマを実装する際、variables.css の定義を変更するだけで全体の色が変わります。これは保守性の高いコードを書く上で重要な考え方です。
また、コード全体で一貫して CSS 変数を使用することで、デザインシステムとしての統一感が生まれます。
text-decoration: none の役割:
<a>タグはブラウザのデフォルトスタイルで下線がつきます。text-decoration: none を指定することで、この下線を消すことができます。これはほぼすべての Web サイトで使われる基本テクニックです。
box-shadow の効果:
現時点ではヘッダーもページ背景も白いため、影の効果は薄く見えます。Part 2 で Hero Section に背景画像を追加すると、影によってヘッダーとコンテンツの境界がはっきり見えるようになります。

Step 4: flexbox.css の修正
修正する場所
メディアクエリ部分（ファイル末尾）
変更前
css@media (max-width:768px) {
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
}
変更後
css@media (max-width:768px) {
.main-navigation {
flex-direction: column;
gap: var(--spacing-xs); /_ md → xs に変更 _/
padding: var(--spacing-sm) var(--spacing-md);
}

.nav-menu {
flex-wrap: wrap;
justify-content: center;
gap: var(--spacing-md);
}
}

```

---

### 学習ポイント

**近接の法則（Gestalt Psychology）による余白設計:**

人間の視覚認知において、近いものは関連していると認識され、離れているものは別のグループと認識されます。この原則を余白設計に応用します。
```

[ナビゲーション領域]
Portfolio ←┐
8px │ 一つのまとまり
Menu ←┘
[Hero Section]
大きな余白（64px）
コンテンツ
タブレット時のナビゲーション内部の余白:

ロゴとメニュー = 「同じナビゲーション」なので近く（8px / xs）
ナビゲーションと Hero Section = 「別のセクション」なので遠く（64px / xl）

主要フレームワークの傾向:
業界標準のフレームワークでも、同じグループ内の要素間隔に 8px（0.5rem）を推奨しています。

Bootstrap: .navbar-nav { margin-top: .5rem; } （8px）
Tailwind CSS: gap-2（0.5rem / 8px）
Material Design: 関連する要素間 = 8px

これは視覚的なまとまりを保ちつつ、適度な余白を確保できる値です。

動作確認
ブラウザで確認する項目
デスクトップサイズ（769px 以上）:

ヘッダーの背景が白
ヘッダーに薄い影がある
「Portfolio」が青（accent-color）
「Portfolio」に下線がない
ナビリンク（About, Skills 等）が黒
ナビリンクに下線がない
ナビリンクを hover すると青に変わる
「Portfolio」をクリックするとページトップに戻る

タブレットサイズ（481px〜768px）:

ロゴとメニューが縦並び
ロゴとメニューの間隔が適度（8px）
メニューが中央揃え

モバイルサイズ（480px 以下）:

ロゴのみ表示（メニューは非表示）
次の JavaScript 講座でハンバーガーメニューを実装予定

ファイル変更のまとめ
変更ファイル一覧

index.html

<body id="top"> 追加
<h2>Portfolio</h2> → <a class="logo" href="#top">Portfolio</a>

variables.css

header { ... } 削除（47-50 行目）

components.css

Header & Navigation セクション追加（4 つのスタイル）

flexbox.css

メディアクエリの gap を xs に変更

Part 1 完了
これでナビゲーションの基本的なスタイリングが完成しました。
次の Part 2 では、Hero Section に背景画像とグラデーションを追加し、テキストを白く装飾します。その時点で、ヘッダーの影の効果もはっきり見えるようになります。

作成日: 2026 年 1 月 4 日
改訂内容: 実装検証に基づく詳細化

# CSS 講座 ⑫ Part 2: Hero Section の仕上げ（改訂版）

## 目標

Hero Section に背景とテキスト装飾を段階的に追加し、視認性を確保する。CSS のカスケードと詳細度について理解する。

**所要時間: 15 分**

---

## 実装の流れ（段階的アプローチ）

### Step 1: グラデーション背景のみ

まず、シンプルなグラデーション背景でスタイルを確認

### Step 2: 背景画像を追加

1920x1080px の背景画像を用意して配置

### Step 3: グラデーションオーバーレイを追加

画像の上にグラデーションを重ねて、テキストの可読性を向上

---

## Step 1: グラデーション背景の実装

### components.css に追加

**追加する場所:** `.nav-menu a:hover { ... }`の後（Header & Navigation セクションの後）

**追加するコード:**

```css
/* Hero Section */
.hero-section {
  text-align: center;
  padding: var(--spacing-xl) var(--spacing-md);
  background: linear-gradient(
    135deg,
    rgba(52, 152, 219, 0.8),
    rgba(41, 128, 185, 0.9)
  );
  color: white;
}

.hero-content h1 {
  color: white;
  margin-bottom: var(--spacing-sm);
  text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.5);
}

.hero-content p {
  font-size: 1.2rem;
  text-shadow: 1px 1px 2px rgba(0, 0, 0, 0.5);
}
```

---

### 学習ポイント

#### なぜ`.hero-content h1`で色を上書きするのか

**現在の index.html の状況:**

- h1 要素は 1 つだけ（Hero Section の「デジタルクリエイター」）
- セマンティック HTML 的にも、1 ページに 1 つの h1 が推奨される

**それでも variables.css を直接変更しない理由:**

将来的に以下のような拡張があり得るため、セクション固有のスタイルは components.css で管理します：

1. **複数ページのサイトに発展**

   ```
   index.html    → h1が白（Hero背景が青）
   about.html    → h1が黒（背景が白）
   contact.html  → h1が異なる色
   ```

2. **同じページ内に別の h1 を追加**
   - モーダル内の h1
   - エラーページの h1
   - 特別なセクションの h1

**CSS の設計思想:**

- **variables.css** = デフォルト（基準となるスタイル）
- **components.css** = 例外（特定の場所だけ変える）

---

#### CSS の詳細度（Specificity）

CSS では、複数のルールが同じ要素に適用される場合、**詳細度が高い方が優先**されます。

**詳細度の計算:**

- ID セレクタ（`#id`）: 100 点
- クラス/属性/疑似クラス（`.class`, `[type]`, `:hover`）: 10 点
- 要素/疑似要素（`h1`, `::before`）: 1 点

**今回の例:**

```css
/* variables.css - 詳細度: 0,0,1（1点） */
h1 {
  color: var(--primary-color); /* #2c3e50（濃い青） */
}

/* components.css - 詳細度: 0,1,1（11点） */
.hero-content h1 {
  color: white; /* こちらが優先される */
}
```

**結果:**

- `.hero-content`内の h1 → 白（詳細度が高い方が適用）
- 将来追加される他の h1 → 濃い青（デフォルトのまま）

**これにより、Hero Section 専用のスタイルを、他の部分に影響を与えずに実装できます。**

---

#### `font-size: 1.2rem`の根拠

**variables.css のフォントサイズ定義:**

```css
--font-size-base: 1rem; /* 本文サイズ */
--font-size-lg: 1.125rem; /* やや大きい */
```

**Hero Section の p を`1.2rem`にする理由:**

1. **強調のため**

   - Hero Section は「キャッチコピー」
   - 通常の本文より大きく表示して目立たせる

2. **サイズ感**

   - 1.2rem ≈ 19.2px（モバイル）
   - 1.2rem ≈ 21.6px（デスクトップ、body が 1.125rem の場合）

3. **h1 とのバランス**
   - h1: 24px〜40px（画面サイズで変化）
   - p: 約 19-22px（固定）
   - h1 より小さいが、十分な存在感

**レスポンシブ対応について:**
p は固定値（1.2rem）ですが、h1 は variables.css の`--font-size-h1`で画面サイズごとに変化します。これにより、デスクトップでは大きな見出しと適度なサブテキスト、モバイルでは読みやすいバランスが保たれます。

---

#### `text-shadow`の数値の根拠

**text-shadow の構文:**

```css
text-shadow: 横 縦 ぼかし 色;
```

**h1 と p で異なる影:**

```css
/* h1の影 */
text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.5);
/* 横2px 縦2px ぼかし4px 黒50% */

/* pの影 */
text-shadow: 1px 1px 2px rgba(0, 0, 0, 0.5);
/* 横1px 縦1px ぼかし2px 黒50% */
```

**文字サイズに応じた影の設計:**

一般的なガイドライン：

- **ずれ（横・縦）**: 文字サイズの約 5-10%
- **ぼかし**: 文字サイズの約 10-20%

| 要素 | 文字サイズ | ずれ | ぼかし | 計算根拠                          |
| ---- | ---------- | ---- | ------ | --------------------------------- |
| h1   | 24-40px    | 2px  | 4px    | 40px × 5% = 2px, 40px × 10% = 4px |
| p    | 19px       | 1px  | 2px    | 19px × 5% ≈ 1px, 19px × 10% ≈ 2px |

**`rgba(0,0,0,0.5)`の意味:**

- `0,0,0` = 黒
- `0.5` = 透明度 50%
- 完全に真っ黒（`rgba(0,0,0,1)`）だと影が強すぎる
- 50%の透明度で、柔らかく自然な影になる

**影の役割:**
背景画像の上でもテキストが読みやすくなるよう、文字の輪郭をはっきりさせます。

---

#### `color: white`について

**以下はすべて同じ色（純白）です:**

```css
color: white;
color: #ffffff;
color: #fff;
color: rgb(255, 255, 255);
color: rgba(255, 255, 255, 1);
```

**使い分けの業界標準:**

| 表記                    | 使用場面                 |
| ----------------------- | ------------------------ |
| `white`, `black`, `red` | 基本色・よく使う色       |
| `#2c3e50`, `#f8f9fa`    | 細かい色・ブランドカラー |
| `var(--accent-color)`   | CSS 変数で管理する色     |

**今回`color: white`を使う理由:**

1. シンプルで読みやすい
2. 純白を指定する最も一般的な方法
3. CSS 変数（`--bg-color: #ffffff`）は別の用途（ページ背景等）

**一貫性について:**
「CSS 変数を使うべきでは？」という疑問があるかもしれませんが、`white`や`black`のような基本色は、キーワードで書くのが一般的です。CSS 変数は「サイト固有の色」「繰り返し使う色」に使用します。

---

## Step 1 の動作確認

### ブラウザで確認する項目

- [ ] Hero Section に青いグラデーション背景
- [ ] 「デジタルクリエイター」が白文字
- [ ] サブテキストが白文字
- [ ] h1 に影がついている
- [ ] p に影がついている
- [ ] **ヘッダーの影が見えるようになった**（白背景 vs 青背景の境界）
- [ ] p が本文より少し大きく見える

---

## Step 2: 背景画像の準備

### 画像の仕様

**推奨サイズ: 1920 x 1080px（16:9）**

**理由:**

- `background-size: cover`が自動的にレスポンシブ対応
- デスクトップでもモバイルでも綺麗に表示
- ファイルサイズが適切（100-300KB 程度）

**画像の構図:**

- 重要な要素は中央に配置
- 上下の端は切れても問題ない構図にする

```
┌─────────────────────────┐
│  [切れてもOK]           │ ← モバイルで見えない
├─────────────────────────┤
│                         │
│    【重要な部分】       │ ← どの画面でも見える
│                         │
├─────────────────────────┤
│  [切れてもOK]           │ ← モバイルで見えない
└─────────────────────────┘
```

### 画像の配置

```
プロジェクトフォルダ/
├── index.html
├── css/
│   └── components.css
└── images/
    └── hero-bg.jpg  ← ここに配置
```

**ファイル名:** `hero-bg.jpg`（または`hero-bg.png`）

---

## Step 3: 背景画像の追加

### ① 画像のみ（グラデーションなし）

**components.css の`.hero-section`を修正:**

```css
.hero-section {
  text-align: center;
  padding: var(--spacing-xl) var(--spacing-md);
  background-image: url("../images/hero-bg.jpg");
  background-size: cover;
  background-position: center;
  color: white;
}
```

**確認項目:**

- [ ] 背景画像が表示される
- [ ] 画像がセクション全体を覆っている
- [ ] テキストが読める（画像が暗めの場合）

---

### ② 画像+グラデーションオーバーレイ

**components.css の`.hero-section`を修正:**

```css
.hero-section {
  text-align: center;
  padding: var(--spacing-xl) var(--spacing-md);
  background-image: linear-gradient(
      135deg,
      rgba(52, 152, 219, 0.6),
      rgba(41, 128, 185, 0.8)
    ), url("../images/hero-bg.jpg");
  background-size: cover;
  background-position: center;
  color: white;
}
```

**学習ポイント:**

**複数背景の重ね順:**

```css
background-image: linear-gradient(...), /* 手前 */ url(...); /* 奥 */
```

- 先に書いたものが手前に表示される
- グラデーションで画像の上に半透明の色を重ねる
- `rgba(..., 0.6)`の 0.6 = 透明度 60%（画像が 40%見える）

**グラデーションオーバーレイの役割:**

1. 画像を少し暗くして、白文字を読みやすくする
2. ブランドカラー（青）を統一感として加える
3. 画像の明るさに関わらず、常に読みやすい

---

## 完成後の動作確認

### すべての画面サイズで確認

**デスクトップ（1280px 以上）:**

- [ ] 背景画像が綺麗に表示される
- [ ] グラデーションで青みがかっている
- [ ] テキストがはっきり読める
- [ ] 画像の重要部分が見える

**タブレット（481-768px）:**

- [ ] 背景画像の中央部分が表示される
- [ ] テキストが読みやすい

**モバイル（480px 以下）:**

- [ ] 背景画像の中央部分が表示される
- [ ] テキストが読みやすい
- [ ] ナビメニューは非表示（Part 1 で実装済み）

---

## トラブルシューティング

### 画像が表示されない場合

**1. ファイルパスを確認**

```css
url('../images/hero-bg.jpg')
```

- `../` = 親フォルダ（css フォルダの外）
- `images/` = images フォルダ
- `hero-bg.jpg` = ファイル名

**2. ファイル名の確認**

- 大文字小文字が一致しているか
- 拡張子が正しいか（.jpg, .jpeg, .png 等）
- 実際のファイル名と一致しているか

**3. DevTools で確認**

- F12 → Network タブ → ページリフレッシュ
- `hero-bg.jpg`が赤くなっている = 404 エラー（見つからない）
- ステータスコードが 200 = 正常

**4. 一時的にグラデーションのみで確認**

```css
.hero-section {
  background: linear-gradient(
    135deg,
    rgba(52, 152, 219, 0.8),
    rgba(41, 128, 185, 0.9)
  );
}
```

これで青背景が表示されれば、CSS 自体は正しい（画像のパスの問題）

---

## Part 2 完了

これで Hero Section の背景と文字装飾が完成しました。

**次の Part 3 では:**

- About Me 画像の角丸と影
- その他の仕上げ

---

**作成日: 2026 年 1 月 4 日**
**改訂内容: 質問事項への回答統合、段階的実装フロー追加、詳細度の説明追加**

# CSS 講座 ⑫ Part 3: About Me 画像の仕上げ（改訂版）

## 目標

プロフィール画像に角丸と影を追加し、柔らかく洗練された印象にする。画像サイズとレイアウトの関係について理解する。

**所要時間: 10 分**

---

## Step 1: components.css に追加

### 追加する場所

**`.about-content h3::before { ... }`の後**

### 追加するコード

```css
.about-content h3::before {
  content: "";
  position: absolute;
  top: 0;
  left: 0;
  bottom: 0;
  width: 4px;
  background-color: var(--accent-color);
}

/* About Section */
.about-image img {
  border-radius: 10px;
  box-shadow: var(--shadow-md);
}

/* ↓ 既存コードが続く */
.learning-history-title {
  margin-top: var(--spacing-md);
  margin-bottom: var(--spacing-sm);
}
```

**注意:** `width: 100%;`は**追加しません**

---

## 学習ポイント

### なぜ`width: 100%`を使わないのか

一般的な Web サイトでは、画像を親要素の幅いっぱいに表示するため`width: 100%`を使うことが多いです。しかし、今回は以下の理由で使用しません。

---

#### 理由 1: 教育カリキュラムとしての整合性

**CSS⑩ での宣言:**
「モバイルファーストに転換する」

**しかし実際のコード:**

- grid.css: デスクトップファーストのメディアクエリ（`@media (max-width: 768px)`）
- flexbox.css: デスクトップファーストのメディアクエリ
- 画像サイズ: 200x300（縦長） → デスクトップ 2 カラム前提

**これは CSS⑩ までデスクトップファーストで考えてきている弊害です。**

移行期間として、完全な統一はしていませんが、この問題を認識することが重要です。

---

#### 理由 2: アスペクト比の矛盾

**モバイルファーストの正しい設計:**

```
1. モバイル（画面幅いっぱい）:
   360px × 240px（横長、3:2）

2. デスクトップ（2カラム、300px固定）:
   200px × 300px（縦長、2:3）
```

**現在の設計（デスクトップ前提）:**

```
1. デスクトップ用に200x300の縦長画像を用意

2. モバイルで表示すると：
   - 横幅いっぱい（360px）に拡大
   - 縦が長すぎる、または変形する
```

**つまり、アスペクト比が逆転しています。**

モバイルファーストで設計するなら、本来は横長画像（300x200 等）を用意し、デスクトップで 2 カラムになった際に縦長に調整すべきです。

---

#### 理由 3: 余白の意味

**画像が持つ意味:**

- プロフィール画像 = 自己開示の度合い
- 大きい画像 = 自己顕示欲が強い印象
- 小さい画像 + 余白 = 控えめ、プライバシー重視

**余白の役割:**

- 「表に出たくない」人への配慮
- プライバシー意識の表現
- 日本的美学（間、引き算の美学）
- **余白 = 絶妙なバランスを取るデザイン要素**

**`width: 100%`で強制的に拡大すると:**

- ユーザーの意図（小さく表示したい）を無視
- 画質の劣化
- デザインの意図を破壊

---

#### 理由 4: reset.css の活用

**reset.css で既に設定済み:**

```css
img {
  max-width: 100%;
  height: auto;
}
```

**動作:**

- 大きい画像（500px 等）→ 親要素（300px）に縮小される
- 小さい画像（200px 等）→ そのまま表示される（拡大しない）

**メリット:**

- 画質の保持（無理な拡大をしない）
- 画像本来のサイズを尊重
- 余白があっても、それは「デザインの一部」

---

### セレクタの詳細度

**なぜ`.about-image img`なのか:**

```css
/* 詳細度: 0,1,1（11点） */
.about-image img {
  border-radius: 10px;
  box-shadow: var(--shadow-md);
}
```

**他の画像には影響しない:**

- スキルカード画像: `.skill-card img` → 変化なし
- プロジェクト画像: `.project-card img` → 変化なし
- About Me 画像のみ: `.about-image img` → 角丸+影

これにより、特定のセクションの画像だけにスタイルを適用できます。

---

## 動作確認

### デスクトップサイズ（769px 以上）

**2 カラムレイアウト:**

```
┌─300px─┬─────────────┐
│       │             │
│ 画像  │  テキスト   │
│ 角丸  │             │
│ 影    │             │
└───────┴─────────────┘
```

**確認項目:**

- [ ] 画像の角が丸い（border-radius）
- [ ] 画像に影がある（box-shadow）
- [ ] 画像が 300px より大きい場合 → 300px に縮小
- [ ] 画像が 200px 等小さい場合 → そのまま表示、余白あり
- [ ] スキル・プロジェクト画像は変化なし

---

### モバイルサイズ（768px 以下）

**1 カラムレイアウト:**

```
┌───────────┐
│   画像    │
│   角丸    │
│   影      │
├───────────┤
│ テキスト  │
└───────────┘
```

**確認項目:**

- [ ] 画像が画面幅いっぱいに表示される（grid.css で 1fr）
- [ ] 画像が画面幅より大きい場合 → 縮小される（max-width: 100%）
- [ ] 角丸と影が適用されている

---

## オプション: 画面幅いっぱいに拡大したい場合

**もし、画像サイズに関わらず常に親要素いっぱいに表示したい場合:**

```css
.about-image img {
  width: 100%; /* この行を追加 */
  border-radius: 10px;
  box-shadow: var(--shadow-md);
}
```

**効果:**

- 小さい画像（200px 等）も 300px に拡大される
- 余白がなくなる
- デスクトップで列幅いっぱいに表示

**デメリット:**

- 画像が粗くなる可能性（拡大による画質劣化）
- ユーザーの意図（小さく表示したい）を無視
- 余白によるデザインの選択肢がなくなる

**選択基準:**

- 画像が常に十分なサイズ（300px 以上）で用意できる → `width: 100%`でも OK
- 画像サイズが不明、または小さい画像を使う可能性がある → `width: 100%`なしが安全

---

## Part 3 完了

これで About Me 画像の装飾が完成しました。

**実装内容:**

- ✅ 角丸（border-radius）
- ✅ 影（box-shadow）
- ✅ 画質を保ちつつレスポンシブ対応
- ✅ 余白によるデザインの選択肢

**学んだこと:**

- 教育カリキュラムの整合性（モバイルファースト）
- アスペクト比の設計思想
- 余白の意味（プライバシー、美学）
- reset.css の活用
- セレクタの詳細度

**次の Part 4 では:**

- animations.css 作成
- ページロードアニメーション
- スムーズスクロール
- CSS 講座の完結

---

**作成日: 2026 年 1 月 4 日**
**改訂内容: width: 100%を削除、教育的説明を追加、オプション提示**

# CSS 講座 ⑫ Part 4: animations.css 作成とアニメーション追加（改訂版）

## 目標

animations.css ファイルを作成し、段階的にアニメーションを実装する。CSS 変数を活用してタイミング関数を管理し、実験しながら学ぶ。CSS 講座を完結させる。

**所要時間: 40 分**

---

## 実装の流れ（段階的アプローチ）

### Part 4-1: スムーズスクロール（5 分）

最もシンプルなアニメーション制御から始める

### Part 4-2: セクションタイトル下線アニメーション + CSS 変数化（10 分）

@keyframes の基本と CSS 変数によるリファクタリングを学ぶ

### Part 4-3: Hero Section アニメーション（10 分）

animation-delay と animation-fill-mode を理解する

### Part 4-4: ナビゲーションアニメーション（10 分）

:nth-child()セレクタとパラパラ表示を実装する

### Part 4-5: まとめ + 実験タイム（5 分）

タイミング関数の違いを体感し、DevTools で調整する

---

## Part 4-1: スムーズスクロール

### Step 1: animations.css ファイルを作成

**場所:** `css/animations.css`（新規作成）

**内容:**

```css
/* ========================================
   CSS⑫: アニメーション
   ======================================== */

/* Smooth Scrolling */
html {
  scroll-behavior: smooth;
}
```

---

### Step 2: index.html に読み込み追加

**追加する場所:** `<head>`内、components.css の後

**追加するコード:**

```html
<link rel="stylesheet" href="./css/components.css" />
<link rel="stylesheet" href="./css/animations.css" /> <!-- 追加 -->
</head>
```

---

### 学習ポイント

**scroll-behavior: smooth とは:**

CSS だけでページ内リンクのスクロールを滑らかにできるプロパティです。

**動作:**

- デフォルト: リンククリックで瞬間移動
- `smooth`: 滑らかにスクロール

**適用要素:**

- `html`要素に指定することで、ページ全体に適用されます

---

### 動作確認

- [ ] ナビゲーションの「About」をクリック
- [ ] 滑らかにスクロールする（瞬間移動しない）
- [ ] 「Skills」「Projects」「Contact」も同様

---

## Part 4-2: セクションタイトル下線アニメーション + CSS 変数化

### Step 1: @keyframes で下線アニメーションを実装

**animations.css に追加:**

```css
/* Smooth Scrolling */
html {
  scroll-behavior: smooth;
}

/* --- アニメーション定義 --- */

/* セクションタイトル下線が伸びるアニメーション */
@keyframes slideInRight {
  from {
    width: 0;
  }
  to {
    width: 100%;
  }
}

/* --- 各要素への適用 --- */

.section-title::after {
  animation: slideInRight 0.8s ease-out;
}
```

---

### 学習ポイント

#### @keyframes の構文

```css
@keyframes アニメーション名 {
  from {
    /* 開始状態 */
  }
  to {
    /* 終了状態 */
  }
}
```

**今回の例:**

- `from { width: 0; }` - 幅ゼロから開始
- `to { width: 100%; }` - 幅 100%まで伸びる

#### animation プロパティ

```css
animation: アニメーション名 時間 タイミング関数;
```

**今回の例:**

```css
animation: slideInRight 0.8s ease-out;
```

- `slideInRight` - アニメーション名（@keyframes で定義したもの）
- `0.8s` - 0.8 秒かけて実行
- `ease-out` - 速く始まり、ゆっくり終わる

---

### 動作確認

- [ ] ページをリロード（Ctrl+Shift+R）
- [ ] About Me, Skills, Projects, Contact の下線が左から右へ伸びる

---

### Step 2: CSS 変数でリファクタリング

**variables.css に追加:**

```css
:root {
  /* 既存の変数... */
  --primary-color: #2c3e50;
  --accent-color: #0891b2;
  /* ... */

  /* アニメーション用タイミング関数 */
  --timing-function: ease-out;
}
```

**animations.css を修正:**

```css
.section-title::after {
  animation: slideInRight 0.8s var(--timing-function);
  /* ease-out → var(--timing-function) に変更 */
}
```

---

### 学習ポイント

#### なぜ CSS 変数化するのか

**変更前（直接指定）:**

```css
.section-title::after {
  animation: slideInRight 0.8s ease-out;
}

.hero-content h1 {
  animation: fadeInUp 1s ease-out 0.4s both;
}

.logo {
  animation: navFadeIn 0.8s ease-out 1.2s both;
}
```

**問題点:**

- 複数箇所で`ease-out`を使用
- タイミング関数を変更したい場合、すべて書き換えが必要
- 実験しにくい

**変更後（CSS 変数）:**

```css
/* variables.css - 1箇所だけ */
--timing-function: ease-out;

/* animations.css - すべてvar()で参照 */
.section-title::after {
  animation: slideInRight 0.8s var(--timing-function);
}
```

**メリット:**

- ✅ 1 箇所変更で全体が変わる
- ✅ 実験しやすい
- ✅ 設計の柔軟性
- ✅ 実務的なスキル

---

### 実験: タイミング関数を変えてみよう

**variables.css の`--timing-function`を変更して、下線の動きの違いを確認しましょう:**

```css
/* パターン1: ゆっくり終わる（デフォルト） */
--timing-function: ease-out;

/* パターン2: 両端が滑らか */
--timing-function: ease-in-out;

/* パターン3: 一定速度 */
--timing-function: linear;

/* パターン4: ゆっくり始まる */
--timing-function: ease-in;
```

**手順:**

1. variables.css を開く
2. `--timing-function`の値を変更
3. ブラウザをリロード（Ctrl+Shift+R）
4. 下線の動きの違いを確認

**質問:**

- どのタイミング関数が最も自然に感じますか？
- `linear`と`ease-out`の違いは何ですか？

---

## Part 4-3: Hero Section アニメーション

### animations.css に追加

**アニメーション定義セクション（@keyframes slideInRight の後）に追加:**

```css
/* 下から浮き上がるアニメーション（Hero用） */
@keyframes fadeInUp {
  from {
    opacity: 0;
    transform: translateY(30px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}
```

**適用セクション（.section-title::after の後）に追加:**

```css
/* Hero Section背景（最優先で開始） */
.hero-section {
  animation: fadeInUp 1.2s var(--timing-function) both;
}

/* メインタイトル（背景の少し後に開始） */
.hero-content h1 {
  animation: fadeInUp 1s var(--timing-function) 0.4s both;
}

/* サブテキスト（タイトルのさらに後に開始） */
.hero-content p {
  animation: fadeInUp 1s var(--timing-function) 0.7s both;
}
```

---

### 学習ポイント

#### opacity と transform の組み合わせ

```css
from {
  opacity: 0; /* 透明 */
  transform: translateY(30px); /* 下に30px */
}
to {
  opacity: 1; /* 不透明 */
  transform: translateY(0); /* 元の位置 */
}
```

**効果:**

- 透明な状態で下に配置
- だんだん見えながら、上に移動
- 「浮き上がる」ような動き

---

#### animation-delay（時間差）

```css
.hero-section {
  animation: fadeInUp 1.2s var(--timing-function) both;
  /* delay指定なし = 0秒で開始 */
}

.hero-content h1 {
  animation: fadeInUp 1s var(--timing-function) 0.4s both;
  /* 0.4秒待ってから開始 */
}

.hero-content p {
  animation: fadeInUp 1s var(--timing-function) 0.7s both;
  /* 0.7秒待ってから開始 */
}
```

**タイムライン:**

```
0.0s: Hero Section背景が動き始める
0.4s: h1タイトルが動き始める
0.7s: pサブテキストが動き始める
```

**効果:**

- 順番に現れる
- 視線誘導（背景 → タイトル → サブテキスト）

---

#### animation-fill-mode: both

```css
animation: fadeInUp 1s var(--timing-function) 0.7s both;
                                                      ↑
                                                    これ
```

**`both`の意味:**

- `forwards` + `backwards`
- 開始前の状態（from）を適用 + 終了後の状態（to）を保持

**なぜ必要？**

**both なしの場合:**

```
0.0s: pが見える（通常の状態）
0.7s: アニメーション開始、透明になって下から浮き上がる
1.7s: アニメーション終了、元の状態に戻る
```

→ delay 中に一瞬見えてしまう

**both ありの場合:**

```
0.0s: pが透明で下に配置（from状態）
0.7s: アニメーション開始
1.7s: アニメーション終了、不透明で元の位置（to状態）のまま
```

→ 最初から最後まで自然

---

### 動作確認

- [ ] ページを完全リロード（Ctrl+Shift+R）
- [ ] Hero Section 背景が下から浮き上がる（0.0 秒開始）
- [ ] h1「デジタルクリエイター」が下から現れる（0.4 秒開始）
- [ ] p サブテキストが下から現れる（0.7 秒開始）
- [ ] p の delay 中（0.0〜0.7 秒）に一瞬見えない（both が効いている）

---

## Part 4-4: ナビゲーションアニメーション

### animations.css に追加

**アニメーション定義セクション（@keyframes fadeInUp の後）に追加:**

```css
/* 上から降りてくるアニメーション（ナビ用） */
@keyframes navFadeIn {
  from {
    opacity: 0;
    transform: translateY(-10px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}
```

**適用セクション（.hero-content p の後）に追加:**

```css
/* ロゴ（ナビが現れ始める） */
.logo {
  animation: navFadeIn 0.8s var(--timing-function) 1.2s both;
}

/* メニュー項目（1つずつパラパラと現れる） */
.nav-menu li {
  animation: navFadeIn 0.8s var(--timing-function) both;
}

.nav-menu li:nth-child(1) {
  animation-delay: 1.3s;
}
.nav-menu li:nth-child(2) {
  animation-delay: 1.4s;
}
.nav-menu li:nth-child(3) {
  animation-delay: 1.5s;
}
.nav-menu li:nth-child(4) {
  animation-delay: 1.6s;
}
```

---

### 学習ポイント

#### fadeInUp と navFadeIn の違い

**fadeInUp（Hero 用）:**

```css
transform: translateY(30px); /* 下から（+30px） */
```

→ 下から浮き上がる

**navFadeIn（ナビ用）:**

```css
transform: translateY(-10px); /* 上から（-10px） */
```

→ 上から降りてくる

**効果:**

- Hero Section = 下から浮き上がる
- ナビゲーション = 上から降りてくる
- 動きに方向性がある（視線誘導）

---

#### :nth-child()セレクタ

```css
.nav-menu li:nth-child(1) {
  animation-delay: 1.3s;
}
.nav-menu li:nth-child(2) {
  animation-delay: 1.4s;
}
.nav-menu li:nth-child(3) {
  animation-delay: 1.5s;
}
.nav-menu li:nth-child(4) {
  animation-delay: 1.6s;
}
```

**`:nth-child(n)`の意味:**

- n 番目の子要素を選択
- `(1)` = 1 番目（About）
- `(2)` = 2 番目（Skills）
- `(3)` = 3 番目（Projects）
- `(4)` = 4 番目（Contact）

**効果:**

- 各メニュー項目に異なる delay
- 0.1 秒ずつずれて表示
- パラパラと現れる洗練された印象

---

### 動作確認

- [ ] ページを完全リロード（Ctrl+Shift+R）
- [ ] 1.2 秒後にロゴ「Portfolio」が上から降りてくる
- [ ] 1.3 秒後に「About」が現れる
- [ ] 1.4 秒後に「Skills」が現れる
- [ ] 1.5 秒後に「Projects」が現れる
- [ ] 1.6 秒後に「Contact」が現れる
- [ ] パラパラと順番に現れる様子を確認

---

## Part 4-5: まとめ + 実験タイム

### 完成したアニメーションのタイムライン

```
0.0s  ━━━━━━━━━━━━━━ Hero Section背景（下から）
      ━━━━━━━━━━━━━━ セクションタイトル下線（左から）

      0.4s ━━━━━━━━━ h1タイトル（下から）

           0.7s ━━━━━━━━━ pサブテキスト（下から）

                1.2s ━━━━━ ロゴ（上から）

                     1.3s ━ About（上から）
                          1.4s ━ Skills（上から）
                               1.5s ━ Projects（上から）
                                    1.6s ━ Contact（上から）
```

---

### 実験: タイミング関数の違いを体感しよう

**variables.css の`--timing-function`を変更して、アニメーション全体の動きを確認しましょう:**

```css
/* パターン1: ゆっくり終わる（現在のデフォルト） */
--timing-function: ease-out;

/* パターン2: 両端が滑らか */
--timing-function: ease-in-out;

/* パターン3: 一定速度 */
--timing-function: linear;

/* パターン4: Material Design標準 */
--timing-function: cubic-bezier(0.4, 0, 0.6, 1);

/* パターン5: バウンス（跳ねる感じ） */
--timing-function: cubic-bezier(0.68, -0.55, 0.265, 1.55);
```

**手順:**

1. variables.css を開く
2. `--timing-function`の値を変更
3. ブラウザを完全リロード（Ctrl+Shift+R）
4. アニメーション全体の動きを確認

**質問:**

- どのタイミング関数が最も自然ですか？
- `linear`はどんな印象ですか？
- バウンスはどんな場面で使えそうですか？

---

### DevTools で cubic-bezier を調整してみよう

**より細かく調整したい場合:**

1. F12 で DevTools を開く
2. Elements タブで`.hero-content h1`を選択
3. Styles パネルで`var(--timing-function)`をクリック
4. variables.css の定義に飛ぶ
5. `--timing-function: cubic-bezier(0.4, 0, 0.6, 1);`に変更
6. `cubic-bezier(0.4, 0, 0.6, 1)`の部分をクリック
7. グラフィカルエディタが開く
8. 曲線をドラッグして調整
9. リアルタイムで動きが変わる

**実務では:**

- 基本的には`ease`系で十分
- 細かい調整が必要な時に cubic-bezier を使う
- DevTools のグラフィカルエディタで調整するのが一般的
- 手動で値を計算することはほぼない

---

## 最終動作確認

### すべてのアニメーション

**ページロード時:**

- [ ] Hero Section 背景が下から浮き上がる
- [ ] h1 タイトルが下から現れる（0.4 秒後）
- [ ] p サブテキストが下から現れる（0.7 秒後）
- [ ] ロゴが上から降りてくる（1.2 秒後）
- [ ] メニュー項目がパラパラと現れる（1.3〜1.6 秒）
- [ ] セクションタイトル下線が左から右へ伸びる

**スムーズスクロール:**

- [ ] ナビゲーションリンクをクリック
- [ ] 滑らかにスクロールする

---

## CSS 講座 ⑫ 完結

### 実装した内容

**Part 1: ナビゲーションの仕上げ**

- ヘッダー背景と影
- ロゴとリンクのスタイル
- CSS のカスケードと詳細度

**Part 2: Hero Section の仕上げ**

- 背景画像とグラデーション
- テキスト装飾
- 複数背景の重ね順

**Part 3: About Me 画像の仕上げ**

- 角丸と影
- 画像サイズとレスポンシブ
- 余白の意味

**Part 4: animations.css 作成**

- スムーズスクロール
- @keyframes アニメーション
- animation-delay, animation-fill-mode
- CSS 変数によるタイミング関数管理
- :nth-child()セレクタ

---

### 完成したファイル構成

```
css/
├── reset.css          # CSSリセット
├── variables.css      # CSS変数（--timing-function追加）
├── flexbox.css        # Flexboxレイアウト
├── grid.css           # CSS Gridレイアウト
├── components.css     # コンポーネントデザイン
└── animations.css     # アニメーション（新規作成）

index.html             # animations.cssを読み込み
```

---

### 学んだこと

**CSS の基礎:**

- セレクタの詳細度
- カスケード
- CSS 変数の実践的活用

**レイアウト:**

- Flexbox
- CSS Grid
- レスポンシブデザイン

**装飾:**

- border-radius, box-shadow
- text-shadow
- background-image
- グラデーション

**アニメーション:**

- scroll-behavior
- @keyframes
- animation プロパティ
- タイミング関数（ease 系、cubic-bezier）
- animation-delay, animation-fill-mode

**設計思想:**

- モバイルファースト
- コンポーネント設計
- CSS 変数による柔軟性
- 余白の意味

---

### 次のステップ: JavaScript 講座

**静的サイトとして完成しました！**

次の JavaScript 講座では、さらにインタラクティブな機能を追加します:

1. **スクロールアニメーション**

   - Intersection Observer API
   - 要素が画面に入った時にアニメーション

2. **その他の JavaScript 機能**

   - テーマ切り替え（ダークモード）
   - フォーム処理
   - ハンバーガーメニュー（モバイル）

3. **animations.css の拡張**
   - その時点でスクロールアニメーション用のクラスを追加
   - prefers-reduced-motion の完全実装

---

**CSS 講座お疲れさまでした！🎉**

完成したポートフォリオサイトを確認し、タイミング関数の実験を楽しんでください。

---

**作成日: 2026 年 1 月 4 日**
**改訂内容: CSS 変数化アプローチ、段階的実装、実験タイム追加**

# Part 2 追記: レスポンシブな改行制御

## 追加実装: Hero Section のテキスト改行制御

Hero Section のサブテキストは、画面幅が狭い時（574px 以下）に 2 行で表示されます。改行位置を制御するため、HTML と CSS を追加します。

---

### HTML 修正

**index.html の該当箇所を修正:**

**修正前:**

```html
<p>3D設計からWeb開発まで、テクノロジーで未来を創造</p>
```

**修正後:**

```html
<p>3D設計からWeb開発まで、<br class="mobile-br" />テクノロジーで未来を創造</p>
```

**変更点:**

- `<br class="mobile-br">`を追加
- 意図した位置で改行を挿入

---

### CSS 追加

**components.css の.hero-content p の後に追加:**

```css
.hero-content p {
  font-size: 1.2rem;
  text-shadow: 1px 1px 2px rgba(0, 0, 0, 0.5);
}

/* レスポンシブな改行制御（コンテンツ専用ブレークポイント） */
@media (min-width: 575px) {
  .mobile-br {
    display: none;
  }
}
```

---

### 学習ポイント

#### `<br>`タグのレスポンシブ制御

**仕組み:**

- `<br>`タグはデフォルトで改行を生成
- CSS で`display: none`にすると改行されない
- メディアクエリで表示/非表示を切り替え

**効果:**

- モバイル（574px 以下）: 改行される（2 行表示）
- デスクトップ（575px 以上）: 改行されない（1 行表示）

---

#### ブレークポイントの選択：コンテンツファースト vs システマティック

**実測値: 574px**
このテキストは、574px 以下で 2 行になります。

**2 つの考え方:**

| 考え方                   | ブレークポイント | 特徴                       |
| ------------------------ | ---------------- | -------------------------- |
| **コンテンツファースト** | 575px            | 実測値に基づく正確な調整   |
| **システマティック**     | 769px            | 既存ブレークポイントと統一 |

---

#### 実務での判断基準：影響範囲

**影響範囲で判断します:**

| ケース                   | 影響範囲   | 推奨アプローチ       | ブレークポイント |
| ------------------------ | ---------- | -------------------- | ---------------- |
| テキスト改行（今回）     | 1 要素のみ | コンテンツファースト | 575px            |
| 長い見出しの折り返し     | 1 要素のみ | コンテンツファースト | 実測値           |
| ナビゲーションの折り返し | 1 要素のみ | コンテンツファースト | 実測値           |
| 2 カラム →1 カラム       | 全体構造   | システマティック     | 769px 等         |
| レイアウト全体の変更     | 複数要素   | システマティック     | 769px 等         |

**判断のポイント:**

- 影響範囲が狭い（1 要素） → コンテンツファースト
- 影響範囲が広い（複数要素・全体構造） → システマティック

---

#### 今回の判断：575px（コンテンツファースト）

**理由:**

1. **影響範囲が狭い**

   - `.mobile-br`という 1 つの要素だけに影響
   - 他のレイアウトに関係ない

2. **正確性**

   - 実測値（574px）に基づく
   - 575-768px で 1 行表示できる

3. **システマティック（769px）の問題**
   - 575-768px でも 2 行のまま
   - 1 行にできるのに「もったいない」

**コメントの重要性:**
コンテンツ専用のブレークポイントを使う場合は、必ずコメントで理由を明記します。これにより、「なぜここだけ 575px なのか」が明確になり、将来の保守性が向上します。

---

### 動作確認

**デスクトップ（575px 以上）:**

- [ ] Hero Section の p が 1 行表示
- [ ] 「3D 設計から Web 開発まで、テクノロジーで未来を創造」が 1 行

**モバイル（574px 以下）:**

- [ ] Hero Section の p が 2 行表示
- [ ] 1 行目：「3D 設計から Web 開発まで、」
- [ ] 2 行目：「テクノロジーで未来を創造」

**DevTools で確認:**

1. F12 → レスポンシブモード
2. 幅を 575px 付近で調整
3. 574px: 2 行 / 575px: 1 行 を確認

---

**これで Part 2 が完成です。次の Part 3 へ進みましょう。**

## Part 3 の差分まとめ

### 基本方針改訂版（元の設計）

- **実装内容:** border-radius: 10px、box-shadow: var(--shadow-md)のみ
- **全画面サイズ:** 角丸矩形（変化なし）
- **学習ポイント:** width: 100%を使わない理由（4 つの詳細な説明）
- **オプション:** width: 100%追加

---

### 今回実装した内容（変更後）

- **実装内容:** 円形プロフィール画像 + clamp()でレスポンシブ
- **モバイル:** 円形、200px ～、中央配置
- **レスポンシブ:** clamp(200px, 30vw, 350px)で可変
- **4 段階実装:**
  1. レイアウト（display: block、margin: 0 auto）
  2. サイズ（width: clamp()、aspect-ratio: 1 / 1）
  3. 装飾（border-radius: 50%、box-shadow）
  4. コンテンツ調整（object-fit: cover）

### 初出の学習内容

- **border-radius: 50%** - 円形の作り方、1/4 円弧の仕組み
- **aspect-ratio: 1 / 1** - 正方形への強制、新しいプロパティ
- **clamp()関数** - 最小値、推奨値、最大値の構造
- **vw 単位** - viewport width の詳細、30vw の意味
- **clamp()の 3 つの利点** - メディアクエリ不要、なめらか、コンテンツファースト

### オプション

- **シンプル版:** border-radius: 10px、box-shadow のみ（元の基本方針に近い）

### 削除された内容

- width: 100%を使わない理由の詳細説明（4 つの理由）
- デスクトップで矩形に変更する実装
- 動作確認セクション
- セレクタの詳細度の説明

### 構成の変化

- **基本方針:** シンプル → 詳細説明 → オプション
- **今回:** 段階的実装（4 段階）→ レスポンシブ → オプション（シンプル版）

## CSS⑫ 基本方針改訂版への追記文案

---

# Part 3 追記: 円形プロフィール画像実装（実際の執筆内容）

## 基本方針改訂版との差異

**基本方針改訂版:**

- border-radius: 10px, box-shadow: var(--shadow-md)のみ
- width: 100%を使わない理由の詳細説明（4 つの理由）
- オプション: width: 100%追加

**実際の実装:**

- モバイル: 円形プロフィール画像（border-radius: 50%）
- レスポンシブ: clamp(200px, 30vw, 350px)で可変サイズ
- デスクトップ: aspect-ratio: auto で元の比率に戻す
- オプション: シンプル版（border-radius: 10px, box-shadow のみ）

---

## 実装内容の詳細

### 4 段階実装

1. **レイアウト（外への影響）**

   - display: block
   - margin: 0 auto

2. **サイズ（自身の大きさ）**

   - width: clamp(200px, 30vw, 350px)
   - aspect-ratio: 1 / 1

3. **装飾（見た目）**

   - border-radius: 50%
   - box-shadow: var(--shadow-md)

4. **コンテンツ調整（中の見え方）**
   - object-fit: cover

### 初出の学習内容

- **border-radius: 50%** - 円形の作り方、1/4 円弧の仕組み
- **aspect-ratio: 1 / 1** - 正方形への強制
- **clamp()関数** - 最小値、推奨値、最大値
- **vw 単位** - viewport width の詳細
- **clamp()の 3 つの利点** - メディアクエリ不要、なめらか、コンテンツファースト

### 変更理由

1. **円形プロフィール画像の主流化**

   - 現代のポートフォリオサイトでは円形が標準
   - SNS（LinkedIn、GitHub 等）との一貫性

2. **レスポンシブ対応の実践**

   - clamp()による可変サイズ
   - モバイルからデスクトップまで最適化

3. **教育的価値**
   - 新しい CSS プロパティ（aspect-ratio, clamp()）
   - vw 単位の実践的活用
   - CSS 講座の集大成として相応しい

---

# Part 4 追記: アニメーション実装（実際の執筆内容）

## 基本方針改訂版との差異

### アニメーション名の変更

**基本方針改訂版:**

- navFadeIn（場所ベースの命名）

**実際の実装:**

- fadeInDown（動きベースの命名）

**変更理由:**

- slideInCenter, fadeInUp との統一
- 再利用性の向上
- 業界標準との一致

---

### CSS 変数の追加位置

**基本方針改訂版:**

- Card & Form Components セクション内、--transition の直後

**実際の実装:**

- :root の最後、Shadow の後に独立した Animation セクション

```css
/* Shadow */
--shadow-xl: 0 6px 25px rgba(0, 0, 0, 0.2);

/* Animation */
--timing-function: ease-out;
```

**変更理由:**

- 最小限の変更
- 既存の構造を壊さない
- 将来的な拡張性

---

### 教育的アプローチの追加

**1. 定義と適用をセットで書く原則の明文化**

基本方針改訂版では暗黙的だったが、実装版で明示化：

「何を変えるか（定義）と、どこに使うか（適用）を近くに書いておくと、後で読み返しやすくなります。」

**2. 失敗体験を組み込んだ both の説明**

- 最初は both なしで実装
- 「うわ、何かおかしいですね」→ 問題体験
- delay の仕組み説明
- backwards, forwards, both の段階的理解
- 問題解決

**3. タイミング関数の比喩表現**

- ease-out: 「ブレーキをかけて止まる車」
- ease-in: 「発進するロケット」
- ease-in-out: 「優雅、高級感」
- linear: 「ローディングアニメーション向き」

**4. キャメルケースの説明**

- アニメーション名の命名規則
- ラクダのこぶの由来
- 業界標準としての位置づけ

---

## 実装順序

1. スムーズスクロール（scroll-behavior: smooth）
2. セクションタイトル下線アニメーション（slideInCenter）
3. CSS 変数化（--timing-function: ease-out）
4. Hero Section アニメーション（fadeInUp + both）
5. ナビゲーションアニメーション（fadeInDown + :nth-child()）
6. まとめ + 実験タイム

---

**作成日: 2026 年 1 月 10 日**
**変更内容: Part 3 円形プロフィール画像実装、Part 4 アニメーション名変更、教育的アプローチ追加**
