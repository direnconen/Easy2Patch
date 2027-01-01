# Ürün detayı

[English](../../docs-en/yazilim-yonetimi/urun-detayi.md)

Bir ürünün ayrıntısını açmak için satıra çift tıklayın, ürün adına tıklayın veya satırın **⋯** menüsünden **Detaylar**'ı seçin. Ayrıntı sağdan açılan bir panelde gösterilir.

## Başlık ve rozetler

Panelin başında üretici, kategori ve ürün adı yer alır. Altındaki rozetler:

* risk (en yüksek CVSS skoru ve bandı),
* ürün kimliği,
* plan (**Planda**, **Elle**, **Planda değil**),
* özel uygulamalarda **ÖZEL** / **Pasif**, ürüne özel ayar varsa **Özel ayarlı**.

Özel uygulamalarda ayrıca **Özel uygulama** kutusu bulunur: **Düzenle**, **Etkinleştir** / **Pasifleştir**, **Sil**.

## Paket bilgileri

| Alan | Anlamı |
|---|---|
| **Sürüm** | Katalogdaki paketin sürümü. |
| **Yayın tarihi** | Üreticinin bu sürümü yayımladığı tarih. |
| **Boyut** | Kurulum dosyasının boyutu. |
| **Mimari / Paket** | x86 / x64 / her ikisi ve paket türü (MSI, EXE …). |
| **Dil** | Paketin dili (varsa). |
| **SHA-256** | Kurulum dosyasının parmak izi; indirilen dosya bu değerle doğrulanır. |
| **Beklenen SHA-1** / **Beklenen SHA-1 (Base64)** | Katalogdaki kurulum dosyasının SHA-1 özeti, onaltılık ve Base64 biçiminde (WSUS ve SCCM Base64 kullanır, üreticiler çoğunlukla onaltılık yayımlar). Yanındaki düğmeyle kopyalanır. |
| **Beklenen SHA-256** | Katalogdaki SHA-256 özeti (WSUS: paketin ek SHA-256 özeti; SCCM / Intune: katalog uygulaması). Katalog vermiyorsa **—**. |
| **Beklenen boyut** | Katalogdaki dosya boyutu (bayt). |
| **Canlı denetim** | Dosyayı indirme adresinden okuyup katalogla karşılaştırır; aşağıya bakın. |

### Paket özetini canlı denetleme

Bir cihazda ya da yayında özet (hash) hatası bildirildiğinde, üreticinin sunucusundaki dosyanın katalogdaki dosyayla aynı olup olmadığını buradan görebilirsiniz. Denetim yalnız elle başlatılır; zamanlanmış bir iş değildir ve hiçbir yayını, dağıtımı ya da ayarı değiştirmez.

1. **İndirme adresinden canlı denetle**'ye tıklayın. Easy2Patch sunucusu dosyayı katalogdaki indirme adresinden **uygulamanın vekil sunucu ayarıyla** okur, diske yazmadan SHA-1 ve SHA-256 özetlerini hesaplar.
2. Okunan miktar çubukta görünür; **İptal** indirmeyi keser; başlattığınız denetim sürerken pencereyi kapatırsanız da indirme iptal edilir. Aynı ürün için aynı anda tek denetim çalışır: ikinci kez başlatırsanız çalışan denetim gösterilir.
3. Sonuç:
   * **Tutuyor**: katalogdaki bütün özetler dosyayla aynı. Sorun üreticinin dosyasında değildir; istemcinin ya da dağıtım noktasının içeriğine bakın.
   * **Tutmuyor**: en az bir özet farklı (hangisi olduğu yazılır). Üretici dosyayı aynı adreste değiştirmiş olabilir; katalog güncellenene kadar yayın aynı hatayı verir. **Destek için kopyala** ile sonucu destek ekibine iletin.
   * **İndirilemedi**: HTTP durumu, vekil, DNS ya da sertifika hatası; nedeni yazılır. Vekil ayarlarını ve sunucunun bu adrese erişimini denetleyin.
   * **Katalogda özet yok**: katalog bu paket için özet vermiyor; dosyanın özetleri bilgi için gösterilir.
