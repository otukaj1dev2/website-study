**noteの記事ネタ: CSS中央配置の試行錯誤記録**

---

# CSSで「テキスト幅に合わせた下線を中央配置」する方法を模索した話

## はじめに

ポートフォリオサイトのセクションタイトルに下線を付けようとしたところ、思わぬ落とし穴にハマりました。要件は以下の通り:

- セクションタイトル(h2)にCSS疑似要素で下線を追加
- 下線の幅はテキスト幅と同じ(100%)
- タイトルは中央揃え
- `transform: translateX(-50%)` を使う(学習目的)

簡単そうに見えて、実は深い...そんな試行錯誤の記録です。

---

## 第1の試み: 固定幅で妥協

### コード
```css
.section-title::after {
  content: '';
  position: absolute;
  bottom: 0;
  left: 50%;
  transform: translateX(-50%);
  width: 80px;  /* 固定幅 */
  height: 4px;
  background: #0891b2;
}
```

### 結果
```
About Me
  ──  ← 短すぎる!
```

### 問題点
- タイトルの長さに関わらず80px固定
- "About Me" (長い) でも "Skills" (短い) でも同じ長さ
- **テキスト幅に合わない**

---

## 第2の試み: 80%指定

「親要素の80%にすれば、テキストに合わせて伸縮するのでは?」

### コード
```css
.section-title::after {
  width: 80%;  /* 親要素の80% */
}
```

### 結果
```
About Me
─────────────────────────  ← 画面幅の80%!
```

### 問題点
- h2はブロック要素 → 親要素の幅いっぱいに広がる
- `width: 80%` = 画面幅の80%
- **テキスト幅とは無関係**

これは衝撃的でした。「親要素の幅 = テキスト幅」という思い込みが崩れた瞬間です。

---

## 第3の試み: max-content

「max-contentでテキスト幅に縮めればいいのでは?」

### コード
```css
.section-title {
  width: max-content;
  margin: 0 auto;
}

.section-title::after {
  width: 100%;  /* テキスト幅100% */
}
```

### 結果
```
About Me (DevToolsで確認)
├─ margin: 0 (上下の余白が消えた!)
```

### 問題点
- `margin: 0 auto` が**上下のmarginも0に**
- `.section-container` の padding が視覚的に消える
- 下に余白がない

**重要な気づき:**
`margin: 0 auto` は `margin: 0(上) auto(右) 0(下) auto(左)` の略記。上下のmarginまで0になってしまう!

---

## 第4の試み: display: table

「tableなら幅が内容に合うはず!」

### コード
```css
.section-title {
  display: table;
  margin: 0 auto;
}
```

### 結果
- テキスト幅に縮む ✓
- 中央揃え ✓
- でも**やっぱり padding が消える**

### 問題点
`display: table` でも `margin: 0 auto` の問題は解決せず。

---

## 第5の試み: display: inline-block

「inline-blockなら...?」

### コード
```css
.section-title {
  display: inline-block;
}

.section-container {
  text-align: center;  /* 親で中央揃え */
}
```

### 結果
- 動作する ✓
- でも**親要素の変更が必要**

### 問題点
- `.section-container` に `text-align: center` を追加
- レスポンシブ対応が複雑になる可能性
- 却下

---

## 正解: width: fit-content + margin個別指定

### 最終コード
```css
.section-title {
  position: relative;
  padding-bottom: 1rem;
  width: fit-content;      /* テキスト幅に縮む */
  margin-left: auto;       /* 左右だけauto */
  margin-right: auto;      /* 上下は触らない */
}

.section-title::after {
  content: '';
  position: absolute;
  bottom: 0;
  left: 50%;
  transform: translateX(-50%);
  width: 100%;             /* テキスト幅100% */
  height: 4px;
  background: #0891b2;
}
```

### なぜこれが正解?

**1. width: fit-content**
- h2要素がテキスト幅に縮む
- モダンブラウザで広くサポート(Chrome 46+, Firefox 94+, Safari 11+)

**2. margin-left/right: auto**
- `margin: 0 auto` ではなく個別指定
- 上下のmarginを上書きしない
- variables.cssの `margin-bottom` が生きる

**3. ::after の width: 100%**
- 親(h2)がテキスト幅に縮んでいる
- その100% = テキスト幅100%

---

## 学んだこと

### 1. ブロック要素の幅は「親要素いっぱい」

```css
h2 {
  /* 何も指定しないと */
  width: 100%;  /* 親要素の幅いっぱい */
}
```

テキスト量とは無関係。これを忘れてハマった。

### 2. margin: 0 auto の罠

```css
margin: 0 auto;
/* ↓ 展開すると */
margin-top: 0;
margin-right: auto;
margin-bottom: 0;  /* これが問題! */
margin-left: auto;
```

中央揃えのつもりが、上下の余白まで消してしまう。

### 3. fit-content の有用性

```css
width: fit-content;  /* コンテンツ幅に縮む */
width: max-content;  /* 改行なしの最大幅 */
width: min-content;  /* 改行ありの最小幅 */
```

レスポンシブ対応で必須のテクニック。

### 4. margin個別指定の重要性

```css
/* NG: 上下も0になる */
margin: 0 auto;

/* OK: 左右だけauto */
margin-left: auto;
margin-right: auto;
```

他のスタイルを上書きしないために、必要最小限のプロパティだけ指定する。

---

## まとめ

**要件:**
- ✓ テキスト幅100%の下線
- ✓ 中央揃え
- ✓ transform使用
- ✓ 既存のmargin維持

**解決策:**
```css
width: fit-content;
margin-left: auto;
margin-right: auto;
```

シンプルだけど、ここに至るまでに5回の試行錯誤がありました。

CSSは奥が深い...!

---

## おまけ: Web標準について

当初、下線をテキスト幅の80%にしようとしていました。しかし主要サイト(Medium, note, GitHub等)を確認したところ、**テキスト幅100%が標準**であることが判明。

思い込みではなく、実際のサイトを観察することの重要性を学びました。

---

**この記事が誰かの試行錯誤の時間短縮になれば幸いです!**

---

## 記事の構成メモ

### タイトル案
1. 「CSSで中央揃えの下線、width: fit-contentに辿り着くまでの5つの失敗」
2. 「margin: 0 autoの罠にハマった話 - テキスト幅に合わせた下線実装」
3. 「CSS試行錯誤記録: ブロック要素の幅とテキスト幅は違うという当たり前のこと」

### 想定読者
- CSSで装飾を実装しようとしている初学者〜中級者
- 「なんか上手くいかない...」と悩んでいる人
- Web標準を意識したコーディングを目指す人

### ポイント
- 失敗の過程を隠さず、ありのままに書く
- なぜ失敗したのか、何を学んだのかを明確に
- 最終的な解決策だけでなく、思考プロセスを共有
- コードと実際の表示を対比させる

この記事、書きますか?