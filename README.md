# WISC-V 特性サポートブック

WISC-Vの5つの主要指標を入力すると、家庭や学校で使いやすい関わり方、声かけ、避けたい言葉、活動案を確認できる静的HTMLツールです。

## 使い方

1. `index.html` をブラウザで開きます。
2. 言語理解、視空間、流動性推理、WMI、処理速度の指標得点を入力します。
3. 各タブを開き、支援の方向性や具体例を確認します。

入力内容はブラウザの `localStorage` に保存されます。

## GitHub Pagesで公開する

このフォルダの中身をGitHubリポジトリのルートに置き、`main` ブランチへpushすると、同梱のGitHub Actions workflowでGitHub Pagesへデプロイできます。

初回だけ、GitHubのリポジトリ設定で以下を確認してください。

- `Settings` → `Pages`
- `Build and deployment` → `Source` を `GitHub Actions` に設定

## 注意

このツールは家庭や学校での関わり方のヒントを整理する補助ツールです。診断、医学的判断、専門家による検査結果の解釈の代替ではありません。
