**CSS⑩ 基本方針 完成版**

---

# CSS 講座 ⑩ 装飾テクニック基礎 詳細設計

## 講座概要

### 位置づけ

- **Stage 9-1**: 装飾テクニック基礎
- CSS 講座 ⑩ として実施
- CSS Grid 応用(CSS⑨)の後、フォームとコンポーネント整理(CSS⑪)の前に学習

### 目的

疑似要素(`::before`, `::after`)と position(`relative`, `absolute`)の基礎を理解し、実用的な装飾テクニックを習得する。

### 所要時間

**約 85 分** (Part 1-6 + 休憩 5 分)

---

## 到達目標

### 必須習得項目

1. **疑似要素の基礎**

   - `::before`, `::after`とは
   - `content`プロパティ
   - 装飾としての活用

2. **position の基礎**

   - `static`(デフォルト)
   - `relative`(基準点)
   - `absolute`(絶対位置)
   - `z-index`基礎

3. **transform の基礎**

   - `translateX()`, `translateY()`
   - `rotate()`
   - transform の順序の重要性

4. **counter()の基礎**

   - `counter-reset`
   - `counter-increment`
   - `counter()` での番号表示

5. **実用的な装飾パターン**
   - セクションタイトル装飾
   - サブ見出し装飾
   - ボタン矢印
   - カード番号
   - バッジ配置

---

## 講座構成

### Part 1: フォントサイズ体系の整理 (20 分)

**目標:** レスポンシブ対応のフォントサイズ体系を構築する

**内容:**

1. 現状確認と問題点
2. variables.css に Typography 変数追加
3. モバイルファースト(min-width)への移行
4. ブレークポイント設定(481px, 769px)
5. 各画面サイズでの確認

**追加する CSS 変数:**

```css
/* Typography - モバイル: デフォルト(0〜480px) */
--font-size-base: 1rem; /* 16px */
--font-size-sm: 0.875rem; /* 14px */
--font-size-lg: 1.125rem; /* 18px */

--font-size-h1: 1.5rem; /* 24px */
--font-size-h2: 1.5rem; /* 24px */
--font-size-h3: 1.25rem; /* 20px */

--line-height-tight: 1.25;
--line-height-normal: 1.6;
--line-height-loose: 1.8;
```

**レスポンシブ対応:**

```css
/* 481px以上 */
@media (min-width: 481px) {
  :root {
    --font-size-base: 1.0625rem; /* 17px */
    --font-size-h1: 2rem; /* 32px */
    --font-size-h2: 1.75rem; /* 28px */
    --font-size-h3: 1.5rem; /* 24px */
  }
}

/* 769px以上 */
@media (min-width: 769px) {
  :root {
    --font-size-base: 1.125rem; /* 18px */
    --font-size-h1: 2.5rem; /* 40px */
    --font-size-h2: 2rem; /* 32px */
    --font-size-h3: 1.75rem; /* 28px */
  }
}
```

**学習ポイント:**

- CSS 変数によるレスポンシブ対応
- モバイルファースト設計
- line-height の理解

---

### Part 2: position の基礎とバッジ配置 (15 分)

**目標:** position と z-index を理解し、バッジを配置する

**内容:**

1. position の基礎説明
2. スキルカードにバッジ追加(💗, 右下)
3. プロジェクトカードにバッジ追加(★, 右上)
4. z-index で重なり順制御

**HTML 変更:**

**Skills セクション (1 枚目のみ):**

```html
<div class="skill-card">
  <img src="./images/skill-3d.png" alt="3Dデザイン作品" />
  <div class="skill-info">
    <h3>3Dデザイン</h3>
    <div class="skill-badge">♥</div>
    <p>
      tinkerCAD,
      bambuStudioを使用して、実用的な3Dモデルを設計・制作。キーホルダーなどの小物から始めて、段々と複雑な形状にも挑戦中。
    </p>
  </div>
</div>
```

**Projects セクション (1 枚目のみ):**

```html
<article class="project-card">
  <div class="project-badge">★</div>
  <video controls poster="./images/gas-game-poster.jpg">
    <source src="./video/gas-game-demo.mp4" type="video/mp4" />
    お使いのブラウザでは、この動画を再生できません。
  </video>
  <div class="project-info">
    <h3>GASミニゲーム</h3>
    <p>
      Geminiとの協業で制作したインタラクティブなミニゲーム。Google Apps
      Scriptを活用してデプロイまで完了。AIとの協働によるプログラミング学習の成果です。
    </p>
    <div class="tech-tags">
      <span class="tech-tag">Gemini AI</span>
      <span class="tech-tag">Google Apps Script</span>
      <span class="tech-tag">JavaScript</span>
    </div>
  </div>
</article>
```

