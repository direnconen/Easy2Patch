# Rapor kataloğu ve senaryolar

[English](../../docs-en/raporlar/rapor-katalogu.md)

**Raporlar** menüsü **rapor kataloğu** sayfasıyla açılır. Sayfa yukarıdan aşağıya dört bölümden oluşur.

## 1. Ne görmek istiyorsunuz?

En üstteki kutuya aradığınızı cümleyle yazın (ör. "yeniden başlatma bekleyen sunucular"). Uygun rapor, filtreleri uygulanmış olarak açılır; yazdıkça aşağıdaki katalog da daralır ve eşleşen rapor sayısı gösterilir. Ayrıntı: [Doğal dil arama](dogal-dil-arama.md).

Zamanlanmış rapor yetkiniz varsa kutunun sağında **Zamanlanmış raporlar** düğmesi ve tanımlı zamanlama sayısı bulunur ([Zamanlanmış raporlar](zamanlanmis-raporlar.md)).

## 2. Ne yapmak istiyorsunuz? (senaryolar)

Senaryolar, sık sorulan bir soruyu yanıtlamak için hangi raporların hangi sırayla kullanılacağını gösterir. Her senaryo kartında raporlar adım adım listelenir; her adımın altında o raporun bu senaryoda neden kullanıldığı yazar. Bir adıma tıkladığınızda rapor açılır ve sayfanın üstünde senaryo şeridi görünür: senaryodaki raporlar sırasıyla açılır, her adım bir öncekinin seçimlerini taşır.

| Senaryo | Ne yanıtlar |
|---|---|
| **Bir bilgisayar neden güncel değil?** | Bir bilgisayarın hangi güncellemelerinin eksik veya başarısız olduğu, nedenleri ve yapılması gerekenler (SCCM ve WSUS). |
| **Haftalık eksik güncelleme toplantısı** | Eksik güncellemesi olan bilgisayarların öncelik, kök neden ve aksiyon listesi; bu hafta yeni ortaya çıkan sorunlar, hata kodları ve bekleyen yeniden başlatmalar. |
| **3rd-party güncellemeleri nerede?** | Üçüncü parti güncellemelerin kataloğu, dağıtımı ve makinelerdeki durumu. |
| **Yönetime özet** | Genel, Microsoft ve üçüncü parti uyumluluk, risk ve trend — tek sayfada. |
| **Microsoft güncellemelerinin durumu** | Dağıtılmış ve dağıtılmamış Microsoft güncellemelerinin uyumluluğu, eksikler ve önem dereceleri. |
| **Bir deployment / SUG nasıl gidiyor?** | Yazılım güncelleme dağıtımlarının ve güncelleme gruplarının durumu, hatalar ve hedef makineler. |
| **İstemci ve altyapı sağlığı** | SCCM istemci sağlığı, tarama, içerik dağıtımı; WSUS eşitleme, iletişim ve temizlik. |
| **Envanter ve varlık yönetimi** | Donanım, yazılım, işletim sistemi ve varlık bilgileri. |

## 3. Son çalıştırılanlar

Bu tarayıcıda son açtığınız raporlar düğme olarak listelenir; tek tıkla yeniden açabilirsiniz.

## 4. Rapor kataloğu

Raporlar **kaynağa** (SCCM, WSUS, Intune ve birleşik görünüm için **Easy2Patch**) göre sütunlara, her sütunda **gruplara** ayrılır: **Yönetici**, **3rd Party**, **Uyumluluk**, **Operasyon**, **Envanter** ve **Detay raporları**. Raporun üzerine geldiğinizde açıklaması görünür. Bazı raporların adının yanında bir işaret bulunur; işaretin üzerine geldiğinizde anlamı yazar (ör. **Sanal uyumluluk**: sonuç, güncelleme henüz yayınlanmamış olsa da Easy2Patch kataloğu ile SCCM envanteri karşılaştırılarak hesaplanır).

### SCCM raporları

| Grup | Raporlar |
|---|---|
| **Yönetici** | Patch Yönetimi – Yönetici Özeti · Patch Risk Karnesi |
| **3rd Party** | 3rd-Party Update Analysis · 3rd-Party Sürüm Kapsaması · 3rd-Party Sanal Uyumluluk (Katalog ve Envanter) · Katalog Dışı Uygulamalar · Gönderilmesi Gereken 3rd-Party Güncellemeler |
| **Uyumluluk** | Patch Compliance · Microsoft (non-3rd-party) Update Compliance · Önem Derecesine Göre Eksik Update'ler · Software Update Group (SUG) Uyumluluğu · Software Update Deployment Durumu · Haftalık Eksik Güncelleme Aksiyon Listesi · Bilgisayar Güncelleme Özeti |
| **Operasyon** | Uygulama Deployment Durumu · İstemci Sağlığı ve Aktivitesi · İçerik Dağıtımı (Distribution Point) · Update Kurulum Aktivitesi · Bakım Pencereleri (Maintenance Windows) · Bekleyen Yeniden Başlatmalar · Software Update Tarama Durumu · Superseded / Expired Update Hijyeni · Update Kurulum Hataları ve Hata Kodları · Sessiz Kaldırılamayan Ürünler |
| **Envanter** | SCCM Envanteri · Asset Inventory · Disk Space Risk · Hardware Inventory · OS & Build Distribution · Software Inventory · Users & Devices |

