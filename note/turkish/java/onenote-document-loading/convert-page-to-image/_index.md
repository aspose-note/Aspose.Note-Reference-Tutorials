---
date: 2026-12-25
description: Aspose.Note ile Java kullanarak OneNote sayfalarını görüntülere dışa
  aktarmayı öğrenin. Bu adım adım rehber, OneNote'u PNG gibi görüntü formatlarına
  verimli bir şekilde nasıl dışa aktaracağınızı gösterir.
keywords:
- how to export onenote
- java convert .one file
- export onenote to image
- save onenote as png
- Aspose.Note Java
lastmod: 2026-12-25
linktitle: Java Kullanarak OneNote Sayfasını Görüntüye Dışa Aktar
og_description: Aspose.Note ile Java kullanarak OneNote sayfalarını görüntülere dışa
  aktarmayı öğrenin. Bu rehber, süreci, ön koşulları ve OneNote'u PNG, JPEG veya diğer
  formatlara hızlıca dönüştürmek için gereken kodu açıklar.
og_image_alt: 'Developer guide: export OneNote pages to images using Java and Aspose.Note'
og_title: Java kullanarak OneNote sayfalarını verimli bir şekilde görüntülere nasıl
  dışa aktarılır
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
title: Java kullanarak OneNote sayfalarını verimli bir şekilde görüntülere nasıl dışa
  aktarılır
url: /tr/java/onenote-document-loading/convert-page-to-image/
weight: 12
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Java kullanarak OneNote sayfalarını görüntülere verimli bir şekilde dışa aktarma

## Giriş

Bu öğreticide Java ve güçlü Aspose.Note kütüphanesini kullanarak **OneNote sayfalarını görüntü dosyalarına nasıl dışa aktaracağınızı** öğreneceksiniz. OneNote sayfasını bir görüntüye dönüştürmek, defter içeriğini raporlara gömmek, OneNote olmayan meslektaşlarla anlık görüntüler paylaşmak veya bir belge‑yönetim sistemi için küçük önizlemeler oluşturmak gerektiğinde faydalıdır. Kodun her satırını adım adım inceleyecek, her ayarın neden önemli olduğunu açıklayacak ve toplu senaryolar için çıktıyı nasıl ayarlayabileceğinizi göstereceğiz.

## Hızlı Yanıtlar

- **Gerekli kütüphane nedir?** Aspose.Note for Java  
- **Görüntü formatını seçebilir miyim?** Evet – JPEG, PNG, BMP, GIF ve TIFF `ImageSaveOptions` aracılığıyla  
- **Üretim için lisansa ihtiyacım var mı?** Ticari dağıtımlar için geçerli bir Aspose.Note lisansı gereklidir.  
- **Hangi sayfayı dışa aktarabilirim?** Sıfır‑tabanlı `PageIndex` ayarlanarak herhangi bir sayfa.  
- **Dönüşüm ne kadar hızlı?** Standart bir JVM üzerinde tipik sayfalar bir saniyenin altında dönüştürülür.

## OneNote sayfalarını görüntülere dışa aktarmak nedir?

OneNote sayfalarını görüntülere dışa aktarmak, sayfanın zengin içeriğini—metin, mürekkep, tablolar ve gömülü medya—JPEG veya PNG gibi statik bir raster resme dönüştürür. Bu, OneNote istemcisi yüklü olmasa bile herhangi bir cihazda görüntülenebilen taşınabilir bir görsel temsil oluşturur.

## OneNote sayfalarını dönüştürmek için Aspose.Note neden kullanılmalı?

Aspose.Note, OneNote sayfalarını **%100 düzen bütünlüğü** ile görüntülere dönüştürür, 5 görüntü formatını (JPEG, PNG, BMP, GIF, TIFF) destekler ve yazı tiplerini, mürekkep darbelerini ve gömülü nesneleri kayıpsız işler. Kütüphane Windows, Linux ve macOS JVM'lerinde çalışır, **tek bir toplu işlemde 10.000'den fazla sayfayı** işleyebilir ve tipik defterler için 200 MB'den az yığın belleği gerektirir.

