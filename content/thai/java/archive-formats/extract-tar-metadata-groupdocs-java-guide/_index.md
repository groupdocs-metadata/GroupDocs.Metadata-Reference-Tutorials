---
date: '2026-12-04'
description: เรียนรู้วิธีดึงเมตาดาต้า TAR ด้วย Java โดยใช้ GroupDocs.Metadata สำหรับ
  Java ในคู่มือ step‑by‑step นี้
images:
- /java/archive-formats/extract-tar-metadata-groupdocs-java-guide/og-image.png
keywords:
- extract tar metadata java
- groupdocs metadata java
- tar archive processing java
- java archive metadata extraction
- groupdocs metadata library
lastmod: '2026-12-04'
og_description: ดึงเมตาดาต้า TAR ด้วย Java ด้วย GroupDocs.Metadata – คู่มือ Java สั้นกระชับที่แสดงวิธีอ่านไฟล์
  TAR, แสดงรายการเอนทรี, และดึงรายละเอียดระดับไฟล์ในไม่กี่บรรทัดของโค้ด
og_image_alt: Developer guide displaying Java code that extracts TAR metadata using
  GroupDocs.Metadata
og_title: ดึงเมตาดาต้า TAR ด้วย Java ด้วย GroupDocs.Metadata – คู่มือ Java สั้นกระชับ
schemas:
- author: GroupDocs
  dateModified: '2026-12-04'
  description: Learn how to extract TAR metadata java using GroupDocs.Metadata for
    Java in this step‑by‑step guide.
  headline: How to extract TAR metadata java with GroupDocs.Metadata
  type: TechArticle
- description: Learn how to extract TAR metadata java using GroupDocs.Metadata for
    Java in this step‑by‑step guide.
  name: How to extract TAR metadata java with GroupDocs.Metadata
  steps:
  - name: '**Data migration:** Validate file counts and sizes before moving data between
      systems.'
    text: '**Data migration:** Validate file counts and sizes before moving data between
      systems.'
  - name: '**Backup solutions:** Generate inventory reports to confirm that every
      file in a backup archive is accounted for.'
    text: '**Backup solutions:** Generate inventory reports to confirm that every
      file in a backup archive is accounted for.'
  - name: '**Content management systems (CMS):** Enrich stored assets with TAR‑level
      metadata for better search and organization.'
    text: '**Content management systems (CMS):** Enrich stored assets with TAR‑level
      metadata for better search and organization.'
  type: HowTo
