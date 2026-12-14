---
date: 2026-12-14
description: 了解如何在 Java 中使用 Aspose.Page eps png 轉換、設定計量授權，並有效率地編寫 PNG 檔案的 Java 程式碼。
images:
- /java/license-management/set-metered-license/og-image.png
keywords:
- aspose page eps png
- set aspose license java
- write png file java
lastmod: 2026-12-14
linktitle: 在 Java 中設定計量授權
og_description: Aspose.Page eps png 轉換在 Java 中可讓您在計量授權下將 EPS 檔案渲染為高品質 PNG 圖像。請依照此一步一步的指南設定授權、執行轉換，並有效率地寫入
  PNG 檔案。
og_image_alt: Guide showing Aspose.Page Java converting EPS to PNG with metered license
og_title: 如何在 Java 中使用 Aspose.Page eps png 轉換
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
title: 如何在 Java 中使用 Aspose.Page eps png 轉換
url: /zh-hant/java/license-management/set-metered-license/
weight: 10
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 如何在 Java 中使用 Aspose.Page eps png 轉換

## 介紹
如果您需要在 Java 應用程式中 **將 EPS 儲存為 PNG**，且希望授權方式保持簡單，您來對地方了。本教學將帶您設定 Aspose.Page 的 **計量授權**、載入 EPS（Encapsulated PostScript）檔案，並將其轉換為 PNG 影像。完成後，您將了解如何 **有效率地將 EPS 渲染為 PNG**，以及如何編寫 **write PNG file Java** 程式碼，以在生產環境中可靠運作。

## 快速解答
- **「save EPS as PNG」是什麼意思？** 它將向量 EPS 檔案轉換為光柵 PNG 影像，保留透明度並使用無損壓縮。  
- **為什麼要使用計量授權？** 您只需為實際處理的頁面付費，適合工作負載變化大的情況。  
- **需要網路連線嗎？** 不需要，計量金鑰會在 JVM 本機驗證。  
- **需要哪個版本的 Java？** 完全支援 Java 8 及以上版本。  
- **設定需要多久？** 基本實作大約 10 分鐘即可完成。

## 「save EPS to PNG」是什麼？
將 EPS 儲存為 PNG 會把向量 Encapsulated PostScript 文件轉換為光柵 PNG 影像，保留透明度並提供無損壓縮。當您需要網頁就緒的圖形、縮圖或可在任何瀏覽器顯示的可列印預覽時，此轉換非常實用，且不需 PostScript 解譯器。

## 為什麼使用 Aspose.Page 將 EPS 渲染為 PNG？
Aspose.Page 提供純 Java API，能高保真度光柵化 EPS 檔案，支援 **50+** 輸出格式，且採用計量授權模式，讓您只為實際轉換的內容付費。此函式庫可在不將整個檔案載入記憶體的情況下處理 **多百頁** 文件，於任何支援 JVM 的平台上提供快速、精確的渲染。

## 前置條件
在開始之前，請確保您已具備：

