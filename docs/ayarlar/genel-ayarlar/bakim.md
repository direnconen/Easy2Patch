# Bakım

[English](../../../docs-en/ayarlar/genel-ayarlar/bakim.md)

**Ayarlar › Genel Ayarlar › Bakım** sayfası tek tıkla çalıştırılan bakım işlemlerini ve veritabanı şeması panelini içerir. Her işlem çalıştırılmadan önce onay ister: "'…' işlemi çalıştırılacak. Devam edilsin mi?" İşlem bittiğinde sonucu bildirim olarak gösterilir ve kayıtlara yazılır. **Geçici klasörü temizle** süre alabilen bir arka plan işidir; ilerlemesi satırda görünür (aşağıya bakın).

![Bakım işlemleri](../../.gitbook/assets/ayarlar-bakim.png)

## Bakım işlemleri

| İşlem | Ne yapar | Ne zaman kullanılır |
|---|---|---|
| **Yayın kilitlerini kaldır** | Süren yayını durdurur; kanal kilidi yayın durunca kalkar. Hedefte yarım kalan bir işlem (ör. SCCM'de uygulama oluşturma) ya da kesilmesi güvenli olmayan bir adım (dağıtım, halka turu) varsa kilit o bitene dek korunur; sonuç ekranında kilidi korunan kanallar ayrıca bildirilir. Yanıt vermeyen yayının kilidi kısa bir beklemeden sonra kaldırılır. Store uygulamalarının yayını da durur: o anda yayınlanan uygulama biter, sırası gelmemiş olanlar durduruldu olur ([Store uygulamaları](../../yazilim-yonetimi/store-uygulamalari.md#yayın-ilerlemesi)); sonuç ekranında Store yayını durdurulan kanallar ayrıca bildirilir. | Bir kanalın kilit şeridi uzun süredir ilerlemiyorsa ([Yayın kilitli kaldı](../../sorun-giderme/yayin-kilitli.md)). |
| **Önbelleği temizle** | Bellekte tutulan verileri (lisans kontrolü, pano verileri vb.) temizler. | Bir ayar veya lisans değişikliği ekrana yansımamış görünüyorsa. |
| **Geçici klasörü temizle** | İndirilmiş ama artık katalogda olmayan ürün klasörlerini, 24 saatten eski yarım indirme artıklarını ve geçici paketleme klasörünü (`Download\Temporary`) siler; süren yayının dosyalarına dokunmaz. Güncel sürümlerin dosyaları kalır. Microsoft Store uygulamalarının artık kullanılmayan içerik klasörlerini de siler (bkz. [Store içerik klasörleri](#store-içerik-klasörleri)). Her başarılı katalog eşitlemesinden sonra otomatik olarak da çalışır (aşağıya bakın). | Disk alanı azaldığında. Yayın sürerken çalıştırılamaz. |
| **Eski Defender takip verisini temizle** | Kaldırılan Defender taramasının geride bıraktığı takip tablosunu (taranan ürünlerin kaydı) boşaltır. CVE kuralının dışlama listesine dokunmaz. | Eski takip kayıtlarını temizlemek için. |
| **Yayın günlüklerini temizle** | Yayınlanan uygulamaların günlük kayıtlarını temizler. | Eski yayın günlüklerini temizlemek için. |
| **Silinmiş özel ürün dosyalarını temizle** | Özel ürün olarak tanımlanmış ve silinmiş kayıt ve dosyaları kalıcı olarak siler. | Silinen özel uygulamaların dosyalarını diskten kaldırmak için. |
| **Veritabanı şemasını doğrula** | Şema sürümünü, bekleyen güncellemeleri ve tutarsızlıkları denetler. | Yükseltmeden sonra veya bir veritabanı hatası şüphesinde. |

### Hangi veri ne kadar yer tutuyor

Dosya silen işlemlerin satırında, çalıştırmadan önce şu bilgiler görünür (değerler **Genel** sayfasındaki **Disk kullanımı** paneliyle aynıdır):

| Alan | Anlamı |
|---|---|
| **Veri** | İşlemin boşalttığı veri; Disk kullanımındaki klasör adıyla aynıdır. |
| **Klasör** | Verinin sunucuda saklandığı klasörün tam yolu. |
| **Şu anki boyut** | Klasörün şu anda kapladığı alan. |
| **Tahmini kazanç** | Sunucu, işlemin şimdi çalıştırılsa silecek kısmının **kesin boyutunu** temizlikle aynı seçim kuralıyla hesaplar (hiçbir şey silmeden) ve düz değer olarak gösterir. Hesaplanırken **…** görünür. Sunucu bu değeri göndermiyorsa (eski sürüm) ya da hesaplayamazsa (ör. klasör okunamadı; 0 bu durumda "boş" anlamına gelmez) yaklaşık değer gösterilir: **~X** klasörün tamamı boşalır; **en çok X** işlem klasörün yalnız bir bölümünü siler, gerçek kazanç X'e eşit ya da ondan küçüktür. |
| **Boşalan alan** | İşlem sırasında sunucu silmeden önce ölçtüğü ve gerçekten sildiği klasörlerin toplam boyutunu bildirir; ekran bu değeri yazar. Bir klasör tamamen silinemediyse (ör. dosya kullanımda) yazılan değer yalnız gerçekten silinenleri kapsar, bu yüzden beklenenden düşük olabilir. Sunucu değer göndermiyorsa (eski sürüm) işlem başarıyla bitince klasör yeniden ölçülür ve çalıştırmadan önceki ile sonraki boyutun farkı yazılır. |

| İşlem | Veri (klasör) | Tahmini kazanç |
|---|---|---|
| **Geçici klasörü temizle** | İndirilen kurulum dosyaları (önbellek) — `Download\Temporary` | katalogda artık bulunmayan ürün klasörlerinin, eski yarım indirme artıklarının ve paketleme klasörünün toplam boyutu; silinecek Store içerik klasörleri varsa satırda ayrıca **Store içerik klasörleri: N klasör, boyut** yazar ve kazanca girer |
| **Silinmiş özel ürün dosyalarını temizle** | Yüklenen dosyalar (özel uygulamalar) — `Download` | silinmiş özel ürünlerin (başka üründe kullanılmayan) yükleme klasörlerinin toplam boyutu |

Diğer işlemler (yayın kilitleri, önbellek, Defender takip verisi, şema denetimi) disk klasörü boşaltmaz; bu bilgiler onlarda görünmez. Klasör boyutları okunamazsa (ör. **Genel Ayarlar** görüntüleme yetkisi yoksa) işlemler bu bilgiler olmadan listelenir.

**Genel** sayfasındaki **Disk kullanımı** panelinin **Geçici dosyaları temizle** düğmesi bu sayfayı **Geçici klasörü temizle** satırına kaydırarak açar; satır kısa süre vurgulanır ve odak üzerine alınır.

Lisansınızın kapsamadığı işlemler listede görünmez: **Eski Defender takip verisini temizle** yalnız Defender kapsamında (Enterprise / Demo), **Silinmiş özel ürün dosyalarını temizle** SCCM ya da Intune kapsamında (Advanced ve üstü) listelenir. Sunucu da aynı kuralı uygular. Geçerli lisans yoksa Bakım sayfası açılmaz.

**Silinmiş özel ürün dosyalarını temizle** geri alınamaz bir işlemdir; onay penceresinde kırmızı düğmeyle onaylanır.

### Geçici klasör temizliği: ilerleme ve sonuç

**Geçici klasörü temizle** onaydan sonra hemen döner ve temizlik sunucuda arka planda sürer. İş sürerken satırda bir ilerleme çubuğu ve **işlenen/toplam · boşalan alan** (ör. `4/10 · 20,0 MB`) görünür; düğme kilitlenir. Toplam henüz bilinmiyorsa çubuk belirsiz (hareketli) görünür. Sayfayı yenileseniz ya da başka bir yerden açsanız da süren iş görünür. Aynı anda ikinci bir temizlik başlatılamaz; çalışırken başlatmayı denerseniz süren iş izlenir. Yayın sürüyorsa temizlik başlamaz ve bunu söyleyen bir uyarı çıkar; yayın bitince yeniden çalıştırın.

İş bitince sonuç bir bildirimle bildirilir:

| Sonuç | Bildirim | Anlamı |
|---|---|---|
| Tamamlandı | **N klasör silindi, X MB boşaldı** | Temizlenecek ne varsa silindi. |
| Kısmen | **N klasör silindi (X MB); M öğe kullanımda olduğu için atlandı, yayın bitince yeniden çalıştırın** (uyarı) | Kilitli ya da kullanımdaki öğeler atlandı; diğerleri silindi. Yayın bitince yeniden çalıştırın. |
| Silinecek yok | **Silinecek geçici dosya yok** (bilgi) | Hiçbir şey silinmedi çünkü silinecek bir şey yoktu. |
| Katalog boş | **Katalog okunamadığı için hiçbir şey silinmedi; katalog eşitlemesinden sonra yeniden deneyin** (uyarı) | Hangi klasörlerin katalogda olduğu bilinmediği için güvenlik gereği hiçbir şey silinmez. |
| Başarısız | Hata bildirimi ve sunucunun nedeni | Temizlik tamamlanamadı; nedeni okuyup düzelttikten sonra yeniden çalıştırın. |

Sonuç sonrası tahmini kazanç ve klasör boyutu yeniden okunur; **Boşalan alan** satırı sunucunun gerçekten silinen miktarını gösterir.

### Store içerik klasörleri

**Geçici klasörü temizle** (elle ve otomatik) Microsoft Store uygulamalarının içerik klasörlerini de temizler. Her sürüm kendi klasöründedir; adı katalogdaki paket kimliğidir. Başka adlı klasörlere ve bağlantılara dokunulmaz.

* **Yerelde** (`Download\Temporary\StoreContent` ve sunucunun geçici klasöründeki yedek konum): Intune'a yüklenen paketin klasörü yalnız önbellektir. Katalogdaki ürünün klasörü, hattının yayını sürmüyorsa ve 7 gündür yazılmadıysa silinir. Katalogdan çıkmış ürünün klasörü 1 gün sonra silinir.
* **SCCM içerik paylaşımında** (yalnız bu kurulumun `StoreApps` klasörü): Klasör bir SCCM uygulamasının içerik kaynağıdır. Bu yüzden yalnız şu üç koşul birlikte sağlanınca silinir: SCCM'deki hiçbir dağıtım türü klasörü içerik kaynağı olarak göstermiyor, hattının yayını sürmüyor ve klasör son 24 saatte yazılmadı. SCCM temizlik anında okunur; okunamazsa paylaşımda hiçbir şey silinmez. Başka bir Easy2Patch kurulumunun klasörüne dokunulmaz. Katalogdan çıkmış ürünler ve hedeften kaldırılan uygulamalar da aynı kurala uyar; **Hedeften kaldır** bittiğinde artık kaynak olmayan klasörler hemen silinir.
* **Gerekenler:** Paylaşım için SCCM [veritabanı](../baglanti-ayarlari/veritabani.md) bağlantısı ve `v_ConfigurationItems` görünümünü okuma izni (SCCM durum uzlaştırmasıyla aynı izin); Easy2Patch'in çalıştığı kimliğin paylaşımdan silme izni. Yeni bağlantı ya da ayar yoktur.
* **Disk kullanımı:** **Genel** sayfasındaki panel bu klasörleri **Store uygulama içeriği (önbellek)**, **Store uygulama içeriği (Windows geçici klasörü)** ve **Store içerik paylaşımı (SCCM kaynağı)** satırlarında gösterir ([Genel](genel.md#disk-kullanımı)).

### Otomatik temizlik

Her başarılı katalog eşitlemesinden sonra (zamanlanmış ya da elle) Easy2Patch şunları kendiliğinden yapar:

* Katalogda artık bulunmayan sürümlerin (yerine yenisi gelen ya da katalogdan çıkarılan) indirilmiş kurulum dosyalarını siler. Son 24 saatte yazılmış klasörlere dokunmaz.
* Kalan klasörlerde 24 saatten eski yarım indirme dosyalarını (`*.part`; indirme kesildiğinde kalabilir) siler.
* Yarım kalmış, 24 saatten eski ve hiçbir kayıtta kullanılmayan özel uygulama yüklemelerini siler. Tamamlanmış yüklemelere dokunmaz.

Bir kanalda yayın ya da katalog yazımı sürüyorsa temizlik o eşitlemede atlanır. Elle başlatılmış bir bakım işlemi (ör. **Geçici klasörü temizle**) sürüyorsa da atlanır. Nedeni görev sonucuna yazılır (**Kayıtlar › Görevler**); temizlik bir sonraki başarılı eşitlemede yeniden denenir. Sonuç **1603** olayıyla olay günlüğüne yazılır; silinemeyen klasör varsa **5603** yazılır.

> [!WARNING]
> **Yayın kilitlerini kaldır** gerçekten çalışan bir yayını da durdurur. Önce kanal sayfasındaki kilit şeridinde ilerlemenin ve geçen sürenin değişip değişmediğine bakın. Ayrıntı: [Yayın kilitli kaldı](../../sorun-giderme/yayin-kilitli.md).

## Veritabanı şeması

Sayfanın alt bölümü Easy2Patch veritabanının şema durumunu gösterir:

| Alan | Anlamı |
|---|---|
| **Şema sürümü** | Uygulanmış son şema güncellemesi. |
| **Bekleyen güncellemeler** | Henüz uygulanmamış güncellemeler; normalde "Sorun yok". |
| **Tutarsızlıklar** | Bulunan sorunların sayısı. Sorun varsa **Tür**, **Nesne** ve **Ayrıntı** sütunlarıyla listelenir. |

Tutarsızlık türleri: **Geçmiş yok**, **Bekleyen güncelleme**, **Tanınmayan güncelleme**, **Eski adım bekliyor**, **Eksik tablo**, **Eksik kolon**, **Eksik dizin**, **Hata**. Eksik tablo, kolon ve dizinler uygulamanın bir sonraki açılışında eklenerek onarılır; sorun sürerse destek ekibine başvurun ([Veritabanı oluşturma ve yükseltme](../../kurulum/veritabani.md)).

**Yenile** paneli yeniden yükler.
