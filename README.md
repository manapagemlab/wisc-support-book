# WISC 特性サポートブック

WISC-IV・WISC-Vの検査結果をもとに、家庭や学校で使いやすい関わり方、声かけ、避けたい言葉、活動案を確認できる静的HTMLツールです。

画面上の指標名は、どちらの検査を受けた人にも分かりやすいように以下の表記で統一しています。

- 言語理解(VCI)
- 視空間(VSI)
- 流動性推理(FRI)
- ワーキングメモリ(WMI)
- 処理速度(PSI)

## 使い方

1. `index.html` をブラウザで開きます。
2. 検査結果票にある指標得点を入力します。
3. 各タブを開き、支援の方向性や具体例を確認します。

入力内容はブラウザの `localStorage` に保存されます。

## Vercelで公開する

このリポジトリはNext.js App Router構成です。GitHubにpushすると、Vercel連携済みプロジェクトで自動デプロイできます。

## Analytics

Vercel Web Analytics 用に `@vercel/analytics` を追加し、`app/layout.tsx` で `@vercel/analytics/next` から `Analytics` コンポーネントを読み込んでいます。

```tsx
{children}
<Analytics />
```

## 開発

```bash
npm install
npm run build
```

## 注意

このツールは家庭や学校での関わり方のヒントを整理する補助ツールです。診断、医学的判断、専門家による検査結果の解釈の代替ではありません。
