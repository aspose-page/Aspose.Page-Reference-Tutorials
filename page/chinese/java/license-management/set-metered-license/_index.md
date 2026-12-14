---
date: 2026-12-14
description: 了解如何在 Java 中使用 Aspose.Page eps png 转换，配置计量授权，并高效编写 PNG 文件的 Java 代码。
images:
- /java/license-management/set-metered-license/og-image.png
keywords:
- aspose page eps png
- set aspose license java
- write png file java
lastmod: 2026-12-14
linktitle: 在 Java 中设置计量授权
og_description: Aspose.Page eps png 转换在 Java 中可让您在计量授权下将 EPS 文件渲染为高质量 PNG 图像。请按照本分步指南配置授权、进行转换并高效写入
  PNG 文件。
og_image_alt: Guide showing Aspose.Page Java converting EPS to PNG with metered license
og_title: 如何在 Java 中使用 Aspose.Page eps png 转换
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
title: 如何在 Java 中使用 Aspose.Page eps png 转换
url: /zh/java/license-management/set-metered-license/
weight: 10
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 如何在 Java 中使用 Aspose.Page eps png 转换

## 介绍
如果您需要在 Java 应用程序中 **将 EPS 保存为 PNG**，并且希望许可证管理简便，那么您来对地方了。本教程将指导您为 Aspose.Page 配置 **计量许可证**，加载 EPS（Encapsulated PostScript）文件，并将其转换为 PNG 图像。完成后，您将了解如何 **高效地将 EPS 渲染为 PNG**，以及如何编写可靠的 **Java PNG 文件写入** 代码，以在生产环境中稳定运行。

## 快速答案
- **“将 EPS 保存为 PNG” 是什么意思？** 它将矢量 EPS 文件转换为光栅 PNG 图像，保留透明度并实现无损压缩。  
- **为什么使用计量许可证？** 您只为实际处理的页面付费，适合工作负载波动的场景。  
- **我需要网络连接吗？** 不需要，计量密钥在 JVM 本地验证。  
- **需要哪个 Java 版本？** 完全支持 Java 8 或更高版本。  
- **设置需要多长时间？** 基本实现大约需要 10 分钟。

## 什么是 “将 EPS 保存为 PNG”？
将 EPS 保存为 PNG 将矢量 Encapsulated PostScript 文档转换为光栅 PNG 图像，保留透明度并提供无损压缩。当您需要网页就绪的图形、缩略图或可在任何浏览器中显示的可打印预览且不依赖 PostScript 解释器时，这种转换非常有用。

## 为什么使用 Aspose.Page 将 EPS 渲染为 PNG？
Aspose.Page 提供纯 Java API，能够高保真地光栅化 EPS 文件，支持 **50+** 输出格式，并提供计量许可证，仅为实际转换的内容付费。该库可以在不将整个文件加载到内存的情况下处理 **数百页** 文档，在任何支持 JVM 的平台上实现快速、准确的渲染。

## 前置条件
在开始之前，请确保您拥有：