## Önkoşullar

Başlamadan önce, aşağıdaki önkoşulların yerine getirildiğinden emin olun:

1. **Java Development Kit (JDK)** – JDK 11 veya daha yenisini kurun. Henüz indirmediyseniz [Oracle's official site](https://www.oracle.com/java/technologies/javase-jdk11-downloads.html) adresinden indirebilirsiniz.  
2. **Aspose.Note for Java** – En son kütüphaneyi [Aspose.Note download page](https://releases.aspose.com/note/java/) adresinden edinin. JAR dosyasını projenizin sınıf yoluna ekleyin.

## Paketleri içe aktar

`Document` sınıfı, Aspose.Note'un bellekte tek bir OneNote defterini temsil eden üst‑seviye nesnesidir. `ImageSaveOptions` sınıfı ise görüntü çıktısı için render seçeneklerini tanımlar.

```java
import java.io.IOException;
import com.aspose.note.Document;
import com.aspose.note.ImageSaveOptions;
import com.aspose.note.SaveFormat;
```

## Adım 1: OneNote belgesini yükle

`Document` sınıfı bir `.one` dosyasını yükler ve sayfalarına, bölümlerine ve kaynaklarına programatik erişim sağlar.

```java
String dataDir = "Your Document Directory";
// Load the document into Aspose.Note
Document oneFile = new Document(dataDir + "Sample1.one");
```

> **Pro tip:** Dosyanız bir JAR içinde bulunuyorsa mutlak bir yol veya kaynak akışı kullanın; bu, çalışma zamanında `FileNotFoundException` oluşmasını önler.

## Adım 2: Görüntü kaydetme seçeneklerini başlat

`ImageSaveOptions`, çıktı formatını seçmenize, DPI ayarlamanıza ve sıkıştırma kalitesini kontrol etmenize olanak tanır. `SaveFormat` değerini `Jpeg` olarak ayarlamak yaygın desteklenen bir dosya üretirken, `Png` şeffaflığı korur.

```java
// Initialize ImageSaveOptions object
ImageSaveOptions options = new ImageSaveOptions(SaveFormat.Jpeg);
```

## Adım 3: Sayfa indeksini belirt

Sayfalar sıfır‑tabanlıdır, bu yüzden `1` **ikinci** sayfayı seçer. Bu değeri ihtiyacınız olan herhangi bir sayfayı dışa aktarmak için ayarlayın veya toplu dönüşüm için tüm sayfalarda döngü oluşturun.

`options.setPageIndex(int)`, render edilecek sayfanın sıfır‑tabanlı indeksini seçer.

```java
// Specify second page for conversion
options.setPageIndex(1);
```

## Adım 4: Belgeyi görüntü olarak kaydet

`Document` nesnesinde `save` metodunu çağırmak, yapılandırdığınız seçenekleri kullanarak render edilen sayfayı dosya sistemine yazar.

`document.save(String, ImageSaveOptions)` sağlanan seçenekleri kullanarak render edilen sayfayı belirtilen dosyaya yazar.

```java
// Save the document
oneFile.save(dataDir + "ConvertSpecificPageToImage_out.jpg", options);
```

## Adım 5: Onayı yazdır

Basit bir konsol mesajı, görüntünün başarıyla oluşturulduğunu onaylar; bu, otomatik işlem hatlarında günlük tutmak için kullanışlıdır.

```java
// Print confirmation message
System.out.println("File saved: " + dataDir + "ConvertSpecificPageToImage_out.jpg");
```

## Yaygın kullanım senaryoları

- **Report generation:** OneNote ekran görüntülerini doğrudan PDF veya HTML raporlarına manuel ekran görüntüsü almadan gömün.  
- **Thumbnail creation:** Büyük bir OneNote sayfa koleksiyonu için düşük çözünürlüklü ön izlemeler oluşturun, hızlı görsel aramayı etkinleştirin.  
- **Cross‑platform sharing:** OneNote istemcisi olmayan macOS, Linux veya mobil cihaz kullanıcılarıyla bir OneNote sayfasının JPEG'ini paylaşın.

## OneNote sayfalarını görüntülere dönüştürme (alternatif senaryolar)

Dönüşüm kodunu `document.getPages()` üzerinde dönen bir döngüye yerleştirin. Her yineleme için `options.setPageIndex(i)` güncelleyin ve isteğe bağlı olarak JPEG sıkıştırmasını kontrol etmek için `options.setQuality(90)` ayarlayın. Bu desen, tek bir metod çağrısı ile tüm defterleri işleyebilmenizi sağlar ve **20.000 sayfaya kadar** olan defterleri bellek tükenmeden işleyebilir.

## Yaygın sorunlar ve çözümler

| Sorun | Sebep | Çözüm |
|-------|--------|-----|
| **Image is blank** | Sayfa indeksi aralık dışında veya belge doğru yüklenmemiş. | `options.setPageIndex` değerinin `0 .. document.getPages().size() - 1` içinde olduğundan emin olun. |
| **Unsupported format** | Belirli formatları desteklemeyen eski bir Aspose.Note sürümü kullanılıyor. | En son Aspose.Note for Java sürümüne güncelleyin. |
| **OutOfMemoryError** | Düşük bellekli bir JVM'de çok büyük sayfalar dönüştürülüyor. | Yığın boyutunu artırın (`-Xmx2g`) veya sayfaları tek tek işleyin. |

## Sıkça Sorulan Sorular

**S1: Bu yöntemle birden fazla sayfayı görüntülere dönüştürebilir miyim?**  
C: Evet. Kaydetme mantığını bir döngüye sarın ve dışa aktarmak istediğiniz her sayfa için `options.setPageIndex(i)` değiştirin.

**S2: Aspose.Note farklı OneNote dosya sürümleriyle uyumlu mu?**  
C: Kesinlikle. Aspose.Note, OneNote 2007, 2010, 2013, 2016 ve sonraki sürümlerden `.one` dosyalarını destekler.

**S3: Dönüşüm sırasında görüntü formatını ve kalitesini özelleştirebilir miyim?**  
C: Evet. `SaveFormat.Png`, `SaveFormat.Bmp` veya `SaveFormat.Tiff` seçin ve JPEG sıkıştırması için `options.setQuality(int)` (0‑100) ayarlayın.

**S4: Aspose.Note diğer programlama dilleri için destek sağlıyor mu?**  
C: Evet. .NET, Python, C++ ve daha fazlası için kütüphaneler mevcuttur; hepsi benzer işlevsellik sunar.

**S5: Ek destek veya yardım nereden bulunabilir?**  
C: [Aspose.Note forum](https://forum.aspose.com/c/note/28) adresindeki Aspose.Note forumunu ziyaret edin veya [official Aspose.Note Java documentation](https://reference.aspose.com/note/java/) adresindeki resmi belgelere bakın.

**S6: Şifre korumalı OneNote dosyalarını nasıl yönetirim?**  
C: Şifreyi programlı olarak sağlamak için belgeyi `new Document("file.one", new LoadOptions(password))` ile yükleyin.

**S7: Aspose.Note oluşturabileceği maksimum görüntü boyutu nedir?**  
C: Kütüphane, yalnızca tahsis ettiğiniz JVM yığın boyutu ile sınırlı olmak kaydıyla, 10.000 × 10.000 piksele kadar görüntü render edebilir.

---

**Son Güncelleme:** 2026-12-25  
**Test Edilen Versiyon:** Aspose.Note for Java 26.4  
**Yazar:** Aspose  

## İlgili öğreticiler

- [OneNote Sayfalarını Dışa Aktar – Belirli Sayfa Aralığını Java ile PDF'ye Dönüştür](/note/java/onenote-document-loading/convert-page-range-to-pdf/)
- [OneNote'ta Defteri Görüntüye Dönüştür - Aspose.Note](/note/java/onenote-notebook-operations/convert-notebook-to-image/)
- [Aspose Java Öğreticisi - OneNote'taki Sayfalar Hakkında Bilgi Al - Aspose.Note](/note/java/onenote-page-manipulation/get-information-about-pages/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}