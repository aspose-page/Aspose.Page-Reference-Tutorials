---
date: 2026-12-25
description: 了解如何使用 Aspose.Page 在 Java 中透過 crop EPS 檔案來減少 EPS 檔案大小——本步驟指南說明如何 crop
  eps、crop eps 圖像以及 trim eps 檔案。
images:
- /java/manipulation-eps/crop/og-image.png
keywords:
- reduce eps file size
- crop eps java
- Aspose.Page Java
- EPS cropping Java
lastmod: 2026-12-25
linktitle: 在 Java 中 Crop EPS 檔案
og_description: 了解如何使用 Aspose.Page 在 Java 中透過 crop EPS 檔案來減少 EPS 檔案大小。本指南會逐步示範完整程式碼，說明為何
  crop 很重要，並提供有效處理大型圖形的技巧。
og_image_alt: 'Guide: cropping EPS files in Java to reduce EPS file size with Aspose.Page'
og_title: 如何在 Java 中 crop EPS 檔案以減少 EPS 檔案大小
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
title: 如何在 Java 中 crop EPS 檔案以減少 EPS 檔案大小
url: /zh-hant/java/manipulation-eps/crop/
weight: 10
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 如何在 Java 中裁剪 EPS 檔案以減少 EPS 檔案大小

## 介紹
如果您需要在 Java 應用程式中以程式方式 **裁剪 EPS** 檔案，且想要 **減少 EPS 檔案大小**，您來對地方了。在本教學中，我們將逐步說明如何使用功能強大的 Aspose.Page for Java 函式庫裁剪 EPS 圖像。完成本指南後，您將了解裁剪 EPS 為何重要，看到所需的完整程式碼，並能將此解決方案整合到自己的專案中。

## 快速回答
- **什麼函式庫在 Java 中處理 EPS 裁剪？** Aspose.Page for Java.  
- **實作基本裁剪大約需要多久？** 約 5‑10 分鐘。  
- **開發時需要授權嗎？** 免費試用可用於評估；正式上線需購買商業授權。  
- **支援哪些 Java 版本？** Java 8 及以上。  
- **我可以自訂任意邊界框嗎？** 可以——您自行提供所需座標。  
- **預期可減少多少檔案大小？** 修剪過多的空白可使檔案縮小最高 30%。  
- **Aspose.Page 能處理大型 EPS 檔案嗎？** 能，最高可處理 500 MB 的文件，且不需將整個檔案載入記憶體。

## 什麼是 EPS 裁剪以及為什麼要使用它？
**EPS 裁剪會建立一個新的邊界框，用以定義 EPS 檔案的可見區域。** 它會移除未使用的邊距，並將您實際需要的圖形區域孤立出來。透過重新定義邊界框，即可直接 **減少 EPS 檔案大小**，從而加快後續處理速度、降低儲存成本，並提升低功耗裝置上的渲染效能。

## 為什麼要裁剪 EPS 檔案？
裁剪 EPS 檔案可讓您 **將檔案大小縮小最高 30 %**，消除多餘的邊距，並為批次處理流程標準化圖形。當需要將數十個 EPS 資產嵌入單一 PDF、產生列印就緒文件，或向頻寬受限的行動客戶端傳遞圖形時，這項功能尤為重要。

## 為什麼使用 Aspose.Page 進行 EPS 裁剪？
Aspose.Page for Java 支援 **30 多種向量與點陣格式**（包括 EPS、PDF、SVG、AI），且可在不將整個文件載入記憶體的情況下處理最高 **500 MB** 的檔案。此函式庫提供單一、流暢的 API，能在 Windows、Linux 與 macOS 上運作，使其成為跨平台企業解決方案的可靠選擇。

## 前置條件
在開始撰寫程式碼之前，請確保您已具備：

