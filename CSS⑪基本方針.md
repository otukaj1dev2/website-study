# CSS 講座 ⑪ コンポーネントデザイン 基本方針

**注意：この基本方針は、実際の講座作成過程で内容や順序を変更する可能性があります。**

---

## 講座概要

### 位置づけ

- **Stage 9-2**: コンポーネントデザイン（完成編）
- CSS 講座 ⑪ として実施
- CSS⑩ 装飾テクニック基礎の後、CSS⑫ アニメーション基礎の前に学習

### 目的

CSS⑩ で学んだ疑似要素・position・transform の基礎を踏まえ、カード装飾（border-radius, box-shadow, hover）、フォーム要素、テーブル、フッターなど実用的なコンポーネントを完成させる。ファイルの役割を明確にし、components.css を完成させる。

### 所要時間

**約 100 分**（Part 1-6 + 休憩 5 分）

---

## 到達目標

### 必須習得項目

1. **ファイルの役割理解**

   - flexbox.css：レイアウト（並び方）
   - components.css：見た目（装飾）
   - 適切な配置の重要性

2. **カード装飾**

   - border-radius（角丸）
   - box-shadow（影）
   - overflow: hidden（子要素の制御）
   - :hover 疑似クラス（ホバーエフェクト）
   - cursor: pointer（カーソル変更）

3. **画像・動画の最適化**

   - object-fit: cover
   - width: 100%; height: 固定値
   - min-width: 0（Flexbox での注意点）

4. **フォーム要素のスタイリング**

   - input, select, textarea の統一スタイル
   - :focus 疑似クラス（フォーカス時）
   - :disabled 疑似クラス（無効化時）
   - outline: none（デフォルトの枠線削除）
   - resize: vertical（textarea のリサイズ制御）

5. **テーブルのスタイリング**

   - border-collapse（罫線の結合）
   - :nth-child(even)（縞模様）
   - モバイルファーストのレスポンシブ対応

6. **フッターのスタイリング**

   - 背景色・文字色の設定
   - padding のモバイルファースト対応
   - リンク色の継承問題と解決

7. **CSS 変数の拡張**

   - shadow 変数
   - transition 変数
   - card-bg, border-color 変数

8. **モバイルファーストの実践**
   - 新しいコードは min-width で記述
   - デフォルト = モバイル
   - 481px 以上 = タブレット
   - 769px 以上 = デスクトップ

---

## ファイル構成

```
css/
├── reset.css          # 既存ファイル
├── variables.css      # 既存ファイル（CSS⑪で拡張）
├── flexbox.css        # 既存ファイル
├── grid.css           # 既存ファイル
├── components.css     # CSS⑩で作成、CSS⑪で大幅に拡張
└── (animations.cssはCSS⑫で作成)

index.html             # 既存ファイル（変更なし）
```

---

## 講座構成

### 【Part 1】カード装飾の基本（15 分）

**目標:** カードの基本的な装飾を理解する

#### ① カード装飾とは

**現状の確認:**

- Skill カードと Project カードは、装飾がない
- 背景が白で境界がわかりにくい
- クリックできるか不明

**今回追加する装飾:**

- 背景色（わずかに色をつける）
- border-radius（角を丸く）
- box-shadow（影で立体感）
- hover 効果（マウスを乗せると動く）

#### ② CSS 変数の拡張

variables.css に以下を追加:

```css
:root {
  /* 既存の変数... */

  /* Card & Shadow（追加） */
  --card-bg: #f8f9fa;
  --shadow-light: 0 2px 10px rgba(0, 0, 0, 0.1);
  --shadow-medium: 0 4px 20px rgba(0, 0, 0, 0.15);
  --transition: all 0.3s ease;
  --border-color: #e1e5e9;
}
```

**説明:**

- `--card-bg`: カードの背景色（少しグレーがかった白）
- `--shadow-light`: 軽い影（通常時）
- `--shadow-medium`: 中程度の影（ホバー時）
- `--transition`: スムーズな変化
- `--border-color`: 枠線の色

#### ③ Skill Card の装飾

components.css に追加:

```css
/* ===== Skill Cards ===== */
.skill-card {
  background: var(--card-bg);
  border-radius: 12px;
  overflow: hidden;
  box-shadow: var(--shadow-light);
  transition: var(--transition);
}

.skill-card:hover {
  transform: translateY(-5px);
  box-shadow: var(--shadow-medium);
}
```

**段階的な追加と確認:**

1. `background: var(--card-bg);` → 背景色が変わる
2. `border-radius: 12px;` → 角が丸くなる
3. `overflow: hidden;` → 画像の角も丸くなる
4. `box-shadow: var(--shadow-light);` → 影がつく
5. `:hover`を追加 → マウスを乗せると浮き上がる

#### ④ Project Card の装飾

```css
/* ===== Project Cards ===== */
.project-card {
  background-color: var(--card-bg);
  border-radius: 12px;
  overflow: hidden;
  box-shadow: var(--shadow-medium);
  transition: var(--transition);
}

.project-card:hover {
  transform: translateY(-3px);
  box-shadow: var(--shadow-medium);
}
```

**Skill Card との違い:**

- 通常時の影が`--shadow-medium`（より目立つ）
- hover 時の移動が-3px（控えめ）

---

### 【Part 2】画像・動画の最適化（15 分）

**目標:** 画像と動画を美しく表示する

#### ① 現在の問題

**flexbox.css を確認:**

