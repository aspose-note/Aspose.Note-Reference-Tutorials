---
date: 2026-12-25
description: Tìm hiểu cách xuất các trang OneNote sang hình ảnh bằng Java với Aspose.Note.
  Hướng dẫn chi tiết này chỉ cho bạn cách xuất OneNote sang các định dạng hình ảnh
  như PNG một cách hiệu quả.
keywords:
- how to export onenote
- java convert .one file
- export onenote to image
- save onenote as png
- Aspose.Note Java
lastmod: 2026-12-25
linktitle: Xuất Trang OneNote sang Hình ảnh bằng Java
og_description: Tìm hiểu cách xuất các trang OneNote sang hình ảnh bằng Java với Aspose.Note.
  Hướng dẫn này giải thích quy trình, các yêu cầu trước và mã để chuyển đổi OneNote
  sang PNG, JPEG hoặc các định dạng khác một cách nhanh chóng.
og_image_alt: 'Developer guide: export OneNote pages to images using Java and Aspose.Note'
og_title: Cách xuất các trang OneNote sang hình ảnh một cách hiệu quả bằng Java
schemas:
- author: Aspose
  dateModified: '2026-12-25'
  description: Learn how to export OneNote pages to images using Java with Aspose.Note.
    This step‑by‑step guide shows you how to export OneNote to image formats such
    as PNG efficiently.
  headline: How to export OneNote pages to images efficiently using Java
  type: TechArticle
- questions:
  - answer: Aspose.Note for Java
    question: What library is required?
  - answer: Yes – JPEG, PNG, BMP, GIF, and TIFF via `ImageSaveOptions`
    question: Can I choose the image format?
  - answer: A valid Aspose.Note license is required for commercial deployments.
    question: Do I need a license for production?
  - answer: Any page by setting the zero‑based `PageIndex`.
    question: Which page can I export?
  - answer: Typical pages convert in under a second on a standard JVM.
    question: How fast is the conversion?
  type: FAQPage
second_title: Aspose.Note Java API
tags:
- export onenote
- Aspose.Note
- java onenote conversion
- image export
title: Cách xuất các trang OneNote sang hình ảnh một cách hiệu quả bằng Java
url: /vi/java/onenote-document-loading/convert-page-to-image/
weight: 12
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cách xuất các trang OneNote thành hình ảnh một cách hiệu quả bằng Java

## Giới thiệu

Trong hướng dẫn này, bạn sẽ học **cách xuất các trang OneNote thành tệp hình ảnh** bằng Java và thư viện mạnh mẽ Aspose.Note. Chuyển đổi một trang OneNote thành hình ảnh hữu ích khi bạn cần nhúng nội dung sổ ghi chú vào báo cáo, chia sẻ ảnh chụp nhanh với đồng nghiệp không có OneNote, hoặc tạo ảnh thu nhỏ cho hệ thống quản lý tài liệu. Chúng tôi sẽ đi qua từng dòng mã, giải thích lý do mỗi cài đặt quan trọng, và chỉ cho bạn cách điều chỉnh đầu ra cho các kịch bản batch.

## Câu trả lời nhanh
- **Thư viện nào được yêu cầu?** Aspose.Note for Java  
- **Tôi có thể chọn định dạng hình ảnh không?** Có – JPEG, PNG, BMP, GIF, và TIFF qua `ImageSaveOptions`  
- **Tôi có cần giấy phép cho môi trường sản xuất không?** Một giấy phép Aspose.Note hợp lệ là bắt buộc cho triển khai thương mại.  
- **Trang nào tôi có thể xuất?** Bất kỳ trang nào bằng cách đặt `PageIndex` bắt đầu từ 0.  
- **Quá trình chuyển đổi nhanh như thế nào?** Các trang điển hình chuyển đổi dưới một giây trên JVM tiêu chuẩn.

## Xuất các trang OneNote thành hình ảnh là gì?
Xuất các trang OneNote thành hình ảnh chuyển đổi nội dung phong phú của trang — văn bản, nét bút, bảng và phương tiện nhúng — thành một bức tranh raster tĩnh như JPEG hoặc PNG. Điều này tạo ra một biểu diễn hình ảnh di động có thể hiển thị trên bất kỳ thiết bị nào, ngay cả khi client OneNote không được cài đặt.