**CSS (components.css):**

```css
/* ===== Card Structure ===== */
.skill-info {
  position: relative;
}

.project-card {
  position: relative;
}

/* ===== Skill Badge (♥, skill-info右下) ===== */
.skill-badge {
  position: absolute;
  bottom: 0;
  right: 0;
  font-size: 1.5rem;
  color: pink;
}

/* ===== Project Badge (★, カード右上) ===== */
.project-badge {
  position: absolute;
  top: var(--spacing-xs);
  right: var(--spacing-xs);
  font-size: 2rem;
  color: #fbbf24;
  z-index: 10;
}
```

**学習ポイント:**

- position: relative (基準点)
- position: absolute (絶対位置)
- top/bottom/left/right
- z-index (重なり順)
- div vs span (要素の違い)

---

### Part 3: 疑似要素基礎とサブ見出し装飾 (15 分)

**目標:** `::before`を理解し、サブ見出しに左端ラインを追加する

**内容:**

1. `::before`, `::after`とは
2. `content`プロパティの必須性
3. About 内の h3 に左端ライン追加
4. position: absolute との組み合わせ

**CSS (components.css):**

```css
/* ===== Subsection Title (h3 in About) ===== */
.about-content h3 {
  position: relative;
  padding-left: var(--spacing-sm);
  margin: var(--spacing-sm) 0;
}

.about-content h3::before {
  content: "";
  position: absolute;
  top: 0;
  left: 0;
  bottom: 0;
  width: 4px;
  background: var(--accent-color);
}
```

**段階的実装:**

1. `content: '●'` で目印
2. `display: inline-block` で赤い四角
3. `position: relative` で基準点設定
4. `position: absolute` で配置
5. `top: 0; bottom: 0;` でライン形状に
6. `padding-left` で間隔調整
7. `margin` ショートハンドで上下余白

**学習ポイント:**

- `::before`, `::after` の基本
- `content` プロパティ (必須)
- `display: inline-block` でサイズ指定
- `position: absolute` でブロック要素化
- `top: 0; bottom: 0;` で縦に伸ばす
- `padding` でスペース確保
- `margin` ショートハンド (上下 左右)

---

### Part 4: セクションタイトル装飾と transform 導入 (10 分)

**目標:** `::after`と`transform`を理解し、セクションタイトルに下線を追加する

**内容:**

1. `::after` で下線追加
2. `transform: translateX(-50%)`で中央配置
3. `width: fit-content`でテキスト幅に縮める
4. margin の個別指定

**CSS (components.css):**

```css
/* ===== Section Title Decoration ===== */
.section-title {
  position: relative;
  padding-bottom: var(--spacing-sm);
  width: fit-content;
  margin-left: auto;
  margin-right: auto;
}

.section-title::after {
  content: "";
  position: absolute;
  bottom: 0;
  left: 50%;
  transform: translateX(-50%);
  width: 100%;
  height: 4px;
  background: var(--accent-color);
}
```

**段階的実装:**

1. `::after` で目印 (`content: '★'`)
2. `inline-block` で青い四角
3. `position: relative` で基準点
4. `position: absolute` で下に配置
5. `left: 50%` で中央へ (ズレる)
6. `transform: translateX(-50%)` で調整
7. `width: fit-content` + `margin`個別指定

**学習ポイント:**

- `::after` 疑似要素
- `transform: translateX(-50%)` で中央配置
- `width: fit-content` でテキスト幅に
- `margin-left/right: auto` (上下を上書きしない)
- テキスト幅 100%の下線 (Web 標準)

**重要な設計判断:**

- ブロック要素の幅 ≠ テキスト幅
- `margin: 0 auto` は上下も 0 にする
- margin 個別指定で他のスタイルを守る

---

### Part 5: ボタン矢印と transform 応用 (15 分)

**目標:** `rotate()`を理解し、ボタンに矢印を追加する

**内容:**

1. ボタンを大きくする
2. `::after`で矢印の土台作成
3. `rotate(45deg)`で矢印に変換
4. `translateY(-40%)`で微調整
5. transform の順序の重要性