```css
/* flexbox.css内 */
.project-card video,
.project-card img,
.skill-card img {
  width: 100%;
  height: 250px;
  object-fit: cover;
  min-width: 0;
}
```

**問題提起:**
「これはレイアウト（並び方）のコード？見た目（装飾）のコード？」

#### ② ファイルの役割

**flexbox.css:**

- display: flex
- justify-content
- align-items
- flex-direction
- gap
  → **レイアウト（並び方）専用**

**components.css:**

- border-radius
- box-shadow
- padding
- object-fit ← **ここに配置すべき**
  → **見た目（装飾）専用**

#### ③ 移植作業

**flexbox.css から削除:**

```css
/* この部分を削除 */
.project-card video,
.project-card img,
.skill-card img {
  width: 100%;
  height: 250px;
  object-fit: cover;
  min-width: 0;
}
```

**components.css に追加:**

```css
/* ===== Image & Video Optimization ===== */
.skill-card img {
  width: 100%;
  height: 250px;
  object-fit: cover;
  min-width: 0;
}

.project-card video,
.project-card img {
  width: 100%;
  height: 250px;
  object-fit: cover;
  min-width: 0;
}
```

**object-fit の復習:**

- `cover`: 画像を切り抜いて領域を埋める
- `width: 100%`: 横幅いっぱい
- `height: 250px`: 高さ固定
- `min-width: 0`: Flexbox での縮小を許可

---

### 【Part 3】フォーム要素のスタイリング（20 分）

**目標:** フォームを使いやすく美しくする

#### ① フォーム要素の統一スタイル

```css
/* ===== Form Elements ===== */
.form-group input,
.form-group select,
.form-group textarea {
  padding: var(--spacing-sm);
  border: 2px solid var(--border-color);
  border-radius: 6px;
  font-size: var(--font-size-base);
  background-color: var(--bg-color);
  color: var(--text-color);
  transition: var(--transition);
}
```

**段階的な追加:**

1. `padding` → 入力しやすい余白
2. `border` → 薄い枠線
3. `border-radius` → 角丸
4. `font-size` → CSS 変数で統一
5. `background-color`, `color` → 色の統一
6. `transition` → スムーズな変化

#### ② フォーカス時のスタイル

```css
.form-group input:focus,
.form-group select:focus,
.form-group textarea:focus {
  outline: none;
  border-color: var(--accent-color);
}
```

**説明:**

- `:focus` → 入力中の状態
- `outline: none` → デフォルトの青枠を削除
- `border-color` → アクセントカラーに変更

**実験してみよう:**
「入力欄をクリックしてください。枠線の色が変わりましたか？」

#### ③ textarea の特別設定

```css
.form-group textarea {
  resize: vertical;
  min-height: 120px;
}
```

**説明:**

- `resize: vertical` → 縦方向のみリサイズ可能
- `min-height` → 最小の高さを確保

---

### 【Part 4】ボタンの装飾（15 分）

**目標:** ボタンを魅力的にする

#### ① ボタンの基本スタイル

```css
/* ===== Submit Button ===== */
.submit-btn {
  position: relative;
  padding: var(--spacing-sm) var(--spacing-md);
  font-size: var(--font-size-base);
  background: var(--accent-color);
  color: white;
  border: none;
  border-radius: 6px;
  font-weight: 600;
  cursor: pointer;
  transition: var(--transition);
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}
```

**ポイント:**

- `cursor: pointer` → マウスカーソルが手のマークに
- `border: none` → デフォルトのボタン枠を削除
- `box-shadow` → 立体感

#### ② ホバーと無効化

```css
.submit-btn:hover {
  background: #0e7490;
  transform: translateY(-2px);
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.15);
}

.submit-btn:disabled {
  opacity: 0.6;
  cursor: not-allowed;
  transform: none;
}
```

**段階的な確認:**

1. ボタンにマウスを乗せる → 色が変わる、浮き上がる
2. DevTools で`disabled`属性を追加 → 薄くなる、クリックできない

#### ③ 矢印の追加（CSS⑩ の復習）

```css
.submit-btn::after {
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

**CSS⑩ で学んだ内容の応用:**

- `::after`で装飾を追加
- `position: absolute`で配置
- `transform`で回転

---

### 【Part 5】テーブルのスタイリング（15 分）

**目標:** テーブルを読みやすくする

#### ① テーブルの基本スタイル

```css
/* ===== Table Styling ===== */
.learning-history-title {
  margin-top: var(--spacing-md);
}

.learning-history {
  width: 100%;
  border-collapse: collapse;
  margin-top: var(--spacing-sm);
}

.learning-history th,
.learning-history td {
  border: 1px solid var(--border-color);
  padding: var(--spacing-xs);
  text-align: left;
}

.learning-history th {
  background: var(--accent-color);
  color: white;
  font-weight: 500;
}

