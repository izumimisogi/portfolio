# みそぎのポートフォリオ：GitHub Pages 配置版

版：0.4.1 ／ 作成：2026年12月1日（日本時間）

03・09・06の統合サンプルをトップとし、画像軽量化ツールの詳細ページにつないだ静的サイトです。HTML・CSSだけで表示・移動・補足説明の開閉ができます。ビルド、Python、Django、Node.js、外部ライブラリの導入は不要です。

## 配置するファイル

ZIPを展開し、**index.htmlが見える階層の中身**を、GitHubリポジトリのルートへコピーしてください。外側のフォルダを丸ごと追加して、index.htmlを一段深く置かないようにします。

| ファイル | 役割 |
|---|---|
| index.html | 統合デザインのトップページ・3作品・担当範囲・経歴 |
| works/comic-lightweight-tool.html | 画像軽量化ツールの制作・改善事例 |
| assets/designs.css | 基本の表示・レスポンシブ・説明図 |
| assets/hybrid.css | 統合デザイン |
| assets/case-study.css | 詳細ページの表示 |
| favicon.svg | 文字マーク |
| .nojekyll | HTML・CSSをそのまま配信するための空ファイル |
| VERSION | この配置版の版番号 |
| VERIFICATION.md | この配置版について確認した範囲 |
| SHA256SUMS.txt | ファイル整合性を確認するための一覧 |
| README.md | この説明書 |

拡張子・フォルダ名・大文字小文字を維持してください。.nojekyllを.nojekyll.txtにしないでください。比較用の旧10案と編集用の原稿は、この公開用ZIPには含めていません。

## Windowsで公開する手順

1. GitHubで新規リポジトリを作成します。名前の例はportfolioです。無料プランでこの方法を使う場合はPublicを選び、READMEを追加して作成します。
2. GitHub Desktopにサインインし、File → Clone repositoryで自分のリポジトリをPCへ取得します。
3. 取得した作業フォルダに、このZIPの中身をコピーします。既存のREADMEを残したい場合は、先に別名で保管するか内容を統合してください。
4. PCでindex.htmlを開き、表示と「制作背景と改善事例を詳しく読む」、詳細ページから戻るリンクを確認します。
5. GitHub DesktopのChangesで送るファイルを確認します。Summaryに変更内容を入力し、Commit to main → Push originを実行します。初期ブランチ名がmain以外なら、そのブランチ名で読み替えてください。
6. GitHubのリポジトリでSettings → Pagesを開きます。SourceはDeploy from a branch、Branchはmain（手順5のブランチ）、Folderは/(root)にしてSaveを押します。
7. Pages設定画面に表示されるURLを開きます。反映には数分かかる場合があります。Actionsで公開処理の成功を確認できます。

リポジトリ名がportfolioなら、通常のURLは https://ユーザー名.github.io/portfolio/ という形式です。実際のURLはPages設定画面で確認してください。詳細ページはその下のworks/comic-lightweight-tool.htmlです。

## 更新方法

作業フォルダ内を編集 → 保存して表示確認 → GitHub Desktopで変更を確認 → Commit → Push originの順で更新します。Pages設定のやり直しは通常不要です。複数のPCで作業する場合は、編集前に他のPCからの変更を取得してください。

READMEだけの編集は本文に反映されません。自己紹介・作品・経歴はindex.html、画像軽量化ツールの説明はworks/comic-lightweight-tool.htmlで編集します。

## 表示・リンクで困った場合

- 404：リポジトリ直下のindex.htmlと、Pagesのブランチ・/(root)設定を確認します。
- CSSが当たらない：assetsフォルダとCSS3ファイルが送信されているか、名前が一致するかを確認します。
- 詳細ページが開かない：worksフォルダごと配置されているかを確認します。
- PCでは動くが公開後に崩れる：相対パスと大文字小文字を確認します。末尾が/portfolio/でも動くよう、サイト内のリンクは相対パスにしています。

## 内容と公開範囲

公開後のサイトとPublicリポジトリのファイルは、第三者が閲覧できます。現在の所有者限定サンプルの閲覧制限が、このZIPに引き継がれるわけではありません。

HTMLにはnoindex,nofollowを残しています。検索エンジンへの掲載を控えるための指定で、アクセス制限ではありません。検索対象にしたい場合は、2つのHTML内のrobotsメタタグを編集してください。

本文は確認済みの経歴・制作記録をもとにしています。本人とAIの担当、個人利用と企業導入、当時のアプリ検証と今回のWebページ検証を区別しています。動画ツールv2は候補版として記載しています。

図はCSSによる説明図で、実際のアプリ画面ではありません。実画面・操作動画、容量削減率等の追加測定は今後の補充項目です。連絡先は未指定のため掲載していません。

各アプリのソース・実行ファイル、私有画像、ダミーデータ、社内資料、編集メモ、認証情報は含みません。各アプリのダウンロード機能や、Djangoアプリを実行する機能はありません。

## 公式資料

- GitHub Pagesの作成：https://docs.github.com/ja/pages/getting-started-with-github-pages/creating-a-github-pages-site
- 公開元の設定：https://docs.github.com/ja/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site
- GitHub Desktop：https://github.com/apps/desktop

この配布版をGitHubへ送信したり、既存サイトの共有設定を変更したりする操作は含まれません。配置用ファイルの提供です。
