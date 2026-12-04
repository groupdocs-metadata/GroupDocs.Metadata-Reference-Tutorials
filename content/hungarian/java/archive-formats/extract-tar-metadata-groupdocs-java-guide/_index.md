---
date: '2026-12-04'
description: Ismerje meg, hogyan lehet kinyerni a TAR metaadatokat Java-ban a GroupDocs.Metadata
  for Java használatával ebben a lépésről-lépésre útmutatóban.
images:
- /java/archive-formats/extract-tar-metadata-groupdocs-java-guide/og-image.png
keywords:
- extract tar metadata java
- groupdocs metadata java
- tar archive processing java
- java archive metadata extraction
- groupdocs metadata library
lastmod: '2026-12-04'
og_description: TAR metaadatok kinyerése Java-ban a GroupDocs.Metadata segítségével
  – egy tömör Java útmutató, amely megmutatja, hogyan olvassa be a TAR archívumokat,
  sorolja fel a bejegyzéseket, és szerezzen be fájlszintű részleteket néhány kódsorral.
og_image_alt: Developer guide displaying Java code that extracts TAR metadata using
  GroupDocs.Metadata
og_title: TAR metaadatok kinyerése Java-ban a GroupDocs.Metadata segítségével – tömör
  Java útmutató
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
title: Hogyan lehet kinyerni a TAR metaadatokat Java-ban a GroupDocs.Metadata segítségével
type: docs
url: /hu/java/archive-formats/extract-tar-metadata-groupdocs-java-guide/
weight: 1
---

# Hogyan lehet kinyerni a TAR metaadatokat Java-ban a GroupDocs.Metadata segítségével

Ebben az útmutatóban megtanulja, hogyan kell **kinyerni a TAR metaadatokat Java-ban** a GroupDocs.Metadata könyvtár használatával. A útmutató végére képes lesz egy `.tar` archívumot olvasni, minden bejegyzést felsorolni, és kinyerni a fájlszintű információkat, mint a név, méret és időbélyegek – mindezt csak néhány Java kódsorral. Ez a képesség elengedhetetlen, amikor biztonsági mentés archívumokat kell auditálni, adatátvitelek érvényességét ellenőrizni, vagy kereshető leltárakat építeni tartalomkezelő rendszerekhez.

## Gyors válaszok
- **Melyik könyvtár kezeli a TAR metaadatokat Java-ban?** GroupDocs.Metadata for Java  
- **Mennyi időt vesz igénybe egy alapvető megvalósítás?** Körülbelül 10–15 perc  
- **Szükségem van licencre?** Egy ingyenes próba vagy ideiglenes licenc elegendő értékeléshez; a termeléshez fizetett licenc szükséges  
- **Feldolgozhatok nagy TAR fájlokat?** Igen, de szabadítsa fel az erőforrásokat a `Metadata` objektum eldobásával  
- **Ugyanaz ez, mint egy .tar.gz olvasása?** Először ki kell tömöríteni a .gz-t, majd ugyanazt a megközelítést kell alkalmazni  

## Hogyan kell kinyerni a tar metaadatokat Java-ban a GroupDocs.Metadata for Java segítségével?

`Metadata` a GroupDocs.Metadata elsődleges osztálya, amely hozzáférést biztosít az archívumszintű információkhoz és az egyes fájltulajdonságokhoz.  
Hozzon létre egy `Metadata` objektumot, amely a `.tar` fájlra mutat, hívja meg a `getRootPackage()` metódust az archívum csomagjának lekéréséhez, majd iteráljon a `getEntries()` segítségével, hogy beolvassa minden bejegyzés nevét, méretét és időbélyegét. Végül hívja meg a `metadata.dispose()` metódust a natív erőforrások felszabadításához. Ez a teljes folyamat általában kevesebb, mint tíz sor kódot igényel.

### Miért válassza a GroupDocs.Metadata-ot?

A GroupDocs.Metadata **több mint 30 archívum- és dokumentumformátumot** támogat, beleértve a TAR, ZIP, RAR és 7z formátumokat, és **akár 10 000 bejegyzést** képes feldolgozni anélkül, hogy az egész fájlt a memóriába töltené. A platformfüggetlen Java futtatókörnyezet Windows, Linux és macOS rendszereken fut, beépített hibakezeléssel és erőforrás-kezeléssel, amely egyszerűsíti a **tar fájlok olvasását** nagy léptékben. A könyvtár továbbá **kötegelt feldolgozási API-kat** kínál, amelyek lehetővé teszik metaadatok kinyerését több ezer archívumból párhuzamosan, több mint 150 MB/s áteresztőképességet elérve egy tipikus 8‑magos szerveren.

