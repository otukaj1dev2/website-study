# CSS 講座 ⑦ Flexbox 応用 基本方針（第 4 次改訂版）

## 講座概要

### 位置づけ

- **Stage 6**: Flexbox 応用
- CSS 講座 ⑦ として実施
- Flexbox 基礎（CSS⑥）の後、CSS Grid 基礎（CSS⑧）の前に学習

### 目的

span タグを導入し、flex-direction、align-items、flex-wrap、flex: 1 を習得する。フォームの縦並び、タグの折り返し、カードの高さ揃えを実装する。

---

## 到達目標

### 必須習得項目

1. **span タグの理解と使用**

   - span タグとは何か
   - div との違い
   - 実用的な使い方

2. **flex-direction（方向制御）**

   - row / column の理解
   - フォーム要素の縦並び実装

3. **align-items の詳細理解**

   - stretch の動作確認
   - center / flex-start / flex-end
   - flex-direction: column での使い方

4. **flex-wrap（折り返し）**

   - wrap / nowrap の理解
   - 画面幅に応じた自動折り返し
   - レスポンシブデザインの基礎

5. **flex: 1（スペース配分）**

   - 残りスペースの配分
   - カードの高さ揃え

6. **実践的なレイアウト**
   - フォームの整列
   - .project-tech の折り返し実装
   - .project-card の高さ揃え

---

## ファイル構成

```
css/
├── flexbox.css        # 既存ファイル（CSS⑥で作成）に追記
└── (その他既存CSS)

index.html             # 既存ファイル（ContactセクションとProjectsセクションを修正）
```

**方針：**

- flexbox.css に追記（components.css は作成しない）
- .tech-tag のスタイルは flexbox.css に記述
- CSS⑩ で components.css へ移動

---

## 講座構成

### 【Part 0】環境構築（span タグの追加）

#### ① tech-tag を追加したい理由

現在、Projects セクションはこのような構造になっています：

```html
<section id="projects">
  <h2>Projects</h2>
  <video>...</video>
  <h3>GASミニゲーム</h3>
  <p>説明文...</p>
  ...
</section>
```

このままでもシンプルな構造で問題ありませんが、せっかくなら使った技術をもっと格好良く、視覚的に分かりやすく表示したいと思いませんか？

例えば、説明文の下に小さなブロック（タグ）として技術名を並べる表現です。

```
GASミニゲーム
説明文...

[Gemini AI] [Google Apps Script] [JavaScript]
```

技術を「タグ」として表示すると、読む人がパッと見ただけで「このプロジェクトはどんな技術で作られたのか」を把握できます。

SNS でハッシュタグが使われているのと同じ原理です。タグを見るだけで投稿の内容が一発で分かりますよね？それと同じで、情報を素早く伝えたいポートフォリオサイトでは、このタグ形式がとても効果的なんです。

この「タグ」を実現するために、いよいよ`<span>`タグを使います。

#### ② span タグについて

`<span>`タグ自体は、CSS 講座の ⑤ でインライン要素として紹介しました。CSS で「ここだけ装飾したい！」という時に使うやつです。

実は、HTML 講座では`<div>`と`<span>`は意図的に使いませんでした。

あの時点ではまだボックスモデルも、ブロック要素とインライン要素の区別も知らない状態でした。そんな中で「特に意味のない要素」と言われる`<div>`や`<span>`を出しても、混乱させるだけだと思ったからです。

でも、いまなら大丈夫です。

CSS④ でボックスモデルを、CSS⑤ でブロックとインラインの違いを理解した。いまが`<span>`タグを使う最高のタイミングです。

それでは、実際に`<span>`タグを追加していきましょう。

#### ③ 画像の追加

よく見ると、**3D キーホルダーには画像がありません**。まずこれを追加しておきましょう。

自分で作ったキーホルダーの画像を用意してください。
images フォルダにファイル名を「project-3d-keychain.png」（サイズ 360×200px）として、画像を入れましょう。HTML⑦ の復習ですね。

`<h3>3Dキーホルダー</h3>`の直上に以下を追加してください：

```html
<img src="./images/project-3d-keychain.png" alt="3Dキーホルダー" />
```

相対パスは使えますか？サイズは多少大きくても構いません。alt は画像が表示されないときの代わりのテキストでしたね。