4. Sonuçta beklenen ve indirilen değerler yan yana (**aynı** / **farklı**), indirilen boyut, yönlendirmeden sonraki son adres, sunucudaki tarih (Last-Modified) ve denetim süresi görünür. **Destek için kopyala** bunların hepsini düz metin olarak panoya kopyalar.

**Gereksinimler:** Kullanıcının o kanalda özel ayar kaydetme yetkisi olmalıdır (kanalın yazma izni; yetkisi olmayan düğmeyi devre dışı görür). Easy2Patch sunucusu, uygulamanın vekil ayarı üzerinden üreticinin indirme adresine erişebilmelidir. Dosya en çok 4 GB olabilir; denetim 30 dakikada tamamlanmazsa **İndirilemedi** olur. Sunucuda aynı anda en çok 4 canlı denetim çalışır; sınır doluysa biri bitince yeniden deneyin. Yönlendirmeler en çok 10 adım izlenir; Easy2Patch sunucusunun kendisine (geri döngü adresi, 127.0.0.1) ya da link-local adreslere (169.254.x.x) giden adım izlenmez ve denetim **İndirilemedi** olur. İç ağdaki dosya sunucuları desteklenir. Denetimin başlatılması **Denetim kaydı**'na yazılır; olay ya da Syslog iletisi üretmez.

## Cihaz kapsamı

