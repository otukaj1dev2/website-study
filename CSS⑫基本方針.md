CSS 講座 ⑫ アニメーションとサイト完成 基本方針
講座概要
位置づけ

CSS 講座 ⑫（最終回）
CSS⑪ コンポーネントデザインの後に実施
CSS 講座の完結として、静的サイトを完成させる

目的
CSS⑪ で実装したコンポーネントに最終的な装飾を加え、ナビゲーションと Hero Section を完成させる。ページロードアニメーションとスムーズスクロールを実装し、静的サイトとして完成させる。
所要時間
約 35 分（Part 1-4）

到達目標
必須習得項目

ナビゲーションの完成

ヘッダーの背景とスタイリング
ブランドロゴの装飾
影による立体感

Hero Section の完成

背景画像とグラデーションオーバーレイ
テキストの視認性確保
text-shadow の使用

基本的なアニメーション

@keyframes の理解
animation プロパティ
animation-delay, animation-fill-mode

スムーズスクロール

scroll-behavior: smooth
ユーザー体験の向上

静的サイトとしての完成

JavaScript なしで動作する完全なサイト
次のステップ（JavaScript 講座）への準備

ファイル構成
css/
├── reset.css # 既存ファイル（変更なし）
├── variables.css # header の背景色を削除
├── flexbox.css # 既存ファイル（変更なし）
├── grid.css # 既存ファイル（変更なし）
├── components.css # Header, Hero, About 画像を追加
└── animations.css # 新規作成

index.html # animations.css の読み込みを追加

重要な設計判断
アニメーションの完全分離について
当初の計画:
components.css からすべての transition と hover 効果を animations.css に移植し、完全分離を達成する。
最終判断:
完全分離は行わない。
理由:

YAGNI 原則（You Aren't Gonna Need It）

今は必要ない機能を実装しない
prefers-reduced-motion は JavaScript 講座で必要になった時に実装

教育的効果

CSS⑪ で完成したコンポーネントの達成感を維持
リファクタリング作業の重複を避ける

自然な学習の流れ

JavaScript 講座でスクロールアニメーションを追加する際
「アニメーションを整理しましょう」という文脈で移植
その時に prefers-reduced-motion の重要性を実感

JavaScript 講座での実装予定:

Intersection Observer API によるスクロールアニメーション
その際に animations.css への移植を実施
prefers-reduced-motion の完全実装

講座構成
Part 1: ナビゲーションの仕上げ（10 分）
目標
ヘッダーに白背景と影を追加し、ブランドロゴを装飾する。
① variables.css の修正
削除するコード（47-50 行目）:
cssheader{
background-color: var(--accent-color);
padding: var(--spacing-md);
}
理由:

header に直接スタイルを書くのは適切でない
components.css で.site-header として実装する

② components.css に追加
ファイルの最初（既存のコメントの下）に追加:
css/_ === COMPONENTS (Stage 5: コンポーネント) === _/
/_ 個別パーツのデザイン - カード・フォーム・ボタン・テーブル _/

/_ Header & Navigation _/
.site-header {
background: white;
box-shadow: var(--shadow-sm);
}

.nav-brand {
font-size: 1.5rem;
font-weight: bold;
color: var(--accent-color);
}

