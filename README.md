# 手鏡

諸家　安土桃山・江戸（日本）

この作品の、パブリックドメインの画像を集めたものです。書のお手本として見たり、臨書や研究に使ったりできます。

## 画像

| ファイル | 説明 | 作者・所蔵 | 権利 | 出典 |
|---|---|---|---|---|
| [images/01.jpg](images/01.jpg) |  | National Diet Library | Public domain | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:NDL1287789_%E6%89%8B%E9%8F%A1_%E3%80%94%E7%AC%AC%EF%BC%91%E5%B8%96%E3%80%95.%E6%BA%9D%E6%9D%90%E6%9F%B3%E6%B1%9F%E3%83%BB%E8%BF%91%E8%A1%9B%E4%BF%A1%E5%B0%B9%E3%83%BB%E6%B0%B8%E5%8E%9F%E6%B0%B8%E9%81%8B.jpg) |
| [images/02.jpg](images/02.jpg) |  | National Diet Library | Public domain | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:NDL1287780_%E6%89%8B%E9%8F%A1_%E3%80%94%E7%AC%AC%EF%BC%91%E5%B8%96%E3%80%95.%E7%83%8F%E4%B8%B8%E5%85%89%E5%BA%83%E3%83%BB%E5%A7%89%E5%B0%8F%E8%B7%AF%E5%85%AC%E6%99%AF.jpg) |
| [images/03.jpg](images/03.jpg) |  | National Diet Library | Public domain | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:NDL1287779_%E6%89%8B%E9%8F%A1_%E3%80%94%E7%AC%AC%EF%BC%91%E5%B8%96%E3%80%95.%E8%B1%8A%E8%87%A3%E7%A7%80%E5%90%89%E3%83%BB%E8%B1%8A%E8%87%A3%E7%A7%80%E9%A0%BC%E3%83%BB%E5%A2%97%E7%94%B0%E9%95%B7%E7%9B%9B%E3%83%BB%E6%B2%A2%E5%BA%B5%E5%AE%97%E5%BD%AD.jpg) |

- `images/` は元の画像の解像度のままです。台・色見本・定規の写った撮影は作品の部分を切り抜き、meta.json の rect に元の画像のどこかを書いています。`thumbs/` は幅 500px のサムネイルです。

## 法帖・書跡の面 (books/)

所蔵館の公開した画像 (PDF・写真) の面から、作品の部分を切り抜いて向きを立てたものです。meta.json の rect は元の面 (原寸) のどこを切り抜いたか、rotate は切り抜いたあとに回した向き (時計回りの度数) です。

| フォルダ | 本 | 面数 | 出典・権利 |
|---|---|---|---|
| [books/cm-w281/](books/cm-w281/) | 手鏡 (Wikimedia Commons) | 9 | [Wikimedia Commons 「NDL1287789 手鏡 〔第１帖〕.溝材柳江・近衛信尹・永原永運.jpg」 / Public domain、「NDL1287780 手鏡 〔第１帖〕.烏丸光広・姉小路公景.jpg」 / Public](https://commons.wikimedia.org/wiki/File:NDL1287789_%E6%89%8B%E9%8F%A1_%E3%80%94%E7%AC%AC%EF%BC%91%E5%B8%96%E3%80%95.%E6%BA%9D%E6%9D%90%E6%9F%B3%E6%B1%9F%E3%83%BB%E8%BF%91%E8%A1%9B%E4%BF%A1%E5%B0%B9%E3%83%BB%E6%B0%B8%E5%8E%9F%E6%B0%B8%E9%81%8B.jpg) |

- `books/<名前>/images/` は元の面の原寸から切り抜いたもの (縮めていません)、`thumbs/` は幅 500px のサムネイルです。

## 書誌 (catalog.json)

作品の題・読み・別名 (aliases: 表記ゆれや通称。墨海の作品検索はこれでも探せます)・書家と書家の読み・書体・時代・国と、伝本や拓本の公開されているページへのリンク (witnesses) です。墨海の作品ページは、ここから書誌情報を出しています。誤りがあれば issue か pull request で知らせてください。

## 書き下しと現代語訳 (kundoku.json)

本文を段落ごとに分け、原文 (gen)・書き下し (kaki)・現代語訳 (yaku) を並べたものです。墨海で書いたもので、CC0 1.0 です。状態は「下校正済み」です。誤りがあれば issue で知らせてください。

- `meta.json` に、画像ごとの出典・作者・権利・元の画像の URL をまとめています。

## 権利

画像は、出典のページでパブリックドメイン (または CC0) とされているものだけです。
このリポジトリは [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/deed.ja) です (LICENSE)。
使うときに「墨海」と、画像の所蔵先・出典を書いていただけると助かります。

## 誤りを見つけたら

別の作品の画像が入っている、字の読みや枠がずれている、権利の表示が違う、などに気づいたら、issue で知らせてください。

ほかの作品の画像は [github.com/boku-kai](https://github.com/boku-kai) にあります。
