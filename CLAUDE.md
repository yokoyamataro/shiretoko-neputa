# CLAUDE.md — 編集ガイド

このリポジトリは「しれとこ斜里ねぷた」公式サイト。スマホ前提の静的サイトで、
`index.html` 1枚に HTML / CSS / JS をすべて内包している。ビルド工程はない。

## 守ること

- 依存パッケージを増やさない。フレームワーク・バンドラは導入しない。
- 画像は `images/` に置き、`<img src="images/...">` の相対参照にする（base64 で埋め込まない）。
- スマホ幅（約390px）を基準にデザインする。PC対応を足す場合も既存のモバイル表示を崩さない。
- `prefers-reduced-motion` を尊重する（アニメーションは抑制可能に保つ）。

## 主要セクション（`index.html` 内）

- `header.site` … 固定ヘッダー＋ハンバーガーメニュー
- `#top .hero` … 公式ポスター（`images/poster.jpg`）＋タイトル＋日程＋CTA
- `#about` … 斜里ねぷたの由来（津軽藩士殉難〜弘前との友好都市）と数値カード
- `#schedule` … 2日間のタイムライン＋運行経路図（`images/routemap.jpg`）
- `#groups` … 運行団体カード（参加日バッジ／「○年連続出陣」）
- `footer.site` … 主催・連絡先・Instagram

## 毎年ここを直す

- hero と `#schedule` の「第44回」「2026年7月17日(金)・18日(土)」等の日付
- `#schedule` の各イベント（慰霊祭／ねぷたフェスティバル／弘前物産展）の日時・会場
- `#groups` の団体名・並び順・参加日バッジ・「00年連続出陣」の年数
- `images/poster.jpg` と `images/routemap.jpg` を最新年のものへ差し替え

## 参加日バッジの規則（`#groups`）

- 両日参加 … `<span class="gday both">7/17・18 両日</span>`
- 単日参加 … `<span class="gday one">7/17(金)</span>` など
- 連続出陣 … `<span class="gyears"><b>00</b>年連続出陣</span>`（数値は実数に）

## デザイントークン（`:root` の CSS 変数）

- 夜の地色：`--sumi` / `--sumi-2` / `--panel`
- 和紙のあかり：`--washi` / `--washi-mute` / `--washi-faint`
- 灯りのアンバー：`--lantern` / `--lantern-hot`
- 武者絵の朱：`--shu` / `--shu-deep`
- 書体：`--display`（筆）/ `--mincho`（明朝・見出し）/ `--gothic`（本文）

色や余白を変えるときは、生の値ではなく上記の変数を使う。

## 動作確認

`npx serve .` か `python -m http.server` で配信して確認する。
画像の相対パスは file:// 直開きだと読めない場合があるため、サーバー経由を推奨。