- 基本的 Java 开发经验。  
- 从 [Aspose.Page Java 下载页面](https://releases.aspose.com/page/java/) 下载的 Aspose.Page 库。  
- 来自您的 Aspose 账户的计量公钥和私钥。

## 导入包
`import` 语句将所需的类引入作用域。请保持此代码块与示例完全一致，以确保代码能够成功编译。

`java.io` 类负责文件流，而 Aspose.Page 类负责许可证管理、文档加载和图像渲染。

```java
import java.io.FileInputStream;
import java.io.FileOutputStream;
import java.io.IOException;
import com.aspose.eps.ImageFormat;
import com.aspose.eps.PsDocument;
import com.aspose.eps.device.ImageSaveOptions;
```

## 如何使用 Aspose.Page Java 将 EPS 保存为 PNG？
加载 EPS 文件，应用计量许可证，使用 `ImageSaveOptions` 配置 PNG，渲染文档到 `ImageDevice`，最后将生成的字节数组写入磁盘。几行 Java 代码即可完成 **将 EPS 保存为 PNG** 的完整工作流。

### 直接答案
加载 EPS 文件后，通过 `MeteredLicense.setMeteredKey(publicKey, privateKey)` 设置计量许可证，使用 `ImageSaveOptions` 将 `SaveFormat` 设置为 `Png`，随后调用 `document.save(device, options)` 渲染文档，最后使用 `Files.write` 将 `device.getImagesBytes()` 的第一个元素写入 `.png` 文件。对典型的单页 EPS 文件，此过程通常在一秒以内完成。

### 步骤 1：初始化文档和图像格式
首先设置计量密钥并定义输出格式（PNG），为转换奠定基础。

**定义锚点：** `MeteredLicense` 类存储您的计量公钥和私钥。  
**定义锚点：** `ImageSaveOptions` 告诉 Aspose.Page 生成哪种光栅格式，并允许您微调 DPI、压缩和颜色深度。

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

### 步骤 2：初始化 PostScript 输入流
打开要转换的 EPS 文件。该流将文档数据提供给 Aspose.Page。

**定义锚点：** `FileInputStream` 从磁盘读取 EPS 文件，使 `Document` 构造函数能够解析 PostScript 数据。`Document` 代表已加载的 EPS/PostScript 文件，并提供渲染功能。

```java
// Initialize PostScript input stream
FileInputStream psStream = new FileInputStream(dataDir + "input.ps");
PsDocument document = new PsDocument(psStream);
```

### 步骤 3：检查文档许可证
在处理之前始终验证计量许可证是否正确应用。

**定义锚点：** `isLicensed()` 仅在提供的密钥有效时返回 `true`，从而防止意外使用未授权的库。

```java
// Check if the document is licensed
if (document.isLicensed())
    System.out.println("Metered License is set successfully.");
else
    System.out.println("Metered License is not set.");
```

### 步骤 4：初始化选项和图像设备
创建控制转换设置的选项对象以及接收渲染图像的设备。

**定义锚点：** `ImageDevice` 在内存中捕获光栅化输出，而 `ImageSaveOptions` 让您调节 DPI、压缩级别和颜色深度。

```java
// Initialize options object with default parameters.
ImageSaveOptions options = new ImageSaveOptions();
// Initialize ImageDevice object with default parameters.
com.aspose.eps.device.ImageDevice device = new com.aspose.eps.device.ImageDevice();
```

### 步骤 5：将 EPS 文件保存为图像
这就是核心的 **将 EPS 保存为 PNG** 调用。文档使用我们配置的选项渲染到图像设备。

**定义锚点：** `document.save(device, options)` 在单一步骤中完成光栅化，将每页 EPS 转换为 PNG 字节数组。

```java
// Save EPS file as image
try {
    document.save(device, options);
} finally {
    psStream.close();
}
```

### 步骤 6：获取并保存图像字节
从设备中提取 PNG 字节并写入磁盘文件。此步骤演示了如何安全地 **Java 写入 PNG 文件**。

**定义锚点：** `Files.write(Paths.get("output.png"), device.getImagesBytes()[0])` 在无需额外库的情况下持久化图像。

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

## 常见问题及解决方案
| 问题 | 原因 | 解决方案 |
|------|------|----------|
| **许可证未被识别** | 密钥不正确或在文档处理后才调用 `setMeteredKey`。 | 仔细检查公钥/私钥字符串，并确保 `setMeteredKey` 在任何 Aspose.Page 调用之前执行。 |
| **输出文件为空** | `device.getImagesBytes()` 返回 `null`，因为 EPS 文件无法解析。 | 确认 EPS 文件有效，并且 `ImageSaveOptions` 指定了非零的画布大小。 |
| **大 EPS 文件出现 OutOfMemoryError** | 渲染大型矢量文件会消耗大量堆内存。 | 按页逐个处理，或增大 JVM 堆内存 (`-Xmx2g`)。 |

## 常见问答

**问：如何获取计量公钥和私钥？**  
答：登录您的 Aspose 账户，进入 **Metered License** 区域，复制生成的公钥和私钥。

**问：Aspose.Page 库免费吗？**  
答：Aspose.Page 提供功能完整的免费试用版；生产使用需购买付费许可证。下载试用请访问 [Aspose 试用下载页面](https://releases.aspose.com/)。

**问：我可以在商业项目中使用 Aspose.Page 吗？**  
答：可以，商业许可证允许在生产环境中部署。购买许可证请前往 [Aspose 购买页面](https://purchase.aspose.com/buy)。

**问：在哪里可以找到更多文档？**  
答：完整的 API 参考位于 [Aspose.Page Java API 参考](https://reference.aspose.com/page/java/)。

**问：如何获取临时评估许可证？**  
答：临时许可证可通过 Aspose 门户获取，详见 [Aspose 临时许可证页面](https://purchase.aspose.com/temporary-license/)。

**问：如果需要转换多页 EPS 文件怎么办？**  
答：使用 `device.getImagesBytes()` 循环遍历每页，并将每个字节数组写入单独的 PNG 文件。

**问：可以修改 PNG 的质量或颜色深度吗？**  
答：可以，在调用 `document.save(...)` 之前配置 `ImageSaveOptions`（例如 `options.setCompressionLevel(9)`）。

---

**最后更新：** 2026-12-14  
**测试环境：** Aspose.Page 24.12 for Java（最新）  
**作者：** Aspose

## 相关教程

- [如何为 Aspose.Page Java API 设置许可证 – 许可证管理](/page/java/license-management/)
- [使用 Aspose.Page Java API 将 PS 转换为 PNG](/page/java/postscript-conversion/to-image/)
- [使用 Aspose.Page 调整 EPS 大小 – Java EPS 操作](/page/java/manipulation-eps/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}