保存してブラウザで確認してください。3 つのプロジェクトすべてに画像（または動画）が表示されているはずです。

このままでもシンプルな構造で問題ありませんが、せっかくなら使った技術をもっと格好良く、視覚的に分かりやすく表示したいと思いませんか？

#### ④ HTML への追加（段階的に）

**ステップ 1：span タグで技術名を囲む**

まず、1 つ目のプロジェクト（GAS ミニゲーム）の説明文の後に、技術名を追加します。

index.html の Projects セクションを開いて、**GAS ミニゲームの`<p>`の直後**に以下を追加してください：

```html
<h3>GASミニゲーム</h3>
<p>
  Geminiとの協業で制作したインタラクティブなミニゲーム。Google Apps
  Scriptを活用してデプロイまで完了。AIとの協働によるプログラミング学習の成果です。
</p>
<!-- ここから追加 -->
<span>Gemini AI</span>
<span>Google Apps Script</span>
<span>JavaScript</span>
<!-- ここまで追加 -->
```

保存してブラウザで確認してください。

**確認ポイント：**
3 つの技術名が横に並んでいます。これが span タグ（インライン要素）の特徴です。

でも、ただの文字が並んでいるだけですね。「タグ」らしい見た目にしていきましょう。

残りの 2 つにも`<span>`を追加しましょう。

**「3D キーホルダー」の`<p>`タグ直下**

```html
<span>tinkerCAD</span>
<span>bambuStudio</span>
<span>3D Printing</span>
```

**「成果物まとめサイト」の`<p>`タグ直下**

```html
<span>Google Sites</span> <span>Web Publishing</span>
```

ブラウザで確認してください。ブラウザ画面の横幅によって多少見え方が違うと思います。

**確認ポイント：**
3 つのプロジェクトすべてで、技術名が横に並んで表示されています。これが span タグ（インライン要素）の特徴です。

でも、ただの文字が並んでいるだけですね。「タグ」らしい見た目にしていきましょう。

**ステップ 2：クラスを追加してスタイルを適用**

さて、このままだとただ文字があるだけですね。少しタグらしい見た目にしましょう。

先ほどの`<span>`タグ全部に`class="tech-tag"`を付けてください。

```html
<span class="tech-tag">Gemini AI</span>
<span class="tech-tag">Google Apps Script</span>
<span class="tech-tag">JavaScript</span>
```

```html
<span class="tech-tag">tinkerCAD</span>
<span class="tech-tag">bambuStudio</span>
<span class="tech-tag">3D Printing</span>
```

```html
<span class="tech-tag">Google Sites</span>
<span class="tech-tag">Web Publishing</span>
```

次に、CSS を書きましょう。flexbox.css の一番下に追加してください。

```css
/* Tech Tags */
.tech-tag {
  background-color: var(--accent-color);
  color: white;
  padding: 0.3rem 0.8rem;
}
```

**CSS の説明：**

- **background-color**: 背景色を指定します
- **color**: 文字色を指定します
- **padding**: 上下に 0.3rem、左右に 0.8rem の余白を付けます

color プロパティは文字の色を変えるプロパティです。青い背景に黒い文字だと読みにくいので、白（white）にしています。

**padding: 0.3rem 0.8rem**は上下に 0.3rem、左右に 0.8rem の余白を付けます。CSS⑥ で学習したショートハンドですね。

ブラウザで確認してください。

タグっぽくなりましたか？青い背景に白い文字で、それらしい見た目になったはずです。

クラス名を付けて、そのクラスに対して CSS を書く。この流れに慣れてきましたか？これが実際のサイト制作でよく使われる方法です。

さて、準備は終わりましたがタグは、おかしなところがあります。気づきますか？Part 2 で解決していきましょう。

---

### 【Part 1】flex-direction: column と align-items（フォームの縦並び）

#### ① フォームの現状確認

Contact セクションのフォームを見てください。

現在、ラベルと入力欄が縦に並んでいます。でも、間隔がバラバラで整っていません。

これを綺麗に整列させるために、Flexbox を使います。

#### ② form 要素にクラスを追加

まず、`<form>`タグに`class="contact-form"`を追加してください。