.learning-history tr:nth-child(even) {
  background: #f0f2f5;
}
```

**ポイント:**

- `border-collapse: collapse` → 罫線を結合
- `:nth-child(even)` → 偶数行に背景色（縞模様）
- `th`の背景色 → アクセントカラーで見出しを強調

**段階的な確認:**

1. `border-collapse` → 罫線が細くなる
2. `th`のスタイル → 見出し行が目立つ
3. `:nth-child(even)` → 縞模様が追加される

---

### 【Part 6】フッターとモバイルファースト実践（20 分）

**目標:** フッターを完成させ、モバイルファーストを実践する

#### ① フッターの基本スタイル（3 分）

**問題提起:**
「.site-footer はどこに書くべき？grid.css？components.css？」

**議論:**

- grid.css：レイアウト構造（grid-area, grid-template-rows）
- components.css：装飾（background, color, padding）

**決定：components.css に書く**

```css
/* ===== Site Footer ===== */
.site-footer {
  background: var(--primary-color);
  color: white;
  padding: var(--spacing-sm) 0;
}
```

**モバイルファーストの原則:**

- デフォルト（モバイル）= `var(--spacing-sm)` = 1rem = 16px
- 大きい画面では後で拡張

#### ② フッターリンクのスタイル（3 分）

**問題提起:**
「フッターの背景は暗い色（#2c3e50）。リンクの色は？」

**実験:**
DevTools で確認 → リンクが青色（見えにくい）

**理由:**

```
.site-footer { color: white; }  ← フッター全体は白文字
しかし、<a>タグは色を継承しない
→ ブラウザのデフォルト色（青）になる
→ 暗い背景に青は見えにくい
→ 明示的に white を指定する必要がある
```

**解決:**

```css
/* ===== Footer Links ===== */
.footer-links a {
  color: white;
  transition: var(--transition);
}

.footer-links a:hover {
  opacity: 0.8;
}
```

#### ③ モバイルファースト - タブレット対応（5 分）

**481px 以上（タブレット）での調整:**

```css
/* ===== Mobile First: 481px以上（タブレット） ===== */
@media (min-width: 481px) {
  .learning-history {
    font-size: 0.9rem;
  }

  .learning-history th,
  .learning-history td {
    padding: 0.75rem;
  }

  .site-footer {
    padding: var(--spacing-md) 0;
  }
}
```

**説明:**

**テーブル:**

- モバイル: `font-size`継承（1rem）、`padding: var(--spacing-xs)` = 8px
- タブレット: `font-size: 0.9rem`、`padding: 0.75rem` = 12px

**フッター:**

- モバイル: `padding: var(--spacing-sm) 0` = 16px
- タブレット: `padding: var(--spacing-md) 0` = 32px

#### ④ モバイルファースト - デスクトップ対応（5 分）

**769px 以上（デスクトップ）での調整:**

```css
/* ===== Mobile First: 769px以上（デスクトップ） ===== */
@media (min-width: 769px) {
  .learning-history {
    font-size: 1rem;
  }

  .site-footer {
    padding: var(--spacing-md) 0;
  }

  .project-info {
    padding: var(--spacing-md);
  }
}
```

**説明:**

**テーブル:**

- モバイル: `font-size`継承（1rem）
- タブレット: `font-size: 0.9rem`
- デスクトップ: `font-size: 1rem`（元に戻る）
- `padding`は変更なし（0.75rem のまま）

**フッター:**

- モバイル: 16px
- タブレット: 32px
- デスクトップ: 32px（変更なし）

**.project-info:**

- モバイル: `padding: var(--spacing-sm)` = 16px（flexbox.css で定義）
- デスクトップ: `padding: var(--spacing-md)` = 32px

**重要な説明:**
「`.project-info`のデフォルトは flexbox.css に書いてありますが、デスクトップ対応は components.css に書きます。これは、レイアウト（flexbox）と装飾（padding 拡張）の役割分担です。」

#### ⑤ モバイルファーストの実践まとめ（4 分）

**現在のコードベース:**

**モバイルファースト（min-width）:**

- variables.css（CSS⑩ で導入）
- components.css（CSS⑪ で作成） ← **今回**

**デスクトップファースト（max-width）:**

- flexbox.css（CSS⑦ で作成）
- grid.css（CSS⑧-⑨ で作成）

**説明:**

```
今は「移行期」です。

新しいコード（components.css）:
→ モバイルファーストで書く
→ min-widthを使う

既存のコード（flexbox.css, grid.css）:
→ デスクトップファースト（max-width）のまま
→ 将来のリファクタリング課題

これは実務でもよくあること:
- 新しい技術を導入
- 新しいコードから新方式で書く
- 既存コードは段階的に改善
- 完璧なコードベースは存在しない
```

**3 つの画面サイズで確認:**

1. モバイル（375px）
2. タブレット（600px）
3. デスクトップ（1280px）

---

## 完成時の variables.css（CSS⑪ 終了時点）

```css
/* CSS変数によるデザインシステム */
:root {
  /* Color Pallet（カラーパレット） */
  --primary-color: #2c3e50;
  --accent-color: #0891b2;
  --bg-color: #ffffff;
  --text-color: #2c3e50;

  /* Spacing（間隔） */
  --spacing-xs: 0.5rem;
  --spacing-sm: 1rem;
  --spacing-md: 2rem;
  --spacing-lg: 3rem;
  --spacing-xl: 4rem;

  /* Container */
  --container-width: 1280px;

  /* Typography - モバイル: デフォルト（0〜480px） */
  --font-size-base: 1rem; /* 16px - 本文 */
  --font-size-sm: 0.875rem; /* 14px - 小さめの文字 */
  --font-size-lg: 1.125rem; /* 18px - 大きめの文字 */

  --font-size-h1: 1.5rem; /* 24px - 最大見出し */
  --font-size-h2: 1.5rem; /* 24px - セクションタイトル */
  --font-size-h3: 1.25rem; /* 20px - サブ見出し */

  --line-height-tight: 1.25; /* 見出し用 */
  --line-height-normal: 1.6; /* 本文用 */
  --line-height-loose: 1.8; /* ゆったりした行間 */

  /* Card & Shadow（CSS⑪で追加） */
  --card-bg: #f8f9fa;
  --shadow-light: 0 2px 10px rgba(0, 0, 0, 0.1);
  --shadow-medium: 0 4px 20px rgba(0, 0, 0, 0.15);
  --transition: all 0.3s ease;
  --border-color: #e1e5e9;
}