### Katalog Dışı Uygulamalar (SCCM)

SCCM envanterinde görülen ve 3. parti yama uyumu oranına katılmayan kurulumları uygulama bazında listeler. Panodaki **Katalog dışı** sayısına tıklayınca açılır; liste o sayıyla aynı hesaplamadan gelir. Rapor 3rd Party grubundadır (rapor kimliği `sccm-3rdparty-not-in-catalog`).

* **Sütunlar:** Uygulama, Yayıncı, Yayıncı tipi, Neden (**Katalogda yok**, **Sürüm hattı katalogda yok** ya da **Sürüm karşılaştırılamadı**), Katalog ürünü, Cihaz, Sürüm sayısı, En düşük sürüm, En yüksek sürüm, Sürümler.
* **Filtreler:** Yayıncı tipi, Neden, En az cihaz, Uygulama adı.
* **Grafik:** Nedene göre katalog dışı kurulum (süzgeçlere uyan kurulumların nedene göre toplamı).
* Liste ilk 30 ya da ilk 5.000 satırla kesilmez (100.000 satıra kadar); Excel'e tam olarak aktarılabilir ([Dışa aktarma](disa-aktarma.md)).
* **Veri tazeliği:** Liste, panodaki Güncel / Eski sürüm / Katalog dışı sayılarıyla aynı anda hesaplanır: envanter görüntüsü yenilendiğinde ikisi birlikte güncellenir. Raporun başında **Son hesaplama** zamanı yazar; raporda **Yenile** listeyi yeniden okur, hesabı yeniden yaptırmaz.

### Sessiz Kaldırılamayan Ürünler (SCCM ve Intune)

