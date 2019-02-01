ScalaMatsuri 2019のWebサイト wikiへようこそ！

ScalaMatsuri 2019のWebサイトは、このrepositoryのGitHub pagesでホストしています。

## 構成
### CFP関連
`_candidates_ja/` ... プロポーザルの日本語版ディレクトリです。各プロポーザルにつき、yamlファイルをおきます。

`_candidates_en/` ... プロポーザルの英語版ディレクトリです。各プロポーザルにつき、yamlファイルをおきます。

#### markdownファイルの命名規則
`英語表示名_INDEX.md`

例えば、TaisukeOeの１つ目のプロポーザルは、 `TaisukeOe_1.md` になります。

#### markdownファイルのフォーマット
[README](https://github.com/scalajp/2019.scalamatsuri.org#%E3%82%BB%E3%83%83%E3%82%B7%E3%83%A7%E3%83%B3%E5%BF%9C%E5%8B%9F%E3%83%9A%E3%83%BC%E3%82%B8%E3%81%AE%E8%BF%BD%E5%8A%A0%E6%96%B9%E6%B3%95)参照

## その他
TODO

## プロポーザル掲載の流れ

1. GoogleForm（日・英）からプロポーザルを送信する。
2. Zapierにより`scalajp/2019.scalamatsuri.org`に、日本語版と英語版の2つissueが起票される。
3. プロポーザルの記載言語のissueについて、本文に記載されているyamlの書式を整えてPullRequest化する。
4. プロポーザルの記載言語『ではない方の』issueについては、issue本文にその言語で本文が記載されている場合はyamlの書式を整えてPullRequest化する。本文が記載されてない場合は翻訳し、PullRequest化する。
5. 3,4のPullRequestについて順次レビューされ、コメントがついたりします。
  日本語のプロポーザルの英語版issueについては、 `@sandy` に`Please review`と書くとネイティブチェックしてもらえます。
6. レビューが終わり次第、mergeされます。