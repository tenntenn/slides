---
presentationID: 1_us4g12ekRDX3nWVODI_GT-HQjpAMpRfs-CyhT3wEmA
breaks: true
title: 生成AI時代のGoの学習について
---

# 生成AI時代のGoの学習について
## golang.tokyo#40<br>Takuya Ueda / @tenntenn<br>Newmo, Inc.<br>Slides: [tenn.in/golangtokyo40](https://tenn.in/golangtokyo40) 

<!--
-->

---

<!-- {"layout": "自己紹介"} -->

# 自己紹介
## 登壇者

---

# 生成AI時代の開発

* Claude Codeなどを使った開発
  * 生成AIにお願いすればある程度のコードは書ける
* コーディングよりレビューがメイン
  * 生成AIおよび他者のコードをレビュー
  * あんまり楽しくはない

---

# Goを学び続ける意味

* プログラミング言語のアップデートは止まらない
* 知識がないと見えるものが違う
  * [同じ5行のコードが全く違って見える12の瞬間、なぜ私たちは学ぶのか？](https://zenn.dev/coconala/articles/reasons-for-continuing-to-learn)
* しかし、ずっとそうなのかは誰も分からない
  * Goのコードは生成されたもの
  * 品質やコード自体に興味を持つ人は減るのかも

---

# Goがこれまで築き上げたもの

* 言語というより開発プラットフォーム
  * gofmtやgo vet、goplsなどのツール群
* セキュアなエコシステム
  * Module Proxyや脆弱性DB

---

# Goは生成AI時代についていけるのか？

* Model Context Protocol (MCP)
  * [MCP公式のGo SDK](https://github.com/modelcontextprotocol/go-sdk)
  * goplsのMCPサーバ化
* コードの最新化
  * [modernize](https://pkg.go.dev/golang.org/x/tools/gopls/internal/analysis/modernize)
  * [x/tools/go/analysis/passes/gofix](https://pkg.go.dev/golang.org/x/tools/go/analysis/passes/gofix)
  * コミュニティ全体を最新化
  * 生成AIがまたそれを学習する

---

# しばらくは知識が生かされる場面

* 新しいコードベースを作る
  * ベースとなるコードが少ない
  * 最初の基盤が作れる知識が必要
* コードの品質の担保
  * 良いレビューをするためには知識が必要
  * 並行処理やエラー処理など
* Linterやコード生成ツールの開発
  * コードベースの劣化を防ぐ
  * 決定的にコードを生成
  * 文法だけに収まらない深い知識が必要

---

# 学ぶのならより高度に

* 体系的に学ぶ
  * 断片的ではなく
  * つまみ食いしない
* 深い知識を学ぶ
  * 単なる機能だけではなく背景も
  * 人に教えることができる知識
