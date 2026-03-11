# Gemity Guide - セットアップ手順

## 📁 フォルダ構成

```
gemity-guide/
├── index.html          ← メインサイト
├── netlify.toml        ← Netlify設定
├── admin/
│   ├── index.html      ← CMS管理画面
│   └── config.yml      ← CMS設定
├── content/
│   └── articles/       ← 記事ファイル（.md）
└── images/
    └── uploads/        ← アップロード画像
```

---

## 🚀 公開手順（約15分）

### STEP 1: GitHubにアップロード

1. [github.com](https://github.com) にアクセスして無料登録
2. 右上「＋」→「New repository」をクリック
3. Repository name: `gemity-guide`
4. Public を選択 → 「Create repository」
5. ダウンロードしたこのフォルダ内のファイルをすべてアップロード

### STEP 2: Netlifyで公開

1. [netlify.com](https://netlify.com) にアクセスして無料登録（GitHubアカウントでログイン可）
2. 「Add new site」→「Import an existing project」
3. GitHubを選択 → `gemity-guide` リポジトリを選択
4. 「Deploy site」をクリック
5. 数十秒で `xxxx.netlify.app` のURLで公開完了！

### STEP 3: CMS（管理画面）を有効化

1. Netlifyダッシュボード → 「Site configuration」→「Identity」
2. 「Enable Identity」をクリック
3. 「Git Gateway」→「Enable Git Gateway」をクリック
4. 「Identity」→「Invite users」で自分のメールアドレスを招待

### STEP 4: 管理画面にアクセス

- URL: `https://あなたのサイト.netlify.app/admin`
- 招待メールのリンクからパスワード設定してログイン
- 「記事」から新しい記事を追加・編集できます！

---

## ✏️ 記事の追加方法

管理画面（/admin）にログイン後：

1. 左メニュー「記事」をクリック
2. 右上「New 記事」をクリック
3. タイトル・カテゴリ・本文を入力
4. 「Publish」をクリックで公開

記事はMarkdown形式で保存され、GitHubに自動的にコミットされます。
Netlifyが変更を検知して自動でサイトを更新します。

---

## ❓ よくある質問

**Q: 記事を下書き保存できる？**
A: はい。「Save draft」で下書き保存できます。

**Q: 画像はどこにアップロードする？**
A: 記事編集画面の「サムネイル画像」フィールドからアップロードできます。`images/uploads/` に保存されます。

**Q: 独自ドメインは使える？**
A: Netlifyの設定から独自ドメインを無料で設定できます。