/_ ↓ 以下、既存のコードが続く _/
.section-title {
position: relative;
...
③ 動作確認

ヘッダーの背景が白
ヘッダーに影がある
「Portfolio」が青（accent-color）
ナビリンクの hover で色が変わる（flexbox.css で実装済み）

Part 2: Hero Section の仕上げ（10 分）
目標
Hero Section に背景画像とグラデーションオーバーレイを追加し、テキストを白にする。
① components.css に追加
Header & Navigation の後に追加:
css/_ Hero Section _/
.hero-section {
text-align: center;
padding: var(--spacing-xl) var(--spacing-md);
background-image:
linear-gradient(135deg, rgba(52, 152, 219, 0.6), rgba(41, 128, 185, 0.8)),
url('../images/hero-bg.jpg.png');
background-size: cover;
background-position: center;
color: white;
}

.hero-content h1 {
color: white;
margin-bottom: var(--spacing-sm);
text-shadow: 2px 2px 4px rgba(0,0,0,0.5);
}

.hero-content p {
font-size: 1.2rem;
text-shadow: 1px 1px 2px rgba(0,0,0,0.5);
}
② 背景画像について
画像パス:

url('../images/hero-bg.jpg.png')
実際の画像ファイル名に合わせて変更

画像がない場合:

グラデーションのみでも見栄えが良い
background-image: linear-gradient(...) だけを使用

③ 学習ポイント
複数背景の重ね順:
cssbackground-image:
linear-gradient(...), /_ 手前 _/
url(...); /_ 奥 _/

先に書いたものが手前に表示される
グラデーションで画像の上に色を重ねる

text-shadow の役割:

背景画像の上でもテキストが読みやすくなる
2px 2px 4px rgba(0,0,0,0.5) = 右下に影

④ 動作確認

Hero Section に背景画像が表示される
グラデーションで色がついている
テキストが白
テキストに影がある
文字が読みやすい

Part 3: About Me 画像の仕上げ（5 分）
目標
プロフィール画像に角丸と影を追加する。
① components.css に追加
Hero Section の後に追加:
css/_ About Section _/
.about-image img {
width: 100%;
border-radius: 10px;
box-shadow: var(--shadow-md);
}
② 学習ポイント
border-radius:

要素の角を丸くする
10px = 角の半径

セレクタの詳細度:

.about-image img = about-image クラス内の img 要素
より具体的な指定により、他の img に影響しない

③ 動作確認

プロフィール画像の角が丸い
画像に影がある
他の画像（スキル、プロジェクト）は変わらない

Part 4: animations.css 作成（10 分）
目標
animations.css ファイルを作成し、ページロードアニメーションとスムーズスクロールを実装する。
① animations.css 作成
css フォルダ内に animations.css を新規作成:
css/_ ========================================
CSS⑫: アニメーション
======================================== _/

/_ Page Load Animation _/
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

.hero-content h1 {
animation: fadeInUp 1s ease-out;
}

.hero-content p {
animation: fadeInUp 1s ease-out 0.5s both;
}

/_ Smooth Scrolling _/
html {
scroll-behavior: smooth;
}
② index.html に読み込み追加

<head>内、components.cssの後に追加:
html<link rel="stylesheet" href="./css/components.css" />
<link rel="stylesheet" href="./css/animations.css" /> <!-- 追加 -->
</head>
③ 学習ポイント
@keyframes fadeInUp:

from = 開始状態（透明で下に 30px）
to = 終了状態（不透明で元の位置）
アニメーション名を定義

animation プロパティ:
cssanimation: fadeInUp 1s ease-out 0.5s both;

fadeInUp = アニメーション名
1s = 1 秒かけて実行
ease-out = ゆっくり終わる
0.5s = 0.5 秒遅れて開始（p のみ）
both = 開始前と終了後の状態を保持

animation-fill-mode: both の重要性:

forwards = 終了後の状態を保持
backwards = 開始前の状態を適用（delay 中）
both = 両方

なぜ both が必要？

delay（0.5s）の間、p が一瞬見えてしまうのを防ぐ
アニメーション終了後、元に戻らないようにする

scroll-behavior: smooth:

ページ内リンク（#about 等）をクリックした時
瞬間移動ではなく、滑らかにスクロール
CSS だけで実装可能

④ 動作確認

ページロードアニメーション:

ブラウザを完全リロード（Ctrl+Shift+R）
Hero Section の h1 が下からふわっと現れる
少し遅れて p が現れる

スムーズスクロール:

ナビゲーションの「About」をクリック
滑らかにスクロールする
他のリンク（Skills, Projects, Contact）も試す

確認項目:

h1 と p が順番にアニメーション
p の delay 中に一瞬見えない（both が効いている）
ナビリンククリックで滑らかにスクロール

CSS 講座完結
完成した機能
実装済み（CSS⑪ まで）:

セクションタイトル下線
サブ見出し左線
スキルカード番号・♥
プロジェクトバッジ ★
カード・ボタンの hover 効果
フォーム要素
フッター
レスポンシブデザイン

今回追加（CSS⑫）:

ナビゲーション（白背景、影、ブランド装飾）
Hero Section（背景画像、テキスト装飾）
About Me 画像（角丸、影）
ページロードアニメーション
スムーズスクロール

静的サイトとして完成
JavaScript なしで動作:

すべてのページが表示される
ナビゲーションが機能する
アニメーションが動作する
レスポンシブデザインが完璧

JavaScript 講座への接続
次回（JavaScript 講座）で実装予定

スクロールアニメーション

Intersection Observer API
要素が画面に入った時にアニメーション

その時に CSS 側で行うこと:

animations.css にスクロール用クラス追加
components.css から animations.css へ移植
prefers-reduced-motion 実装

その他の JavaScript 機能:

テーマ切り替え（ダークモード）
フォーム処理
ハンバーガーメニュー（モバイル）

なぜ今、移植しないのか
YAGNI 原則に基づく判断:

必要になってから実装する
今は静的サイトとして完成させることに集中
JavaScript 講座で文脈がある状態で移植する

教育的メリット:

CSS⑪ の達成感を維持
リファクタリング作業の重複を避ける
実務的な開発の流れを体験

重要な補足事項
モバイルファーストについて
現状:

variables.css: モバイルファースト（min-width）
grid.css, flexbox.css: デスクトップ優先（max-width）

CSS⑩ での判断:
「今回は移行期間なので、flex と grid のメディアクエリは変更しない」
理由:

一度に全体を変更すると混乱する
段階的に移行する方が安全
学習者の理解を優先

背景画像の扱い
画像の重さについて:

現代の通信速度では通常の画像は問題ない
WQHD 程度までなら許容範囲
8K 等の超高解像度は避ける

レスポンシブ対応:

今回は特別な対応不要
モバイルでもデスクトップでも同じ画像を使用
パフォーマンス最適化は将来の課題

最終チェックリスト
動作確認

ヘッダーが白背景で影がある
「Portfolio」が青
Hero Section に背景画像（またはグラデーション）
Hero Section のテキストが白
ページロード時に h1→p の順でアニメーション
ナビリンククリックで滑らかにスクロール
About Me 画像が角丸
スキルカードに番号と ♥
プロジェクトの動画に ★
すべての hover 効果が動作
モバイル・デスクトップ両対応
エラーがない（DevTools Console 確認）

ファイル確認

variables.css - header の背景削除
components.css - Header, Hero, About 画像追加
animations.css - 新規作成
index.html - animations.css 読み込み追加

CSS 講座お疲れさまでした！🎉
次回の JavaScript 講座で、さらにインタラクティブなサイトに進化させましょう。

作成日: 2026 年 1 月 3 日
対象: 高校生・プログラミング初学者
前提: CSS①〜⑪ 完了