Easy2Patch kurulum aracıyla kaldırması **19301–19304** koduyla biten uygulamaları listeler; hangi ürüne kaldırma şablonu yazılması gerektiğini gösterir. SCCM raporu Operasyon grubunda (`sccm-silent-uninstall-failures`), Intune raporu uygulama raporlarının yanındadır (`intune-silent-uninstall-failures`). Kodların anlamı ve düzeltmesi için bkz. [Kaldırma tamamlanmıyor](../sorun-giderme/yayin-basarisiz.md#kaldırma-tamamlanmıyor) ve [Kaldırma komutu şablonu](../yazilim-yonetimi/ozel-ayarlar.md#kaldırma-komutu-şablonu).

* **Sütunlar:** Uygulama, Sürüm, Cihaz, koda göre cihaz sayısı (**Yanıt bekledi (19301)**, **Kayıt kaldı (19302)**, **Süre doldu (19303)**, **Şablon çözülemedi (19304)**), Son hata, Kaldırıcı ailesi, Katalog anahtarı.
* **Katalog anahtarı:** sunucunun son yayında cihaza gönderdiği bilgi: **Gönderildi** (ailenin tek sessiz kaldırma anahtarı gönderildi), **Ürün ayarında kapalı**, **Aile tanınmadı** (kaldırma komutunu şablonla verin), **Bilinmiyor (eski yayın)** (uygulama bu bilgi tutulmadan önce yayınlandı; sonraki yayında dolar), **Easy2Patch yayını değil**. Cihazın anahtarı gerçekten kullanıp kullanmadığı ve kaldırıcı türünün katalogla çelişmesi yalnız cihazdaki kurulum aracı günlüğünde yazar ([Günlük dosyaları](../sorun-giderme/gunluk-dosyalari.md)).
* **Grafik:** Koda göre cihaz.
* **Filtreler:** Uygulama adı, Katalog anahtarı, cihaz kapsamı.
* SCCM'de Easy2Patch veritabanı okunamıyorsa satırlar yine listelenir; Katalog anahtarı **Easy2Patch veritabanı okunamadı** gösterir.

### WSUS raporları

| Grup | Raporlar |
|---|---|
| **Yönetici** | Yönetici Özeti – Executive Overview (WSUS) |
| **3rd Party** | 3rd-Party Update Analysis (WSUS) |
| **Uyumluluk** | Patch Compliance (WSUS) · Microsoft (non-3rd-party) Update Compliance (WSUS) · Sınıflandırmaya Göre Eksik Update'ler (WSUS) · Bilgisayar Grubu Uyumluluğu (WSUS) · Haftalık Eksik Güncelleme Aksiyon Listesi (WSUS) · Bilgisayar Güncelleme Özeti |
| **Operasyon** | WSUS Temizlik Adayları · İçerik ve Depolama · Kurulum Aktivitesi (WSUS) · Kurulum Hataları ve HRESULT Analizi · İletişim Kurmayan / Rapor Göndermeyen Bilgisayarlar · Senkronizasyon Geçmişi |
| **Envanter** | WSUS Envanteri · Asset Inventory (WSUS) · Hardware Inventory (WSUS) · İşletim Sistemi ve Agent Dağılımı · Software Inventory (WSUS) |

### Intune raporları

Intune raporları canlı sorgu değil, **Intune rapor verisi** (Intune'dan okunup Easy2Patch'e kaydedilen anlık görüntü) üzerinden çalışır; bu yüzden Intune sütunu ancak bir anlık görüntü varsa listelenir. Intune'un bir veritabanı bağlantısı yoktur; Intune sütunu yoksa katalogda nedenini söyleyen bir not görünür:

| Not | Anlamı | Ne yapılır |
|---|---|---|
| **Intune bağlantısı tanımlı değil** | Intune bağlantı ayarları (Tenant ID, Client ID, gizli anahtar) eksik. | **Intune bağlantı ayarlarını aç** bağlantısıyla Ayarlar › Bağlantı › Intune sayfasına gidip bağlantıyı tamamlayın. |
| **Intune rapor verisi eşitlemesi kapalı** | Bağlantı hazır, ancak rapor verisinin okunması kapatılmış (varsayılan açıktır). | **Rapor verisi ayarlarını aç** bağlantısıyla Intune sayfasındaki **Rapor verisi** bölümüne gidip eşitlemeyi açın ve kaydedin. |
| **Intune verisi henüz eşitlenmedi** | Eşitleme açık, ancak henüz anlık görüntü oluşmadı (ilk eşitleme sürüyor, başarısız oldu ya da henüz çalışmadı). Son eşitleme başarısızsa hata metni notta yazar. | **Şimdi eşitle** düğmesiyle (izniniz varsa) hemen başlatın; bitince raporlar kendiliğinden listelenir. |

Bağlantıyı açma izniniz yoksa not yalnız nedeni yazar. Her Intune raporunun başlığında **Intune verisi: <zaman>** satırı anlık görüntünün zamanını gösterir; izniniz varsa yanında **Şimdi eşitle** bulunur ([Rapor görüntüleme](rapor-goruntuleme.md)). Bağlantı ve eşitleme ayarları: [Intune bağlantı ayarları](../ayarlar/baglanti-ayarlari/intune.md#rapor-verisi-eşitleme).

### Intune – 3rd-Party güvenlik açıkları

Intune cihazlarındaki 3rd-party yazılımın açık CVE, KEV ve CVSS durumu iki raporda görünür (3rd Party grubu ve Detay raporları). Bu iki rapor Intune rapor verisinde başka bir kaynaktan karşılığı olmayan yeni raporlardır.

| Rapor | Ne gösterir |
|---|---|
| **Intune – 3rd-Party Güvenlik Açıkları** | Önem (CVSS) ve ürün dağılımı, CVE durumu (açık CVE var, temiz, değerlendirilmedi), CISA son tarihi geçmiş KEV açıkları, açık CVE listesi, ürün sürümleri, cihaz ve kurulum listeleri; her CVE kimliği o CVE'nin cihazlarını açar. |
| **Intune – CVE – Cihazlar** | Seçilen CVE'nin açık olduğu cihazlar: ürün, cihazdaki sürüm, açığı kapatan sürüm, güncelleme etkisi ve son eşitleme. |

* **Veri:** Cihazdaki ürün, panonun kullandığı eşleştirici ile bir katalog paketine bağlanmış keşfedilen yazılımdır; CVE sonucu o paket ve sürüm için CVE sayfalarındaki kurulu sürüm değerlendirmesidir (pano güvenlik kartı ve skor ile aynı veri). KEV bilgisi yerel CISA KEV listesinden okunur.
* **Değerlendirilmedi hiçbir zaman temiz sayılmaz:** değerlendirme yanıtı olmayan, ürünün kaynakta bulunamadığı ya da sürümü okunamayan kurulumlar ayrı gösterilir.
* **Sayılar:** bir kurulum, bir cihazdaki bir paket ve sürümdür; her sayıda bir cihaz bir kez sayılır. Pano SCCM ve Intune envanterini birlikte saydığı için Intune tek envanter kaynağı değilse panodaki sayı bu rapordakinden büyük olur.
* **Gereken:** rapor görüntüleme izni, Intune lisansı, Intune rapor verisi (anlık görüntü) ve CVE değerlendirme işinin (cve.evaluate) en az bir kez çalışmış olması. KEV sütunları ve süreleri için KEV listesinin indirilmiş olması gerekir; liste 7 günden eskiyse ekranlar KEV bilgisini gizler, bu rapor listenin son kopyasını olduğu gibi gösterir ve kopyanın son değişiklik zamanını yazar.

### Bilgisayar Güncelleme Özeti

**Uyumluluk** grubunda SCCM ve WSUS için ayrı bir **Bilgisayar Güncelleme Özeti** raporu vardır. Her makine tek satırdır ve dört grup sayılır: **dönemde kurulan**, **dönemde başarısız**, **şu an gerekli** ve **yeniden başlatma bekleyen**. Satırı açınca o makinenin update'leri görünür (başarısız olanlarda tarih ve hata kodu dahil).

* **Dönem:** Varsayılan **geçen aydır**. Kurulan ve başarısız sayıları bu dönemdeki olaylardır; gerekli ve yeniden başlatma sayıları dönemden bağımsız, şu anki durumdur.
* **Göstergeler:** Sorunu olan makine, dönemde başarısız, yeniden başlatma bekleyen, şu an gerekli ve dönemde kurulan; bir kutuya tıklamak listeyi o makinelere daraltır. Grafik update satırlarını sınıflandırmaya göre dört gruba bölerek gösterir.
* **Excel / CSV:** Makine tablosunun yanında her satırı bir makine ve update olan düz bir sayfa gelir.
* **Zamanlama:** Haftalık ya da aylık gönderim için dönem olarak **geçen hafta**, **geçen ay** veya **geçen çeyrek** seçilebilir; e-posta gövdesinde özet açıksa tabloda en sorunlu ilk 20 makine listelenir ([Zamanlanmış raporlar](zamanlanmis-raporlar.md)).

Sayılar Patch Compliance ve Update Kurulum Aktivitesi raporlarındaki tanımlarla aynıdır ([Ortak tanımlar](ortak-tanimlar.md)).

### Özet raporlar ve bağlantılı ayrıntı raporları

Çok sekmeli büyük envanter ve kayıt sayfaları, kısa bir özet rapora ve bağlantılı ayrıntı raporlarına ayrılmıştır. Özet raporda temel sayılar ve ilgili ayrıntı raporlarına bağlantılar bulunur; sekmelerdeki içerik değişmeden yeni raporlara taşınmıştır.

| Özet rapor | Bağlantılı ayrıntı raporları |
|---|---|
| **SCCM Envanteri** | SCCM Site ve Altyapı · SCCM Koleksiyon, Uygulama ve Update Nesneleri · SCCM İstemci ve Kullanıcı Envanteri |
| **WSUS Envanteri** | WSUS Sunucu ve Altyapı · WSUS Bilgisayar ve Update Envanteri |
| **Intune Envanteri** | Intune Cihaz, Politika ve Uygulama Envanteri · Intune Kimlik, Kayıt ve Rol Envanteri |
| **Intune Kayıt Özeti** (eski adı Kayıt ve Autopilot) | Windows Autopilot · Intune Kayıt Kapsamı |

Eski raporların adresleri ve zamanlamaları geçerlidir. WSUS Envanteri'nin Senkronizasyon sekmesi, aynı içeriği taşıyan **Senkronizasyon Geçmişi** raporuna bağlantı oldu.

### Detay raporları

**Detay raporları** grubundaki raporlar (ör. **Bilgisayar Detayı**, **Cihazlar**, **Collection Özeti**, **Update Detayı**, **Update Durumu – Makineler**, **Deployment – Makineler**, **Bilgisayar – Eksik Update'ler ve Nedenleri**, **Ürün – Makineler (sanal durum)**) genellikle başka bir rapordaki bir sayıya veya satıra tıklandığında, ilgili filtrelerle açılır. Katalogdan doğrudan da açabilirsiniz; bu durumda filtreleri kendiniz seçersiniz.

> [!NOTE]
> Kurumunuzda bulunan rapor listesi lisansınıza ve bağlı veri kaynaklarınıza göre farklılık gösterebilir. Sayfanın altındaki "Rapor kataloğu · N" başlığı görebildiğiniz rapor sayısını gösterir.