```html
<form class="contact-form">
  <label for="name">お名前</label>
  <input type="text" id="name" name="name" required />
  ...
</form>
```

#### ③ CSS を適用（段階的に）

flexbox.css に`.contact-form`の CSS を追加します。

**ステップ 1: display: flex**

```css
.contact-form {
  display: flex;
}
```

保存してブラウザで確認してください。

**何が起きた？**
すべての要素が横並びになってしまいました。CSS⑥ で学んだ通り、`display: flex`のデフォルトは横並び（row）です。

**ステップ 2: gap を追加**

```css
.contact-form {
  display: flex;
  gap: var(--spacing-sm);
}
```

保存してブラウザで確認してください。

要素間に間隔ができましたが、まだ横並びのままです。

**ステップ 3: flex-direction: column を追加**

```css
.contact-form {
  display: flex;
  gap: var(--spacing-sm);
  flex-direction: column;
}
```

保存してブラウザで確認してください。

縦並びになりました！フォーム要素の間隔も揃いました。

**flex-direction: column**は「縦並び」を指定するプロパティです。

**flex-direction の値：**

- **row**：横並び（デフォルト）
- **column**：縦並び（今回使用）

CSS⑥ で学んだ Flexbox は、デフォルトで横並びでした。`flex-direction: column`を指定することで、縦並びに変更できます。

gap は要素間の間隔でしたね。縦並びの場合、gap は「上下の間隔」として機能します。

#### ④ align-items の詳細理解

さて、ここで align-items について詳しく学びましょう。

CSS⑥ では、justify-content と align-items を navigation で学びました。そこでは align-items: center を使って縦方向の中央揃えをしましたね。

でも、align-items にはもう 1 つ重要な値があります。**stretch（伸ばす）**です。

**ステップ 4: align-items: stretch の効果を確認**

`.contact-form`に`align-items: stretch;`を追加してください。

```css
.contact-form {
  display: flex;
  gap: var(--spacing-sm);
  flex-direction: column;
  align-items: stretch;
}
```

保存してブラウザで確認してください。

**何も変わっていない？**

実は、**align-items のデフォルト値が stretch** なので、書いても書かなくても同じです。

でも、DevTools で確認してみましょう。F12 キーを押して検証ツールを開いてください。

入力欄（input や textarea）を選択してみてください。幅（width）が親要素いっぱいに広がっているはずです。

これが**stretch**の効果です。

**align-items: stretch の意味：**

- 子要素を親要素の幅いっぱいに伸ばす
- flex-direction: column の場合、横方向に伸ばす
- flex-direction: row の場合、縦方向に伸ばす

**試しに他の値に変えてみましょう。**

`align-items: flex-start;`に変更してください。

```css
.contact-form {
  display: flex;
  gap: var(--spacing-sm);
  flex-direction: column;
  align-items: flex-start;
}
```

保存してブラウザで確認してください。

入力欄の幅が内容分だけになりました。これでは使いにくいですね。

**元に戻してください（stretch）。**

```css
.contact-form {
  display: flex;
  gap: var(--spacing-sm);
  flex-direction: column;
  align-items: stretch;
}
```

**align-items の値（まとめ）：**

- **stretch**：親要素いっぱいに伸ばす（デフォルト）
- **center**：中央揃え
- **flex-start**：開始位置揃え
- **flex-end**：終了位置揃え

**重要ポイント：**

- flex-direction: column の場合、align-items は「横方向」を制御
- flex-direction: row の場合、align-items は「縦方向」を制御

CSS⑥ では縦方向の中央揃えで使いましたが、今回は横方向の伸ばし方で使っています。

#### ⑤ form-group で更に整える

各フィールド（ラベル+入力欄）を`<div class="form-group">`で囲みます。

```html
<form class="contact-form">
  <div class="form-group">
    <label for="name">お名前</label>
    <input type="text" id="name" name="name" required />
  </div>

  <div class="form-group">
    <label for="email">メールアドレス</label>
    <input type="email" id="email" name="email" required />
  </div>

  <div class="form-group">
    <label for="contact-type">お問い合わせ種別</label>
    <select id="contact-type" name="contact-type" required>
      <option value="">選択してください</option>
      <option value="project">プロジェクトについて</option>
      <option value="collaboration">一緒に制作しませんか</option>
      <option value="advice">アドバイスをください</option>
      <option value="other">その他</option>
    </select>
  </div>

  <div class="form-group">
    <label for="message">メッセージ</label>
    <textarea id="message" name="message" rows="5"></textarea>
  </div>

  <button type="submit">送信</button>
</form>
```

