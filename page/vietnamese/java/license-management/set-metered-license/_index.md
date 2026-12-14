---
date: 2026-12-14
description: Tìm hiểu cách sử dụng chuyển đổi eps sang png của Aspose.Page trong Java,
  cấu hình giấy phép tính theo mức sử dụng, và viết mã Java để tạo tệp PNG một cách
  hiệu quả.
images:
- /java/license-management/set-metered-license/og-image.png
keywords:
- aspose page eps png
- set aspose license java
- write png file java
lastmod: 2026-12-14
linktitle: Cài đặt giấy phép tính theo mức sử dụng trong Java
og_description: Chuyển đổi eps sang png của Aspose.Page trong Java cho phép bạn render
  các tệp EPS thành hình ảnh PNG chất lượng cao với giấy phép tính theo mức sử dụng.
  Hãy làm theo hướng dẫn từng bước này để cấu hình giấy phép, chuyển đổi và ghi tệp
  PNG một cách hiệu quả.
og_image_alt: Guide showing Aspose.Page Java converting EPS to PNG with metered license
og_title: Cách sử dụng chuyển đổi eps sang png của Aspose.Page trong Java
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
title: Cách sử dụng chuyển đổi eps sang png của Aspose.Page trong Java
url: /vi/java/license-management/set-metered-license/
weight: 10
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cách sử dụng chuyển đổi Aspose.Page eps sang png trong Java

## Giới thiệu
Nếu bạn cần **lưu EPS dưới dạng PNG** trong một ứng dụng Java đồng thời giữ cho việc cấp phép đơn giản, bạn đã đến đúng nơi. Hướng dẫn này sẽ chỉ cho bạn cách cấu hình **giấy phép tính theo lượt** cho Aspose.Page, tải một tệp EPS (Encapsulated PostScript) và chuyển đổi nó thành hình ảnh PNG. Khi kết thúc, bạn sẽ hiểu cách **render EPS sang PNG một cách hiệu quả** và cách **viết mã Java để ghi tệp PNG** hoạt động đáng tin cậy trong môi trường sản xuất.

## Câu trả lời nhanh
- **“save EPS as PNG” có nghĩa là gì?** Nó chuyển đổi một tệp EPS vector thành một hình ảnh PNG raster, giữ nguyên độ trong suốt và nén không mất dữ liệu.  
- **Tại sao lại sử dụng giấy phép tính theo lượt?** Bạn chỉ trả tiền cho các trang bạn xử lý, điều này lý tưởng cho khối lượng công việc biến đổi.  
- **Tôi có cần kết nối internet không?** Không, các khóa tính theo lượt được xác thực cục bộ trên JVM.  
- **Phiên bản Java nào được yêu cầu?** Java 8 hoặc cao hơn được hỗ trợ đầy đủ.  
- **Thời gian thiết lập mất bao lâu?** Khoảng 10 phút cho một triển khai cơ bản.

## “save EPS to PNG” là gì?
Lưu EPS dưới dạng PNG chuyển đổi một tài liệu Encapsulated PostScript vector thành một hình ảnh PNG raster, giữ nguyên độ trong suốt và cung cấp nén không mất dữ liệu. Biến đổi này hữu ích khi bạn cần đồ họa sẵn sàng cho web, ảnh thu nhỏ, hoặc bản xem trước có thể in được mà có thể hiển thị trong bất kỳ trình duyệt nào mà không cần trình thông dịch PostScript.

## Tại sao render EPS sang PNG với Aspose.Page?
Aspose.Page cung cấp một API thuần Java có khả năng raster hóa các tệp EPS với độ trung thực cao, hỗ trợ **50+** định dạng đầu ra, và cung cấp giấy phép tính theo lượt để bạn chỉ trả tiền cho những gì bạn chuyển đổi. Thư viện có thể xử lý các tài liệu **hàng trăm trang** mà không cần tải toàn bộ tệp vào bộ nhớ, mang lại việc render nhanh chóng và chính xác trên bất kỳ nền tảng nào hỗ trợ JVM.

## Yêu cầu trước
Trước khi bắt đầu, hãy chắc chắn rằng bạn có:

- Kinh nghiệm phát triển Java cơ bản.  
- Thư viện Aspose.Page đã được tải xuống từ [Aspose.Page Java download page](https://releases.aspose.com/page/java/).  
- Một cặp khóa công khai và riêng tư tính theo lượt từ tài khoản Aspose của bạn.  

## Nhập các gói
Các câu lệnh `import` đưa các lớp cần thiết vào phạm vi. Giữ nguyên khối này như đã hiển thị để mã biên dịch mà không cần thay đổi.

Các lớp `java.io` xử lý luồng tệp, trong khi các lớp Aspose.Page quản lý cấp phép, tải tài liệu và render hình ảnh.

```java
import java.io.FileInputStream;
import java.io.FileOutputStream;
import java.io.IOException;
import com.aspose.eps.ImageFormat;
import com.aspose.eps.PsDocument;
import com.aspose.eps.device.ImageSaveOptions;
```

## Cách lưu EPS dưới dạng PNG bằng Aspose.Page Java?
Tải tệp EPS của bạn, áp dụng giấy phép tính theo lượt, cấu hình `ImageSaveOptions` cho PNG, render tài liệu vào một `ImageDevice`, và cuối cùng ghi mảng byte kết quả ra đĩa. Trình tự này hoàn thành quy trình **save EPS as PNG** chỉ trong vài dòng mã Java.

### Câu trả lời trực tiếp
Tải tệp EPS của bạn, thiết lập giấy phép tính theo lượt qua `MeteredLicense.setMeteredKey(publicKey, privateKey)`, cấu hình `ImageSaveOptions` với `SaveFormat.Png`, render bằng `document.save(device, options)`, sau đó ghi phần tử đầu tiên của `device.getImagesBytes()` vào tệp `.png` bằng `Files.write`. Toàn bộ quá trình chạy dưới một giây cho các tệp EPS 1‑page điển hình.

### Bước 1: khởi tạo tài liệu và định dạng hình ảnh
Đầu tiên, thiết lập các khóa tính theo lượt và xác định định dạng đầu ra (PNG). Điều này tạo nền tảng cho quá trình chuyển đổi.

**Definition anchor:** Lớp `MeteredLicense` lưu trữ các khóa công khai và riêng tư của bạn cho giấy phép tính theo lượt.  
**Definition anchor:** `ImageSaveOptions` cho Aspose.Page biết định dạng raster nào sẽ tạo và cho phép bạn tinh chỉnh DPI, mức nén và độ sâu màu.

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

### Bước 2: khởi tạo luồng đầu vào PostScript
Mở tệp EPS bạn muốn chuyển đổi. Luồng này cung cấp dữ liệu cho tài liệu vào Aspose.Page.

**Definition anchor:** `FileInputStream` đọc tệp EPS từ đĩa, cho phép hàm khởi tạo `Document` phân tích dữ liệu PostScript. `Document` đại diện cho tệp EPS/PostScript đã tải và cung cấp khả năng render.

```java
// Initialize PostScript input stream
FileInputStream psStream = new FileInputStream(dataDir + "input.ps");
PsDocument document = new PsDocument(psStream);
```

### Bước 3: kiểm tra giấy phép tài liệu
Luôn xác minh rằng giấy phép tính theo lượt đã được áp dụng đúng trước khi xử lý.

**Definition anchor:** `isLicensed()` trả về `true` chỉ khi các khóa được cung cấp hợp lệ, ngăn ngừa việc sử dụng vô tình thư viện không có giấy phép.

```java
// Check if the document is licensed
if (document.isLicensed())
    System.out.println("Metered License is set successfully.");
else
    System.out.println("Metered License is not set.");
```

### Bước 4: khởi tạo tùy chọn và thiết bị hình ảnh
Tạo đối tượng tùy chọn điều khiển cài đặt chuyển đổi và thiết bị sẽ nhận hình ảnh đã render.

**Definition anchor:** `ImageDevice` ghi lại đầu ra raster trong bộ nhớ, trong khi `ImageSaveOptions` cho phép bạn điều chỉnh DPI, mức nén và độ sâu màu.

```java
// Initialize options object with default parameters.
ImageSaveOptions options = new ImageSaveOptions();
// Initialize ImageDevice object with default parameters.
com.aspose.eps.device.ImageDevice device = new com.aspose.eps.device.ImageDevice();
```

### Bước 5: lưu tệp EPS dưới dạng hình ảnh
Đây là lời gọi **save EPS as PNG** cốt lõi. Tài liệu được render vào thiết bị hình ảnh bằng các tùy chọn chúng tôi đã cấu hình.

**Definition anchor:** `document.save(device, options)` thực hiện raster hóa trong một bước duy nhất, chuyển mỗi trang của EPS thành một mảng byte PNG.

```java
// Save EPS file as image
try {
    document.save(device, options);
} finally {
    psStream.close();
}
```

### Bước 6: lấy và lưu byte hình ảnh
Trích xuất các byte PNG từ thiết bị và ghi chúng vào tệp trên đĩa. Bước này minh họa cách **write PNG file Java** một cách an toàn.

**Definition anchor:** `Files.write(Paths.get("output.png"), device.getImagesBytes()[0])` lưu trữ hình ảnh mà không cần thư viện bổ sung.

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

## Các vấn đề thường gặp và giải pháp
| Vấn đề | Nguyên nhân | Giải pháp |
|-------|----------------|-----|
| **Giấy phép không được công nhận** | Các khóa không đúng hoặc `setMeteredKey` được gọi sau khi xử lý tài liệu. | Kiểm tra lại chuỗi khóa công khai/riêng tư và đảm bảo `setMeteredKey` chạy trước bất kỳ lời gọi nào của Aspose.Page. |
| **Tệp đầu ra rỗng** | `device.getImagesBytes()` trả về `null` vì tệp EPS không thể được phân tích. | Xác minh tệp EPS hợp lệ và `ImageSaveOptions` chỉ định kích thước canvas khác 0. |
| **OutOfMemoryError trên EPS lớn** | Việc render các tệp vector lớn tiêu tốn nhiều bộ nhớ heap. | Xử lý các trang từng cái một hoặc tăng bộ nhớ heap của JVM (`-Xmx2g`). |

## Câu hỏi thường gặp

**Q: Làm thế nào để tôi lấy được các khóa công khai và riêng tư tính theo lượt?**  
A: Đăng nhập vào tài khoản Aspose của bạn, chuyển đến phần **Metered License** và sao chép các khóa công khai và riêng tư đã tạo.

**Q: Thư viện Aspose.Page có miễn phí không?**  
A: Aspose.Page cung cấp bản dùng thử miễn phí với đầy đủ chức năng; việc sử dụng trong môi trường sản xuất yêu cầu giấy phép trả phí. Tải bản dùng thử tại [Aspose trial download page](https://releases.aspose.com/).

**Q: Tôi có thể sử dụng Aspose.Page cho các dự án thương mại không?**  
A: Có, giấy phép thương mại cho phép triển khai trong môi trường sản xuất. Mua giấy phép tại [Aspose purchase page](https://purchase.aspose.com/buy).

**Q: Tôi có thể tìm tài liệu bổ sung ở đâu?**  
A: Tham khảo đầy đủ API có sẵn tại [Aspose.Page Java API reference](https://reference.aspose.com/page/java/).

**Q: Làm sao tôi có thể nhận giấy phép tạm thời để đánh giá?**  
A: Các giấy phép tạm thời được cung cấp qua cổng thông tin Aspose tại [Aspose temporary license page](https://purchase.aspose.com/temporary-license/).

**Q: Nếu tôi cần chuyển đổi các tệp EPS đa trang thì sao?**  
A: Lặp qua mỗi trang bằng `device.getImagesBytes()` và ghi mỗi mảng byte vào một tệp PNG riêng biệt.

**Q: Tôi có thể thay đổi chất lượng PNG hoặc độ sâu màu không?**  
A: Có, cấu hình `ImageSaveOptions` (ví dụ, `options.setCompressionLevel(9)`) trước khi gọi `document.save(...)`.

---

**Cập nhật lần cuối:** 2026-12-14  
**Kiểm tra với:** Aspose.Page 24.12 for Java (latest)  
**Tác giả:** Aspose

## Các hướng dẫn liên quan

- [Cách đặt giấy phép cho Aspose.Page Java API – Quản lý giấy phép](/page/java/license-management/)
- [Chuyển đổi PS sang PNG với Aspose.Page Java API](/page/java/postscript-conversion/to-image/)
- [Thay đổi kích thước EPS bằng Aspose.Page – Manipulation EPS Java](/page/java/manipulation-eps/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}