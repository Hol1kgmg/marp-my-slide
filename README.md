# marp-my-slide

[Marp](https://marp.app/) (Markdown Presentation Ecosystem) を使ったスライド作成用リポジトリ。
Markdown でスライドを記述し、VSCode の Marp 拡張機能でプレビュー・エクスポートする。

## 前提条件

[mise](https://mise.jdx.dev/) がインストールされ、シェルに統合されていること。

macOS (Homebrew):

```bash
brew install mise
```

シェル統合 (zsh):

```bash
echo 'eval "$(mise activate zsh)"' >> ~/.zshrc
source ~/.zshrc
```

## セットアップ

```bash
mise trust && mise run setup
```

gitleaks / lefthook のインストールと Git フックの設定が一括で行われます。

## スライドの作成方法

`slides/` 配下は `.gitignore` により `slides/template/` を除いて Git 管理対象外になっている。
`slides/template/` には以下の3ファイルが含まれる。

- `slides.md` — スライド本体
- `hearing.md` — ヒアリングシート(発表時間・場面・想定聴衆などの使用状況、伝えたいメッセージ)
- `outline.md` — `hearing.md` をもとにした文字ベースのスライド構成案

**`slides/template/` は直接編集しない。** 必ず複製先で作業する。新しいスライドを作成する場合は、
以下の順で進める。

1. `slides/template` ディレクトリごと `slides/` 直下に複製し、複製先のディレクトリ名をスライド名にリネームする(名前が未定の場合は仮名で複製し、後でリネームする)
2. 複製先の `hearing.md` の項目をヒアリングして埋める
3. それをもとに複製先の `outline.md` で構成案を作成し、合意を取る
4. 合意した内容をもとに複製先の `slides.md` の TODO 箇所を編集する

```bash
cp -r slides/template slides/<スライド名>
```

VSCode で Marp 拡張機能をインストールした状態で `slides.md` を開くとプレビューできる。

## テーマ

`src/theme.css` にカスタムテーマ `marp-template` が定義されている。
背景画像は `src/slide_background_00AAEB.png` を使用する。
`.vscode/settings.json` で Marp 拡張の参照テーマとして設定済み。