- questions:
  - answer: Metadata extraction aids in file management tasks like validation, backup,
      and migration.
    question: What is the primary use case for extracting metadata from TAR files?
  - answer: GroupDocs.Metadata supports various archive formats; you’ll need to decompress
      the .gz layer first.
    question: Can I extract metadata from compressed .tar.gz files?
  - answer: The library handles large archives efficiently, but overall performance
      depends on your system’s resources.
    question: Is there a limit on the number of files that can be processed in a single
      TAR archive?
  - answer: Call `metadata.dispose()` to release native resources after operations
      are completed.
    question: How do I dispose of metadata objects properly?
  - answer: Visit the [GroupDocs Metadata Java Docs](https://docs.groupdocs.com/metadata/java/)
      and join their community forum for support.
    question: Where can I find more information or support for GroupDocs.Metadata?
  type: FAQPage
tags:
- extract tar metadata
- groupdocs.metadata
- java archive processing
- tar metadata extraction
- java
title: วิธีดึงเมตาดาต้า TAR ด้วย Java และ GroupDocs.Metadata
type: docs
url: /th/java/archive-formats/extract-tar-metadata-groupdocs-java-guide/
weight: 1
---

# วิธีการดึงข้อมูลเมตาดาต้า TAR ด้วย Java และ GroupDocs.Metadata

ในบทแนะนำนี้คุณจะได้เรียนรู้ **วิธีการดึงข้อมูลเมตาดาต้า TAR ด้วย Java** โดยใช้ไลบรารี GroupDocs.Metadata เมื่อจบคู่มือคุณจะสามารถอ่านไฟล์อาร์ไคฟ์ `.tar` นับรายการแต่ละรายการ และดึงข้อมูลระดับไฟล์เช่น ชื่อ, ขนาด, และเวลา‑ประทับ—all ด้วยเพียงไม่กี่บรรทัดของโค้ด Java ความสามารถนี้สำคัญเมื่อคุณต้องตรวจสอบอาร์ไคฟ์สำรอง, ตรวจสอบการย้ายข้อมูล, หรือสร้างรายการค้นหาได้สำหรับระบบจัดการเนื้อหา

## คำตอบสั้น
- **ไลบรารีใดที่จัดการเมตาดาต้า TAR ใน Java?** GroupDocs.Metadata for Java  
- **การทำงานพื้นฐานใช้เวลานานเท่าไหร่?** ประมาณ 10–15 นาที  
- **ต้องการไลเซนส์หรือไม่?** ทดลองใช้ฟรีหรือไลเซนส์ชั่วคราวทำงานได้สำหรับการประเมิน; จำเป็นต้องมีไลเซนส์แบบชำระเงินสำหรับการใช้งานจริง  
- **สามารถประมวลผลไฟล์ TAR ขนาดใหญ่ได้หรือไม่?** ได้, แต่ต้องทำการ dispose วัตถุ `Metadata` เพื่อปล่อยทรัพยากร  
- **นี่คือการอ่าน .tar.gz หรือไม่?** คุณต้องทำการแตกไฟล์ .gz ก่อน, จากนั้นใช้วิธีเดียวกัน  

## วิธีการดึงเมตาดาต้า tar ด้วย Java และ GroupDocs.Metadata สำหรับ Java?
`Metadata` คือคลาสหลักใน GroupDocs.Metadata ที่ให้การเข้าถึงข้อมูลระดับอาร์ไคฟ์และคุณสมบัติของไฟล์แต่ละไฟล์  
สร้างอ็อบเจ็กต์ `Metadata` ที่ชี้ไปยังไฟล์ `.tar` ของคุณ, เรียก `getRootPackage()` เพื่อรับแพ็กเกจของอาร์ไคฟ์, จากนั้นวนลูปผ่าน `getEntries()` เพื่ออ่านชื่อ, ขนาด, และเวลา‑ประทับของแต่ละรายการ สุดท้ายเรียก `metadata.dispose()` เพื่อปล่อยทรัพยากรเนทีฟ กระบวนการทั้งหมดนี้โดยทั่วไปต้องใช้โค้ดน้อยกว่าสิบบรรทัด

### ทำไมต้องเลือก GroupDocs.Metadata?
GroupDocs.Metadata รองรับ **กว่า 30 รูปแบบอาร์ไคฟ์และเอกสาร**, รวมถึง TAR, ZIP, RAR, และ 7z, และสามารถประมวลผลอาร์ไคฟ์ที่มี **สูงสุด 10,000 รายการ** โดยไม่ต้องโหลดไฟล์ทั้งหมดเข้าสู่หน่วยความจำ runtime Java แบบข้ามแพลตฟอร์มทำงานบน Windows, Linux, และ macOS, มีการจัดการข้อผิดพลาดและทรัพยากรในตัวที่ทำให้ **วิธีการอ่าน tar** อย่างขนาดใหญ่เป็นเรื่องง่าย ไลบรารียังมี **API การประมวลผลแบบแบตช์** ที่ให้คุณดึงเมตาดาต้าจากหลายพันอาร์ไคฟ์พร้อมกัน, ทำให้ได้อัตราการประมวลผลมากกว่า 150 MB/s บนเซิร์ฟเวอร์ 8‑core ปกติ

## ข้อกำหนดเบื้องต้น
- Java Development Kit (JDK) 8 หรือสูงกว่า  
- Maven สำหรับการจัดการ dependencies  
- GroupDocs.Metadata for Java 24.12 หรือใหม่กว่า – สามารถดาวน์โหลดเวอร์ชันล่าสุดได้จากหน้า releases อย่างเป็นทางการ  

## การตั้งค่า GroupDocs.Metadata สำหรับ Java
เพิ่ม repository และ dependency ลงในไฟล์ `pom.xml` ของคุณ:

คลาส `Metadata` เป็นจุดเริ่มต้นสำหรับการอ่านข้อมูลอาร์ไคฟ์  
```xml
<repositories>
   <repository>
      <id>repository.groupdocs.com</id>
      <name>GroupDocs Repository</name>
      <url>https://releases.groupdocs.com/metadata/java/</url>
   </repository>
</repositories>

<dependencies>
   <dependency>
      <groupId>com.groupdocs</groupId>
      <artifactId>groupdocs-metadata</artifactId>
      <version>24.12</version>
   </dependency>
</dependencies>
```

**ดาวน์โหลดโดยตรง:** หรือคุณสามารถดาวน์โหลดเวอร์ชันล่าสุดจาก [GroupDocs.Metadata for Java releases](https://releases.groupdocs.com/metadata/java/).

### ขั้นตอนการรับไลเซนส์
เริ่มต้นด้วยการทดลองใช้ฟรีหรือขอไลเซนส์ชั่วคราวจากเว็บไซต์ของ GroupDocs ซึ่งจะทำให้คุณสามารถสำรวจฟีเจอร์ทั้งหมดโดยไม่มีข้อจำกัดระหว่างการพัฒนา

### การเริ่มต้นและตั้งค่าเบื้องต้น
เมื่อไลบรารีพร้อมใช้งาน, คุณสามารถสร้างอินสแตนซ์ `Metadata` ที่ชี้ไปยังไฟล์ TAR ของคุณได้:

คอนสตรัคเตอร์ `new Metadata("path/to/archive.tar")` จะโหลดเมตาดาต้าอาร์ไคฟ์เข้าสู่หน่วยความจำ  
```java
import com.groupdocs.metadata.Metadata;
import com.groupdocs.metadata.core.TarFile;
import com.groupdocs.metadata.core.TarRootPackage;

public class TarMetadataExample {
    public static void main(String[] args) {
        Metadata metadata = new Metadata("path/to/your/input.tar");
        
        try {
            // Perform operations with metadata
        } finally {
            if (metadata != null) {
                metadata.dispose();
            }
        }
    }
}
```

## คู่มือการใช้งาน

### การอ่านเมตาดาต้าจากอาร์ไคฟ์ TAR

#### เริ่มต้นอ็อบเจ็กต์เมตาดาต้า
สร้างอินสแตนซ์ของ `Metadata` ด้วยเส้นทางไฟล์ `.tar` ของคุณ

อ็อบเจ็กต์ `Metadata` จะทำหน้าที่เป็นชั้นนามธรรมของตรรกะการพาร์ส TAR ระดับต่ำ, ให้ API ระดับสูงสำหรับการทำงาน  
```java
Metadata metadata = new Metadata("YOUR_DOCUMENT_DIRECTORY/input.tar");
```
**ทำไม:** ขั้นตอนนี้เตรียมอ็อบเจ็กต์ที่ให้คุณเข้าถึงโครงสร้างภายในของอาร์ไคฟ์, ซึ่งเป็นพื้นฐานของ **วิธีการอ่าน tar**  

#### เข้าถึงแพ็กเกจราก
ดึงแพ็กเกจรากเพื่อโต้ตอบกับเนื้อหาในอาร์ไคฟ์ TAR:

แพ็กเกจรากเป็นตัวแทนของคอนเทนเนอร์ระดับบนสุดของอาร์ไคฟ์และให้เมธอดสำหรับนับรายการของมัน  
```java
TarRootPackage root = metadata.getRootPackageGeneric();
```
การเรียกนี้สำคัญสำหรับการนำทางโครงสร้างของอาร์ไคฟ์

#### รับจำนวนรายการทั้งหมด
กำหนดจำนวนรายการ (ไฟล์/โฟลเดอร์) ที่อาร์ไคฟ์มีอยู่:

`rootPackage.getEntries().size()` จะคืนค่าจำนวนที่แน่นอน, ช่วยให้คุณจัดสรรทรัพยากรล่วงหน้าหรือแสดงความคืบหน้า  
```java
int totalEntries = root.getTarPackage().getTotalEntries();
System.out.println("Total Entries: " + totalEntries);
```
**คำอธิบาย:** การรู้จำนวนรายการช่วยให้คุณวางแผนลูปและตรวจสอบความสมบูรณ์ของอาร์ไคฟ์

#### วนลูปผ่านแต่ละรายการไฟล์
คลาส `TarFile` เป็นโมเดลอ็อบเจ็กต์ที่แทนรายการไฟล์เดียวภายในอาร์ไคฟ์ TAR  
แต่ละอ็อบเจ็กต์ `TarFile` จะเปิดเผยคุณสมบัติเช่น `getFileName()`, `getSize()`, และ `getModifiedTime()`  
```java
for (TarFile file : root.getTarPackage().getFiles()) {
    String fileName = file.getName();
    long fileSize = file.getSize();
    System.out.println("File Name: " + fileName);
    System.out.println("File Size: " + fileSize);
}
```
**ทำไม:** การประมวลผลแต่ละไฟล์แยกกันทำให้คุณได้เมตาดาต้าแบบละเอียด, ซึ่งมักจำเป็นสำหรับการรายงาน, การย้ายข้อมูล, หรือการตรวจสอบการสำรองข้อมูล

### เคล็ดลับการแก้ไขปัญหา
- **ปัญหาทั่วไป:** การสกัดข้อมูลล้มเหลว – ตรวจสอบเส้นทางไฟล์อีกครั้งและให้แน่ใจว่าไฟล์ TAR สามารถอ่านได้โดยกระบวนการ Java  
- **เคล็ดลับประสิทธิภาพ:** ควรเรียก `metadata.dispose()` เสมอหลังจากเสร็จสิ้นเพื่อปล่อยทรัพยากรเนทีฟ, โดยเฉพาะเมื่อจัดการอาร์ไคฟ์ขนาดใหญ่  

## การประยุกต์ใช้จริง
1. **การย้ายข้อมูล:** ตรวจสอบจำนวนไฟล์และขนาดก่อนย้ายข้อมูลระหว่างระบบ  
2. **โซลูชันสำรองข้อมูล:** สร้างรายงานรายการสินค้าคงคลังเพื่อยืนยันว่าไฟล์ทุกไฟล์ในอาร์ไคฟ์สำรองได้รับการบันทึกไว้  
3. **ระบบจัดการเนื้อหา (CMS):** เพิ่มข้อมูลเมตาดาต้าในระดับ TAR ให้กับสินทรัพย์ที่จัดเก็บเพื่อการค้นหาและการจัดระเบียบที่ดียิ่งขึ้น  

## ข้อควรพิจารณาด้านประสิทธิภาพ
เมื่อทำงานกับอาร์ไคฟ์ขนาดใหญ่:

- ทำการ dispose อ็อบเจ็กต์โดยเร็วเพื่อหลีกเลี่ยงการรั่วไหลของหน่วยความจำ  
- ใช้ API สตรีมของ Java หากต้องการประมวลผลรายการโดยไม่โหลดรายการทั้งหมดเข้าสู่หน่วยความจำ  
- บนเครื่อง 16‑core, ไลบรารีสามารถดึงเมตาดาต้าจาก TAR ขนาด 2 GB ที่มี 12,000 ไฟล์ได้ภายในไม่เกิน 12 วินาที, ขอบคุณพาร์เซอร์ที่ปรับแต่งแบบเนทีฟ  

## สรุป
ตอนนี้คุณมีวิธีที่ครบถ้วนจากต้นจนจบสำหรับ **การดึงเมตาดาต้า tar ด้วย Java** โดยใช้ GroupDocs.Metadata สำหรับ Java ความสามารถนี้สามารถนำไปผสานกับเครื่องมือการย้ายข้อมูล, ยูทิลิตี้สำรอง, หรือระบบใด ๆ ที่พัฒนาโดย Java ที่ต้องการข้อมูลเชิงลึกเกี่ยวกับเนื้อหาอาร์ไคฟ์

**ขั้นตอนต่อไป:** สำรวจคลาสเพิ่มเติมใน API ของ GroupDocs.Metadata—เช่นคุณสมบัติของ `TarFile` สำหรับเวลา‑ประทับ, สิทธิ์, และหัวข้อกำหนดเอง เพื่อเพิ่มความสมบูรณ์ให้กับกระบวนการดึงเมตาดาต้าของคุณ คุณยังสามารถรวมการดึงเมตาดาต้ากับ Apache Commons Compress หากต้องการจัดการอาร์ไคฟ์หลังจากอ่านรายละเอียดแล้ว  

## คำถามที่พบบ่อย

**Q: กรณีการใช้งานหลักของการดึงเมตาดาต้าจากไฟล์ TAR คืออะไร?**  
A: การดึงเมตาดาต้าช่วยในงานจัดการไฟล์เช่นการตรวจสอบ, การสำรอง, และการย้ายข้อมูล  

**Q: ฉันสามารถดึงเมตาดาต้าจากไฟล์ .tar.gz ที่บีบอัดได้หรือไม่?**  
A: GroupDocs.Metadata รองรับรูปแบบอาร์ไคฟ์หลายประเภท; คุณต้องทำการแตกชั้น .gz ก่อน  

**Q: มีขีดจำกัดจำนวนไฟล์ที่สามารถประมวลผลในอาร์ไคฟ์ TAR เดียวหรือไม่?**  
A: ไลบรารีจัดการอาร์ไคฟ์ขนาดใหญ่ได้อย่างมีประสิทธิภาพ, แต่ประสิทธิภาพโดยรวมขึ้นอยู่กับทรัพยากรของระบบของคุณ  

**Q: ฉันจะทำการ dispose วัตถุเมตาดาต้าอย่างถูกต้องได้อย่างไร?**  
A: เรียก `metadata.dispose()` เพื่อปล่อยทรัพยากรเนทีฟหลังจากดำเนินการเสร็จสิ้น  

**Q: ฉันสามารถหาข้อมูลหรือการสนับสนุนเพิ่มเติมเกี่ยวกับ GroupDocs.Metadata ได้จากที่ไหน?**  
A: เยี่ยมชม [GroupDocs Metadata Java Docs](https://docs.groupdocs.com/metadata/java/) และเข้าร่วมฟอรั่มชุมชนของพวกเขาสำหรับการสนับสนุน  

**คำถามเพิ่มเติม**

**Q: GroupDocs.Metadata ทำงานบนสภาพแวดล้อม Windows และ Linux ทั้งสองหรือไม่?**  
A: ใช่, ไลบรารี Java เป็นแบบอิสระแพลตฟอร์มและทำงานได้ทุกที่ที่ติดตั้ง JDK ที่เข้ากันได้  

**Q: ฉันสามารถดึงเวลา‑ประทับของไฟล์ (การสร้าง/การแก้ไข) จากรายการ TAR ได้หรือไม่?**  
A: คลาส `TarFile` ให้การเข้าถึงฟิลด์หัวข้อมาตรฐานของ TAR, รวมถึงเวลา‑ประทับ  

**Q: ฉันจะจัดการกับอาร์ไคฟ์ที่มีการป้องกันด้วยรหัสผ่านอย่างไร?**  
A: สำหรับอาร์ไคฟ์ที่เข้ารหัส, ให้ใส่รหัสผ่านเมื่อสร้างอ็อบเจ็กต์ `Metadata` (ดูเอกสารอ้างอิง API สำหรับ overload ที่ตรงกัน)  

**แหล่งข้อมูล**
- **เอกสาร:** [GroupDocs Metadata Java Docs](https://docs.groupdocs.com/metadata/java/)  
- **เอกสารอ้างอิง API:** [GroupDocs API Reference](https://reference.groupdocs.com/metadata/java/)  
- **ดาวน์โหลด:** [GroupDocs Releases](https://releases.groupdocs.com/metadata/java/)  
- **GitHub:** [GroupDocs Metadata on GitHub](https://github.com/groupdocs-metadata/GroupDocs.Metadata-for-Java)  
- **การสนับสนุนฟรี:** [GroupDocs Forum](https://forum.groupdocs.com/c/metadata/)  
- **ไลเซนส์ชั่วคราว:** [Get a Temporary License](https://purchase.groupdocs.com/temporary-license/)

**อัปเดตล่าสุด:** 2026-12-04  
**ทดสอบด้วย:** GroupDocs.Metadata for Java 24.12  
**ผู้เขียน:** GroupDocs

## บทแนะนำที่เกี่ยวข้อง

- [วิธีการดึงคอมเมนต์ zip ด้วย Java โดยใช้ GroupDocs.Metadata – คู่มือ](/metadata/java/archive-formats/extract-zip-metadata-groupdocs-java-guide/)
- [อัปเดตคอมเมนต์ของ Zip Archive Groupdocs Metadata Java](/metadata/java/archive-formats/update-zip-archive-comments-groupdocs-metadata-java/)
- [วิธีการดึงเมตาดาต้าด้วย GroupDocs.Metadata สำหรับ Java – บทแนะนำและตัวอย่าง](/metadata/java/)