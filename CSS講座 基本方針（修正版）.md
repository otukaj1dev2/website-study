CSS 講座基本方針の修正案を提示します。

---

# CSS 講座 基本方針（第 4 次改定版）

## 全体構成

### 講座回数

- **全 13 回構成**（CSS①〜⑬）
- 各回の分量を適切に保ち、理解と実践の時間を確保
- 重要な概念は独立した回で丁寧に扱う
- **理解の定着を最優先**とし、詰め込みを避ける

### 学習段階（Stage）

- **Stage 1**: CSS リセットと基礎（講座 ②）
- **Stage 2**: CSS 変数（講座 ③）
- **Stage 3**: ボックスモデル基礎（講座 ④）
- **Stage 4**: ブロック/インライン/display（講座 ⑤）
- **Stage 5**: Flexbox 基礎（講座 ⑥）
- **Stage 6**: Flexbox 応用（講座 ⑦）
- **Stage 7**: CSS Grid 基礎（講座 ⑧）
- **Stage 8**: CSS Grid 応用（講座 ⑨）
- **Stage 9**: コンポーネント（講座 ⑩）
- **Stage 10**: アニメーション基礎（講座 ⑪）
- **Stage 11**: アニメーション応用（講座 ⑫）
- **統合**: ダークテーマと最終調整（講座 ⑬）

---

## 各講座の詳細構成

### CSS 講座 ① 環境確認と CSS フォルダ作成

**目標**: 開発環境を整え、CSS 導入の準備をする

**内容:**

1. 環境確認（HTML, images, video）
2. css フォルダ作成
3. 次回予告（reset.css 作成について）

---

### CSS 講座 ② CSS リセットと基礎（Stage 1）

**目標**: CSS 基本文法を理解し、最小限のリセットと基本スタイルを実装する

**内容:**

1. CSS とは何か・基本文法
2. CSS リセットの意味と必要性
3. reset.css 作成（最小限）
4. DevTools 紹介（CSS の確認方法として実際に使用）
5. 基本セレクタ（要素セレクタのみ）
6. 基本プロパティ実践

**【今回の学習】:**

- セレクタ（要素）
- CSS リセット
- background-color, color, font-size, padding
- DevTools

---

### CSS 講座 ③ CSS 変数とクラスセレクタ（Stage 2）

**目標**: CSS Custom Properties でデザインシステムを構築し、クラスセレクタを実践する

**内容:**

1. variables.css 作成
2. カラーパレット定義
3. スペーシング変数設定
4. 変数の使用方法（var()）
5. rem と px の使い分け説明
6. クラスセレクタの実践
7. ID セレクタの実践（必要に応じて）

**【今回の学習】:**

- CSS 変数（Custom Properties）
- :root
- var()関数
- クラスセレクタ・ID セレクタ
- rem と px の使い分け

---

### CSS 講座 ④ ボックスモデル基礎（Stage 3）

**目標**: ボックスモデルの 4 層構造を理解し、box-sizing の重要性を学ぶ

**内容:**

1. practice-box.html/css 作成
2. ボックスモデルの 4 層構造
3. content、padding、border、margin の理解
4. width/height の設定
5. ショートハンド記法
6. マージンの相殺
7. box-sizing: border-box
8. reset.css への追加

**【今回の学習】:**

- ボックスモデルの概念
- padding（内側の余白）
- margin（外側の余白）
- border（枠線）
- box-sizing: border-box
- マージン相殺

---

### CSS 講座 ⑤ ブロック/インライン/display（Stage 4）

**目標**: 要素の表示形式を理解し、display プロパティを使いこなす

**内容:**

1. div 要素と span 要素の導入
2. ブロック要素の特徴
3. インライン要素の特徴と制限
4. インライン要素で height が効かない理由
5. display プロパティ（block, inline, inline-block）
6. 実践：レイアウトへの応用

**【今回の学習】:**

- div/span 要素
- ブロック要素とインライン要素
- display: block/inline/inline-block
- 要素の並び方の制御

---

### CSS 講座 ⑥ Flexbox 基礎（Stage 5）

**目標**: 1 次元レイアウトシステムの基礎を理解し実装する

**内容:**