/* 481px以上：タブレット */
@media (min-width: 481px) {
  :root {
    --font-size-base: 1.0625rem; /* 17px */
    --font-size-h1: 2rem; /* 32px */
    --font-size-h2: 1.75rem; /* 28px */
    --font-size-h3: 1.5rem; /* 24px */
  }
}

/* 769px以上：デスクトップ */
@media (min-width: 769px) {
  :root {
    --font-size-base: 1.125rem; /* 18px */
    --font-size-h1: 2.5rem; /* 40px */
    --font-size-h2: 2rem; /* 32px */
    --font-size-h3: 1.75rem; /* 28px */
  }
}
```

---

## 完成時の components.css（CSS⑪ 終了時点）

```css
/* ========================================
   CSS⑩で実装済み（そのまま維持）
   ======================================== */

/* ===== Section Title Decoration ===== */
.section-title {
  position: relative;
  width: fit-content;
  margin-left: auto;
  margin-right: auto;
  padding-bottom: var(--spacing-sm);
}

.section-title::after {
  content: "";
  position: absolute;
  bottom: 0;
  left: 50%;
  transform: translateX(-50%);
  width: 100%;
  height: 4px;
  background-color: var(--accent-color);
}

/* ===== Subsection Title (About h3) ===== */
.about-content h3 {
  position: relative;
  padding-left: var(--spacing-sm);
}

.about-content h3::before {
  content: "";
  position: absolute;
  top: 0;
  left: 0;
  bottom: 0;
  width: 4px;
  background-color: var(--accent-color);
}

/* ===== Skill Card Number (counter) ===== */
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
  font-size: var(--font-size-base);
  font-weight: 400;
  color: var(--accent-color);
  letter-spacing: 0.1rem;
}

/* ===== Skill Badge (♥マーク - 1枚目のみ) ===== */
.skill-info {
  position: relative;
  padding: var(--spacing-sm);
}

.skill-card:first-child .skill-info::before {
  content: "♥";
  position: absolute;
  bottom: 0;
  right: 0;
  font-size: 1.5rem;
  color: pink;
}

/* ===== Project Badge (★マーク - 動画付きカードのみ) ===== */
.project-media {
  position: relative;
}

.project-media:has(video)::before {
  content: "★";
  position: absolute;
  top: 0;
  right: 0;
  font-size: 2rem;
  color: #fbbf24;
  z-index: 10;
}

