# ふうた｜動画編集ポートフォリオ

動画編集者「ふうた」のポートフォリオサイト。クラウドワークス・ランサーズでの案件応募時に、サンプルURLとして提示する用途の静的サイトです。

- フレームワーク不要の静的サイト（`index.html` + `style.css` + `script.js`）
- 外部ライブラリ不使用（Webフォントのみ Google Fonts を読み込み）
- レスポンシブ対応・スマホ表示対応
- 文字コード UTF-8

## ファイル構成

```
portfolio/
├── index.html         … 本体（1ページ構成）
├── style.css          … スタイル
├── script.js          … スクロール表示・ヘッダー挙動（軽量JS）
├── README.md          … このファイル
├── .gitignore
└── assets/
    ├── sample-demo-30s.mp4          … 縦型30秒・AI動画実演サンプル
    ├── business-sample-google.mp4   … 横型75秒・ビジネス解説サンプル
    ├── poster-demo.jpg              … 縦型動画のポスター画像（ffmpegで切り出し）
    └── poster-business.jpg          … 横型動画のポスター画像（ffmpegで切り出し）
```

## ローカルでの確認方法

`index.html` をブラウザで直接開くだけでも表示できます。
動画の `preload` 挙動などを実環境に近づけたい場合は、簡易サーバー経由での確認を推奨します。

```bash
# Python がある場合
python -m http.server 8000
# → http://localhost:8000 を開く
```

## 公開（デプロイ）方法

いずれの方法でも、このフォルダ一式（`assets` の動画・画像を含む）をそのまま公開します。
ビルド作業は不要です。

### 選択肢A：GitHub Pages（無料・手軽）

1. GitHub に新規リポジトリを作成し、このフォルダの内容を push する。
2. リポジトリの **Settings → Pages** を開く。
3. **Build and deployment** の Source を「Deploy from a branch」にし、ブランチを `main`（フォルダは `/root`）に設定して保存。
4. 数十秒〜数分で `https://<ユーザー名>.github.io/<リポジトリ名>/` に公開される。

> 動画ファイルもリポジトリに含めているため、別途アップロードは不要です。

### 選択肢B：Netlify（ドラッグ&ドロップで最速）

1. [app.netlify.com](https://app.netlify.com/) にログイン。
2. **Add new site → Deploy manually** を開き、この `portfolio` フォルダをドラッグ&ドロップ。
3. 自動で `https://<ランダム名>.netlify.app` に公開される（後からサイト名・独自ドメインに変更可）。

### 選択肢C：Cloudflare Pages

1. [dash.cloudflare.com](https://dash.cloudflare.com/) → **Workers & Pages → Create → Pages**。
2. GitHub 連携でリポジトリを選ぶ（または「Direct Upload」でフォルダをアップロード）。
3. ビルド設定は不要（Framework preset: なし、Build command: 空、Output: ルート）。
4. `https://<プロジェクト名>.pages.dev` に公開される。

## 公開前の差し替え（TODO）

お問い合わせボタンのリンクはプレースホルダ（`href="#"`）です。
`index.html` 内の以下のコメント箇所を、実際のURLに差し替えてください。

```html
<!-- TODO: 公開前に href="#" を実際のクラウドワークスのプロフィールURLに差し替える -->
<!-- TODO: 公開前に href="#" を実際のランサーズのプロフィールURLに差し替える -->
```

また、料金セクション（`#pricing`）の金額・本数は**たたき台の目安**です。
各プランには「内容によりご相談ください」と添えていますが、公開前に実際の提供内容へ調整してください。

## ポスター画像の再生成（任意）

動画の表紙画像を差し替えたい場合は、ffmpeg で任意のフレームを切り出せます。

```bash
ffmpeg -y -ss 2 -i assets/sample-demo-30s.mp4 -frames:v 1 -q:v 3 assets/poster-demo.jpg
ffmpeg -y -ss 5 -i assets/business-sample-google.mp4 -frames:v 1 -q:v 3 assets/poster-business.jpg
```

## 備考

- 掲載動画はすべて個人制作のサンプルです（守秘義務により実案件は非掲載）。
- 経験年数・実績数などの事実でない数値、実在企業名・ロゴは使用していません。
