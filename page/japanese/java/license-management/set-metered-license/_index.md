---
date: 2026-12-14
description: Java で Aspose.Page の eps png 変換を使用する方法、メータード ライセンスの設定方法、そして PNG ファイルを書き出す
  Java コードの効率的な書き方を学びます。
images:
- /java/license-management/set-metered-license/og-image.png
keywords:
- aspose page eps png
- set aspose license java
- write png file java
lastmod: 2026-12-14
linktitle: Java で Metered License を設定する
og_description: Aspose.Page の eps png 変換（Java）を使用すると、メータード ライセンスで EPS ファイルを高品質な PNG
  画像にレンダリングできます。ライセンス設定、変換、PNG ファイルの効率的な書き出し手順をステップバイステップでご案内します。
og_image_alt: Guide showing Aspose.Page Java converting EPS to PNG with metered license
og_title: Java で Aspose.Page の eps png 変換を使用する方法
schemas:
- author: Aspose
  dateModified: '2026-12-14'
  description: Learn how to use Aspose.Page eps png conversion in Java, configure
    a metered license, and write PNG file Java code efficiently.
  headline: How to use Aspose.Page eps png conversion in Java
  type: TechArticle
- description: Learn how to use Aspose.Page eps png conversion in Java, configure
    a metered license, and write PNG file Java code efficiently.
  name: How to use Aspose.Page eps png conversion in Java
  steps:
  - name: initialize document and image format
    text: First, set the metered keys and define the output format (PNG). This establishes
      the foundation for the conversion. The `MeteredLicense` class stores your public
      and private keys, while `ImageSaveOptions` tells Aspose.Page to produce PNG
      output.
  - name: initialize PostScript input stream
    text: Open the EPS file you want to convert. The stream feeds the document into
      Aspose.Page. The `FileInputStream` reads the EPS file from disk, allowing the
      `Document` constructor to parse the PostScript data. `Document` represents the
      loaded EPS/PostScript file and provides rendering capabilities.
  - name: check document license
    text: Always verify that the metered license was applied correctly before processing.
      The `isLicensed()` method returns `true` only when the supplied keys are valid,
      preventing accidental usage of an unlicensed library.
  - name: initialize options and image device
    text: Create the options object that controls conversion settings and the device
      that will receive the rendered image. `ImageDevice` captures the rasterized
      output in memory, while `ImageSaveOptions` lets you tweak DPI, compression level,
      and color depth.
  - name: save EPS file as image
    text: This is the core **save EPS as PNG** call. The document is rendered into
      the image device using the options we configured. The `document.save(device,
      options)` method performs the rasterization in a single step.
  - name: get and save image bytes
    text: Extract the PNG bytes from the device and write them to a file on disk.
      This step demonstrates how to **write PNG file Java** safely. `Files.write(Paths.get("output.png"),
      device.getImagesBytes()[0])` persists the image without additional libraries.
  type: HowTo