次に、`.form-group`の CSS を追加します。

```css
.form-group {
  display: flex;
  flex-direction: column;
}
```

保存してブラウザで確認してください。

各フィールド内でも、ラベルと入力欄が縦に並ぶようになりました。

**Flexbox の入れ子：**

- `.contact-form`：フィールド全体を縦並び
- `.form-group`：各フィールド内でラベルと入力欄を縦並び

Flexbox は入れ子構造で使えます。外側と内側、それぞれで`flex-direction: column`を指定することで、綺麗に整列します。

#### ⑥ contact-methods の追加（復習）

Contact セクションには、もう 1 つ縦並びにしたい部分があります。

`<div class="contact-info">`の中にある連絡方法の部分です。現在はこのような構造です：

```html
<div class="contact-info">
  <h3>お気軽にご連絡ください</h3>
  <p>プロジェクトのご相談や技術について話し合いませんか？...</p>

  <h4>学校経由でのお問い合わせ</h4>
  <p>学校の先生を通じてご連絡いただけます。</p>

  <h4>プロジェクト協業</h4>
  <p>同世代の方との技術交流や共同制作を歓迎します。</p>
</div>
```

この 2 つの連絡方法を`<div class="contact-methods">`で囲み、さらに各方法を`<div class="contact-method">`で囲みます。

```html
<div class="contact-info">
  <h3>お気軽にご連絡ください</h3>
  <p>プロジェクトのご相談や技術について話し合いませんか？...</p>

  <div class="contact-methods">
    <div class="contact-method">
      <h4>学校経由でのお問い合わせ</h4>
      <p>学校の先生を通じてご連絡いただけます。</p>
    </div>

    <div class="contact-method">
      <h4>プロジェクト協業</h4>
      <p>同世代の方との技術交流や共同制作を歓迎します。</p>
    </div>
  </div>
</div>
```

次に、`.contact-methods`の CSS を追加します。

```css
.contact-methods {
  display: flex;
  flex-direction: column;
  gap: var(--spacing-sm);
}
```

保存してブラウザで確認してください。

連絡方法の間隔が整いました。

これは`.contact-form`と同じ構造ですね。復習として追加しました。

#### ⑦ まとめ

- `flex-direction: column`で縦並び
- gap で間隔調整
- `align-items: stretch`で要素を横方向に伸ばす（デフォルト）
- Flexbox の入れ子構造

フォームが綺麗に整いましたね。次の Part では、技術タグの問題を解決します。

---

### 【Part 2】flex-wrap（折り返し）

#### ① レスポンシブデザインについて

今あなたは、このサイトを PC で見ていますか？タブレット？スマホですか？

このサイト自体はどれで見ても大丈夫なようにつくられていますが、私たちがつくっている index.html はどうでしょう？

ためしに、「スマホで見た時にどう見えるか」確認してみましょうか？

ブラウザの検証ツールを開いてください。F12 か、右クリック → 検証でしたね。

検証ツール画面とブラウザ画面の境界をドラッグして狭くしてみてください。横幅（width）240px くらいでいいでしょう。

これがスマートフォンで見る画面くらいです。

どうですか？

`<p>`タグの文字は、きれいに折り返してますが`<span>`の方はおかしいです。
変な位置で折り返されていたり、重なっていたりします。

この問題を解決する技術を「レスポンシブデザイン」といいます。

同じ HTML ファイルが、どの画面サイズでも綺麗に表示される。これが現代の Web サイトの基本です。

では、今回の問題を Flexbox で解決していきましょう。

#### ② ステップ 1：div で囲む

`<span>`部分がおかしくなるので、`<div>`タグで囲って修正していきます。

index.html の 3 つのプロジェクトすべてで、span タグを`<div class="project-tech">`で囲んでください。

**1 つ目：GAS ミニゲーム**

