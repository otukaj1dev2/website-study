CSS⑥ 基本方針の修正版を提示します。

---

# CSS 講座 ⑥ Flexbox 基礎 基本方針（第 3 次改訂版）

## 講座概要

### 位置づけ

- **Stage 5**: Flexbox 基礎
- CSS 講座 ⑥ として実施
- ブロック/インライン/display（CSS⑤）の後、Flexbox 応用（CSS⑦）の前に学習

### 目的

1 次元レイアウトシステムである Flexbox の基礎を理解し、フッターとナビゲーションの実装を通じて、display: flex、gap、justify-content、align-items の使い方を習得する。

---

## 到達目標

### 必須習得項目

1. **Flexbox の基本概念**

   - 1 次元レイアウトシステムの理解
   - 親要素（Flex コンテナ）と子要素（Flex アイテム）の関係

2. **基本プロパティ**

   - display: flex（横並びの基本）
   - gap（要素間の間隔）
   - justify-content（横方向の配置）
   - align-items（縦方向の配置）

3. **入れ子（ネスト）構造**

   - display: flex の効果は直接の子要素にのみ適用
   - 孫要素を制御するには親要素にも display: flex

4. **2 つの実装アプローチ**
   - 内側 → 外側（footer）
   - 外側 → 内側（navigation）

---

## ファイル構成

```
css/
├── reset.css          # 既存ファイル（list-style追加）
├── variables.css      # 既存ファイル
├── flexbox.css        # 今回新規作成
└── (その他既存CSS)

index.html             # 既存ファイル（直接編集）
```

**方針：practice 用 HTML は作成しない**

- index.html で直接実践
- 実際のサイト構造で学習
- より実用的なアプローチ

---

## 講座構成

### 【準備】環境構築（5 分）

- flexbox.css 作成
- index.html の`<head>`に読み込み追加

---

### 【Part 1】Flexbox とは？（導入・10 分）

#### ① Flexbox の概要

- ブロック要素は縦に並ぶ（復習）
- 横に並べる仕組み：親要素を変形
- 親要素と子要素の概念

#### ② 視覚的説明

- 図を使った説明
- 「大きな箱」と「小さな箱」のイメージ
- 横に並べたい箱を、更に大きな箱に入れる

---

### 【Part 2】Flex の基本（footer 部分・15 分）

#### ③ .footer-links の実装（内側から）

**HTML:**

```html
<ul class="footer-links">
  <li><a href="#about">About</a></li>
  <li><a href="#projects">Projects</a></li>
  <li><a href="#contact">Contact</a></li>
</ul>
```

**CSS:**

```css
.footer-links {
  display: flex;
  gap: var(--spacing-md);
}
```

**学習内容：**

- display: flex で横並び
- gap で要素間の間隔
- gap と margin の違い（実用面のみ）
- Flex コンテナ、Flex アイテムの用語

#### ④ list-style の削除（reset.css）

```css
ul {
  list-style: none;
}
```

**学習内容：**

- リストマーカーの削除
- list-style の値（disc, circle, square, none）
- reset.css の役割の再確認

#### ⑤ .footer-content の実装（外側へ）

**HTML:**

```html
<footer>
  <div class="footer-content">
    <p>&copy; 2025 Portfolio. All rights reserved.</p>
    <ul class="footer-links">
      ...
    </ul>
  </div>
</footer>
```

**CSS:**

```css
.footer-content {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0 var(--spacing-md);
}
```

**学習内容：**

- justify-content: space-between（両端配置）
- align-items: center（縦方向中央揃え）
- padding（内側の余白）
- 「Part 3 で詳しく説明」と予告

---

### 【Part 3】Flexbox のネスト（navigation 部分・15 分）

#### ⑥ .main-navigation の実装（外側から）

**HTML:**

```html
<nav class="main-navigation">
  <h2>Portfolio</h2>
  <ul class="nav-menu">
    ...
  </ul>
</nav>
```

**CSS:**

```css
.main-navigation {
  display: flex;
}
```

**学習内容：**

- `<h2>`と`<ul>`が横並び
- 外側から実装する方法

#### ⑦ .nav-menu の実装（内側へ）

```css
.nav-menu {
  display: flex;
}
```

**学習内容：**

- `<li>`が横並び

#### ⑧ Flexbox の入れ子（ネスト）の詳細説明

**重要ルールの確認：**

display: flex の効果は、直接の子要素にしか効きません。孫要素には効果が及びません。

今回の例：

- HTML の構造：`<nav>`(親) → `<h2><ul>`(子) → `<li>`(孫)
- `<nav>`(親)に flex をかけても`<h2>`と`<ul>`(子)にしか効かない
- `<li>`(孫)は縦のまま
- `<ul>`(子)に flex をかけると、`<li>`(孫)に効く

このように、孫要素を整列させるには、その親要素にも display: flex を指定する必要があります。これを「Flexbox の入れ子(ネスト)」と呼びます。

**Part 2 との比較：**

- Part 2：内側 → 外側（`.footer-links` → `.footer-content`）
- Part 3：外側 → 内側（`.main-navigation` → `.nav-menu`）
- どちらの方法でも OK

この「直接の子にしか効かない」というルールは、複雑なレイアウトを組む上でとても重要です。

---

### 【Part 4】justify-content と align-items（navigation 完成・20 分）

#### ⑨ justify-content の追加と詳細説明

```css
.main-navigation {
  display: flex;
  justify-content: space-between;
}
```

**学習内容：**

- justify-content: space-between（両端配置）
- Portfolio が左端、メニューが右端に配置
- justify（揃える・整える）+ content（内容・要素）の意味
- 他の値の試行：
  - center（中央揃え）
  - flex-start（左揃え・デフォルト）
  - flex-end（右揃え）
  - space-around（周りに均等スペース）