**CSS (components.css):**

```css
/* ===== Button with Arrow ===== */
button[type="submit"] {
  position: relative;
  padding: var(--spacing-sm) var(--spacing-xl);
  font-size: var(--font-size-base);
}

button[type="submit"]::after {
  content: "";
  position: absolute;
  top: 50%;
  right: 40%;
  width: 8px;
  height: 8px;
  border-top: 2px solid currentColor;
  border-right: 2px solid currentColor;
  transform: translateY(-40%) rotate(45deg);
}
```

**段階的実装:**

1. ボタンを大きくする (`padding`)
2. `::after` で L 字型作成
3. `rotate(45deg)` で矢印に
4. `translateY(-40%)` で微調整
5. 実験: 矢印の向きを変える

**学習ポイント:**

- `rotate()` による矢印作成
- border を使った図形作成
- `transform` の順序の重要性
- transform は座標軸も回転する
- `translateY()` は補助的 (主役は`rotate()`)

**重要な理解:**

- `transform: translateY(-40%) rotate(45deg)` は左から順に適用
- `rotate()`を書いた時点で座標軸が回転
- CSS⑫ で translate の本格学習

---

### Part 6: スキルカード番号と counter() (10 分)

**目標:** `counter()`を理解し、スキルカードに自動番号を追加する

**内容:**

1. `counter-reset`でカウンター初期化
2. `counter-increment`でカウンター増加
3. `counter()`で番号表示
4. `::before`との組み合わせ

**CSS (components.css):**

```css
/* ===== Skill Card Number ===== */
.skills-grid {
  counter-reset: skill-counter;
}

.skill-card {
  counter-increment: skill-counter;
}

.skill-info h3 {
  position: relative;
  padding-left: 2.5rem;
}

.skill-info h3::before {
  content: counter(skill-counter, decimal-leading-zero);
  position: absolute;
  top: 0;
  left: 0;
  font-size: 1rem;
  font-weight: 400;
  color: var(--accent-color);
  letter-spacing: 0.1rem;
}
```

**段階的実装:**

1. `counter-reset` で初期化
2. `counter-increment` で増加
3. `::before` で番号表示
4. スタイル調整

**学習ポイント:**

- `counter()` の基本
- `counter(名前, decimal-leading-zero)` で 01, 02, 03
- `::before` との組み合わせ
- 自動番号の便利さ

**設計判断:**

- 番号の配置: 左配置 (Web 標準)
- h3 と p のインデント: 揃えない (視覚的階層)
- パターン B 採用理由:
  - 自然な視線誘導 (左 → 右)
  - モバイルで縦方向短縮
  - Medium, GitHub, Notion と同じ

---

## 完成時の components.css (CSS⑩ 終了時点)

```css
/* ===== CSS COMPONENTS (Stage 9-1: 装飾テクニック基礎) ===== */

/* ===== Card Structure ===== */
.skill-info {
  position: relative;
}

.project-card {
  position: relative;
}

/* ===== Skill Badge (♥, skill-info右下) ===== */
.skill-badge {
  position: absolute;
  bottom: 0;
  right: 0;
  font-size: 1.5rem;
  color: pink;
}

/* ===== Project Badge (★, カード右上) ===== */
.project-badge {
  position: absolute;
  top: var(--spacing-xs);
  right: var(--spacing-xs);
  font-size: 2rem;
  color: #fbbf24;
  z-index: 10;
}

/* ===== Subsection Title (h3 in About) ===== */
.about-content h3 {
  position: relative;
  padding-left: var(--spacing-sm);
  margin: var(--spacing-sm) 0;
}

.about-content h3::before {
  content: "";
  position: absolute;
  top: 0;
  left: 0;
  bottom: 0;
  width: 4px;
  background: var(--accent-color);
}

/* ===== Section Title Decoration ===== */
.section-title {
  position: relative;
  padding-bottom: var(--spacing-sm);
  width: fit-content;
  margin-left: auto;
  margin-right: auto;
}

.section-title::after {
  content: "";
  position: absolute;
  bottom: 0;
  left: 50%;
  transform: translateX(-50%);
  width: 100%;
  height: 4px;
  background: var(--accent-color);
}

/* ===== Button with Arrow ===== */
button[type="submit"] {
  position: relative;
  padding: var(--spacing-sm) var(--spacing-xl);
  font-size: var(--font-size-base);
}

button[type="submit"]::after {
  content: "";
  position: absolute;
  top: 50%;
  right: 40%;
  width: 8px;
  height: 8px;
  border-top: 2px solid currentColor;
  border-right: 2px solid currentColor;
  transform: translateY(-40%) rotate(45deg);
}

/* ===== Skill Card Number ===== */
.skills-grid {
  counter-reset: skill-counter;
}

.skill-card {
  counter-increment: skill-counter;
}

.skill-info h3 {
  position: relative;
  padding-left: 2.5rem;
}

.skill-info h3::before {
  content: counter(skill-counter, decimal-leading-zero);
  position: absolute;
  top: 0;
  left: 0;
  font-size: 1rem;
  font-weight: 400;
  color: var(--accent-color);
  letter-spacing: 0.1rem;
}
```

