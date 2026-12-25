---
date: 2026-12-25
description: Tìm hiểu cách giảm kích thước tệp EPS bằng cách cắt các tệp EPS trong
  Java sử dụng Aspose.Page – hướng dẫn từng bước cho thấy cách cắt EPS, cắt hình ảnh
  EPS và cắt tệp EPS.
images:
- /java/manipulation-eps/crop/og-image.png
keywords:
- reduce eps file size
- how to crop eps
- Aspose.Page Java
- eps cropping java
lastmod: 2026-12-25
linktitle: Cắt tệp EPS trong Java
og_description: Tìm hiểu cách giảm kích thước tệp EPS bằng cách cắt các tệp EPS trong
  Java sử dụng Aspose.Page – hướng dẫn nhanh với mã và mẹo giúp bạn cắt đồ họa và
  giảm kích thước tệp một cách hiệu quả.
og_image_alt: 'Guide: cropping EPS files in Java to reduce EPS file size with Aspose.Page'
og_title: Cách cắt các tệp EPS trong Java để giảm kích thước tệp EPS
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
      the result to an output stream. Provide the four coordinates (lower‑left x,
      lower‑left y, upper‑right x, upper‑right y) that define the area you want to
      keep. The method performs the cropping and writes the result to `output_cr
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
      [Aspose.Page releases page](https://releases.aspose.com/page/java/).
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
title: Cách cắt các tệp EPS trong Java để giảm kích thước tệp EPS
url: /vi/java/manipulation-eps/crop/
weight: 10
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cách cắt ảnh EPS trong Java để giảm kích thước tệp EPS

## Giới thiệu
Nếu bạn cần **cắt EPS** các tệp một cách lập trình trong một ứng dụng Java và muốn **giảm kích thước tệp EPS**, bạn đã đến đúng nơi. Trong hướng dẫn này, chúng tôi sẽ đi qua toàn bộ quá trình cắt một hình ảnh EPS bằng thư viện mạnh mẽ Aspose.Page for Java. Khi kết thúc, bạn sẽ hiểu tại sao việc cắt EPS lại quan trọng, xem mã chính xác bạn cần, và sẵn sàng tích hợp giải pháp vào dự án của mình.

## Câu trả lời nhanh
- **Thư viện nào xử lý việc cắt EPS trong Java?** Aspose.Page for Java.  
- **Mất bao lâu để triển khai một phép cắt cơ bản?** Khoảng 5‑10 phút.  
- **Tôi có cần giấy phép cho việc phát triển không?** Bản dùng thử miễn phí đủ cho việc đánh giá; giấy phép thương mại cần thiết cho môi trường sản xuất.  
- **Các phiên bản Java nào được hỗ trợ?** Java 8 và các phiên bản mới hơn.  
- **Tôi có thể định nghĩa bất kỳ hộp bao tùy chỉnh nào không?** Có – bạn cung cấp các tọa độ cần thiết.

## EPS cropping là gì và tại sao sử dụng nó?
EPS cropping tạo ra một hộp bao mới xác định vùng hiển thị của tệp EPS. Nó cho phép bạn loại bỏ khoảng trắng không cần thiết, cô lập đồ họa bạn cần, và do đó **giảm kích thước tệp EPS** trong khi giữ nguyên nội dung hình ảnh. Bằng cách định nghĩa lại hộp bao, bạn tránh việc nhúng các lề trống mà nếu không sẽ làm tệp phình to, giúp các PDF hoặc báo cáo sau này trở nên gọn hơn và render nhanh hơn.

## Tại sao cần cắt các tệp EPS?
Việc cắt các tệp EPS cho phép bạn **giảm kích thước tệp lên đến 30 %**, loại bỏ các lề thừa, và chuẩn hoá đồ họa cho các quy trình xử lý hàng loạt. Điều này đặc biệt hữu ích khi bạn cần nhúng hàng chục tài nguyên EPS vào một PDF duy nhất, hoặc khi bạn cung cấp đồ họa cho các thiết bị tiêu thụ năng lượng thấp, nơi mỗi kilobyte đều quan trọng. Việc giảm kích thước cũng tăng tốc truyền tải qua mạng và cải thiện thời gian tải tài liệu tổng thể.

## Yêu cầu trước
Trước khi chúng ta bắt đầu với mã, hãy chắc chắn rằng bạn có:

- **Thư viện Aspose.Page for Java** đã được cài đặt – tải xuống từ trang chính thức [Aspose.Page for Java release page](https://releases.aspose.com/page/java/) hoặc từ trang chính [Aspose.Page releases page](https://releases.aspose.com/).  
- **Bộ công cụ phát triển Java (JDK)** phiên bản 8 trở lên đã được cài đặt trên máy của bạn.  
- **Một thư mục** để lưu trữ EPS đầu vào (`input.eps`) và tệp EPS đã cắt (`output_crop.eps`).

## Nhập các gói
Đầu tiên, nhập các lớp Java cần thiết. Đoạn mã này giữ nguyên như trong hướng dẫn gốc:

```java
import java.io.FileInputStream;
import java.io.FileOutputStream;
import com.aspose.eps.PsDocument;
```

## Cách cắt ảnh EPS trong Java
Tải EPS nguồn của bạn, định nghĩa một hộp bao mới, và gọi API cắt – toàn bộ thao tác được hoàn thành trong năm bước ngắn gọn.

### Bước 1: đặt thư mục tài liệu và luồng đầu vào
```java
// The path to the documents directory.
String dataDir = "Your Document Directory";
// Create an input stream for EPS file
FileInputStream inputEpsStream = new FileInputStream(dataDir + "input.eps");
```
Ở đây chúng tôi chỉ định mã tới thư mục chứa tệp EPS nguồn và mở một luồng để đọc nó.

### Bước 2: khởi tạo đối tượng PsDocument
Lớp `PsDocument` đại diện cho một tệp EPS trong bộ nhớ, cho phép bạn đọc và sửa đổi các thuộc tính của nó.  
```java
// Initialize PsDocument object with input stream
PsDocument doc = new PsDocument(inputEpsStream);
```
Đối tượng này cung cấp cho bạn quyền truy cập vào hộp bao gốc và các siêu dữ liệu khác.

### Bước 3: trích xuất hộp bao ban đầu
```java
// Get initial bounding box of EPS image
int[] initialBoundingBox = doc.extractEpsBoundingBox();
```
Việc trích xuất hộp bao gốc cung cấp cho bạn các tọa độ của khu vực hiển thị hiện tại – hữu ích để quyết định bạn cần cắt bao nhiêu.

### Bước 4: tạo luồng đầu ra
```java
// Create output stream for PostScript document
FileOutputStream outputEpsStream = new FileOutputStream(dataDir + "output_crop.eps");
```
Chúng tôi mở một luồng nơi EPS đã cắt sẽ được ghi.

### Bước 5: định nghĩa hộp bao mới và cắt
Phương thức `cropEps` cắt tài liệu theo một hộp bao mới và ghi kết quả vào luồng đầu ra.  
```java
// Create new bounding box
float[] newBoundingBox = new float[] { 260, 300, 480, 432 };
// Crop EPS image and save to the output stream
doc.cropEps(outputEpsStream, newBoundingBox);
```
Cung cấp bốn tọa độ (x trái‑dưới, y trái‑dưới, x phải‑trên, y phải‑trên) xác định khu vực bạn muốn giữ lại. Phương thức thực hiện việc cắt và ghi kết quả vào `output_crop.eps`.

## Các vấn đề thường gặp và giải pháp
- **Tọa độ không đúng:** EPS sử dụng đơn vị điểm (1/72 inch). Nếu việc cắt bị lệch, hãy kiểm tra lại việc chuyển đổi đơn vị.  
- **Lỗi không tìm thấy tệp:** Đảm bảo `dataDir` kết thúc bằng dấu phân cách đường dẫn thích hợp (`/` hoặc `\`).  
- **Ngoại lệ giấy phép:** Chạy mã mà không có giấy phép hợp lệ có thể thêm watermark vào đầu ra. Áp dụng giấy phép tạm thời hoặc vĩnh viễn trước khi sử dụng trong môi trường sản xuất.

## Câu hỏi thường gặp

**Q: Aspose.Page có tương thích với Java 8 không?**  
A: Có, Aspose.Page hoạt động với Java 8 và các phiên bản sau này.

**Q: Tôi có thể sử dụng Aspose.Page cho các dự án thương mại không?**  
A: Chắc chắn. Cần có giấy phép thương mại cho việc triển khai trong môi trường sản xuất. Bạn có thể mua tại [Aspose purchase page](https://purchase.aspose.com/buy).

**Q: Tôi có thể tìm tài nguyên bổ sung và hỗ trợ cộng đồng ở đâu?**  
A: Truy cập diễn đàn chính thức [Aspose.Page forum](https://forum.aspose.com/c/page/39) để thảo luận, mẫu mã và mẹo khắc phục sự cố.

**Q: Có bản dùng thử miễn phí để thử nghiệm không?**  
A: Có, bạn có thể tải bản dùng thử miễn phí của Aspose.Page từ trang phát hành [Aspose.Page releases page](https://releases.aspose.com/page/java/).

**Q: Làm thế nào để tôi nhận được giấy phép tạm thời cho việc đánh giá ngắn hạn?**  
A: Giấy phép tạm thời có thể được yêu cầu qua cổng giấy phép [temporary license request page](https://purchase.aspose.com/temporary-license/).

## Kết luận
Bây giờ bạn đã biết **cách cắt các tệp EPS** trong Java bằng Aspose.Page để **giảm kích thước tệp EPS**. Bằng cách định nghĩa một hộp bao tùy chỉnh và gọi `cropEps`, bạn có thể loại bỏ các lề không mong muốn hoặc cô lập các phần cụ thể của đồ họa EPS chỉ với vài dòng mã. Tích hợp đoạn mã này vào các quy trình xử lý tài liệu lớn hơn để tự động hoá việc thao tác EPS, **cắt ảnh EPS**, và **cắt nội dung tệp EPS** một cách hiệu quả.

---

**Cập nhật lần cuối:** 2026-12-25  
**Được kiểm tra với:** Aspose.Page for Java 24.11  
**Tác giả:** Aspose

## Các hướng dẫn liên quan

- [Cách thay đổi kích thước tệp EPS trong Java với Aspose.Page](/page/java/manipulation-eps/resize/)
- [Chuyển đổi EPS sang PNG với Aspose.Page Java (Giấy phép Đoạn)](/page/java/license-management/set-metered-license/)
- [Hướng dẫn Aspose Page Java – Thêm siêu dữ liệu XMP vào tệp EPS](/page/java/xmp-metadata-manipulation/add-metadata/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}