**【準備】環境構築**

- flexbox.css 作成
- index.html の`<head>`に読み込み追加

**【Part 1】Flexbox とは？（導入）**

1. Flexbox の概要（ブロック要素は縦に並ぶ・横に並べる仕組み）
2. 親要素と子要素の概念
3. 視覚的説明（図を使った説明）

**【Part 2】Flex の基本（footer 部分）** 4. .footer-links の実装（内側から）

- display: flex
- gap

5. list-style の削除（reset.css）
6. .footer-content の実装（外側へ）
   - justify-content: space-between
   - align-items: center
   - padding

**【Part 3】Flexbox のネスト（navigation 部分）** 7. .main-navigation の実装（外側から）

- display: flex

8. .nav-menu の実装（内側へ）
   - display: flex
9. Flexbox の入れ子（ネスト）の詳細説明
   - display: flex の効果は直接の子要素にのみ
   - Part 2 との比較（内側 → 外側 vs 外側 → 内側）

**【Part 4】justify-content と align-items（navigation 完成）** 10. justify-content の追加と詳細説明 - space-between、center、flex-start、flex-end、space-around - デフォルト値：flex-start 11. align-items の追加と詳細説明 - center、flex-start、flex-end、stretch - デフォルト値：stretch 12. .nav-menu に gap 追加 13. .main-navigation に padding 追加

**【今回の学習】:**

- display: flex
- gap
- justify-content
- align-items
- Flexbox の入れ子（ネスト）
- padding

**完成時の CSS:**

