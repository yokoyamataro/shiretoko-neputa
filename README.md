# しれとこ斜里ねぷた 公式サイト

第44回 しれとこ斜里ねぷた（2026年7月17日(金)・18日(土)）の公式サイト。
スマホ前提・1ファイル中心の静的サイトです。サーバー側の処理はありません。

## 構成

```
shari-neputa/
├─ index.html        … サイト本体（HTML/CSS/JSを内包）
├─ images/
│  ├─ poster.jpg     … トップの公式ポスター
│  └─ routemap.jpg   … 運行経路図（公式ポスター裏面より）
├─ README.md
├─ CLAUDE.md         … Claude Code 用の編集ガイド
└─ .gitignore
```

## ローカルで確認する

ダブルクリックで `index.html` を開くだけでも表示できますが、画像の相対パスを
確実に読むにはローカルサーバー経由が安全です。

```bash
# どちらか
npx serve .
# または
python -m http.server 8000   # → http://localhost:8000
```

VS Code なら拡張機能「Live Server」で右クリック →「Open with Live Server」が手軽です。

## 公開する（push で自動デプロイ）

1. GitHub にリポジトリを作成して push
2. Cloudflare Pages または Vercel でこのリポジトリを連携
   - ビルド設定：フレームワークなし／ビルドコマンドなし／出力ディレクトリ `/`（ルート）
3. 以降は `git push` するだけで自動的に公開が更新されます

独自ドメイン（例：`shari-neputa.jp`）を取得した場合は、Pages/Vercel 側のドメイン設定で割り当てます。

## 毎年の更新ポイント

- 開催回・年・日程（`index.html` の hero と schedule）
- スケジュール（慰霊祭・ねぷたフェスティバル・物産展の日時／会場）
- 運行経路図（`images/routemap.jpg` を差し替え）
- 運行団体（`#groups` のカード／参加日バッジ／「○年連続出陣」の年数）
- ポスター画像（`images/poster.jpg` を差し替え）

## 公開前に埋める「仮」項目

- フッターの電話・メール・Instagram の URL
- 各団体の「00年連続出陣」を実数に
- 技能士太鼓の参加日（暫定で両日）
- 名称（しれとこ斜里ねぷた／知床しゃりねぷた）と主催表記の最終確定

主催：友好都市 弘前ねぷた斜里保存会／協賛：しれとこ夏まつり実行委員会
連絡先：斜里町役場 TEL 0152-23-3131
