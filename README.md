# yoshi-1-1.github.io

Yoshitaka Machida (`@yoshi-1-1`) の個人ポートフォリオサイトです。  
GitHub Pages（`https://yoshi-1-1.github.io/`）のルートディレクトリ（`/`）からビルド手順なしで直接配信できる、1ページ完結の静的サイトとして設計しています。

## 設計方針（Subtractive Design / 引き算の設計）

- **依存ゼロ・ビルド不要:** DB・SPAフレームワーク・バンドラ・外部JSライブラリを一切使用せず、セマンティックHTML5・軽量カスタムCSS変数・最小限のVanilla JS・インラインSVGのみで構築しています。
- **30秒で把握できるドキュメント構造:** クラウドインフラ・データセンター・防災テック領域の採用担当者や現場エンジニアが、課題定義・設計判断・アーキテクチャ・実装実績を縦スクロールで素早く追えるテックドキュメント調UIを採用しています。
- **セキュリティ・プライバシー徹底:** Publicリポジトリで直接配信される前提のもと、APIキー・トークン・メールアドレス（`mailto:` 含む）・住所・電話番号などの機密・個人情報は一切記載せず、公開プロフィールリンクのみに集約しています。

## ディレクトリ構成

```text
yoshi-1-1.github.io/
├── index.html          # メインページ（セマンティックHTML5 / CSS変数 / インラインSVG / Vanilla JS）
├── assets/
│   └── favicon.svg     # ターミナルプロンプト風の軽量SVGファビコン
└── README.md           # リポジトリ概要・設計方針・ローカル確認手順
```

## 外部リンクの更新方法（`SITE_LINKS`）

GitHub・Qiita・note・X (Twitter) などの外部URLは、[index.html](./index.html) 内の単一オブジェクト `SITE_LINKS` で一元管理しています。

```javascript
const SITE_LINKS = {
  github: "https://github.com/yoshi-1-1",
  wildfireAlert: "https://github.com/yoshi-1-1/wildfire-alert",
  bousaiTechRadar: "https://github.com/yoshi-1-1/bousai-tech-radar",
  qiita: "#", // 例: "https://qiita.com/yoshi-1-1"
  note: "https://note.com/9good9",
  x: "#"      // 例: "https://x.com/your_handle"
};
```

- プレースホルダー（`"#"`) を実URL（`https://...`）に書き換えるだけで、ヘッダーアイコン・Hero CTAボタン・技術発信カードすべてに自動反映され、ステータス表示も `COMING SOON` から `LIVE` へ切り替わります。

## ローカル確認手順

ビルド不要のため、任意の簡易HTTPサーバーで即座に確認できます。

### Python 3 を使用する場合

```bash
python3 -m http.server 8000
```

ブラウザで `http://localhost:8000` を開いて表示・レスポンシブ挙動・リンク設定を確認してください。

### Node.js を使用する場合

```bash
npx --yes serve .
```

## GitHub Pages 公開手順

1. GitHub上で `yoshi-1-1.github.io` リポジトリを作成（または既存リポジトリへプッシュ）します。
2. リポジトリの **Settings → Pages** を開き、**Source** を `Deploy from a branch`、**Branch** を `main` / `/ (root)` に設定します。
3. 数分後、`https://yoshi-1-1.github.io/` から公開されます。
