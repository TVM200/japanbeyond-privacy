# japanbeyond-privacy

JapanBeyondHARU / eBay Shipping Policy Tool の Privacy Policy 静的ページです。eBay OAuth の RuName 設定（Privacy Policy URL）用です。

このサイトに Client ID、Client Secret、トークン、`.env` の値は置きません。

## GitHub Pages で公開する

eBay が認可画面から開けるよう、**公開リポジトリ**として出します。送料ツール本体のリポジトリが非公開なら、このフォルダだけ別リポジトリにするのが確実です。

### 1. 公開リポジトリを作る

1. GitHub にサインインする
2. **New repository** で `japanbeyond-privacy` を作る
3. **Public** にする
4. README の自動作成は不要（このフォルダのファイルを使う）

### 2. このフォルダの内容をリポジトリのルートに置く

GitHub 上のリポジトリルートに `privacy-policy.html` がある状態にします。

```bash
cd japanbeyond-privacy
git init
git add privacy-policy.html README.md
git commit -m "Add privacy policy page for eBay OAuth RuName"
git branch -M main
git remote add origin https://github.com/YOUR_GITHUB_USERNAME/japanbeyond-privacy.git
git push -u origin main
```

`YOUR_GITHUB_USERNAME` は実際の GitHub ユーザー名（または Organization 名）に置き換えてください。

### 3. Pages を有効にする

1. GitHub の `japanbeyond-privacy` リポジトリを開く
2. **Settings** → **Pages**
3. **Build and deployment** → **Source**: Deploy from a branch
4. **Branch**: `main`、フォルダ: `/ (root)`
5. **Save** する

数分待つと公開されます。

### 4. Privacy Policy URL を確認する

公開 URL:

```text
https://YOUR_GITHUB_USERNAME.github.io/japanbeyond-privacy/privacy-policy.html
```

ブラウザで開き、ページが表示されることを確認してください。

### 5. eBay RuName に貼る

eBay Developer Portal の **Get a Token from eBay via Your Application** で:

- **Privacy Policy URL** に上記 URL を貼る
- **Auth Accepted URL** / **Auth Declined URL** はローカルツール側（例: `http://localhost:8765/callback`）

Organization の GitHub Pages を使う場合、URL のホスト名は `YOUR_ORG.github.io` になります。