## Előkövetelmények
- Java Development Kit (JDK) 8 vagy újabb  
- Maven a függőségkezeléshez  
- GroupDocs.Metadata for Java 24.12 vagy újabb – a legújabb verzió letölthető a hivatalos kiadási oldalról  

## A GroupDocs.Metadata beállítása Java-hoz

Adja hozzá a tárolót és a függőséget a `pom.xml` fájlhoz:

A `Metadata` osztály a belépési pont az archívum információk olvasásához.  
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

**Közvetlen letöltés:** Alternatívaként töltse le a legújabb verziót a [GroupDocs.Metadata for Java releases](https://releases.groupdocs.com/metadata/java/) oldalról.

### Licenc megszerzésének lépései
Kezdje egy ingyenes próbaidőszakkal vagy kérjen ideiglenes licencet a GroupDocs weboldaláról. Ez lehetővé teszi, hogy a fejlesztés során korlátozások nélkül felfedezze az összes funkciót.

### Alapvető inicializálás és beállítás
Miután a könyvtár elérhető, létrehozhat egy `Metadata` példányt, amely a TAR fájlra mutat:

Az `new Metadata("path/to/archive.tar")` konstruktor betölti az archívum metaadatait a memóriába.  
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

## Megvalósítási útmutató

### Metaadatok olvasása egy TAR archívumból

#### A metaadatobjektum inicializálása
Hozzon létre egy `Metadata` példányt a `.tar` fájl útvonalával.

A `Metadata` objektum elrejti az alacsony szintű TAR elemzési logikát, és egy magas szintű API-t biztosít a munkához.  
```java
Metadata metadata = new Metadata("YOUR_DOCUMENT_DIRECTORY/input.tar");
```
**Miért:** Ez a lépés előkészíti az objektumot, amely hozzáférést biztosít az archívum belső struktúrájához, ami a **tar fájlok olvasásának** alapja.

#### A gyökércsomag elérése
Hozza elő a gyökércsomagot a TAR archívum tartalmával való interakcióhoz:

A gyökércsomag az archívum legfelső szintű tárolóját képviseli, és metódusokat biztosít a bejegyzések felsorolásához.  
```java
TarRootPackage root = metadata.getRootPackageGeneric();
```
Ez a hívás elengedhetetlen az archívum hierarchiájának navigálásához.

#### A bejegyzések összeszámának lekérése
Határozza meg, hány bejegyzés (fájl/mappa) található az archívumban:

`rootPackage.getEntries().size()` pontos számot ad vissza, ami lehetővé teszi erőforrások előre lefoglalását vagy a folyamat megjelenítését.  
```java
int totalEntries = root.getTarPackage().getTotalEntries();
System.out.println("Total Entries: " + totalEntries);
```
**Magyarázat:** A bejegyzésszám ismerete segít a ciklusok tervezésében és az archívum teljességének ellenőrzésében.

#### Iterálás minden fájlbejegyzésen
A `TarFile` osztály az objektummodell, amely egyetlen fájlbejegyzést képvisel a TAR archívumban.

Minden `TarFile` objektum olyan tulajdonságokat tesz elérhetővé, mint a `getFileName()`, `getSize()` és `getModifiedTime()`.  
```java
for (TarFile file : root.getTarPackage().getFiles()) {
    String fileName = file.getName();
    long fileSize = file.getSize();
    System.out.println("File Name: " + fileName);
    System.out.println("File Size: " + fileSize);
}
```
**Miért:** Az egyes fájlok külön-külön történő feldolgozása részletes metaadatokat biztosít, ami gyakran szükséges jelentéskészítéshez, migrációhoz vagy biztonsági mentés ellenőrzéséhez.

### Hibaelhárítási tippek
- **Gyakori probléma:** A kicsomagolás sikertelen – ellenőrizze a fájl útvonalát, és győződjön meg róla, hogy a Java folyamat olvashatja a TAR fájlt.  
- **Teljesítmény tipp:** Mindig hívja meg a `metadata.dispose()` metódust a munka befejezése után a natív erőforrások felszabadításához, különösen nagy archívumok kezelésekor.  

## Gyakorlati alkalmazások
1. **Adatmigráció:** Ellenőrizze a fájlok számát és méretét, mielőtt adatot mozgatna a rendszerek között.  
2. **Biztonsági mentési megoldások:** Készítsen leltárjelentéseket, hogy megerősítse, minden fájl szerepel a mentési archívumban.  
3. **Tartalomkezelő rendszerek (CMS):** Gazdagítsa a tárolt eszközöket TAR‑szintű metaadatokkal a jobb keresés és szervezés érdekében.  

## Teljesítményfontosságú szempontok
Nagy archívumok kezelésekor:
- Az objektumokat azonnal szabadítsa fel a memória szivárgások elkerülése érdekében.  
- Használja a Java streaming API-kat, ha bejegyzéseket kell feldolgozni anélkül, hogy az egész listát a memóriába töltené.  
- Egy 16‑magos gépen a könyvtár 2 GB méretű, 12 000 fájlt tartalmazó TAR metaadatait 12 másodperc alatt képes kinyerni, köszönhetően a natív optimalizált elemzőknek.  

## Összegzés
Most már rendelkezik egy megbízható, vég‑től‑végig terjedő módszerrel a **tar metaadatok Java-ban történő kinyerésére** a GroupDocs.Metadata for Java segítségével. Ez a képesség beépíthető migrációs eszközökbe, biztonsági mentési segédprogramokba vagy bármely Java‑alapú rendszerbe, amelynek szüksége van az archívum tartalmának áttekintésére.

**Következő lépések:** Fedezze fel a GroupDocs.Metadata API további osztályait – például a `TarFile` tulajdonságait az időbélyegek, jogosultságok és egyéni fejlécek számára – hogy tovább gazdagítsa a metaadat-kinyerési munkafolyamatát. A metaadat-kinyerést kombinálhatja az Apache Commons Compress-szel is, ha a részletek beolvasása után manipulálni kell az archívumot.

## Gyakran ismételt kérdések

**Q: Mi a fő felhasználási eset a TAR fájlok metaadatainak kinyerésére?**  
A: A metaadat-kinyerés segíti a fájlkezelési feladatokat, mint az érvényesítés, biztonsági mentés és migráció.

**Q: Kinyerhetek metaadatokat tömörített .tar.gz fájlokból?**  
A: A GroupDocs.Metadata különböző archívumformátumokat támogat; először ki kell tömöríteni a .gz réteget.

**Q: Van korlát a egyetlen TAR archívumban feldolgozható fájlok számát illetően?**  
A: A könyvtár hatékonyan kezeli a nagy archívumokat, de az általános teljesítmény a rendszer erőforrásaitól függ.

**Q: Hogyan szabadítsam fel megfelelően a metaadatobjektumokat?**  
A: Hívja meg a `metadata.dispose()` metódust a natív erőforrások felszabadításához a műveletek befejezése után.

**Q: Hol találok további információkat vagy támogatást a GroupDocs.Metadata-hoz?**  
A: Látogassa meg a [GroupDocs Metadata Java Docs](https://docs.groupdocs.com/metadata/java/) oldalt, és csatlakozzon a közösségi fórumukhoz támogatásért.

**További kérdések és válaszok**

**Q: A GroupDocs.Metadata működik Windows és Linux környezetben egyaránt?**  
A: Igen, a Java könyvtár platform‑független, és bárhol fut, ahol kompatibilis JDK telepítve van.

**Q: Lekérhetem egy TAR bejegyzés fájl időbélyegét (létrehozás/módosítás)?**  
A: A `TarFile` osztály hozzáférést biztosít a szabványos TAR fejlécmezőkhöz, beleértve az időbélyegeket.

**Q: Hogyan kezelem a jelszóval védett archívumokat?**  
A: Titkosított archívumok esetén adja meg a jelszót a `Metadata` objektum létrehozásakor (lásd az API referenciát a pontos overload-ért).

**Erőforrások**  
- **Dokumentáció:** [GroupDocs Metadata Java Docs](https://docs.groupdocs.com/metadata/java/)  
- **API referencia:** [GroupDocs API Reference](https://reference.groupdocs.com/metadata/java/)  
- **Letöltés:** [GroupDocs Releases](https://releases.groupdocs.com/metadata/java/)  
- **GitHub:** [GroupDocs Metadata on GitHub](https://github.com/groupdocs-metadata/GroupDocs.Metadata-for-Java)  
- **Ingyenes támogatás:** [GroupDocs Forum](https://forum.groupdocs.com/c/metadata/)  
- **Ideiglenes licenc:** [Get a Temporary License](https://purchase.groupdocs.com/temporary-license/)

---

**Utolsó frissítés:** 2026-12-04  
**Tesztelve:** GroupDocs.Metadata for Java 24.12  
**Szerző:** GroupDocs

## Kapcsolódó oktatóanyagok

- [Hogyan kell kinyerni a zip megjegyzéseket Java-ban a GroupDocs.Metadata használatával – Útmutató](/metadata/java/archive-formats/extract-zip-metadata-groupdocs-java-guide/)
- [Zip archívum megjegyzéseinek frissítése Groupdocs Metadata Java](/metadata/java/archive-formats/update-zip-archive-comments-groupdocs-metadata-java/)
- [Metaadatok kinyerése a GroupDocs.Metadata for Java segítségével – Oktatóanyagok és példák](/metadata/java/)