## Tại sao sử dụng Aspose.Note để chuyển đổi các trang OneNote?
Aspose.Note chuyển đổi các trang OneNote thành hình ảnh với **độ chính xác bố cục 100 %**, hỗ trợ 5 định dạng hình ảnh (JPEG, PNG, BMP, GIF, TIFF) và xử lý phông chữ, nét bút, và các đối tượng nhúng mà không mất mát. Thư viện chạy trên JVM của Windows, Linux và macOS, xử lý **hơn 10.000 trang trong một batch duy nhất**, và yêu cầu dưới 200 MB bộ nhớ heap cho các sổ ghi chú điển hình.

## Yêu cầu trước

Trước khi bắt đầu, hãy đảm bảo bạn đã có các yêu cầu sau:

1. **Bộ công cụ phát triển Java (JDK)** – Cài đặt JDK 11 hoặc mới hơn. Bạn có thể tải xuống từ [trang chính thức của Oracle](https://www.oracle.com/java/technologies/javase-jdk11-downloads.html) nếu chưa có.  
2. **Aspose.Note for Java** – Lấy thư viện mới nhất từ [trang tải xuống Aspose.Note](https://releases.aspose.com/note/java/). Thêm JAR vào classpath của dự án.

## Nhập các gói

Lớp `Document` là đối tượng cấp cao nhất của Aspose.Note đại diện cho một sổ OneNote duy nhất trong bộ nhớ. Lớp `ImageSaveOptions` định nghĩa các tùy chọn render cho đầu ra hình ảnh.

```java
import java.io.IOException;
import com.aspose.note.Document;
import com.aspose.note.ImageSaveOptions;
import com.aspose.note.SaveFormat;
```

## Bước 1: Tải tài liệu OneNote

Lớp `Document` tải tệp `.one` và cung cấp cho bạn quyền truy cập lập trình vào các trang, phần và tài nguyên của nó.

```java
String dataDir = "Your Document Directory";
// Load the document into Aspose.Note
Document oneFile = new Document(dataDir + "Sample1.one");
```

> **Mẹo chuyên nghiệp:** Sử dụng đường dẫn tuyệt đối hoặc luồng tài nguyên nếu tệp của bạn nằm trong JAR; cách này tránh `FileNotFoundException` tại thời gian chạy.

## Bước 2: Khởi tạo tùy chọn lưu hình ảnh

`ImageSaveOptions` cho phép bạn chọn định dạng đầu ra, đặt DPI và kiểm soát chất lượng nén. Đặt `SaveFormat` thành `Jpeg` tạo ra tệp được hỗ trợ rộng rãi, trong khi `Png` giữ nguyên độ trong suốt.

```java
// Initialize ImageSaveOptions object
ImageSaveOptions options = new ImageSaveOptions(SaveFormat.Jpeg);
```

## Bước 3: Chỉ định chỉ mục trang

Các trang được đánh chỉ số bắt đầu từ 0, vì vậy `1` chọn **trang thứ hai**. Điều chỉnh giá trị này để xuất bất kỳ trang nào bạn cần, hoặc lặp qua tất cả các trang để chuyển đổi batch.

`options.setPageIndex(int)` chọn chỉ mục bắt đầu từ 0 của trang sẽ được render.

```java
// Specify second page for conversion
options.setPageIndex(1);
```

## Bước 4: Lưu tài liệu dưới dạng hình ảnh

Gọi `save` trên đối tượng `Document` sẽ ghi trang đã render vào hệ thống tệp sử dụng các tùy chọn bạn đã cấu hình.

`document.save(String, ImageSaveOptions)` ghi trang đã render vào tệp được chỉ định bằng các tùy chọn đã cung cấp.

```java
// Save the document
oneFile.save(dataDir + "ConvertSpecificPageToImage_out.jpg", options);
```

## Bước 5: In xác nhận

Một thông báo console đơn giản xác nhận rằng hình ảnh đã được tạo thành công, rất hữu ích cho việc ghi log trong các pipeline tự động.

```java
// Print confirmation message
System.out.println("File saved: " + dataDir + "ConvertSpecificPageToImage_out.jpg");
```

## Các trường hợp sử dụng phổ biến

- **Tạo báo cáo:** Nhúng ảnh chụp màn hình OneNote trực tiếp vào báo cáo PDF hoặc HTML mà không cần chụp màn hình thủ công.  
- **Tạo ảnh thu nhỏ:** Tạo các bản xem trước độ phân giải thấp cho một bộ sưu tập lớn các trang OneNote, cho phép tìm kiếm hình ảnh nhanh.  
- **Chia sẻ đa nền tảng:** Chia sẻ JPEG của một trang OneNote với người dùng trên macOS, Linux hoặc thiết bị di động không có client OneNote.

## Cách chuyển đổi các trang OneNote thành hình ảnh (kịch bản thay thế)

Đặt mã chuyển đổi bên trong một vòng lặp lặp qua `document.getPages()`. Cập nhật `options.setPageIndex(i)` cho mỗi vòng lặp, và tùy chọn điều chỉnh `options.setQuality(90)` để kiểm soát nén JPEG. Mẫu này cho phép bạn xử lý toàn bộ sổ ghi chú bằng một lời gọi phương thức duy nhất, xử lý các sổ ghi chú **lên tới 20.000 trang** mà không làm cạn kiệt bộ nhớ.

## Các vấn đề thường gặp và giải pháp

| Vấn đề | Nguyên nhân | Giải pháp |
|-------|------------|----------|
| **Hình ảnh trống** | Chỉ mục trang ngoài phạm vi hoặc tài liệu không được tải đúng cách. | Xác minh `options.setPageIndex` nằm trong khoảng `0 .. document.getPages().size() - 1`. |
| **Định dạng không được hỗ trợ** | Sử dụng phiên bản Aspose.Note cũ hơn không có một số định dạng. | Cập nhật lên phiên bản Aspose.Note for Java mới nhất. |
| **OutOfMemoryError** | Chuyển đổi các trang rất lớn trên JVM có bộ nhớ thấp. | Tăng kích thước heap (`-Xmx2g`) hoặc xử lý các trang từng cái một. |

## Câu hỏi thường gặp

**Q1: Tôi có thể chuyển đổi nhiều trang thành hình ảnh bằng phương pháp này không?**  
A: Có. Đặt logic lưu trong vòng lặp và thay đổi `options.setPageIndex(i)` cho mỗi trang bạn muốn xuất.

**Q2: Aspose.Note có tương thích với các phiên bản tệp OneNote khác nhau không?**  
A: Chắc chắn. Aspose.Note hỗ trợ các tệp `.one` từ OneNote 2007, 2010, 2013, 2016 và các phiên bản sau.

**Q3: Tôi có thể tùy chỉnh định dạng và chất lượng hình ảnh trong quá trình chuyển đổi không?**  
A: Có. Chọn `SaveFormat.Png`, `SaveFormat.Bmp`, hoặc `SaveFormat.Tiff`, và đặt `options.setQuality(int)` cho nén JPEG (0‑100).

**Q4: Aspose.Note có hỗ trợ các ngôn ngữ lập trình khác không?**  
A: Có. Thư viện có sẵn cho .NET, Python, C++, và hơn thế nữa, tất cả đều cung cấp chức năng tương đương.

**Q5: Tôi có thể tìm hỗ trợ hoặc trợ giúp bổ sung ở đâu?**  
A: Truy cập diễn đàn Aspose.Note tại [Aspose.Note forum](https://forum.aspose.com/c/note/28) hoặc tham khảo tài liệu chính thức tại [official Aspose.Note Java documentation](https://reference.aspose.com/note/java/).

**Q6: Làm thế nào để xử lý các tệp OneNote được bảo vệ bằng mật khẩu?**  
A: Tải tài liệu bằng `new Document("file.one", new LoadOptions(password))` để cung cấp mật khẩu theo chương trình.

**Q7: Kích thước hình ảnh tối đa mà Aspose.Note có thể tạo là bao nhiêu?**  
A: Thư viện có thể tạo hình ảnh lên tới 10.000 × 10.000 pixel, chỉ bị giới hạn bởi kích thước heap JVM bạn cấp phát.

**Cập nhật lần cuối:** 2026-12-25  
**Kiểm thử với:** Aspose.Note for Java 26.4  
**Tác giả:** Aspose  



## Các hướng dẫn liên quan

- [Xuất các trang OneNote – Chuyển đổi phạm vi trang cụ thể sang PDF bằng Java](/note/java/onenote-document-loading/convert-page-range-to-pdf/)
- [Chuyển đổi sổ ghi chú sang hình ảnh trong OneNote - Aspose.Note](/note/java/onenote-notebook-operations/convert-notebook-to-image/)
- [Hướng dẫn Java Aspose - Lấy thông tin về các trang trong OneNote - Aspose.Note](/note/java/onenote-page-manipulation/get-information-about-pages/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}