/* ===== Button with Arrow ===== */
.submit-btn::after {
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

/* ========================================
   CSS⑪で追加（新規実装）
   ======================================== */

/* ===== Card Styling ===== */
.skill-card {
  background: var(--card-bg);
  border-radius: 12px;
  overflow: hidden;
  box-shadow: var(--shadow-light);
  transition: var(--transition);
}

.skill-card:hover {
  transform: translateY(-5px);
  box-shadow: var(--shadow-medium);
}

.project-card {
  background-color: var(--card-bg);
  border-radius: 12px;
  overflow: hidden;
  box-shadow: var(--shadow-medium);
  transition: var(--transition);
}

.project-card:hover {
  transform: translateY(-3px);
  box-shadow: var(--shadow-medium);
}

/* ===== Image & Video Optimization ===== */
.skill-card img {
  width: 100%;
  height: 250px;
  object-fit: cover;
  min-width: 0;
}

.project-card video,
.project-card img {
  width: 100%;
  height: 250px;
  object-fit: cover;
  min-width: 0;
}

.project-info {
  padding: var(--spacing-sm);
}

/* ===== Tech Tags ===== */
.tech-tag {
  background-color: var(--accent-color);
  color: white;
  padding: 0.2rem 0.8rem;
  border-radius: 20px;
  font-size: 0.85rem;
  font-weight: 500;
}

/* ===== Form Elements ===== */
.form-group input,
.form-group select,
.form-group textarea {
  padding: var(--spacing-sm);
  border: 2px solid var(--border-color);
  border-radius: 6px;
  font-size: var(--font-size-base);
  background-color: var(--bg-color);
  color: var(--text-color);
  transition: var(--transition);
}

.form-group input:focus,
.form-group select:focus,
.form-group textarea:focus {
  outline: none;
  border-color: var(--accent-color);
}

.form-group textarea {
  resize: vertical;
  min-height: 120px;
}

/* ===== Submit Button ===== */
.submit-btn {
  position: relative;
  padding: var(--spacing-sm) var(--spacing-md);
  font-size: var(--font-size-base);
  background: var(--accent-color);
  color: white;
  border: none;
  border-radius: 6px;
  font-weight: 600;
  cursor: pointer;
  transition: var(--transition);
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.submit-btn:hover {
  background: #0e7490;
  transform: translateY(-2px);
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.15);
}

.submit-btn:disabled {
  opacity: 0.6;
  cursor: not-allowed;
  transform: none;
}

/* ===== Table Styling ===== */
.learning-history-title {
  margin-top: var(--spacing-md);
}

.learning-history {
  width: 100%;
  border-collapse: collapse;
  margin-top: var(--spacing-sm);
}

.learning-history th,
.learning-history td {
  border: 1px solid var(--border-color);
  padding: var(--spacing-xs);
  text-align: left;
}

.learning-history th {
  background: var(--accent-color);
  color: white;
  font-weight: 500;
}

.learning-history tr:nth-child(even) {
  background: #f0f2f5;
}

/* ===== Site Footer ===== */
.site-footer {
  background: var(--primary-color);
  color: white;
  padding: var(--spacing-sm) 0;
}

/* ===== Footer Links ===== */
.footer-links a {
  color: white;
  transition: var(--transition);
}

.footer-links a:hover {
  opacity: 0.8;
}

/* ========================================
   モバイルファースト対応
   ======================================== */

/* ===== Mobile First: 481px以上（タブレット） ===== */
@media (min-width: 481px) {
  .learning-history {
    font-size: 0.9rem;
  }

  .learning-history th,
  .learning-history td {
    padding: 0.75rem;
  }

  .site-footer {
    padding: var(--spacing-md) 0;
  }
}

/* ===== Mobile First: 769px以上（デスクトップ） ===== */
@media (min-width: 769px) {
  .learning-history {
    font-size: 1rem;
  }

  .site-footer {
    padding: var(--spacing-md) 0;
  }

  .project-info {
    padding: var(--spacing-md);
  }
}
```

---

## 成功指標

### 理解度チェックポイント

- [ ] カード装飾の基本（background, border-radius, box-shadow）を理解
- [ ] :hover 疑似クラスでインタラクティブな効果を実装できる
- [ ] object-fit で画像・動画を最適化できる
- [ ] フォーム要素を統一的にスタイリングできる
- [ ] :focus 疑似クラスでユーザビリティを向上できる
- [ ] テーブルを読みやすくスタイリングできる
- [ ] モバイルファーストの原則を理解し、min-width で実装できる
- [ ] ファイルの役割（レイアウト vs 装飾）を理解
- [ ] CSS 変数の拡張と活用ができる

### 次回(CSS⑫)への準備完了度

- [ ] カード装飾の基礎を習得
- [ ] フォーム要素のスタイリングを習得
- [ ] モバイルファーストの実践を理解
- [ ] アニメーション（CSS⑫）への期待

---

## 注意事項

### やらないこと（CSS⑫ 以降へ）

- `@keyframes`によるアニメーション（CSS⑫ へ）
- スクロールアニメーション（JavaScript 講座へ）
- 複雑なホバーアニメーション（CSS⑫ へ）

### 強調すること

- **ファイルの役割分担**: レイアウト（flexbox.css）vs 装飾（components.css）
- **モバイルファーストの実践**: 新しいコードは min-width
- **移行期の状態**: 既存コードと新コードの共存
- **CSS 変数の活用**: 統一性と保守性
- **ユーザビリティ**: フォーカス、ホバー、無効化の配慮
- **実用性**: すぐ使えるパターン

---

## 重要な学び

### 1. リンク色の継承問題

```
.site-footer { color: white; }
→ フッター全体は白文字

しかし、<a>タグは color を継承しない
→ ブラウザのデフォルト色（青）になる
→ 暗い背景に青は見えにくい
→ 明示的に color: white が必要
```

### 2. ファイル配置の原則

- **grid.css**: レイアウト構造（grid-area, grid-template-rows）
- **components.css**: 装飾（background, color, padding）
- **混在させない**: 保守性と明確さ

### 3. モバイルファーストの段階的移行

```
新しいコード（CSS⑪）:
→ モバイルファースト（min-width）

既存コード（CSS⑦-⑨）:
→ デスクトップファースト（max-width）のまま

これは実務でもよくある状態。
完璧なコードベースは存在しない。
```

---

## 次回(CSS⑫)への接続

CSS⑪ でカード装飾・フォーム・テーブル・フッターを完成させました。CSS⑫ では、以下を学習します:

- `@keyframes`によるアニメーション
- トランジションとアニメーションの違い
- スクロールに応じた効果（JavaScript 連携の準備）
- より高度なホバーアニメーション

---

_作成日: 2024 年 12 月 21 日_
_対象: 高校生・プログラミング初学者_
_前提: CSS⑩ 装飾テクニック基礎 修了レベル_

Part 1 ～ 5 の基本方針からの変更点まとめ

全体構成の変更
基本方針：

Part 1: カード装飾の基本
Part 2: 画像・動画の最適化
Part 3: フォーム要素のスタイリング

実際：

Part 1: ファイルの役割とコードの整理（新設）
Part 2: カード装飾の基本
Part 3: 共通部分の変数化（新設）
Part 4: フォーム要素のスタイリング
Part 5: ボタンの装飾

Part 1：ファイルの役割とコードの整理（完全新設）
基本方針にはなかった内容：

リファクタリングの概念導入

コードの混在問題の提起
保守性の重要性
ファイルの役割の明確化

安全な移植手順の教育

① コピー&ペースト
② コメントアウトして確認
③ 削除
（カット&ペーストは危険）

実際の移植作業

.skill-info { padding }
.project-card video/img, .skill-card img { width, height, object-fit, min-width }
メディアクエリ内の padding

基本方針の「Part 2: 画像・動画の最適化」を統合

Part 2：カード装飾の基本
基本方針との違い：ほぼ同じ、わずかな変更のみ
変更点：

変数定義のタイミング

基本方針: 最初に variables.css で変数定義
実際: lightblue で試してから#f8f9fa に変更（段階的）

説明の詳細化

#f8f9fa を選んだ理由（サイトのカラーパレットとの統一性、彩度の低さ、控えめさ）
影の濃さの使い分け（0.1 / 0.15 / 0.2-0.3）
Project Card と Skill Card の違いの深い説明

教育的アプローチ

DevTools で値を変更させる実験
Material Design の複数影の例を追加

Part 3：共通部分の変数化（完全新設）
基本方針にはなかった内容：

変数化の教育的説明

CSS③ の復習
「繰り返しの排除」と「関連する値の体系的管理」の 2 つの側面

段階的なアプローチ

① 繰り返しを見つける
②variables.css に変数を定義
③components.css で変数に置き換え

命名規則の説明

sm, md, lg, xl の業界標準

実際の置き換え作業

具体的なコード変更手順
ブラウザでの確認

Part 4：フォーム要素のスタイリング
基本方針からの追加・変更：

font-family の変数化（新規追加）

css --font-family-base: "Noto Sans JP", sans-serif;

```
   - CSS継承の詳細説明
   - selectとtextarea placeholderの問題発見
   - Noto Sans JPの説明
   - sans-serifの説明
   - フォールバックの復習

2. **デザイン意図の詳細化**
```

border: 2px solid #e1e5e9;

太さと色の選定理由
「線」vs「面」の UI/UX 概念
Tailwind の標準（1px #d1d5db）との比較

border-radius の変数化

css --border-radius-sm: 6px;

```
   - カードの12pxとの使い分け

4. **padding vs heightの教育的説明**
   - なぜheightを使わないか
   - フォントサイズ変更時の柔軟性

---

## Part 5：ボタンの装飾

**基本方針から大幅に拡充：**

### 新規追加された内容

1. **ボタンの役割理解（セクション1）**
```

基本方針: なし
実際:

- フォーム要素とボタンの違い
- Primary/Secondary Button の説明
- 配置の慣習（右側が重要）
- CTA（Call To Action）の概念
- 画像 3 枚で視覚的説明

```

2. **Primary Buttonの標準デザイン（セクション2）**
```

基本方針: なし
実際:

- ① 視覚的な重み（塗りつぶし）
- ② ゆとりのある余白
- ③ インタラクション
- ④ 適切なカドの丸み

Bootstrap/Material Design/Tailwind の標準を参照

```

3. **段階的な実装（セクション3）**
```

基本方針: 一括追加
実際: 6 ステップに分割

① 背景色と文字色、枠線の削除 + padding 確認（CSS⑩ で設定済み）
② 角丸と文字のスタイル + font-family 追加
③ カーソルを手のマークに
④ 影をつける
⑤ ホバー効果
⑥ ボタン押下時の効果（:active）← 新規
具体的な変更点

コード変更

css 基本方針:
border-radius: 6px;
box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);

実際:
border-radius: var(--border-radius-sm);
font-family: var(--font-family-base); ← 追加
box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);

ホバー時の影

css 基本方針: rgba(0, 0, 0, 0.15)
実際: rgba(0, 0, 0, 0.2)

:active 疑似クラスの追加

css .submit-btn:active {
transform: translateY(0);
}

理由: モバイルファーストの観点
:hover = PC 専用
:active = PC/スマホ両対応

```

4. **教育的説明の追加**
   - transitionの位置の重要性
   - VSCodeカラーパレットの使い方
   - 色の選び方（10-20%暗く）
   - 影の数値に絶対的正解はない
   - 変数化しない理由

5. **豆知識の追加**
```

「ボタンの文字について」

- 短く、具体的に
- スマホで 2 行にならないように

:disabled は削除

基本方針にはあったが、実際の執筆では扱わず

variables.css への追加
基本方針との違い：
css 基本方針:
--card-bg: #f8f9fa;
--shadow-light: 0 2px 10px rgba(0, 0, 0, 0.1);
--shadow-medium: 0 4px 20px rgba(0, 0, 0, 0.15);
--transition: all 0.3s ease;
--border-color: #e1e5e9;

実際:
/_ Card & Form Components _/
--card-bg: #f8f9fa;
--border-radius: 12px;
--border-radius-sm: 6px; ← 追加
--transition: all 0.3s ease;
--border-color: #e1e5e9;

/_ Shadow _/
--shadow-sm: 0 2px 10px rgba(0, 0, 0, 0.1);
--shadow-md: 0 4px 20px rgba(0, 0, 0, 0.15);
--shadow-lg: 0 4px 20px rgba(0, 0, 0, 0.2);
--shadow-xl: 0 6px 25px rgba(0, 0, 0, 0.2);

/_ Typography _/
--font-family-base: "Noto Sans JP", sans-serif; ← 追加

総括
最大の変更点：

Part 1（リファクタリング）の新設

実践的なコード整理の教育
保守性の概念導入

Part 3（変数化）の新設

リファクタリングの実践
変数化の 2 つの側面（繰り返し排除/体系的管理）

Part 5（ボタン）の大幅拡充

デザインシステムの標準
ボタンの役割とヒエラルキー
モバイルファースト（:active）

教育的アプローチの強化

段階的な実装
デザイン意図の明示
業界標準の参照

Part 6 の基本方針からの変更点をまとめます。

Part 6：仕上げの装飾とモバイルファースト実践（基本方針からの変更点）
タイトル変更

基本方針：Part 5 = テーブル、Part 6 = フッター
実際：Part 6 = 仕上げの装飾とモバイルファースト実践（テーブル、フッター、モバイル対応をすべて含む）

１．テーブルのスタイリング
構成の大幅変更：
基本方針では一括でコード追加でしたが、実際は 8 ステップに分解しました。
実際の構成：
① タイトルが上とくっつきすぎている
② 表に罫線をつける
③ 罫線が二重に見える
④ 表の中が窮屈だ
⑤ 表とタイトルを少し離そう
⑥ 表の幅を調整しよう
⑦ 見出し行の強調
⑧ 縞模様（:nth-child）
追加された教育内容：

HTML 講座 ⑨ の復習（② で追加）

テーブル構造の図解（画像 2 枚使用）
th, td, tr, thead, tbody の復習

border-collapse の詳細説明（③ で追加）

なぜ二重に見えるか（ボックスモデルの復習）
collapse と separate の違い
テーブル専用プロパティであることの明示
テーブルの使い方（動的データに適している）
「特定の要素専用のプロパティ」という概念

margin-top と margin-bottom の使い分け（⑤ で追加）

余白の責任という概念
Self-contained vs Contextual spacing
コンポーネント志向の説明
再利用性の重要性
モダンな手法への言及

:nth-child()の詳細説明（⑧ で追加）

親要素内での順番を数える仕組み
thead 内と tbody 内で別々に数える
even と odd の違いを実験させる
DevTools で切り替えて確認
even を選んだ理由（見出しとの対比）

レスポンシブ・テーブルの予告（⑥ の最後に追加）

今回は 3 列なので width: 100% で綺麗に収まりますが、もっと列が増えた場合は、スマホで横にスクロールさせる「レスポンシブ・テーブル」という技も必要になります。それは今後学んでいきましょう。
コード順序の変更：
基本方針：
css.learning-history-title {
margin-top: var(--spacing-md);
}

.learning-history {
width: 100%;
border-collapse: collapse;
margin-top: var(--spacing-sm);
}

.learning-history th,
.learning-history td {
border: 1px solid var(--border-color);
padding: var(--spacing-xs);
text-align: left;
}

.learning-history th {
background: var(--accent-color);
color: white;
font-weight: 500;
}

.learning-history tr:nth-child(even) {
background: #f0f2f5;
}
実際：
css.learning-history-title {
margin-top: var(--spacing-md);
margin-bottom: var(--spacing-sm); ← 追加（margin-top ではなく bottom）
}

.learning-history {
width: 100%;
border-collapse: collapse;
/_ margin-top は削除 _/
}

.learning-history th,
.learning-history td {
border: 1px solid var(--border-color);
padding: var(--spacing-xs);
/_ text-align: left は削除（th は中央揃えのまま、td は既に左揃え） _/
}

.learning-history th {
background: var(--accent-color);
color: white;
font-weight: 500;
}

.learning-history tr:nth-child(even) {
background: #f0f2f5;
}
主な変更理由：

margin-top ではなく margin-bottom でタイトルと表の距離を調整（コンポーネント志向）
text-align: left は不要（th は中央揃えが適切、td は既に左揃え）

画像追加：
表の構成要素の図解（HTML 講座 ⑨ の復習用）
table タグの例（HTML 構造の確認用）
完成したテーブル（縞模様の確認用）

## ２．フッターの装飾

### 基本方針からの追加内容：

#### ① --primary-color の初使用と配色理論の説明（新規追加）

**基本方針:**

- シンプルに背景色と文字色を設定

**実際:**

- **配色理論の混乱の明示**

```
  実は、現在の使い方を見ると、--accent-colorの方が広く使われています
  （ヘッダー、ボタン、見出し）。

  一般的な配色理論では、より広く使う色を「プライマリー」、
  強調部分を「アクセント」と呼びます。
  そのため、今の命名には少し混乱があります。
```

- **将来の整理計画の提示**

```
  JavaScript講座で背景画像の実装やテーマ切り替え機能を追加する際に、
  この2つの色の使い方を整理する予定です。
```

- **教育的意義の強調**

```
  重要なのは、「2つの青を使い分けてサイト全体に統一感を出す」という考え方
```

**理由:**

- 完璧でないコードベースの現実を見せる
- 将来の改善可能性を示す
- 本質（統一感）と細部（命名）の優先順位を学ぶ

---

## ３．モバイルファースト実践

### 基本方針からの大幅な変更：

#### 問題発見と解決のアプローチの変更

**基本方針:**

```
481pxで確認 → 問題発見 → 修正 → 完了
```

**実際:**

```
481pxで確認 → 問題①②③を順次発見 →
各問題ごとに原因特定・範囲確認・修正 →
複数サイズで最終確認
```

---

### 問題 ①：footer 内テキストの高さが揃っていない

#### 新規追加された教育内容：

1. **「意図しない余白の累積」という概念**

```
   このように、複数の要素のmarginやpaddingが重なって
   予想外の余白が生まれることを「意図しない余白の累積」といいます。
```

2. **構造的問題の判断プロセス**

```
   481pxで問題発見
   ↓
   346pxでも確認（2行になる極小画面）
   ↓
   判断：すべての画面サイズで共通の構造的な問題
   ↓
   メディアクエリではなくベースで修正
```

3. **判断基準の明示**

```
   判断の基準
   - 特定の画面サイズだけの問題 → メディアクエリで解決
   - すべての画面サイズで共通の問題 → ベースで解決
```

4. **レスポンシブ開発の現実**

```
   今回のように、レスポンシブ対応を行っていて
   ベースのモバイル画面に問題があることに気づくケースはよくあります。
```

**教育的価値:**

- 問題の範囲を確認する重要性
- 構造的問題と画面サイズ依存問題の区別
- 実務的な開発フロー

---

### 問題 ②：Skill カードの余白がない

#### 新規追加された内容：

1. **420px での確認プロセス**

```
   481pxで問題発見
   ↓
   「これはタブレットだけの問題でしょうか?」
   ↓
   420pxで確認
   ↓
   モバイルでも同じ問題
```

2. **max-width: 768px メディアクエリの修正**

```css
   .skill-info {
     padding: var(--spacing-sm) 0;  ← 修正前
     padding: var(--spacing-sm);     ← 修正後
   }
```

**基本方針との違い:**

- 基本方針：この問題自体が想定されていない
- 実際：CSS⑩ で作成したメディアクエリに不具合があることを発見・修正

---

### 問題 ③：全体的に余白が狭い

#### 新規追加された詳細説明：

1. **padding: var(--spacing-md) 0; の役割分担**

```
   .site-footerだけは少し違うので注意して下さい。

   これは上下に24px、左右は0pxの指定です。

   フッターの左右の余白は、.footer-contentで既に管理されています
   （padding: 0 var(--spacing-md);）。

   そのため、.site-footerでは上下の余白だけを調整すれば良いのです。

   このように、役割分担を明確にすることで、
   スタイルの管理がシンプルになります。
```

2. **複数サイズでの確認プロセス**

```
   625px（タブレット範囲の中央値）
   768px（タブレット範囲の上限）
```

3. **複数サイズで確認する理由の詳細**

```
   ブレークポイント（481px）では問題なくても、
   少し大きいサイズ（例：600px）で別の問題が起きることがあります。

   例えば：
   - テキストが長くなって折り返す
   - 画像のアスペクト比が崩れる
   - 余白が不自然になる

   複数のサイズで確認することで、範囲全体で問題がないことを保証できます。
```

---

### ② デスクトップ対応（769px 以上）

#### 基本方針からの大幅変更：

**基本方針:**

```
デスクトップでも同様に調整
```

**実際:**

```
追加調整は不要
理由：タブレットで24pxに増やした余白で十分
```

#### 新規追加された教育内容：

1. **フォントサイズ設計の一般的な考え方**

```
   一般的に、画面サイズに応じたフォントサイズの調整には、
   次のような考え方があります：

   本文は控えめに増やす（10-20%程度）
   - モバイル：16px → タブレット：17px（+6%） → デスクトップ：18px（+12%）
   - 読みやすさ重視
   - 大きくしすぎると逆に読みにくい

   見出しは大きく増やす（30-50%以上）
   - h1: 24px → 32px（+33%） → 40px（+67%）
   - h2: 24px → 28px（+17%） → 32px（+33%）
   - インパクト重視
   - 階層の明確化
```

2. **追加調整が不要な理由**

```
   余白は適切でしょうか？

   タブレットで24pxに増やした余白が、デスクトップでも十分に見えますね。

   今回は、追加の調整は行いません。

   もちろん、必要であればvar(--spacing-lg) (32px)に増やすこともできます。
   しかし、現在の24pxでバランスが取れているので、このまま進めます。
```

3. **複数サイズでの確認**

```
   1024px（一般的なノートPC）
   1360px（Chromebook）
```

**教育的意義:**

- 「調整しない」という選択肢も学習
- 設計判断の透明性
- バランスの判断基準

---

### ③ レスポンシブデザインのチェック方法まとめ（新規追加）

**基本方針:**

- まとめセクションなし

**実際:**

- 体系的なまとめを追加

#### 内容：

**1. ブレークポイントで確認・修正**

```
- まず切り替わりの瞬間（481px、769px）で確認
- 問題を発見したらその場で修正
- 同じサイズで修正結果を確認
```

**2. 複数サイズで最終確認**

```
- ブレークポイント周辺のサイズで確認
- タブレット範囲：625px、768px
- デスクトップ範囲：1024px、1360px
```

**3. 構造的な問題を見極める**

```
- 特定の画面サイズだけの問題か？
- すべての画面サイズで共通の構造的な問題か？

判断基準：
- 特定の画面サイズだけの問題 → メディアクエリで解決
- すべての画面サイズで共通の問題 → ベースで解決
```

**4. max-width vs min-width**

```
- max-width: 「この幅以下のとき」→ 特定サイズのみ適用
- min-width: 「この幅以上のとき」→ モバイルファースト

基本は min-width（モバイルファースト） を使い、
特定の画面サイズでのみ必要なスタイルは max-width を使います。
```

**教育的意義:**

- 実務的なワークフローの体系化
- 判断基準の明確化
- 再現可能なプロセスの提示

---

## Part 6 全体の総括

### 最大の変更点：

1. **問題発見と解決のプロセスの詳細化**

   - 基本方針：シンプルな手順
   - 実際：実務的なデバッグプロセス

2. **教育的概念の追加**

   - 「意図しない余白の累積」
   - 「構造的問題」vs「画面サイズ依存問題」
   - 「役割分担」の設計思想

3. **判断基準の明示化**

   - メディアクエリ vs ベース修正
   - 調整する vs 調整しない
   - max-width vs min-width

4. **実務的ワークフローの提示**

   - 複数サイズでの確認プロセス
   - 問題範囲の確認方法
   - デバッグの思考プロセス

5. **配色理論の現実**
   - 完璧でないコードベースの存在
   - 将来の改善可能性
   - 本質と細部の優先順位

---

_追記日: 2025 年 1 月 2 日_
_Part 6 完成版との差分まとめ_
