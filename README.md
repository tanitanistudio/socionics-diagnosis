# 公式無料 ソシオニクス診断 | AI-KNOW

> AI-KNOW 公式・完全無料のソシオニクス診断。60問で16タイプを判定（MBTIの、その先へ）。

---

## 公開URL

| ページ | URL |
|---|---|
| LP（トップ） | https://tanitanistudio.github.io/socionics-diagnosis/lp.html |
| 診断クイズ（60問） | https://tanitanistudio.github.io/socionics-diagnosis/quiz.html |
| 診断結果 | https://tanitanistudio.github.io/socionics-diagnosis/result.html |

> 結果画面はクイズ完了後に localStorage 経由で表示される。デモとして `result.html?type=ILE` のようにクエリで強制表示も可能。

---

## ファイル構成

```
socionics-diagnosis/
├── index.html          # lp.html へのリダイレクト
├── lp.html             # ランディングページ
├── quiz.html           # 診断クイズ（60問・スコアリング）
├── result.html         # 診断結果ページ
├── images/             # キャラクター画像（640x640）
│   ├── ILE.png, SEI.png, …（16種類）
│   └── thumb/          # サムネイル（240x240・カルーセルや結果カード用）
└── README.md
```

---

## 技術仕様

- フロントエンド完結。サーバー不要。バニラJavaScript（フレームワーク不使用）。
- スコアリングはクライアント側で完結し、localStorage に保存。
- 途中保存に対応（`aiknow_socionics_v2_progress`）。
- フォント: Noto Sans JP（本文）／ Inter（英数字ラベル）。
- カラー: 水色ベース `--primary:#4EA8D9` / `--secondary:#7FCFE8`。結果ヒーローは各タイプのキャラクターカラーに動的に切り替わる。
- レスポンシブ: モバイルファースト（640px / 720px / 1080px でブレイクポイント）。

---

## 診断ロジック

### 質問構成（60問 × 4軸）

| Part | 範囲 | 軸 | テーマ |
|---|---|---|---|
| Part 1 | Q1–15 | E/I | 人との関わり |
| Part 2 | Q16–30 | N/S | 情報の捉え方 |
| Part 3 | Q31–45 | T/F | 判断の基準 |
| Part 4 | Q46–60 | j/p | 行動のリズム（合理／非合理） |

> 提示順は4軸を交互にシャッフル（`buildOrder()`）。連続で同じ軸が出ないように設計。

### スコアリング式

```
通常項目: score = (response - 4) × weight × direction
逆転項目: score = (4 - response) × weight × direction
```

| 変数 | 説明 |
|---|---|
| `response` | ユーザー回答値（1〜7） |
| `weight` | 主軸項目 1.0–1.5 ／ 副軸寄与 0.3 |
| `direction` | E/N/T/j 方向 `+1`、I/S/F/p 方向 `-1` |

### タイプ判定

4軸の符号 → MBTIコード → ソシオニクスコードにマッピング。

```js
// quiz.html 内の typeMap
'ENTj':'LIE', 'ENTp':'ILE', 'ENFj':'EIE', 'ENFp':'IEE',
'ESTj':'LSE', 'ESTp':'SLE', 'ESFj':'ESE', 'ESFp':'SEE',
'INTj':'LII', 'INTp':'ILI', 'INFj':'EII', 'INFp':'IEI',
'ISTj':'LSI', 'ISTp':'SLI', 'ISFj':'ESI', 'ISFp':'SEI'
```

### 信頼度スコア

各軸ごとに `|axisScore| / theoreticalMax × 100` を計算し、3段階の判定ラベルを返す。

| スコア | ラベル |
|---|---|
| 高 | ✅ 明確 |
| 中 | 〜 標準 |
| 低 | ⚠ ゆらぎあり |

---

## デザイン原則

| 項目 | 内容 |
|---|---|
| コアターゲット | 10〜30代女性（広い年代に受け入れられる王道デザイン） |
| キャラクター | 16タイプ全員が Gemini 生成のオリジナルキャラで登場 |
| ヒーロー表示 | 3Dちび絵柄のキャラを円形フレームで大きく表示 |
| カラー | `linear-gradient(160deg, #E8D5F5 → #F5D5E8 → #FDE8D5)` パステル基調 |
| アニメーション | `@keyframes bob / floatUp` で穏やかに上下動（`prefers-reduced-motion` 対応） |

---

## 開発者ノート

### ローカル検証

```bash
cd /path/to/socionics-diagnosis
python3 -m http.server 8000
open http://localhost:8000/lp.html
```

### デモ表示（任意タイプの結果画面）

```
result.html?type=ILE
result.html?type=EIE
result.html?type=SEI
```

### localStorage キー

| キー | 用途 |
|---|---|
| `aiknow_socionics_v2_progress` | 回答中の進捗（途中保存） |
| `aiknow_socionics_v2_result` | 完了した最終結果 |

---

## ライセンス

© 2026 Ikigai INC. / AI-KNOW. All rights reserved.  
キャラクター画像は Gemini で生成し、AI-KNOW 独自デザイン仕様で監修したもの。