```html
<div class="project-tech">
  <span class="tech-tag">Gemini AI</span>
  <span class="tech-tag">Google Apps Script</span>
  <span class="tech-tag">JavaScript</span>
</div>
```

**2 つ目：3D キーホルダー**

```html
<div class="project-tech">
  <span class="tech-tag">tinkerCAD</span>
  <span class="tech-tag">bambuStudio</span>
  <span class="tech-tag">3D Printing</span>
</div>
```

**3 つ目：成果物まとめサイト**

```html
<div class="project-tech">
  <span class="tech-tag">Google Sites</span>
  <span class="tech-tag">Web Publishing</span>
</div>
```

`<span>`のインデントは下げておきましょう。`<span>`の部分を選択して Tab キーを押します。

保存してブラウザで確認してください。見た目は変わっていません。

#### ③ ステップ 2：CSS を適用

flexbox.css を開いて、`.tech-tag`の直下に`.project-tech`の CSS を追加してください。

```css
.project-tech {
  display: flex;
  gap: var(--spacing-sm);
}
```

**なぜ display: flex と gap を使う？**

span タグはインライン要素なので、すでに横並びになっています。でも、タグ同士がくっついていますね。

padding はタグの**内側**の余白でした。タグとタグの**間**に余白を付けるには、gap を使います。そして、gap を使うには display: flex が必要です。CSS⑥ で学習しましたね。

保存してブラウザで確認してください。

タグ同士の間隔が空きました。これでだいぶ見やすくなりましたね。

**でも、まだ問題があります。**

ブラウザの横幅を狭くしてみてください（240px くらいまで）。

タグが画面からはみ出したり、変な位置で折り返されたりしていませんか？

次のステップで、この問題を解決します。

#### ④ ステップ 3：flex-wrap を追加

`.project-tech`に`flex-wrap: wrap;`を追加してください。

```css
.project-tech {
  display: flex;
  gap: var(--spacing-sm);
  flex-wrap: wrap;
}
```

ブラウザ画面を見てください。

**画面の横幅を変えながら確認してみましょう。**

検証ツールを開いた状態で、ブラウザの横幅をゆっくり狭くしていってください。

タグが自動で下の段に移動していきます。画面幅に合わせて、タグが綺麗に折り返されていますね。

これが**flex-wrap: wrap**の効果です。

**flex-wrap**は「折り返し」を制御するプロパティです。wrap（ラップ）は「包む」「巻く」という意味で、ここでは「折り返す」という意味になります。サランラップのラップです。

**flex-wrap の値：**

- **wrap**：折り返す（今回使用）
- **nowrap**：折り返さない（デフォルト）

画面が狭くなったら自動で折り返す。画面が広くなったら横に並ぶ。画面サイズに応じて、レイアウトが自動で調整されます。

スマホで見ても、タブレットで見ても、パソコンで見ても、常に綺麗な表示になります。これがレスポンシブデザインです。

#### ⑤ まとめ

- flex-wrap: wrap で自動折り返し
- 画面サイズに応じてレイアウトが変化
- レスポンシブデザインの基礎

技術タグが完成しました。次の Part では、プロジェクトカードの高さを揃えます。

---

### 【Part 3】flex: 1（スペース配分とカードの高さ揃え）

#### ① 問題の提示

現在、Projects セクションで 3 つのプロジェクトカードを見てください。

**問題：**

- カードの高さが揃っていない
- 説明文の長さが違うため

これを解決するために、まずカード全体を構造化します。

#### ② HTML の構造化

各プロジェクトを`<article class="project-card">`で囲み、内部を整理します。

**1 つ目：GAS ミニゲーム**

```html
<article class="project-card">
  <div class="project-media">
    <video controls poster="./images/gas-game-poster.jpg">
      <source src="./video/gas-game-demo.mp4" type="video/mp4" />
      お使いのブラウザでは、この動画を再生できません。
    </video>
  </div>
  <div class="project-info">
    <h3>GASミニゲーム</h3>
    <p>
      Geminiとの協業で制作したインタラクティブなミニゲーム。Google Apps
      Scriptを活用してデプロイまで完了。AIとの協働によるプログラミング学習の成果です。
    </p>
    <div class="project-tech">
      <span class="tech-tag">Gemini AI</span>
      <span class="tech-tag">Google Apps Script</span>
      <span class="tech-tag">JavaScript</span>
    </div>
  </div>
</article>
```

