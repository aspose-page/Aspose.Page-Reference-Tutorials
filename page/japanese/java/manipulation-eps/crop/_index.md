---
date: 2026-12-25
description: Aspose.Page を使用して Java で EPS ファイルをトリミングし、EPS ファイルサイズを削減する方法を学びます。ステップバイステップのガイドで、EPS
  のトリミング方法、EPS 画像のトリミング、EPS ファイルのトリム方法を示します。
images:
- /java/manipulation-eps/crop/og-image.png
keywords:
- reduce eps file size
- crop eps java
- Aspose.Page Java
- EPS cropping Java
lastmod: 2026-12-25
linktitle: JavaでEPSファイルをトリミング
og_description: Aspose.Page を使用して Java で EPS ファイルをトリミングし、EPS ファイルサイズを削減する方法を学びます。このガイドでは、正確なコードを順に解説し、トリミングが重要な理由を説明し、大きなグラフィックを効率的に扱うためのヒントを紹介します。
og_image_alt: 'Guide: cropping EPS files in Java to reduce EPS file size with Aspose.Page'
og_title: JavaでEPSファイルをトリミングしてEPSファイルサイズを削減する方法
schemas:
- author: Aspose
  dateModified: '2026-12-25'
  description: Learn how to reduce EPS file size by cropping EPS files in Java using
    Aspose.Page – a step‑by‑step guide that shows how to crop eps, crop eps image
    and trim eps file.
  headline: How to crop EPS files in Java to reduce EPS file size
  type: TechArticle
- description: Learn how to reduce EPS file size by cropping EPS files in Java using
    Aspose.Page – a step‑by‑step guide that shows how to crop eps, crop eps image
    and trim eps file.
  name: How to crop EPS files in Java to reduce EPS file size
  steps:
  - name: set document directory and input stream
    text: Here we point the code to the folder that holds our source EPS file and
      open a stream for reading it.
  - name: initialize PsDocument object
    text: The `PsDocument` class represents an EPS file in memory, allowing you to
      read and modify its properties. The object gives you access to the original
      bounding box and other metadata.
  - name: extract initial bounding box
    text: Extracting the original bounding box gives you the coordinates of the current
      visible area – handy for deciding how much you need to trim.
  - name: create output stream
    text: We open a stream where the cropped EPS will be written.
  - name: define new bounding box and crop
    text: The `cropEps` method trims the document to a new bounding box and writes
      the result to `output_crop.eps`. Provide the four coordinates (lower‑left x,
      lower‑left y, upper‑right x, upper‑right y) that define the area you want to
      keep. The method performs the cropping and writes the result to `output_crop.eps`.
  type: HowTo