```css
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

---

### CSS 講座 ⑦ Flexbox 応用（Stage 6）

**目標**: flex-wrap、flex-direction、flex: 1 を理解し、実践的なレイアウトを実装する

**内容:**

**【Part 1】flex-wrap（折り返し）**

1. .project-tech の実装
   - flex-wrap: wrap
   - 画面幅に応じた自動折り返し

**【Part 2】flex-direction と主軸・交差軸** 2. 問題の提示（プロジェクトカードの高さ不揃い） 3. flex-direction: column の実装 4. 主軸と交差軸の概念説明

- row: 主軸=横、交差軸=縦
- column: 主軸=縦、交差軸=横

**【Part 3】flex: 1（スペース配分）** 5. flex: 1 で残りスペースを埋める 6. カードレイアウトの完成

**【Part 4】モバイル対応（軽く触れる）** 7. レスポンシブ調整（flex-direction の切り替え） 8. メディアクエリの紹介（詳細は CSS⑨ へ）

**【今回の学習】:**

- flex-wrap
- flex-direction
- 主軸と交差軸
- flex: 1
- レスポンシブの基礎

---

### CSS 講座 ⑧ CSS Grid 基礎（Stage 7）

**目標**: 2 次元レイアウトシステムの基礎を理解する

**内容:**

1. grid.css 作成
2. CSS Grid とは？（2 次元レイアウト）
3. Flexbox との使い分け
4. サイト全体 Grid 構造（grid-template-areas）
5. About セクションのグリッドレイアウト
6. 基本的な grid プロパティ
7. grid-template-columns/rows

**【今回の学習】:**

- display: grid
- grid-template-areas
- grid-template-columns
- grid-template-rows
- grid-area
- gap（Grid 版）

---

### CSS 講座 ⑨ CSS Grid 応用（Stage 8）

**目標**: レスポンシブグリッドを実装する

**内容:**

1. Skills セクションのカードグリッド
2. auto-fit, minmax の活用
3. Projects セクションのグリッド
4. メディアクエリ基礎
5. レスポンシブデザインの考え方
6. --container-width 定義
7. max-width と margin: 0 auto の追加

**【今回の学習】:**

- repeat()
- auto-fit / auto-fill
- minmax()
- メディアクエリ（@media）
- レスポンシブグリッド
- --container-width

---

### CSS 講座 ⑩ コンポーネントデザイン（Stage 9）

**目標**: 再利用可能なコンポーネントを作成する

**内容:**

1. components.css 作成
2. カードコンポーネント
3. ボタンコンポーネント
4. フォーム要素のスタイリング
5. テーブルのスタイリング（最小限）
6. 画像・動画の最適化

**【今回の学習】:**

- コンポーネント設計思想
- 再利用可能なスタイル
- フォームのスタイリング
- object-fit

---

### CSS 講座 ⑪ アニメーション基礎（Stage 10）

**目標**: CSS Transitions でホバーエフェクトを実装する

**内容:**

1. animations.css 作成
2. transition プロパティ
3. transform プロパティ（translateY, scale）
4. ホバーアニメーション
5. カードのホバーエフェクト

**【今回の学習】:**

- transition
- transform
- :hover 擬似クラス
- translateY(), scale()
- transition-timing-function

---

### CSS 講座 ⑫ アニメーション応用（Stage 11）

**目標**: CSS Keyframes でアニメーションを作成する

**内容:**

1. @keyframes アニメーション
2. fadeInUp, slideInLeft の実装
3. アニメーションクラスの準備（JavaScript 連携用）
4. アクセシビリティ対応（prefers-reduced-motion）

**【今回の学習】:**

- @keyframes
- animation プロパティ
- animation-delay
- animation-fill-mode
- prefers-reduced-motion

---

### CSS 講座 ⑬ ダークテーマと最終調整（統合）

**目標**: テーマ切り替え機能と CSS 全体を統合する

**内容:**

1. ダークテーマ実装（[data-theme="dark"]）
2. CSS 変数でのテーマ管理
3. レスポンシブデザイン最終確認
4. パフォーマンス最適化
5. デプロイ準備

**【今回の学習】:**

- 属性セレクタ
- テーマ設計
- CSS 変数の活用（応用）
- 最終チェックリスト

---

## 重点技術（優先順位順）

### 1. ボックスモデル（講座 ④⑤）

- CSS レイアウトの基礎概念
- padding、margin、border の理解
- display プロパティの理解
- すべてのレイアウト学習の前提知識

### 2. Flexbox（講座 ⑥⑦）

- 1 次元レイアウトの基本
- 最も使用頻度が高い
- 理解しやすく実用的

### 3. CSS Grid（講座 ⑧⑨）

- 現代 Web の 2 次元レイアウトの核
- 複雑なレイアウトを簡潔に実装
- レスポンシブデザインの要

### 4. CSS 変数（講座 ③）

- デザインシステムの基盤
- メンテナンス性の向上
- テーマ切り替えの準備

### 5. アニメーション（講座 ⑪⑫）

- ユーザー体験の向上
- 視覚的フィードバック
- JavaScript 連携の準備

---

## 成功指標

### 技術習得目標

- [ ] CSS リセットの理解と実装
- [ ] CSS 変数によるデザインシステム構築
- [ ] ボックスモデルの完全理解
- [ ] ブロック/インライン/display の理解
- [ ] Flexbox 完全理解
- [ ] CSS Grid 完全理解
- [ ] レスポンシブデザイン実装
- [ ] 基本的なアニメーション実装
- [ ] コンポーネント設計の理解

### 完成時の状態

- 全セクションに適切なスタイルが適用されている
- モバイル・デスクトップ両対応
- ホバーエフェクトなどのインタラクション実装
- ダークテーマ対応
- JavaScript 講座への準備完了

---

## 改定の主な変更点

### 2025 年 10 月 28 日 第 4 次改定

**1. Flexbox 講座の分割**

- CSS⑥: Flexbox 基礎（Part 1〜4）
- CSS⑦: Flexbox 応用（Part 5〜7 相当）
- 学習量を適切に調整

**2. 講座番号の調整**

- CSS⑦ 以降、すべての講座番号を 1 つずつ後ろにずらす
- 全 13 回構成に変更

**3. max-width と margin: 0 auto の扱い**

- CSS⑥ では使用しない
- CSS⑨ で--container-width 定義後に追加

**4. Stage 構成の再編**

- Stage 5: Flexbox 基礎（CSS⑥）
- Stage 6: Flexbox 応用（CSS⑦）
- Stage 7: CSS Grid 基礎（CSS⑧）
- Stage 8: CSS Grid 応用（CSS⑨）

---

_第 4 次改定日: 2025 年 10 月 28 日_
_対象: 高校生・プログラミング初学者_
_前提: HTML 講座修了レベル_