Ayrıntı penceresi açıldığında bu bölüm ürünün listedeki üç sayısını gösterir: **Kurulu (son sürüm)**, **Gerekli** ve **Eski sürüm yüklü**. Üstteki seçimle sayı değiştirilir; altında listedeki hücrenin ayrıntı kartı görünür (kaynak kırılımı, neden, örtüşme, dışarıda kalanlar, veri zamanı). **Bilgisayarları göster** düğmesi o sayının bilgisayar listesini açar. Kaynak satırındaki **Raporu aç** bağlantısı yalnız raporun tam o bilgisayar kümesini gösterdiği yerde (WSUS'ta kurulu ve gerekli) bulunur. Tanımlar ve sayım kuralları için [Liste ve filtreler](liste-ve-filtreler.md#cihaz-kapsamı-sütunları) sayfasına bakın.

SCCM ürünlerinde ayrıca **Ürünün herhangi bir sürümünün kurulu olduğu bilgisayarlar (SCCM envanter raporu)** bağlantısı bulunur; bu rapor son sürümle sınırlı değildir, ürünün her sürümünü listeler.
## Dağıtım durumu

Bu bölüm ürünün kanalın hedef sistemindeki kurulum durumunu özetler. Sayılar envanter yenilendiğinde (varsayılan olarak üç saatte bir) güncellenir; bölümün altında verinin hangi tarihe ait olduğu yazar.

| Alan | Anlamı |
|---|---|
| **Kurulu** | Ürünün kurulu olduğu cihazlar. |
| **Gerekli** | Hedeflenmiş ama kurulumu tamamlanmamış cihazlar. |
| **Hatalı** | Kurulumu hata veren cihazlar. |
| **Süren** | Kurulumu süren cihazlar. |
| **Uygulanamaz** | Gereksinimleri karşılanmadığı için ürünün uygulanmadığı cihazlar. |
| **Bilinmiyor** | Durumu bilinmeyen cihazlar (yalnız varsa gösterilir). |
| **En sık hata kodları** | Hatalı cihazların bildirdiği en sık kodlar ve etkilenen cihaz sayısı. Bilinen kodların yanında kısa açıklaması yazar. |

### Sayıların kanala göre anlamı

Dağıtım durumu kanalın kendi hedef sisteminden gelir; üstteki **Cihaz kapsamı** ise üç kaynağı birlikte okur. Bu yüzden **Kurulu** ve **Gerekli** burada ve **Cihaz kapsamı** bölümünde farklı olabilir.

| Kanal | **Dağıtım durumu** |
|---|---|
| **Uygulamalar (SCCM)** | Easy2Patch'in yayınladığı SCCM uygulamasının dağıtımlarındaki cihazlar. **Gerekli**: hedeflenmiş ama kurulu olmayan (hatalı, süren ve bilinmeyen dahil). **Uygulanamaz**: gereksinimi karşılanmayan. Hata kodları, hatalı cihazların bildirdiği son kodlardır. |
| **Güncellemeler (WSUS)** | WSUS'a göre güncellemenin bilgisayarlardaki durumu. **Gerekli**: kurulmamış, indirilmiş, hatalı ya da yeniden başlatma bekleyen. **Süren**: indirilmiş ya da yeniden başlatma bekleyen. Hata kodları, hatalı bilgisayarların son kurulum hatasıdır. |
| **Intune Uygulamaları / Güncellemeleri** | Intune'a göre uygulamanın kurulum durumu. **Gerekli**: hatalı, bekleyen ya da kurulmamış. **Süren**: kurulumu bekleyen. Hata kodları, hatalı cihazların bildirdiği kodlardır. |

Ürün için dağıtım kaydı yoksa "Bu ürün için dağıtım kaydı yok." yazar.

### Sık görülen hata kodları

| Kod | Açıklama |
|---|---|
| `0x80070643` / `0x00000643` | Kurulum sırasında ölümcül hata (MSI 1603) |
| `0x80070652` / `0x00000652` | Başka bir kurulum sürüyor (MSI 1618) |
| `0x80070661` / `0x00000661` | Paket bu işlemci mimarisini desteklemiyor (MSI 1633) |
| `0x00000666` | Ürünün başka bir sürümü zaten kurulu (MSI 1638) |
| `0x80070BC2` / `0x00000BC2` | Kuruldu, yeniden başlatma gerekli (3010) |
| `0x80070BC9` | Bekleyen yeniden başlatma yüzünden kurulamadı (3017) |
| `0x80240017` | Güncelleme bu bilgisayara uygulanamaz |
| `0x80240022` | İşlem tüm güncellemelerde başarısız oldu |
| `0x8024200D` | Güncellemenin yeniden indirilmesi gerekiyor |
| `0x80070005` | Erişim reddedildi |
| `0x80070070` | Diskte yeterli boş alan yok |
| `0x80070002` | Dosya bulunamadı |
| `0x80072EFD` | Sunucuya bağlanılamadı |
| `0x80072EE2` | Sunucu bağlantısı zaman aşımına uğradı |
| `0x800B0109` | İmza sertifikası istemcide güvenilir değil |
| `0x800B0004` | İmza istemcide güvenilir değil |
| `0x87D00324` | Kurulum bitti ama uygulama algılanmadı (algılama kuralı karşılanmadı) |
| `0x87D00325` | Kaldırma bitti ama uygulama hâlâ algılanıyor |
| `0x87D00607` | İçerik bulunamadı (dağıtım noktasında içerik yok) |
| `0x87D00665` | Kurulum için bakım penceresi yok |
| `0x87D00668` | Kurulumdan sonra güncelleme hâlâ gerekli görünüyor |
| `0x00004B65` / `0x80074B65` | Kaldırıcı sessiz çalışmadı: yanıt bekledi ve kapatıldı (Easy2Patch dağıtım aracı, 19301) |
| `0x00004B66` / `0x80074B66` | Kaldırıcı başarı döndü ama uygulama hâlâ kayıtlı (19302) |
| `0x00004B67` / `0x80074B67` | Kaldırma süresi doldu (19303) |
| `0x00004B68` / `0x80074B68` | Özel ayardaki kaldırma şablonu cihazda çözülemedi (19304) |

SCCM'de ürünün kaldırma dağıtımlarından yalnız hata alan cihazlar hatalı sayılır ve kodları bu listeye girer; başarılı kaldırma kurulu sayısını değiştirmez. Kaldırma kodlarında (`0x…4B65`–`0x…4B68`) sebep kodun yanında yazar ve cihaz sayısı ürünün **Dağıtım durumu** sayfasını o sebeple süzülmüş olarak açar; şablonla düzeltme için bkz. [Kaldırma komutu şablonu](ozel-ayarlar.md#kaldırma-komutu-şablonu) ve [Kaldırma tamamlanmıyor](../sorun-giderme/yayin-basarisiz.md#kaldırma-tamamlanmıyor).

İmza hataları (`0x800B0109`, `0x800B0004`) genellikle WSUS imza sertifikasının istemcilerin **Güvenilir Kök** ve **Güvenilir Yayımcılar** depolarına dağıtılmadığını gösterir ([Sertifika](../ayarlar/yonetim/sertifika.md)).

## Açıklama

Ürünün katalogdaki açıklaması. Üreticinin değişiklik notları varsa ilk anlamlı paragrafı gösterilir; **Tüm değişiklik notlarını göster** ile tamamı açılır.

## CVE özeti

Ürünle eşleşen CVE kayıtlarının önem derecesine göre dağılımı (**Kritik**, **Yüksek**, **Orta**, **Düşük**). **Tümünü gör** ürünün CVE listesini açar; listede CVE kimliği, CVSS, yayın tarihi, KEV durumu ve açıklama yer alır. Satırın **⋯** menüsündeki **CVE listesi** aynı pencereyi açar.

## Hedefteki sürümler

Ürünün kanalın hedefinde (SCCM, WSUS veya Intune) duran sürümleri listelenir:

* **Güncel sürüm** etiketi katalogdaki son sürümü, **Eski sürüm hedefte duruyor** etiketi hâlâ hedefte bulunan önceki sürümleri gösterir. Eski sürüm varsa "N eski sürüm hâlâ … üzerinde." uyarısı çıkar.
* Her satırda gönderim zamanı, yayın türü ve dağıtım sayısı yazar.
* Liste önce Easy2Patch'in kayıtlarından gelir ("Kayıtlara göre · tarih"). **Hedeften oku** simgesi hedef sistemi o anda sorgular ("Hedeften okundu · tarih"). Hedef okunamazsa kayıtlı bilgiler gösterilmeye devam eder.
* Değişiklik yetkiniz varsa eski sürümlerin yanında **Kaldır** düğmesi bulunur; onaydan sonra yalnız o sürüm hedeften kaldırılır. Geri alınamaz.

## Yerini aldığı eski sürümler

Bu paketin katalogda yerini aldığı eski sürümler, yeniden eskiye listelenir (ilk 10; **Tümünü göster** ile hepsi). **Güncellemeler (WSUS)** kanalında her sürümün WSUS'taki durumu da gösterilir ve WSUS'ta hâlâ canlı olan eski sürümleri kapatma işlemi bu bölümden başlatılır ([WSUS'ta eski sürümleri kapatma](wsus-eski-surumler.md)).

## Yayın geçmişi

Ürünün bu kanaldaki yayın, dağıtım, kaldırma, süre doldurma ve eski sürüm kapatma olaylarının zaman sırası. Her olayda durum, zaman, sürüm ve ileti bulunur; uzun iletiler **Ayrıntı** ile açılır. Henüz kayıt yoksa "Henüz yayın kaydı yok" yazar.

* **Yayınlandı / Dağıtıldı:** hedefe gerçekten gönderildi (yeni uygulama ya da güncelleme, üzerine yazma, yeni dağıtım).
* **Atlandı:** ürün bu sürümle hedefte zaten vardı (dağıtımı da vardı); hedefe hiçbir şey gönderilmedi. Art arda atlanan çalışmalar tek satırda toplanır; satırdaki sayı kaç çalışmada atlandığını, üzerine gelince görünen metin ilk çalışmanın zamanını gösterir.

## Panelin altındaki düğmeler

Değişiklik yetkiniz varsa panelin altında, ürünün durumuna göre şu düğmeler görünür: **Zamanlanmış plana ekle** / **Plandan çıkar**, **Şimdi yayınla**, **Şimdi yayınla ve dağıt** ve **Özel ayarlar**.