- **Aspose.Page for Java** 函式庫已安裝 – 從官方頁面下載 [Aspose.Page for Java release page](https://releases.aspose.com/page/java/)。  
- **Java Development Kit (JDK)** 8 或更新版本已安裝於您的機器上。  
- **一個資料夾** 用於儲存您的輸入 EPS (`input.eps`) 與裁剪後的檔案 (`output_crop.eps`)。  
- 可選：若您計畫在正式環境執行程式，需提供有效的 Aspose.Page 授權檔案。

## 匯入套件
首先，匯入必要的 Java 類別。此程式碼片段與原始教學完全相同：

```java
import java.io.FileInputStream;
import java.io.FileOutputStream;
import com.aspose.eps.PsDocument;
```

## 如何在 Java 中裁剪 EPS 圖像
載入來源 EPS，定義新的邊界框，並呼叫裁剪 API——整個操作可在五個簡潔步驟內完成。以下方法會讀取 EPS，修剪不需要的空白，並將裁剪結果寫入新檔，同時保留原始向量品質。

## 如何透過在 Java 中裁剪 EPS 來減少 EPS 檔案大小？
您可透過載入 EPS、提取其原始邊界框、定義排除空白邊距的更緊密框框，然後呼叫 `cropEps` 來達成檔案大小的縮減。API 只重新寫入可見部分，因此輸出檔案的繪圖指令較少，標頭也更小，從而產生明顯較輕的檔案。

### 步驟 1：設定文件目錄與輸入串流
```java
// The path to the documents directory.
String dataDir = "Your Document Directory";
// Create an input stream for EPS file
FileInputStream inputEpsStream = new FileInputStream(dataDir + "input.eps");
```
此處我們將程式指向保存來源 EPS 檔案的資料夾，並開啟讀取串流。

### 步驟 2：初始化 PsDocument 物件
`PsDocument` 類別在記憶體中表示 EPS 檔案，讓您能讀取與修改其屬性。  
```java
// Initialize PsDocument object with input stream
PsDocument doc = new PsDocument(inputEpsStream);
```
此物件讓您取得原始邊界框及其他中繼資料。

### 步驟 3：提取初始邊界框
```java
// Get initial bounding box of EPS image
int[] initialBoundingBox = doc.extractEpsBoundingBox();
```
提取原始邊界框可取得目前可見區域的座標——對於決定需要裁剪多少非常方便。

### 步驟 4：建立輸出串流
```java
// Create output stream for PostScript document
FileOutputStream outputEpsStream = new FileOutputStream(dataDir + "output_crop.eps");
```
我們開啟一個串流，用於寫入裁剪後的 EPS。

### 步驟 5：定義新邊界框並裁剪
`cropEps` 是一個將文件裁剪至新邊界框並寫入輸出串流的方法。  
```java
// Create new bounding box
float[] newBoundingBox = new float[] { 260, 300, 480, 432 };
// Crop EPS image and save to the output stream
doc.cropEps(outputEpsStream, newBoundingBox);
```
提供四個座標（左下 x、左下 y、右上 x、右上 y），以定義您想保留的區域。此方法執行裁剪並將結果寫入 `output_crop.eps`。

## 常見問題與解決方案
- **座標不正確：** EPS 使用點 (1/72 英吋)。若裁剪結果偏差，請再次確認單位換算。  
- **找不到檔案錯誤：** 確認 `dataDir` 以正確的路徑分隔符結尾（`/` 或 `\`）。  
- **授權例外：** 未使用有效授權執行程式可能會在輸出檔案上加上浮水印。請在正式使用前套用臨時或永久授權。  
- **大型檔案記憶體使用：** 若檔案超過 200 MB，請增大 JVM 堆積大小（`-Xmx2g`），以避免 `OutOfMemoryError`。  
- **意外的空白：** 某些 EPS 檔案含有隱藏註解會影響邊界框；如有需要，可在裁剪前使用 `PsDocument.getPageInfo().clearComments()`。

## 常見問答

**Q: Aspose.Page 是否相容於 Java 8？**  
A: 是，Aspose.Page 可在 Java 8 及之後的版本上運作。

**Q: 我可以在商業專案中使用 Aspose.Page 嗎？**  
A: 當然可以。正式部署需購買商業授權。您可於 [Aspose purchase page](https://purchase.aspose.com/buy) 取得授權。

**Q: 我可以在哪裡找到其他資源與社群支援？**  
A: 請造訪官方 [Aspose.Page forum](https://forum.aspose.com/c/page/39) 參與討論、取得程式碼範例與故障排除建議。

**Q: 是否提供免費試用以進行測試？**  
A: 有，您可從發行頁面下載 Aspose.Page 的免費試用版 [Aspose.Page releases page](https://releases.aspose.com/)。 

**Q: 如何取得臨時授權以進行短期評估？**  
A: 可於授權入口網站申請臨時授權 [temporary license request page](https://purchase.aspose.com/temporary-license/)。

## 結論
您現在已了解如何使用 Aspose.Page 在 Java 中 **裁剪 EPS** 檔案以 **減少 EPS 檔案大小**。透過自訂邊界框並呼叫 `cropEps`，只需幾行程式碼即可修剪不需要的邊距或孤立 EPS 圖形的特定部分。將此程式碼片段整合至更大的文件處理流程中，即可自動化 EPS 操作、**裁剪 EPS 圖像** 資產，並有效 **修剪 EPS 檔案** 內容。憑藉 Aspose.Page 廣泛的格式支援與高效能引擎，您能在不犧牲速度與品質的前提下，批次處理數百個檔案。

---

**Last Updated:** 2026-12-25  
**Tested With:** Aspose.Page for Java 24.11  
**Author:** Aspose

## 相關教學

- [如何使用 Aspose.Page 在 Java 中調整 EPS 檔案大小](/page/java/manipulation-eps/resize/)
- [使用 Aspose.Page Java（計量授權）將 EPS 轉換為 PNG](/page/java/license-management/set-metered-license/)
- [Aspose Page Java 教學 – 為 EPS 檔案新增 XMP 中繼資料](/page/java/xmp-metadata-manipulation/add-metadata/)

{{< blocks/products/pf/backtop-button >}}

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}