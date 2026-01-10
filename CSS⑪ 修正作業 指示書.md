CSS⑪ 修正作業 指示書
作業目的
CSS⑫ でアクセシビリティ対応（prefers-reduced-motion）を完全に機能させるため、components.css からすべての動的効果を削除し、animations.css で一元管理できる状態にする。

作業原則
削除するもの

✂️ transition プロパティ（すべて）
✂️ :hover 疑似クラス内の動的効果（transform, opacity, background 変更等）
✂️ :active 疑似クラス内の動的効果
✂️ :focus 疑似クラス内の動的効果（border-color 変更等）

残すもの

✅ 静的なスタイル（background, color, border-radius, padding, margin 等）
✅ cursor: pointer（表示であり動作ではない）
✅ 構造的なスタイル（display, flex, grid 等）

作業手順

1. バックアップ作成
   bash# components.css のバックアップを作成
   cp components.css components.css.backup
2. 削除作業（6 箇所）
   削除箇所 1: .skill-card
   削除前:
   css.skill-card {
   counter-increment: skill-counter;
   background-color: var(--card-bg);
   border-radius: var(--border-radius);
   overflow: hidden;
   box-shadow: var(--shadow-sm);
   transition: var(--transition); /_ ← 削除 _/
   }

.skill-card:hover { /_ ← このブロック全体を削除 _/
transform: translateY(-5px);
box-shadow: var(--shadow-lg);
}
削除後:
css.skill-card {
counter-increment: skill-counter;
background-color: var(--card-bg);
border-radius: var(--border-radius);
overflow: hidden;
box-shadow: var(--shadow-sm);
cursor: pointer;
}

削除箇所 2: .project-card
削除前:
css.project-card {
background-color: var(--card-bg);
border-radius: var(--border-radius);
overflow: hidden;
box-shadow: var(--shadow-md);
transition: var(--transition); /_ ← 削除 _/
}

.project-card:hover { /_ ← このブロック全体を削除 _/
transform: translateY(-3px);
box-shadow: var(--shadow-xl);
}
削除後:
css.project-card {
background-color: var(--card-bg);
border-radius: var(--border-radius);
overflow: hidden;
box-shadow: var(--shadow-md);
}

削除箇所 3: .project-link
削除前:
css.project-link {
display: inline-block;
background: var(--primary-color);
color: white;
padding: 0.8rem var(--spacing-md);
border-radius: 6px;
font-weight: 500;
transition: var(--transition); /_ ← 削除 _/
align-self: flex-start;
}

.project-link:hover { /_ ← このブロック全体を削除 _/
opacity: 0.9;
transform: translateY(-1px);
}
削除後:
css.project-link {
display: inline-block;
background: var(--primary-color);
color: white;
padding: 0.8rem var(--spacing-md);
border-radius: 6px;
font-weight: 500;
align-self: flex-start;
cursor: pointer;
}

削除箇所 4: フォーム要素
削除前:
css.form-group input,
.form-group select,
.form-group textarea {
padding: 0.8rem;
border: 2px solid var(--border-color);
border-radius: 6px;
font-size: 1rem;
background: var(--bg-color);
color: var(--text-color);
transition: var(--transition); /_ ← 削除 _/
}

.form-group input:focus, /_ ← このブロック全体を削除 _/
.form-group select:focus,
.form-group textarea:focus {
outline: none;
border-color: var(--accent-color);
}
削除後:
css.form-group input,
.form-group select,
.form-group textarea {
padding: 0.8rem;
border: 2px solid var(--border-color);
border-radius: 6px;
font-size: 1rem;
background: var(--bg-color);
color: var(--text-color);
}

削除箇所 5: .submit-btn
削除前:
css.submit-btn {
background: var(--accent-color);
color: white;
padding: var(--spacing-sm) var(--spacing-md);
border: none;
border-radius: 6px;
font-size: 1.1rem;
font-weight: 600;
cursor: pointer;
transition: var(--transition); /_ ← 削除 _/
}

.submit-btn:hover { /_ ← このブロック全体を削除 _/
background: #0e7490;
transform: translateY(-2px);
}

.submit-btn:active { /_ ← このブロック全体を削除 _/
transform: translateY(0);
}
削除後:
css.submit-btn {
background: var(--accent-color);
color: white;
padding: var(--spacing-sm) var(--spacing-md);
border: none;
border-radius: 6px;
font-size: 1.1rem;
font-weight: 600;
cursor: pointer;
}

削除箇所 6: .footer-links a
削除前:
css.footer-links a {
color: white;
transition: var(--transition); /_ ← 削除 _/
}

.footer-links a:hover { /_ ← このブロック全体を削除 _/
opacity: 0.8;
}
削除後:
css.footer-links a {
color: white;
}

3. 動作確認
   確認項目

ブラウザをリフレッシュ
カードに hover しても動かないことを確認（正常）
ボタンに hover しても変化しないことを確認（正常）
フォームに focus しても枠線が変わらないことを確認（正常）
見た目（色、配置、サイズ）は変わっていないことを確認
DevTools > Console にエラーがないことを確認

期待される状態

すべてのインタラクティブ効果が無効化されている
静的な見た目は維持されている

4. CSS⑪ ドキュメント追記（オプション）
   CSS⑪ 基本方針または完成版ドキュメントに以下を追記:
   markdown## 次回(CSS⑫)への接続

CSS⑪ でカード装飾・フォーム・テーブル・フッターの**見た目**を完成させました。
動きの部分（hover 効果、transition 等）は**CSS⑫ アニメーション講座**で実装します。

これにより、以下が可能になります:

- アニメーションの一元管理
- アクセシビリティ対応（prefers-reduced-motion）の完全実装
- ファイルの責任分離

完了確認
✅ components.css から 6 箇所の動的効果を削除
✅ 静的スタイルは維持
✅ cursor: pointer は維持
✅ ブラウザで動作確認
✅ エラーなし