- デフォルト値：flex-start（数学の ×1 と同じ）

#### ⑩ align-items の追加と詳細説明

```css
.main-navigation {
  display: flex;
  justify-content: space-between;
  align-items: center;
}
```

**学習内容：**

- align-items: center（縦方向中央揃え）
- align（揃える）+ items（項目・要素）の意味
- justify-content が横方向、align-items が縦方向
- 他の値の試行：
  - flex-start（上揃え）
  - flex-end（下揃え）
  - stretch（縦方向に伸ばす・デフォルト）
- stretch の効果が分かりにくい理由（要素に高さ指定なし）
- カードレイアウトなど高さが異なる要素を揃える時に便利

#### ⑪ .nav-menu に gap 追加

```css
.nav-menu {
  display: flex;
  gap: var(--spacing-md);
}
```

**学習内容：**

- gap の復習（Part 2 で学習済み）
- メニュー項目間の間隔調整

#### ⑫ .main-navigation に padding 追加

```css
.main-navigation {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: var(--spacing-sm) var(--spacing-md);
}
```

**学習内容：**

- padding（内側の余白）
- 上下・左右の指定方法
- var(--spacing-sm)は 1rem、var(--spacing-md)は 2rem

---

## 完成時の CSS

```css
/* flexbox.css */

.main-navigation {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: var(--spacing-sm) var(--spacing-md);
}

.nav-menu {
  display: flex;
  gap: var(--spacing-md);
}

.footer-content {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0 var(--spacing-md);
}

.footer-links {
  display: flex;
  gap: var(--spacing-md);
}
```

**reset.css への追加:**

```css
ul {
  list-style: none;
}
```

---

## 教え方のポイント

### 実践重視

- 設定を変更しながら試してもらう
- DevTools で値を変えて動作確認
- Before/After の比較

### 視覚的理解

- 図を使った説明（親要素・子要素）
- ブラウザ画面で実際の変化を確認
- DevTools の Flexbox ビューアー活用

### つまずきポイントの先回り

- **入れ子構造**：1 回目と 2 回目の flex の違いを明確に
- **justify-content の効果**：実際に値を変えて確認
- **align-items の stretch**：効果が分かりにくい理由を説明

### Part 2 と Part 3 の対比

- Part 2：内側 → 外側（`.footer-links` → `.footer-content`）
- Part 3：外側 → 内側（`.main-navigation` → `.nav-menu`）
- どちらのアプローチも理解できるように

---

## 練習問題

### 問題 1（基本）

.nav-menu の gap の値を変更して、間隔の変化を確認しよう

### 問題 2（応用）

.footer-content の justify-content を他の値（center、flex-start、flex-end）に変更して動作を確認しよう

### 問題 3（発展）

justify-content と align-items を組み合わせて、様々な配置パターンを試してみよう

---

## 成功指標

### 理解度チェックポイント

- [ ] display: flex で要素が横並びになることを理解
- [ ] gap で要素間の間隔を設定できる
- [ ] justify-content で横方向の配置ができる
- [ ] align-items で縦方向の配置ができる
- [ ] Flexbox の入れ子（ネスト）構造を理解
- [ ] 「直接の子にしか効かない」ルールを理解
- [ ] 内側 → 外側と外側 → 内側の両方のアプローチを理解

### 次回（CSS⑦ Flexbox 応用）への準備完了度

- [ ] Flexbox の基本を理解している
- [ ] 親要素と子要素の関係を理解している
- [ ] 実際のサイト構造で Flexbox を使える
- [ ] flex-wrap、flex-direction、flex: 1 への期待が持てる

---

## 時間配分（目安 60 分）

1. 準備: 5 分
2. Part 1（導入）: 10 分
3. Part 2（footer）: 15 分
4. Part 3（ネスト）: 15 分
5. Part 4（justify-content/align-items）: 20 分
6. 練習問題・まとめ: 5 分

**注意：各 Part 間で適宜休憩を挟む**

---

## 注意事項

### やらないこと（次回 CSS⑦ へ）

- flex-wrap（折り返し）
- flex-direction（方向制御）
- flex: 1（スペース配分）
- flex-grow / flex-shrink / flex-basis の詳細
- 主軸と交差軸の概念
- order プロパティ
- align-self
- position との組み合わせ
- メディアクエリの詳細（CSS⑨ へ）
- max-width、margin: 0 auto（CSS⑨ で--container-width 定義後に追加）

### 強調すること

- **gap の便利さ**：margin より簡単
- **入れ子の理解**：直接の子要素にのみ効果
- **2 つのアプローチ**：内側 → 外側と外側 → 内側
- **実際のサイトでの活用**：すぐ使える知識
- **次回への期待**：flex-wrap、flex-direction、flex: 1 で更に強力に

---

## 次回（CSS⑦）への接続

CSS⑥ で学んだ Flexbox の基礎を踏まえ、CSS⑦ では以下を学習します：

- flex-wrap：画面幅に応じた折り返し
- flex-direction：縦並びと主軸・交差軸
- flex: 1：スペース配分とカードレイアウトの完成
- モバイル対応の基礎

---

## 主な変更点（第 3 次改訂）

1. **講座範囲の明確化**

   - Part 1〜4 のみ（基礎に特化）
   - Part 5〜7 は CSS⑦ へ移動

2. **完成時の CSS を明記**

   - 4 つのセレクタのみ
   - max-width と margin: 0 auto は含まない

3. **次回への接続を明示**
   - CSS⑦ で学ぶ内容を予告
   - 学習の連続性を確保

---

_第 3 次改訂日: 2025 年 10 月 28 日_
_対象: 高校生・CSS 初学者_
_前提: CSS 講座 ①②③④⑤ 修了_