- questions:
  - answer: Yes, Aspose.Page works with Java 8 and any later version.
    question: Is Aspose.Page compatible with Java 8?
  - answer: Absolutely. A commercial license is required for production deployments.
      You can obtain one [Aspose purchase page](https://purchase.aspose.com/buy).
    question: Can I use Aspose.Page for commercial projects?
  - answer: Visit the official [Aspose.Page forum](https://forum.aspose.com/c/page/39)
      for discussions, code samples, and troubleshooting tips.
    question: Where can I find additional resources and community support?
  - answer: Yes, you can download a free trial of Aspose.Page from the releases page
      [Aspose.Page releases page](https://releases.aspose.com/).
    question: Is there a free trial available for testing?
  - answer: A temporary license can be requested from the licensing portal [temporary
      license request page](https://purchase.aspose.com/temporary-license/).
    question: How do I obtain a temporary license for short‑term evaluation?
  type: FAQPage
second_title: Aspose.Page Java API
tags:
- reduce eps file size
- Aspose.Page
- Java EPS processing
- crop EPS
title: JavaでEPSファイルをトリミングしてEPSファイルサイズを削減する方法
url: /ja/java/manipulation-eps/crop/
weight: 10
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# JavaでEPSファイルをトリミングしてサイズを削減する方法

## はじめに
Javaアプリケーションでプログラム的に**EPSをトリミング**し、**EPSファイルサイズを削減**したい場合は、ここが適切な場所です。このチュートリアルでは、強力な Aspose.Page for Java ライブラリを使用して EPS 画像をトリミングする全プロセスを解説します。ガイドの最後までに、なぜ EPS のトリミングが重要かを理解し、必要なコードを確認し、独自のプロジェクトにソリューションを統合できるようになります。

## クイック回答
- **JavaでEPSトリミングを処理するライブラリは何ですか？** Aspose.Page for Java.  
- **基本的なトリミングの実装にどれくらい時間がかかりますか？** 約5〜10分です。  
- **開発にライセンスは必要ですか？** 無料トライアルで評価できますが、製品版には商用ライセンスが必要です。  
- **サポートされているJavaバージョンは？** Java 8以降です。  
- **任意のカスタムバウンディングボックスを定義できますか？** はい、必要な座標を指定します。  
- **どの程度サイズ削減が期待できますか？** 余分な余白をトリミングすると、最大で30 %小さくなります。  
- **Aspose.Pageは大きなEPSファイルを処理できますか？** はい、ファイル全体をメモリに読み込まずに最大500 MBのドキュメントを処理できます。

## EPSトリミングとは何か、なぜ使用するのか
**EPSトリミングは、EPSファイルの表示領域を定義する新しいバウンディングボックスを作成します。** これにより未使用の余白が削除され、実際に必要なグラフィック領域が分離されます。バウンディングボックスを再定義することで、直接**EPSファイルサイズを削減**でき、下流の処理が高速化し、ストレージコストが低減し、低消費電力デバイスでのレンダリング性能が向上します。

## なぜEPSファイルをトリミングするのか
EPSファイルをトリミングすると、**最大30 %ファイルサイズを縮小**でき、余分な余白を排除し、バッチ処理パイプライン向けにグラフィックを標準化できます。特に、数十個のEPSアセットを単一のPDFに埋め込む場合や、印刷用ドキュメントを生成する場合、帯域幅が制限されたモバイルクライアントにグラフィックを配信する場合に有用です。

## なぜAspose.PageをEPSトリミングに使用するのか
Aspose.Page for Java は、**30以上のベクターおよびラスタ形式**（EPS、PDF、SVG、AI など）をサポートし、**500 MB**までのファイルをドキュメント全体をメモリに読み込まずに処理できます。このライブラリは、Windows、Linux、macOS で動作する単一の流暢な API を提供し、クロスプラットフォームのエンタープライズソリューションに信頼できる選択肢となります。

## 前提条件
- **Aspose.Page for Java** ライブラリがインストールされていること – 公式ページ [Aspose.Page for Java release page](https://releases.aspose.com/page/java/) からダウンロードしてください。  
- **Java Development Kit (JDK)** 8 以上がマシンにインストールされていること。  
- **フォルダー** を用意し、入力 EPS (`input.eps`) とトリミング後のファイル (`output_crop.eps`) を保存できるようにします。  
- オプション: 本番環境でコードを実行する場合は、有効な Aspose.Page ライセンスファイルが必要です。

## パッケージのインポート
まず、必要な Java クラスをインポートします。このスニペットは元のチュートリアルと全く同じです:

```java
import java.io.FileInputStream;
import java.io.FileOutputStream;
import com.aspose.eps.PsDocument;
```

## JavaでEPS画像をトリミングする方法
ソース EPS を読み込み、新しいバウンディングボックスを定義し、トリミング API を呼び出します – 全体の操作は5つの簡潔なステップで完了します。以下のメソッドは EPS を読み取り、不要な余白をトリミングし、トリミング結果を新しいファイルに書き出します。元のベクタ品質はそのまま保持されます。

## JavaでEPSをトリミングしてEPSファイルサイズを削減する方法は？
EPS を読み込み、元のバウンディングボックスを抽出し、空白の余白を除外したよりタイトなボックスを定義し、`cropEps` を呼び出すことでファイルサイズを削減します。API は表示領域のみを書き換えるため、出力ファイルは描画コマンドが少なくヘッダーも小さくなり、目に見えて軽量なファイルになります。

### 手順 1: ドキュメントディレクトリと入力ストリームの設定
```java
// The path to the documents directory.
String dataDir = "Your Document Directory";
// Create an input stream for EPS file
FileInputStream inputEpsStream = new FileInputStream(dataDir + "input.eps");
```
ここでは、ソース EPS ファイルが格納されたフォルダーをコードで指定し、読み取り用ストリームを開きます。

### 手順 2: PsDocument オブジェクトの初期化
`PsDocument` クラスはメモリ上の EPS ファイルを表し、そのプロパティの読み取りと変更が可能です。  
```java
// Initialize PsDocument object with input stream
PsDocument doc = new PsDocument(inputEpsStream);
```
このオブジェクトを通じて、元のバウンディングボックスやその他のメタデータにアクセスできます。

### 手順 3: 初期バウンディングボックスの抽出
```java
// Get initial bounding box of EPS image
int[] initialBoundingBox = doc.extractEpsBoundingBox();
```
元のバウンディングボックスを抽出すると、現在の表示領域の座標が得られます – どれだけトリミングするかを決めるのに便利です。

### 手順 4: 出力ストリームの作成
```java
// Create output stream for PostScript document
FileOutputStream outputEpsStream = new FileOutputStream(dataDir + "output_crop.eps");
```
トリミングされた EPS が書き込まれるストリームを開きます。

### 手順 5: 新しいバウンディングボックスの定義とトリミング
`cropEps` は、ドキュメントを新しいバウンディングボックスにトリミングし、結果を出力ストリームに書き込むメソッドです。  
```java
// Create new bounding box
float[] newBoundingBox = new float[] { 260, 300, 480, 432 };
// Crop EPS image and save to the output stream
doc.cropEps(outputEpsStream, newBoundingBox);
```
保持したい領域を定義する4つの座標（左下 x、左下 y、右上 x、右上 y）を指定します。このメソッドがトリミングを実行し、結果を `output_crop.eps` に書き込みます。

## よくある問題と解決策
- **座標が正しくない:** EPS はポイント（1/72 インチ）を使用します。トリミングがずれている場合は、単位変換を再確認してください。  
- **ファイルが見つからないエラー:** `dataDir` が適切なパス区切り文字（`/` または `\`）で終わっていることを確認してください。  
- **ライセンス例外:** 有効なライセンスなしでコードを実行すると、出力に透かしが付く可能性があります。本番使用前に一時または永続ライセンスを適用してください。  
- **大容量ファイルのメモリ使用量:** 200 MB を超えるファイルの場合、JVM ヒープサイズを (`-Xmx2g`) に増やして `OutOfMemoryError` を回避してください。  
- **予期しない余白:** 一部の EPS ファイルにはバウンディングボックスに影響を与える隠しコメントが含まれています。必要に応じてトリミング前に `PsDocument.getPageInfo().clearComments()` を使用してください。

## よくある質問

**Q: Aspose.PageはJava 8と互換性がありますか？**  
A: はい、Aspose.Page は Java 8 以降のすべてのバージョンで動作します。

**Q: Aspose.Pageを商用プロジェクトで使用できますか？**  
A: もちろんです。製品環境での展開には商用ライセンスが必要です。ライセンスは [Aspose purchase page](https://purchase.aspose.com/buy) から取得できます。

**Q: 追加のリソースやコミュニティサポートはどこで見つけられますか？**  
A: 公式の [Aspose.Page forum](https://forum.aspose.com/c/page/39) でディスカッション、コードサンプル、トラブルシューティングのヒントをご覧ください。

**Q: テスト用の無料トライアルはありますか？**  
A: はい、[Aspose.Page releases page](https://releases.aspose.com/) から Aspose.Page の無料トライアルをダウンロードできます。

**Q: 短期評価用の一時ライセンスはどう取得しますか？**  
A: ライセンスポータルの [temporary license request page](https://purchase.aspose.com/temporary-license/) から一時ライセンスをリクエストできます。

## 結論
これで、Aspose.Page を使用して Java で **EPSをトリミング**し、**EPSファイルサイズを削減**する方法が分かりました。カスタムバウンディングボックスを定義し `cropEps` を呼び出すだけで、不要な余白を削除したり、EPS グラフィックの特定部分を分離したりできます。このスニペットをより大規模なドキュメント処理パイプラインに組み込めば、EPS の操作を自動化し、**EPS画像をトリミング**し、**EPSファイルを削減**する作業を効率的に行えます。Aspose.Page の豊富なフォーマットサポートと高性能エンジンにより、数百ファイルのバッチ処理でも速度や品質を犠牲にせずに対応できます。

---

**最終更新:** 2026-12-25  
**テスト環境:** Aspose.Page for Java 24.11  
**作者:** Aspose

## 関連チュートリアル

- [JavaでAspose.Pageを使用してEPSファイルのサイズ変更方法](/page/java/manipulation-eps/resize/)
- [Aspose.Page JavaでEPSをPNGに変換（メータードライセンス）](/page/java/license-management/set-metered-license/)
- [Aspose Page Java チュートリアル – EPSファイルにXMPメタデータを追加](/page/java/xmp-metadata-manipulation/add-metadata/)

{{< blocks/products/pf/backtop-button >}}

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}