**2 つ目と 3 つ目も同様の構造にしてください。**

**追加したクラスの役割：**

- **article**: 独立した記事（プロジェクト 1 つ分）
- **.project-card**: プロジェクトカード全体
- **.project-media**: 画像・動画エリア
- **.project-info**: テキスト情報エリア

#### ③ CSS を適用

flexbox.css に以下を追加します。

```css
.project-card {
  display: flex;
  flex-direction: column;
}

.project-info {
  display: flex;
  flex-direction: column;
}

.project-info p {
  flex: 1;
}
```

保存してブラウザで確認してください。

**効果を確認：**

- 3 つのカードの高さが揃いました！

なぜこうなるのか、詳しく見ていきましょう。

#### ④ flex: 1 の詳細説明

**flex: 1 の意味：**

- 残りスペースを全て使う
- 「伸びる・縮む」性質を持つ

**今回の.project-info 内の構造：**

```
h3：内容の高さ（固定）
p：flex: 1（残りスペース全て）
.project-tech：内容の高さ（固定）
```

**結果：**

- h3 と.project-tech は内容分の高さ
- p 要素が残りスペースを全て占める
- カード全体の高さが揃う

#### ⑤ まとめ

- flex-direction: column で縦並びを明示
- flex: 1 で残りスペース配分
- カードの高さ揃え

プロジェクトセクションが完成しました。

---

### 【Part 4】モバイル対応の基礎（10 分）

#### ① メディアクエリの軽い紹介

flex-direction を使ったレスポンシブの例を紹介（実装はしません）：

```css
/* 例：画面幅768px以下でナビゲーションを縦並びに */
@media (max-width: 768px) {
  .main-navigation {
    flex-direction: column;
  }
}
```

**説明：**

- @media：画面サイズに応じてスタイルを変える
- 詳細は CSS⑨ で学習
- Flexbox との相性が良い

#### ② 次回（CSS⑧）への予告

**CSS Grid：2 次元レイアウトシステム**

- Flexbox は 1 次元（横 or 縦）
- Grid は 2 次元（横 and 縦）
- より複雑なレイアウトが簡単に

**例：Skills セクション**

- 3 枚のカードを横に並べる
- 画面幅に応じて自動調整
- これが CSS Grid の得意分野

#### ③ まとめ

- メディアクエリの概要
- レスポンシブデザインの考え方
- CSS Grid への期待

---

## 完成時の CSS

### flexbox.css（CSS⑥ からの追記分）

```css
/* === CSS⑥で作成済み === */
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

/* === CSS⑦で追加 === */

/* Part 1: flex-direction: column と align-items */
.contact-form {
  display: flex;
  flex-direction: column;
  gap: var(--spacing-sm);
  align-items: stretch;
}

.form-group {
  display: flex;
  flex-direction: column;
}

.contact-methods {
  display: flex;
  flex-direction: column;
  gap: var(--spacing-sm);
}

/* Part 0 & 2: Tech Tags & flex-wrap */
.tech-tag {
  background-color: var(--accent-color);
  color: white;
  padding: 0.3rem 0.8rem;
}

.project-tech {
  display: flex;
  flex-wrap: wrap;
  gap: var(--spacing-sm);
}

/* Part 3: flex: 1 */
.project-card {
  display: flex;
  flex-direction: column;
}

.project-info {
  display: flex;
  flex-direction: column;
}

.project-info p {
  flex: 1;
}
```

**注意：**

- .tech-tag の border-radius は CSS⑩ で追加
- components.css への移動も CSS⑩ で実施
- フォームのスタイル（border, padding など）の詳細は CSS⑩ で追加

---

## 教え方のポイント

### 実践重視

- DevTools で値を変更しながら確認
- Before/After の比較を明確に
- 画面幅を変えて動作確認

### 視覚的理解

- flex-direction: column の効果
- align-items: stretch の動作確認
- flex-wrap の折り返し動作
- flex: 1 のスペース配分
- カードの高さ揃えのビフォーアフター

### つまずきポイントの先回り