---

## 成功指標

### 理解度チェックポイント

- [ ] `::before`, `::after`の違いを説明できる
- [ ] `content`プロパティの重要性を理解
- [ ] `position: relative/absolute`の関係を理解
- [ ] `transform`の順序の重要性を理解
- [ ] 疑似要素で装飾を追加できる
- [ ] `counter()`で自動番号を実装できる
- [ ] バッジを好きな位置に配置できる

### 次回(CSS⑪)への準備完了度

- [ ] 疑似要素の基礎を理解
- [ ] position の基礎を理解
- [ ] transform の基礎を理解
- [ ] 実用的な装飾パターンを習得
- [ ] フォームスタイリングへの期待

---

## 注意事項

### やらないこと(CSS⑪ 以降へ)

- `position: fixed/sticky`(JavaScript 講座前に学習)
- `border-radius`詳細(CSS⑪ へ)
- `box-shadow`詳細(CSS⑪ へ)
- ホバーアニメーション(CSS⑫ へ)
- `transition`(CSS⑫ へ)
- フォーム要素の詳細スタイリング(CSS⑪ へ)

### 強調すること

- **疑似要素の便利さ**: HTML を変更せずに装飾
- **position の重要性**: レイアウトの基礎
- **transform の基礎**: 座標軸の回転に注意
- **実用性**: すぐ使えるパターン
- **モダンなデザイン**: テクノロジー系サイトに合う
- **次回への期待**: フォーム・カード装飾で完成度アップ

---

## 次回(CSS⑪)への接続

CSS⑩ で学んだ疑似要素と position の基礎を踏まえ、CSS⑪ では以下を学習します:

- カード装飾(border-radius, box-shadow, hover)
- フォーム要素の詳細スタイリング
- テーブルスタイリング
- 画像・動画の最適化
- CSS 変数の拡張
- components.css 完成

---

_作成日: 2025 年 12 月 7 日_
_対象: 高校生・プログラミング初学者_
_前提: CSS⑨ Grid 応用 修了レベル_

# CSS⑩ Part 3 執筆方針メモ

## 重要な方針変更

基本方針には記載されていないが、以下の構成で進める：

### Part 3 の構成

#### 前半：疑似要素の基本

1. 問題提起（HTML を変更する手間）
2. 疑似要素の紹介（::before, ::after）
3. About セクションの h3 に左端ライン追加（段階的実装）
4. 疑似要素の基本を理解

#### 後半：リファクタリング

5. ★ マークと ♥ マークを疑似要素で書き直す
6. HTML から`<div class="project-badge">★</div>`と`<div class="skill-badge">♥</div>`を削除
7. CSS で疑似要素として実装
8. 比較：HTML がシンプルになったことを確認

### この構成の狙い

1. **段階的な学習**

   - まず疑似要素単独で理解（シンプルなライン）
   - 次に疑似要素+position の組み合わせ（★ と ♥）

2. **実務的なスキル習得**

   - リファクタリングの体験
   - コード改善のプロセスを学ぶ

3. **疑問の自然な解消**

   - 「★ も疑似要素で書けるのでは？」という疑問を、実際に書き換えることで解消
   - HTML で書く方法 vs 疑似要素で書く方法の比較

4. **理解の深化**
   - 同じ結果を異なる方法で実現
   - それぞれの利点・欠点を体感

### 教育的価値

- 「最初に書いたコードを改善する」という現実的なプロセス
- 両方の方法を経験することで、使い分けの判断力が身につく
- HTML と CSS の分離という設計思想の理解

---

作成日：2025 年 12 月 14 日
対象：CSS⑩ Part 3 執筆用
