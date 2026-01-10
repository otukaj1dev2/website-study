# CSS 講座 ④ ボックスモデル 基本方針

## 講座概要

### 位置づけ

- **Stage 3**: ボックスモデル
- CSS 講座 ④ として実施
- CSS 変数の次、レイアウト（Flexbox/Grid）の前に学習

### 目的

CSS レイアウトの基礎となる「ボックスモデル」の概念を理解し、要素の大きさや余白の制御方法を習得する。

---

## 到達目標

### 必須習得項目

1. **ボックスモデルの 4 層構造**

   - content（内容）
   - padding（内側の余白）
   - border（枠線）
   - margin（外側の余白）

2. **サイズ制御**

   - width / height の使い方
   - box-sizing: border-box の理解と活用

3. **余白の理解**

   - padding と margin の違い
   - マージンの相殺（margin collapse）

4. **表示形式の理解**

   - ブロック要素の特徴
   - インライン要素の特徴
   - インライン要素で height が効かないこと
   - display プロパティ（block, inline, inline-block）

5. **HTML 要素の導入**
   - div 要素（ブロック要素の代表）
   - span 要素（インライン要素の代表）

### 見送り項目（中級講座へ）

- position プロパティ
- float
- z-index
- overflow の詳細

---

## ファイル構成

```
CSS講座④/
├── practice-box.html  # 実習用HTML（新規作成）
├── practice-box.css   # 実習用CSS（新規作成）
├── index.html         # 既存ファイル（参照のみ）
└── css/
    ├── reset.css      # 既存ファイル（box-sizing追加）
    └── variables.css  # 既存ファイル（参照のみ）
```

---

## 講座構成

### 【準備】環境セットアップ

- practice-box.html の作成
- practice-box.css の作成
- シンプルな構造で概念理解に集中

### 【Part 1】ボックスモデルとは

#### ① リセット CSS の確認

```css
* {
  margin: 0;
  padding: 0;
}
```

- なぜリセットするのか再確認

#### ② ボックスモデルの可視化

```html
<div class="box">Box 1</div>
<div class="box target">Box 2（ターゲット）</div>
<div class="box">Box 3</div>
```

- 真ん中のボックスで各プロパティを説明
- width, height, padding, border, margin を順番に適用
- DevTools でボックスモデルを視覚的に確認

#### ③box-sizing の理解

```css
* {
  box-sizing: border-box;
}
```

- content-box vs border-box の違い
- なぜ border-box が便利なのか
- reset.css に追加

#### ④ マージンの相殺

- 垂直マージンの相殺ルール
- なぜ相殺が起きるのか
- 相殺を避ける方法（padding 使用など）

### 【Part 2】ブロックとインライン（表示形式）

#### ⑤ 要素の並び方の違い

```html
<!-- ブロック要素 -->
<div>ブロック1</div>
<div>ブロック2</div>

<!-- インライン要素 -->
<span>インライン1</span>
<span>インライン2</span>
<span>インライン3</span>
```

- ブロック：縦に並ぶ、幅 100%
- インライン：横に並ぶ、内容分の幅

#### ⑥ インライン要素の制限

- height が効かない実演
- 垂直方向の margin が効かない
- 垂直方向の padding は見た目だけ

#### ⑦ インラインの padding 問題

```css
span {
  padding: 20px;
  background: yellow;
}
```

- 上下の padding が他の行に重なる問題
- 実際の高さに影響しない

#### ⑧display プロパティで解決

```css
.inline-block-box {
  display: inline-block;
}
```

- inline-block：横並び＋サイズ指定可能
- 使い分けの指針

### 【Part 3】実際のサイトでの活用（軽く触れる程度）

#### 既存コードとの関連

- reset.css の box-sizing
- variables.css のスペーシング変数
- 今後のレイアウト学習への布石

---

## 練習問題

### 問題 1（基本）

practice-box.html 内で、3 つの div を作り、それぞれ異なる padding 値を設定

### 問題 2（応用）

インライン要素を inline-block に変更し、サイズを指定してみる

### 問題 3（発展）

マージンの相殺を意図的に起こし、解決方法を 2 つ試す

---

## 教え方のポイント

### 視覚的理解を重視

- DevTools のボックスモデル表示を活用
- 背景色や border で領域を可視化
- 段階的に値を変更して違いを確認

### つまずきポイントの先回り

- **マージンの相殺**：「なぜ思った通りにならない？」を先に説明
- **インライン要素の制限**：「height が効かない」ことを実演
- **box-sizing**：実際にサイズ計算して違いを体感

### 実用性の強調

- 「この知識がないと Flexbox/Grid で詰まる」
- 「プロの現場でも基礎の基礎」
- 「デバッグ時に必ず使う知識」

---

## 成功指標

### 理解度チェックポイント

- [ ] padding と margin の違いを説明できる
- [ ] box-sizing: border-box の利点を理解している
- [ ] マージンの相殺を予測できる
- [ ] ブロック/インライン/inline-block を使い分けられる
- [ ] DevTools でボックスモデルを確認できる

### 次回への準備完了度

- [ ] 要素の大きさをコントロールできる
- [ ] 余白の調整ができる
- [ ] display プロパティの基本を理解
- [ ] div/span 要素に慣れている

---

## 時間配分（目安 60 分）

1. 導入・準備: 5 分
2. Part 1（ボックスモデル）: 25 分
3. Part 2（ブロック/インライン）: 20 分
4. Part 3（実サイトとの関連）: 5 分
5. 練習問題・まとめ: 5 分

---

## 注意事項

### やらないこと

- position によるレイアウト（中級へ）
- float の説明（現代では非推奨）
- 複雑なレイアウトパターン（Flexbox/Grid 講座へ）

### 強調すること

- **基礎の重要性**：すべてのレイアウトの土台
- **実践的な知識**：今すぐ使える内容
- **次回への期待**：「この知識で Flexbox がスムーズに学べる」

---

_作成日: 2025 年 10 月 17 日_
_対象: 高校生・CSS 初学者_
_前提: CSS 講座 ①②③ 修了_