- **span タグ**：div との違いを明確に
- **flex-direction**：row と column の違い
- **align-items: stretch**：デフォルト値であることの説明
- **flex-wrap**：レスポンシブの重要性を体験
- **flex: 1 の効果**：「残りスペース」の概念を丁寧に

### 学習順序の工夫

- フォーム（column + align-items）→ タグ（wrap）→ カード（flex: 1）
- 段階的に難易度を上げる
- 各 Part で 1 つの概念に集中

---

## 練習問題

### 問題 1（基本）

.project-tech の flex-wrap を nowrap に変更して、折り返さない状態を確認しよう

### 問題 2（応用）

.nav-menu に flex-wrap: wrap を追加して、画面幅を狭めた時の動作を確認しよう

### 問題 3（発展）

.contact-form の align-items を flex-start に変更して、どうなるか確認しよう（すぐに元に戻す）

---

## 成功指標

### 理解度チェックポイント

- [ ] span タグと div の違いを説明できる
- [ ] flex-direction: column で縦並びができる
- [ ] align-items: stretch の動作を理解
- [ ] flex-wrap で折り返しができる
- [ ] レスポンシブデザインの重要性を理解
- [ ] flex: 1 で残りスペースを配分できる
- [ ] カードの高さを揃えられる
- [ ] フォームを綺麗に整列できる

### 次回（CSS⑧ CSS Grid 基礎）への準備完了度

- [ ] Flexbox の基本と応用を理解
- [ ] 1 次元レイアウトの限界を感じている
- [ ] 2 次元レイアウト（Grid）への期待
- [ ] レスポンシブデザインの基礎概念

---

## 時間配分（目安 75 分）

1. Part 0（span タグと HTML 修正）: 15 分
2. Part 1（flex-direction: column と align-items）: 20 分
3. Part 2（flex-wrap）: 15 分
4. Part 3（flex: 1）: 20 分
5. Part 4（モバイル対応の基礎）: 10 分
6. 練習問題・まとめ: 5 分

**注意：各 Part 間で適宜休憩を挟む**

---

## 注意事項

### やらないこと（次回以降へ）

- flex-grow / flex-shrink / flex-basis の詳細（中級へ）
- order プロパティ（中級へ）
- align-self（中級へ）
- align-content（中級へ）
- 主軸と交差軸の詳細（簡略化）
- row-reverse / column-reverse（触れるだけ）
- メディアクエリの詳細実装（CSS⑨ へ）
- max-width、margin: 0 auto（CSS⑨ で--container-width 定義後に追加）
- border-radius（CSS⑩ へ）
- components.css への移動（CSS⑩ へ）
- フォーム要素の詳細スタイリング（CSS⑩ へ）

### 強調すること

- **span タグの実用性**：文章の一部をまとめる
- **flex-direction: column**：縦並びの制御
- **align-items: stretch の重要性**：フォームなど縦並びで使う時のデフォルト値
- **flex-wrap の実用性**：レスポンシブデザインの基本
- **flex: 1 の便利さ**：カード高さ揃えの定番
- **実際のサイトでの活用**：すぐ使える知識
- **学習順序の意味**：簡単なものから段階的に

---

## 次回（CSS⑧）への接続

CSS⑦ で学んだ Flexbox の応用を踏まえ、CSS⑧ では以下を学習します：

- CSS Grid：2 次元レイアウトシステム
- grid-template-areas：サイト全体構造
- grid-template-columns/rows：基本的なグリッド
- Skills セクションのカードレイアウト
- Flexbox との使い分け

---

## 改定履歴

### 第 4 次改訂（2025 年 11 月 3 日）

**主な変更点：**

1. **Part 1 の内容変更**

   - align-items: stretch の詳細説明を追加
   - display: flex → gap → flex-direction: column → align-items の順序で段階的に実装
   - .contact-methods の追加（復習）

2. **完成時の CSS の更新**

   - .contact-form に align-items: stretch を明示
   - .contact-methods を追加

3. **教え方のポイントの更新**

   - align-items: stretch の動作確認を追加

4. **時間配分の調整**
   - Part 1 を 15 分 → 20 分に変更

---

_第 4 次改訂日: 2025 年 11 月 3 日_  
_対象: 高校生・CSS 初学者_  
_前提: CSS 講座 ①②③④⑤⑥ 修了_