- questions:
  - answer: Log into your Aspose account, navigate to the **Metered License** section,
      and copy the generated public and private keys.
    question: How do I obtain metered public and private keys?
  - answer: Aspose.Page offers a free trial with full functionality; production use
      requires a paid license. Download the trial [Aspose trial download page](https://releases.aspose.com/).
    question: Is the Aspose.Page library free?
  - answer: Yes, a commercial license permits deployment in production environments.
      Purchase a license [Aspose purchase page](https://purchase.aspose.com/buy).
    question: Can I use Aspose.Page for commercial projects?
  - answer: The full API reference is available [Aspose.Page Java API reference](https://reference.aspose.com/page/java/).
    question: Where can I find additional documentation?
  - answer: Temporary licenses are provided through the Aspose portal [Aspose temporary
      license page](https://purchase.aspose.com/temporary-license/).
    question: How can I get a temporary license for evaluation?
  type: FAQPage
second_title: Aspose.Page Java API
tags:
- aspose.page
- java image conversion
- metered licensing
title: Java で Aspose.Page の eps png 変換を使用する方法
url: /ja/java/license-management/set-metered-license/
weight: 10
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# JavaでAspose.PageのEPSからPNGへの変換を使用する方法

## はじめに
Javaアプリケーションでライセンスをシンプルに保ちながら **EPSをPNGとして保存** したい場合、ここが適切な場所です。このチュートリアルでは、Aspose.Page の **メーター制ライセンス** の設定、EPS（Encapsulated PostScript）ファイルの読み込み、そして PNG 画像への変換手順を説明します。最後まで読むと、**EPSを効率的にPNGにレンダリング** する方法と、**JavaでPNGファイルを書き込む** コードを本番環境で信頼して使用できる方法が理解できます。

## クイック回答
- **「EPSをPNGとして保存」とは何か**？ ベクターベースの EPS ファイルをラスタ画像の PNG に変換し、透過性とロスレス圧縮を保持します。  
- **なぜメーター制ライセンスを使用するのか？** 処理したページ数分だけ支払うので、変動するワークロードに最適です。  
- **インターネット接続は必要ですか？** いいえ、メーターキーは JVM 上でローカルに検証されます。  
- **必要な Java バージョンは？** Java 8 以上が完全にサポートされています。  
- **セットアップにどれくらい時間がかかりますか？** 基本的な実装でおおよそ 10 分です。

## 「EPSをPNGに保存する」とは何ですか？
EPS を PNG に保存することは、ベクターベースの Encapsulated PostScript ドキュメントをラスタ PNG 画像に変換し、透過性を保持しつつロスレス圧縮を提供することです。この変換は、Web 用のグラフィック、サムネイル、または PostScript インタプリタを必要とせずに任意のブラウザで表示できる印刷プレビューが必要な場合に便利です。

## なぜAspose.PageでEPSをPNGにレンダリングするのか？
Aspose.Page は、純粋な Java API を提供し、EPS ファイルを高忠実度でラスタライズし、**50 以上** の出力フォーマットをサポート、さらにメーター制ライセンスにより変換した分だけ支払う仕組みです。このライブラリは、ファイル全体をメモリに読み込むことなく **数百ページ** のドキュメントを処理でき、JVM をサポートする任意のプラットフォームで高速かつ正確なレンダリングを実現します。

## 前提条件
- 基本的な Java 開発経験。  
- The Aspose.Page library downloaded from [Aspose.Page Java ダウンロードページ](https://releases.aspose.com/page/java/)。  
- Aspose アカウントから取得したメーター制の公開キーとプライベートキーのペア。  

## パッケージのインポート
`import` 文は必要なクラスをスコープに持ち込みます。このブロックは示された通りに保持しないとコードがコンパイルできません。

`java.io` クラスはファイルストリームを処理し、Aspose.Page クラスはライセンス管理、ドキュメントの読み込み、画像レンダリングを担当します。

```java
import java.io.FileInputStream;
import java.io.FileOutputStream;
import java.io.IOException;
import com.aspose.eps.ImageFormat;
import com.aspose.eps.PsDocument;
import com.aspose.eps.device.ImageSaveOptions;
```

## Aspose.Page Javaを使用してEPSをPNGとして保存する方法は？
EPS ファイルを読み込み、メーター制ライセンスを適用し、PNG 用に `ImageSaveOptions` を設定し、ドキュメントを `ImageDevice` にレンダリングし、最後に生成されたバイト配列をディスクに書き込みます。この手順で **EPS を PNG として保存** のワークフローが数行の Java コードで完了します。

### 直接回答
EPS ファイルを読み込み、`MeteredLicense.setMeteredKey(publicKey, privateKey)` でメーター制ライセンスを設定し、`SaveFormat.Png` を使用して `ImageSaveOptions` を構成し、`document.save(device, options)` でレンダリングし、`device.getImagesBytes()` の最初の要素を `Files.write` を使って `.png` ファイルに書き込みます。標準的な 1 ページの EPS ファイルでは、全工程が 1 秒未満で完了します。

### ステップ1：ドキュメントと画像フォーマットの初期化
まず、メーターキーを設定し、出力フォーマット（PNG）を定義します。これが変換の基盤となります。

**Definition anchor:** `MeteredLicense` クラスはメーター制ライセンス用の公開キーとプライベートキーを保持します。  
**Definition anchor:** `ImageSaveOptions` は Aspose.Page に生成するラスタ形式を指示し、DPI、圧縮、色深度を細かく調整できるようにします。

```java
// set metered public and private keys
com.aspose.page.Metered metered = new com.aspose.page.Metered();
// Access the setMeteredKey property and pass public and private keys as parameters
metered.setMeteredKey(
    "<type public key here>",
    "<type private key here>");
// The path to the documents directory.
String dataDir = "Your Document Directory";
ImageFormat imageFormat = ImageFormat.PNG;
```

### ステップ2：PostScript入力ストリームの初期化
変換したい EPS ファイルを開きます。ストリームはドキュメントを Aspose.Page に供給します。

**Definition anchor:** `FileInputStream` はディスク上の EPS ファイルを読み取り、`Document` コンストラクタが PostScript データを解析できるようにします。`Document` は読み込まれた EPS/PostScript ファイルを表し、レンダリング機能を提供します。

```java
// Initialize PostScript input stream
FileInputStream psStream = new FileInputStream(dataDir + "input.ps");
PsDocument document = new PsDocument(psStream);
```

### ステップ3：ドキュメントライセンスの確認
処理を開始する前に、メーター制ライセンスが正しく適用されていることを必ず確認してください。

**Definition anchor:** `isLicensed()` は提供されたキーが有効な場合にのみ `true` を返し、未ライセンスのライブラリ使用を防止します。

```java
// Check if the document is licensed
if (document.isLicensed())
    System.out.println("Metered License is set successfully.");
else
    System.out.println("Metered License is not set.");
```

### ステップ4：オプションと画像デバイスの初期化
変換設定を制御するオプションオブジェクトと、レンダリングされた画像を受け取るデバイスを作成します。

**Definition anchor:** `ImageDevice` はメモリ内にラスタライズされた出力を保持し、`ImageSaveOptions` は DPI、圧縮レベル、色深度を調整できるようにします。

```java
// Initialize options object with default parameters.
ImageSaveOptions options = new ImageSaveOptions();
// Initialize ImageDevice object with default parameters.
com.aspose.eps.device.ImageDevice device = new com.aspose.eps.device.ImageDevice();
```

### ステップ5：EPSファイルを画像として保存
これがコアとなる **EPS を PNG として保存** の呼び出しです。ドキュメントは設定したオプションを使用して画像デバイスにレンダリングされます。

**Definition anchor:** `document.save(device, options)` は単一ステップでラスタライズを実行し、EPS の各ページを PNG バイト配列に変換します。

```java
// Save EPS file as image
try {
    document.save(device, options);
} finally {
    psStream.close();
}
```

### ステップ6：画像バイトを取得して保存
デバイスから PNG バイトを抽出し、ディスク上のファイルに書き込みます。この手順は **JavaでPNGファイルを書き込む** 方法を安全に示しています。

**Definition anchor:** `Files.write(Paths.get("output.png"), device.getImagesBytes()[0])` は追加のライブラリなしで画像を永続化します。

```java
// Get images bytes. One bytes array for one page. In our case, we have one page.
byte[][] imagesBytes = device.getImagesBytes();
// Save image bytes to file
FileOutputStream fs = new FileOutputStream(dataDir + "eps_out." + imageFormat.toString().toLowerCase());
try {
    fs.write(imagesBytes[0], 0, imagesBytes[0].length);
} catch (IOException ex) {
    System.out.println(ex.getMessage());
} finally {
    fs.close();
}
```

## 一般的な問題と解決策
| 問題 | 発生原因 | 解決策 |
|-------|----------------|-----|
| **ライセンスが認識されない** | キーが正しくないか、`setMeteredKey` がドキュメント処理後に呼び出されています。 | 公開キー/プライベートキー文字列を再確認し、`setMeteredKey` が Aspose.Page の呼び出しより前に実行されていることを確認してください。 |
| **出力ファイルが空** | `device.getImagesBytes()` が `null` を返しました。これは EPS ファイルが解析できなかったためです。 | EPS ファイルが有効であること、`ImageSaveOptions` がゼロでないキャンバスサイズを指定していることを確認してください。 |
| **大きな EPS で OutOfMemoryError** | 大規模なベクターファイルのレンダリングはヒープメモリを大量に消費します。 | ページを1つずつ処理するか、JVM ヒープを増やしてください（例：`-Xmx2g`）。 |

## よくある質問

**Q: メーター制の公開キーとプライベートキーはどう取得しますか？**  
A: Aspose アカウントにログインし、**Metered License** セクションへ移動して、生成された公開キーとプライベートキーをコピーします。

**Q: Aspose.Page ライブラリは無料ですか？**  
A: Aspose.Page はフル機能の無料トライアルを提供していますが、本番での使用には有料ライセンスが必要です。トライアルは [Aspose トライアルダウンロードページ](https://releases.aspose.com/) からダウンロードしてください。

**Q: 商用プロジェクトで Aspose.Page を使用できますか？**  
A: はい、商用ライセンスにより本番環境でのデプロイが可能です。ライセンスは [Aspose 購入ページ](https://purchase.aspose.com/buy) で購入してください。

**Q: 追加のドキュメントはどこで見つけられますか？**  
A: 完全な API リファレンスは [Aspose.Page Java API リファレンス](https://reference.aspose.com/page/java/) で利用可能です。

**Q: 評価用の一時ライセンスはどう取得できますか？**  
A: 一時ライセンスは Aspose ポータルの [Aspose 一時ライセンスページ](https://purchase.aspose.com/temporary-license/) から提供されます。

**Q: 複数ページの EPS ファイルを変換したい場合は？**  
A: `device.getImagesBytes()` を使用して各ページをループし、各バイト配列を別々の PNG ファイルに書き込みます。

**Q: PNG の品質や色深度を変更できますか？**  
A: はい、`document.save(...)` を呼び出す前に `ImageSaveOptions`（例：`options.setCompressionLevel(9)`）を設定してください。

**最終更新日:** 2026-12-14  
**テスト環境:** Aspose.Page 24.12 for Java (latest)  
**作者:** Aspose

## 関連チュートリアル

- [Aspose.Page Java API のライセンス設定方法 – ライセンス管理](/page/java/license-management/)
- [Aspose.Page Java API で PS を PNG に変換](/page/java/postscript-conversion/to-image/)
- [Aspose.Page を使用した EPS のリサイズ – Java EPS 操作](/page/java/manipulation-eps/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}