- 基本的 Java 開發經驗。  
- 從 [Aspose.Page Java download page](https://releases.aspose.com/page/java/) 下載的 Aspose.Page 函式庫。  
- 來自您的 Aspose 帳戶的一對計量公私鑰。  

## 匯入套件
`import` 陳述式將所需類別引入作用域。請保持此區塊與範例完全相同，以確保程式碼能順利編譯。

`java.io` 類別負責檔案串流，而 Aspose.Page 類別則管理授權、文件載入與影像渲染。

```java
import java.io.FileInputStream;
import java.io.FileOutputStream;
import java.io.IOException;
import com.aspose.eps.ImageFormat;
import com.aspose.eps.PsDocument;
import com.aspose.eps.device.ImageSaveOptions;
```

## 如何使用 Aspose.Page Java 將 EPS 儲存為 PNG？
載入 EPS 檔案、套用計量授權、為 PNG 設定 `ImageSaveOptions`、將文件渲染至 `ImageDevice`，最後將得到的位元組陣列寫入磁碟。這一連串步驟即可在幾行 Java 程式碼內完成 **save EPS as PNG** 工作流程。

### 直接答案
載入 EPS 檔案後，使用 `MeteredLicense.setMeteredKey(publicKey, privateKey)` 設定計量授權，將 `ImageSaveOptions` 設為 `SaveFormat.Png`，再以 `document.save(device, options)` 進行渲染，最後使用 `Files.write` 將 `device.getImagesBytes()` 的第一個元素寫入 `.png` 檔案。對於一般 1 頁的 EPS 檔案，整個流程在一秒內完成。

### 步驟 1：初始化文件與影像格式
首先設定計量金鑰並定義輸出格式（PNG），為轉換奠定基礎。

**Definition anchor:** `MeteredLicense` 類別儲存您用於計量授權的公私鑰。  
**Definition anchor:** `ImageSaveOptions` 告訴 Aspose.Page 要產生哪種光柵格式，並讓您微調 DPI、壓縮與色深。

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

### 步驟 2：初始化 PostScript 輸入串流
開啟您想要轉換的 EPS 檔案。此串流將資料餵入 Aspose.Page。

**Definition anchor:** `FileInputStream` 從磁碟讀取 EPS 檔案，使 `Document` 建構子能解析 PostScript 資料。`Document` 代表已載入的 EPS/PostScript 檔案，提供渲染功能。

```java
// Initialize PostScript input stream
FileInputStream psStream = new FileInputStream(dataDir + "input.ps");
PsDocument document = new PsDocument(psStream);
```

### 步驟 3：檢查文件授權
在處理之前，務必確認計量授權已正確套用。

**Definition anchor:** `isLicensed()` 只有在提供的金鑰有效時才回傳 `true`，可防止未授權使用函式庫的情況。

```java
// Check if the document is licensed
if (document.isLicensed())
    System.out.println("Metered License is set successfully.");
else
    System.out.println("Metered License is not set.");
```

### 步驟 4：初始化選項與影像裝置
建立控制轉換設定的選項物件，以及接收渲染結果的裝置。

**Definition anchor:** `ImageDevice` 在記憶體中捕獲光柵化輸出，而 `ImageSaveOptions` 讓您調整 DPI、壓縮等級與色深。

```java
// Initialize options object with default parameters.
ImageSaveOptions options = new ImageSaveOptions();
// Initialize ImageDevice object with default parameters.
com.aspose.eps.device.ImageDevice device = new com.aspose.eps.device.ImageDevice();
```

### 步驟 5：將 EPS 檔案儲存為影像
這是核心的 **save EPS as PNG** 呼叫。文件使用先前設定的選項渲染至影像裝置。

**Definition anchor:** `document.save(device, options)` 在單一步驟完成光柵化，將每頁 EPS 轉換為 PNG 位元組陣列。

```java
// Save EPS file as image
try {
    document.save(device, options);
} finally {
    psStream.close();
}
```

### 步驟 6：取得並儲存影像位元組
從裝置中提取 PNG 位元組，並寫入磁碟檔案。此步驟示範如何安全地 **write PNG file Java**。

**Definition anchor:** `Files.write(Paths.get("output.png"), device.getImagesBytes()[0])` 可在不額外函式庫的情況下持久化影像。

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

## 常見問題與解決方案
| 問題 | 發生原因 | 解決方案 |
|------|----------|----------|
| **License not recognized** | 金鑰不正確或在文件處理之後才呼叫 `setMeteredKey`。 | 再次確認公私鑰字串，並確保 `setMeteredKey` 在任何 Aspose.Page 呼叫之前執行。 |
| **Output file is empty** | 因為 EPS 檔案無法解析，`device.getImagesBytes()` 回傳 `null`。 | 確認 EPS 檔案有效，且 `ImageSaveOptions` 設定了非零的畫布大小。 |
| **OutOfMemoryError on large EPS** | 大型向量檔案會消耗大量堆積記憶體。 | 改為一次處理單頁，或增加 JVM 堆積大小（例如 `-Xmx2g`）。 |

## 常見問答

**Q：如何取得計量公私鑰？**  
A：登入您的 Aspose 帳戶，前往 **Metered License** 區段，複製產生的公私鑰。

**Q：Aspose.Page 函式庫是免費的嗎？**  
A：Aspose.Page 提供功能完整的免費試用版；正式使用需購買授權。下載試用版請前往 [Aspose trial download page](https://releases.aspose.com/)。  

**Q：我可以在商業專案中使用 Aspose.Page 嗎？**  
A：可以，商業授權允許在生產環境部署。購買授權請至 [Aspose purchase page](https://purchase.aspose.com/buy)。  

**Q：在哪裡可以找到其他文件？**  
A：完整的 API 參考可於 [Aspose.Page Java API reference](https://reference.aspose.com/page/java/) 取得。  

**Q：如何取得臨時授權以供評估？**  
A：臨時授權可透過 Aspose 入口網站取得，請見 [Aspose temporary license page](https://purchase.aspose.com/temporary-license/)。  

**Q：如果需要轉換多頁 EPS 檔案該怎麼辦？**  
A：使用 `device.getImagesBytes()` 逐頁迭代，將每個位元組陣列寫入獨立的 PNG 檔案。  

**Q：我可以更改 PNG 的品質或色深嗎？**  
A：可以，在呼叫 `document.save(...)` 前設定 `ImageSaveOptions`（例如 `options.setCompressionLevel(9)`）。  

---

**Last Updated:** 2026-12-14  
**Tested with:** Aspose.Page 24.12 for Java (latest)  
**Author:** Aspose

## 相關教學

- [如何為 Aspose.Page Java API 設定授權 – 授權管理](/page/java/license-management/)
- [使用 Aspose.Page Java API 將 PS 轉換為 PNG](/page/java/postscript-conversion/to-image/)
- [使用 Aspose.Page 調整 EPS 大小 – Java EPS 操作](/page/java/manipulation-eps/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}