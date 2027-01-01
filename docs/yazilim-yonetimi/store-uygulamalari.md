# Store Uygulamaları

[English](../../docs-en/yazilim-yonetimi/store-uygulamalari.md)

**Yazılım Yönetimi › Store Uygulamaları** sayfası, Microsoft Store'dan gelen **MSIX/AppX** uygulamalarını listeler: Hesap Makinesi, Paint, Not Defteri, Ekran Alıntısı Aracı gibi Windows'la gelen uygulamalar ve katalogdaki diğer ücretsiz Store uygulamaları. Her uygulamanın sürümünü, çerçevelerini ve bilinen CVE'lerini gösterir. Uygulamayı Intune'a Win32 uygulaması ya da SCCM'e uygulama olarak yayınlar.

Bu uygulamalar Uninstall kayıt defterinde görünmez ve kullanıcı başına kayıtlıdır. Store bir GPO ile kapatıldığında da güncellenmezler. Bu sayfa onları cihaz genelinde, Store'a erişmeden günceller.

Sayfa **Advanced**, **Enterprise** ve **Demo** lisanslarında görünür (yetenek `store.apps`). Yayın ayrıca hedefin yeteneğini ister; bkz. [Yayın için gerekenler](#yayın-için-gerekenler) (Intune) ve [SCCM için gerekenler](#sccm-için-gerekenler).

## Store kataloğu

Store uygulamaları klasik katalogdan **ayrı** bir katalogla gelir. Klasik katalog, onun ekranları ve eski Easy2Patch sürümleri bu ayrımdan etkilenmez.

* **Eşitleme:** Store kataloğu, klasik katalogla birlikte **Katalog eşitleme** görevinde ve onun zamanlamasıyla indirilir (**Ayarlar › [Zamanlama](../ayarlar/zamanlama.md#katalog-eşitleme-kartı)**). Ayrı bir görev ve ayrı bir zamanlama yoktur. Yeni sürüm yoksa yalnız küçük bir işaretçi dosyası okunur. Store kataloğunun sürümü ve uygulama sayısı **Katalog eşitleme** kartında görünür.
* **Eski görev:** Önceki sürümlerdeki ayrı **Store uygulamaları kataloğu** görevi kaldırıldı. Eski çalışmaları **Kayıtlar › [Görevler](../kayitlar/gorevler.md)** sekmesinde görünmeye devam eder.
* **Adres:** Store kataloğu, katalog paketlerinin indirildiği sunucudan gelir. Ayrı bir bağlantı ayarı yoktur. İndirme Easy2Patch'in [Proxy](../ayarlar/genel-ayarlar/proxy.md) ayarını kullanır.
* **Denetim:** Katalog önce boyut, SHA-256, imza ve içerik denetiminden geçer.
  * İmzalayan, klasik kataloğu imzalayanla aynı olmalıdır.
  * Klasik kataloğun imza sertifikası Windows'un güvendiği bir köke bağlı değilse Easy2Patch o sertifikanın kendisini (SHA-256 parmak izini) kaydeder. Store kataloğu ancak aynı sertifikayla imzalanmışsa kabul edilir; aynı ada sahip başka bir sertifika yetmez.
  * Klasik kataloğun sertifikası güvenilir bir köke bağlıysa Store kataloğunun sertifikası da güvenilir bir köke bağlı olmalıdır.
  * Denetimden geçmeyen katalog kullanılmaz; önceki katalog kalır.
  * Kabul edilenden eski bir katalog kabul edilmez.
* **İlk eşitleme:** Store kataloğunun kabul edilmesi için önce klasik katalog içe aktarılmış olmalıdır. Klasik katalog, Store kataloğunun hem adresini hem de imzalayanını belirler.

Sayfanın üstündeki durum kartı Store kataloğunun sürümünü ve son başarılı denetim zamanını gösterir. Katalog henüz yoksa ya da son deneme başarısız olduysa kartın altındaki uyarı nedeni yazar:

| Uyarı | Ne yapmalı |
|---|---|
| Katalog hizmeti henüz Store kataloğu yayımlamadı. | Bekleyin; katalog yayımlanınca bir sonraki katalog eşitlemesinde gelir. |
| Klasik katalog henüz içe aktarılmadığı için Store kataloğunun adresi bulunamadı. | Klasik katalog eşitlemesini tamamlayın ([Katalog eşitleme](../sorun-giderme/katalog-esitleme.md)). |
| Klasik kataloğun imzalayanı henüz bilinmiyor… | Bir sonraki katalog eşitlemesinden sonra kendiliğinden düzelir. Sürerse uyarıdaki **Son denemenin ayrıntısı** satırı nedeni yazar. |
| İndirilen Store kataloğu denetimden geçmedi… | Önceki katalog kullanılıyor. Nedeni uyarıdaki **Son denemenin ayrıntısı** satırında yazar. Sürerse destekle görüşün. |
| Vekil / DNS / TLS / zaman aşımı iletileri | [Proxy](../ayarlar/genel-ayarlar/proxy.md) ayarını ve [Erişilmesi gereken adresler](../kurulum/erisilmesi-gereken-adresler.md) tablosunu denetleyin. |

## İşletim sistemi hattı

Paint, Not Defteri ve Ekran Alıntısı Aracı gibi birçok uygulamanın güncel sürümü yalnız Windows 11'de çalışır. Bu yüzden katalogda her uygulama **işletim sistemi hattına** göre ayrı satırdır: **Win11**, **Win10** ya da hat bağımsız.

* Sürüm numaraları **yalnız aynı hat içinde** karşılaştırılır. Win11 paketi sayıca daha büyük görünse de Win10 cihaza kurulamaz.
* Her satırın **En düşük OS** değeri vardır. Yayında bu değer gereksinim kuralına yazılır ve daha eski Windows'lu cihaz yayının dışında kalır.

## Liste

Sayfa, SCCM ve Intune uygulama listeleriyle aynı bileşenlerden oluşur. Yukarıdan aşağı: durum kartı, özet kutuları, arama ve süzgeç satırı, tablo.

### Durum kartı

| Öğe | Açıklama |
|---|---|
| **Katalog** etiketi | Store kataloğunun sürümü ve son başarılı denetim zamanı. Katalog yoksa ya da son deneme başarısızsa kartın altında uyarı görünür (bkz. yukarıdaki tablo). |
| **SCCM** / **Intune** bağlantı etiketleri | Yayın hedeflerinin bağlantı durumu; SCCM ve Intune sayfalarındaki etiketin aynısıdır. Hedef yapılandırılmamışsa **Hedef yapılandırılmadı** yazar. |
| **Eşitle** | Store listesini ve yayın durumlarını yeniden okur. Store kataloğunu indirmez; katalog **Katalog eşitleme** göreviyle gelir. |
| **Bağlantıyı sına** | Görünen hedeflerin (SCCM, Intune) bağlantısını sınar. |
| **İlgili ayarlar** | Dağıtım ayarları (SCCM uygulama, Intune), Zamanlama ve SCCM / Intune bağlantı sayfalarına gider. |

Store uygulamalarının ayrı bir bakım işlemi olmadığı için kartta **Bakım** düğmesi yoktur.

### Store planı şeridi

Durum kartının hemen altındaki şerit, Store planının kendi zamanlamasını gösterir. Şerit, SCCM ve Intune sayfalarındaki zamanlanmış yayın şeridinin aynısıdır: plandaki uygulama sayısı, tekrar, sonraki çalışma ve son çalışmanın sonucu. Store planı kanalların zamanlamasından bağımsızdır. Bir kanalın **Otomatik yayın** anahtarı kapalı olsa da plandaki Store yöntemleri bu zamanlamayla o kanala gider (bkz. [Hangi çalışma yayınlar](#hangi-çalışma-yayınlar)).

* **Otomatik yayın:** Store planının zamanlanmış çalışmasını açar ya da kapatır.
* **Planı düzenle:** Tekrarı ve saati değiştirir. Saat sunucunun saatidir. Store planının "katalog eşitlemesinden sonra" kipi ve dakikalık tekrarı yoktur.
* **Planı şimdi çalıştır:** Plandaki yöntemleri zamanı beklemeden gönderir. Önce onay ister. Bu çalışmada yöntemler zamanlanmış işlem süre sınırına bağlı değildir. Çalışmanın tamamı yine en çok bu sınırın 15 dakika fazlası kadar sürer.
* **Sonraki çalışma:** Planlı bir uygulamanın sonraki çalışması tablonun **Plan** sütununda da görünür. Zamanlama kapalıyken sütunda sonraki çalışma yazmaz.
* **İzinler:** Şerit, zamanlamayı görüntüleme izniyle görünür. Anahtar ve **Planı düzenle** zamanlamayı değiştirme izni ister. **Planı şimdi çalıştır** bunlara ek olarak Store yayın iznini ister.

Aynı zamanlama **Ayarlar › [Zamanlama](../ayarlar/zamanlama.md#store-planı)** sayfasının görev listesinde **Zamanlanmış yayın — Store uygulamaları** satırındadır.

### Kanal yayını şeridi

Store yöntemlerini yayınlayan kanallardan birinde (**Uygulamalar (SCCM)**, **Intune Uygulamaları**, **Intune Güncellemeleri**) yayın sürerken durum kartının hemen altında o kanalın kilit şeridi görünür. Şerit kanal sayfalarındaki şeridin aynısıdır: kanal adı, yayının kipi, ürün sayısı, başlangıç zamanı ve başlatan; ilerleme, **İlerlemeyi aç** ve **Durdur**. Aynı anda birden çok kanalda yayın varsa her kanal için bir şerit görünür. Şerit yayın başlayınca görünür, bitince kalkar; sayfayı yenilemek gerekmez. Halka turunun kısa kanal kilidi şerit göstermez. Bkz. [Yayın penceresi ve kilit](yayin-penceresi-ve-kilit.md).


### Özet kutuları

| Kutu | Sayılan |
|---|---|
| **Uygulama** | Listedeki uygulama satırları: her işletim sistemi hattı ve aynı hattın **Eski sürüm** satırları ayrı sayılır (çerçeveler hariç). |
| **Planda** | En az bir hedefin zamanlanmış planında olan uygulamalar. |
| **Elle** | Planda olmayan ve son yayınını bir kullanıcının elle başlattığı uygulamalar. Zamanlanmış çalışmanın ya da CVE otomatik yayınının yaptığı yayın sayılmaz. |
| **Yayınlandı** | Son yayını başarılı olan uygulamalar. Hedeften kaldırılan yayın sayılmaz. |
| **Başarısız** | Son yayını başarısız olan uygulamalar. |
| **CVE kapatan uygulama** | Bilinen bir CVE'yi kapatan uygulamalar. |
| **Sömürülen CVE kapatan** | Aktif sömürülen (KEV) bir CVE'yi kapatan uygulamalar. |

Plan ve yayın durumu ürün hattına aittir ve hattın güncel sürümünün satırında görünür; **Eski sürüm** etiketli satırlarda görünmez. Her kutudaki sayı, o kutuya tıklayınca listede görünen satır sayısıdır; plan ve yayın durumu olmayan **Eski sürüm** satırları bu yüzden yalnız **Uygulama** ve CVE kutularında sayılır. Store yayınları için cihaz dağıtım kaydı tutulmadığından **Dağıtıldı** kutusu yoktur. Bir kutudaki sayıya tıklayınca liste yalnız o kutunun kayıtlarına süzülür ve kutu işaretlenir; aynı sayıya yeniden tıklamak süzgeci kaldırır.

### Arama ve süzgeçler

| Alan | Açıklama |
|---|---|
| Arama | Ada, paket kimliğine ya da Store kimliğine göre arar. |
| **Üretici**, **Önem** | SCCM listesindeki süzgeçlerle aynıdır. |
| **Durum** | Son yayının durumu: Yayınlandı, Başarısız, Onay bekliyor, Sırada (yayın sürüyor), Yayınlanmadı. |
| **Planda / Elle / Planda değil** | Yayın kipine göre süzer. |
| **Hat** | Listeyi bir işletim sistemi hattına süzer (Tümü, Windows 11, Windows 10). Katalogda hattı yazan uygulama yalnız o hatta görünür. Hattı yazmayan uygulamanın hattı **En düşük OS** değerinden bulunur: 10.0.22000 (Windows 11) ve üstünü isteyen uygulama yalnız Windows 11'de, daha eski Windows'ta da çalışan uygulama iki hatta da görünür. |
| **CVE** | Yalnız CVE kapatan ya da sömürülen (KEV) CVE kapatan uygulamaları listeler. |
| **Çerçeveleri göster** | Ortak çerçeveleri de listeler (VCLibs, UI.Xaml, Windows App Runtime). Çerçeveler tek başına yayınlanmaz; onları kullanan uygulamayla gider. |

**Temizle** düğmesi tüm süzgeçleri kaldırır. Arama, süzgeçler, seçili kutu ve sayfa adres satırına yazılır: sayfayı yenileyince ya da adresi paylaşınca aynı liste açılır. `?only=frameworks` adresi yalnız çerçeveleri listeler.

### Tablo

| Sütun | Açıklama |
|---|---|
| **Uygulama** | Store logosu, ad, yayıncı; altında Store kimliği, mimariler (x64, arm64, x86, neutral), paket türü (MSIX ya da MSIXBUNDLE) ve varsa **Çerçeve** / **Eski sürüm** etiketleri. Logosu olmayan uygulamada adın ilk harfi görünür. |
| **Sürüm** | Cihazdaki `Get-AppxPackage` çıktısıyla aynı uygulama sürümü. Paket (bundle) sürümü ayrıntı panelinde ayrıca görünür. |
| **Boyut** | Paketin boyutu. |
| **Risk (CVSS)** | Kapatılan CVE'lerin en yüksek CVSS puanına göre önem. |
| **CVE** | Bu sürümün kapattığı bilinen CVE sayısı. Düzeltmesi daha yeni bir sürümde olan CVE varsa yanında "n açık" yazar. |
| **En düşük OS** | Paketin istediği en düşük Windows sürümü; yayında gereksinim kuralına yazılır. |
| **Hat** | Uygulamanın çalıştığı hat: **Windows 11**, **Windows 10** ya da iki hatta da çalışan uygulamada **Windows 10 ve 11**. Hat, **Hat** süzgeciyle aynı kuralla bulunur. Sütunun süzgecinde **Windows 10 ve 11** satırı yalnız iki hatta çalışan uygulamaları listeler. |
| **Güncel / Eski / Yok / Bilinmiyor** | Ürün hattının cihaz sayıları; her hücrede **SCCM** ve **Intune** ayrı satırdadır (üst satır SCCM, alt satır Intune; kaynak adı yalnız **Güncel** sütununda yazar, öteki üç sütunun satırları onunla aynı hizadadır). Sayıya tıklayınca bilgisayarlar listelenir; sayının yanındaki **i** simgesinin üzerine gelince ya da ona tıklayınca sayının kaynağı ve veri zamanı görünür. Bkz. [Cihaz sayıları](#cihaz-sayıları). Sütun SCCM sayısına, SCCM sayıları eşitse Intune sayısına göre sıralanır; sayısı olmayan kaynak her iki yönde sonda kalır. Sütun süzgeci, kaynaklardan birinin sayısı koşula uyunca satırı gösterir; iki kaynağın sayıları toplanmaz. |
| **Plan** | Uygulamanın plan durumu (Planda, Elle ya da Planda değil) ve planlıysa sonraki çalışma. |
| **Hedef** | Hedef ve yöntem başına bir satır: hedef (SCCM ya da Intune), yöntem (**Uygulama** = Kur ve güncel tut, **Güncelleme** = Yalnız kurulu cihazları güncelle), o yöntemin son yayınının durum etiketi, sürümü ve zamanı; yöntem plandaysa takvim simgesi. Yayını da plan kaydı da olmayan hedef için soluk tek satır görünür (ör. **SCCM · Yayınlanmadı**). Hedeften kaldırılan yöntem yayınlanmamış sayılır. Uygulama yeniden başlatılırken yarıda kalan bir yayın **Başarısız** görünür. Yayın kayıtları 30 saniyede bir, yayın sürerken ya da Store kanallarından biri kilitliyken 5 saniyede bir okunur. Uygulama başka bir yoldan yayınlanırken (planın zamanlanmış çalışması, CVE kuralı ya da başka bir kullanıcının yayını) satırda **Yayınlanıyor** rozeti görünür. Plan çalışmasında ya da toplu yayında sırası henüz gelmemiş uygulamada **Sırada** rozeti görünür; sırası gelince rozet **Yayınlanıyor** olur. İki rozet de o kanalın yayın biletinin ilerleme penceresini açar. Yöntemin uygulaması hedefte artık yoksa satırda **Hedefte yok** etiketi görünür (bkz. [Hedefte yok](#hedefte-yok)). Sütun, uygulamanın en yeni yayınının hedefine ve durumuna göre sıralanır; süzgeci hedef ve durum seçer (ör. **Intune · Başarısız**) ve satırlarından biri seçime uyan uygulamayı listeler. |

Satırın sol kenar rengi, SCCM listesinde olduğu gibi plan durumunu gösterir: zamanlanmış planda olan uygulama ile elle yayınlanmış uygulama ayrı renktedir. Sütun başlığına tıklayınca liste o sütuna göre sıralanır; başlıktaki süzgeç simgesi sütuna ayrıca süzgeç koyar. Liste sayfalara bölünür; sayfa başına kayıt sayısı tablonun altında seçilir.

### Satır menüsü ve toplu işlemler

Satırın sonundaki menü (satıra sağ tıklayınca da açılır) ve seçili satırlar için açılan toplu işlem çubuğu SCCM listesindekilerle aynıdır. Yazma izniniz ve lisansınız olan her hedef için şu işlemler bulunur:

* **Zamanlanmış plana ekle** (planda olan uygulamada **Plandaki kaydı değiştir**) ve **Plandan çıkar**.
* **Şimdi yayınla**: uygulamayı hemen yayınlar. Yayını süren uygulamada bu işlem kapalıdır.
* **Hedefteki nesne › Uygulamayı SCCM’den kaldır / Uygulamayı Intune’den kaldır** (toplu işlem çubuğunda **SCCM üzerinden sil** / **Intune üzerinden sil**): uygulamayı hedeften siler; bkz. [Hedeften kaldır](#hedeften-kaldır). Uygulamanın o hedefte uygulaması yoksa ya da yayını sürüyorsa bu işlem kapalıdır ve nedeni yazar.
* **Detaylar**: ayrıntı panelini açar.

**Eski sürüm** etiketli satırda plan ve yayın işlemleri kapalıdır; hat, güncel sürümüyle yayınlanır ve planlanır.

İşlem penceresi, ayrıntı panelindeki **Yayınla** bölümüyle aynı seçimleri ister: **Yayın kipi** (**Yalnız kurulu cihazları güncelle** ya da **Kur ve güncel tut**), SCCM'de koleksiyonlar, Intune'da gruplar ve atama amacı. **Şimdi yayınla** seçili uygulamaları tek yayın işi olarak başlatır; uygulamalar sunucuda sırayla yayınlanır ve pencere SCCM listesindeki yayın penceresinin ilerleme görünümünü gösterir (bkz. [Yayın ilerlemesi](#yayın-ilerlemesi)). Sunucunun başlatmadığı uygulamalar (ör. o arada yayını başlamış olan) pencerede nedeniyle bir kez listelenir, ilerleme görünümüne girmez. Hiçbiri başlatılamazsa yayın işi açılmaz. Plan işlemlerinde uygulamalar sırayla gönderilir; gönderim bitene kadar pencere kapanmaz.

**Plandaki kaydı değiştir** penceresi plandaki kaydı okuyarak açılır: kip, atama amacı ve koleksiyon ya da gruplar kayıttaki gibidir; kip listesinde yalnız o hedefte planda olan kipler bulunur. Kaydetmek aynı kaydı yeniden yazar.

Toplu işlemde şu uygulamalar pencerede nedeniyle ayrıca listelenir ve işleme girmez: çerçeveler, eski sürümler, yayını süren uygulamalar (yayında), o hedefte zaten planda olan uygulamalar (plana eklemede; kaydı tek tek değiştirin) ve planda olmayan uygulamalar (plandan çıkarmada). Store uygulamalarında süresini doldurma işlemi yoktur.

### Hedeften kaldır

**Hedeften kaldır**, SCCM ve Intune listelerindeki kaldırmanın aynısıdır: aynı **Kaldırma onayı** penceresi ve aynı kaldırma işi çalışır.

* **Ne silinir:** Seçilen hedefte ürün hattının Easy2Patch'in yayınladığı uygulamaları silinir: SCCM'de iki yöntemin (**Uygulama**, **Güncelleme**) SCCM uygulaması, Intune'da iki yöntemin Intune uygulaması. Öteki hedef değişmez.
* **Görev dizileri:** Bir görev dizisinin kullandığı SCCM uygulaması silinmez; ilerleme penceresinde satırı **Korundu: uygulamayı bir görev dizisi kullanıyor; hedeften silinmedi.** olur ve başarısız sayılmaz. Görev dizilerine dokunulmaz.
* **Pencerede ayrı listelenenler:** O hedefte uygulaması olmayan ürünler, yayını süren ürünler ve bu ekrandan başlatılan kaldırması henüz bitmemiş ürünler nedeniyle listelenir ve kaldırılmaz; seçilenlerin hepsi böyleyse **Kaldır** düğmesi kapalıdır. Kaldırma sürerken o hattın yayını başlamaz.
* **Tekrarlanan kaldırma:** Seçilen ürünlerin hepsinin o hedeften kaldırılması zaten sürüyorsa (ör. başka bir pencereden ya da sayfa yenilendikten sonra yeniden istendiyse) ikinci bir kaldırma başlamaz; **Bu ürünlerin kaldırılması zaten sürüyor; ikinci bir kaldırma başlatılmadı.** bildirimi çıkar ve sürmekte olan işin ilerlemesi açılabilir. Seçilen ürünlerin hiçbirinin o hedefte uygulaması kalmadıysa (ör. ilk kaldırma bittikten sonra eski liste üzerinden yeniden istendiyse) kaldırma gerekmez; **Kaldırılacak bir şey yok: seçilen ürünlerin bu hedefte uygulaması yok.** bilgisi çıkar. İkisi de hata sayılmaz; **Plandan da çıkar** seçiliyse iki durumda da o hedefin plan kayıtları silinir.
* **Plandan da çıkar:** Ürün o hedefte plandaysa seçenek sorulur (başlangıçta seçili). Seçilirse o hedefin plan kayıtları da silinir; seçilmezse sonraki zamanlanmış çalışma uygulamayı yeniden oluşturur. Seçenek seçiliyken pencere silinecek yöntemleri adıyla yazar (ör. **Plandan çıkacak yöntemler: Intune Kur + Intune Güncelle**): o hedefin bütün yöntemleri birlikte silinir. Plan böyle boşalırsa sonraki zamanlanmış çalışma ürünsüz biter ve son çalışma **Planda ürün yok** olarak görünür.
* **Hangi kanalda çalışır:** Intune'dan kaldırma, yöntem **Kur** da **Güncelle** de olsa **Intune Uygulamaları** kanalının işinde çalışır; SCCM'den kaldırma **Uygulamalar (SCCM)** kanalında. İlerleme penceresi ve olay kaydı (1108, *ürün hedeften kaldırıldı*) bu kanalın adıyla görünür.
* **Sonuç:** Silinen yöntem **Hedef** sütununda ve özet kutularında yayınlanmamış sayılır; **Yayın geçmişi**'nde satırı **Hedeften kaldırıldı** olur. Sonraki yayın hedefte yeni bir uygulama oluşturur.
* **Kayıtlar:** Denetim kaydı, kaldırması başlayan ürünleri ve atlanan ürünleri (o hedefte uygulaması olmayan, yayını ya da kaldırması süren) sayı ve adlarıyla ayrı yazar; hiçbirinin kaldırması başlamadıysa kayıt **başlatılamadı** der ve başarısız sayılır. Kaldırma zaten sürüyorsa kayıt **zaten sürüyor, sürmekte olan işe bağlandı**, ürünlerin hedefte uygulaması yoksa **gerekmedi, ürün hedefte değil** der; ikisi de başarılı sayılır. SCCM ve Intune silme olaylarında (SIEM) uygulama görünen adıyla yazılır (ör. **Paint (win11)**).
* **İzin:** O hedefe yayınla aynı izinler gerekir: SCCM için `sw.store.write` ve `sw.app.write`, Intune için `sw.store.write` ve `sw.iapp.write`. Kaldırma işinin gittiği kanalın listesini görme izni de gerekir (SCCM için `sw.app.view`, Intune için `sw.iapp.view`); izin yoksa kaldırma başlamaz.

## Cihaz sayıları

**Güncel**, **Eski**, **Yok** ve **Bilinmiyor** sütunları, ürün hattının kaç bilgisayarda hangi durumda olduğunu gösterir. SCCM ve Intune ayrı sayılır; iki kaynaktaki sayılar toplanmaz, her hücrede iki satır olarak görünür. Sayılar listeyle birlikte gelir; sayfa açılınca son bilinen sonuç hemen görünür. Liste ya da ayrıntı paneli SCCM'e bağlanmaz.

### Sayıların anlamı

Yalnız hattın çalıştığı Windows sürümündeki etkin bilgisayarlar sayılır (Windows 11 hattı: derleme 22000 ve üstü; Windows 10 hattı: 10240–21999; hat bağımsız uygulamada ikisi de). Her bilgisayar bir kez, aşağıdaki sırayla ilk uyan durumda sayılır:

| Durum | Anlamı |
|---|---|
| **Güncel** | Katalogdaki sürüm ya da daha yenisi kurulu. SCCM'de kullanıcılardan birinde eski sürüm kaldıysa bilgisayar yine **Güncel** sayılır: o kullanıcı yeni sürümü sonraki oturum açışında alır. Bilgisayar listesinde bu durum not olarak görünür. Algılama da aynı kuralla çalışır (bkz. Intune'a yayın › Cihazda ne olur?). |
| **Eski** | Uygulamanın daha eski bir sürümü kurulu. |
| **Yok** | Bilgisayarın uygulama listesi biliniyor ve bu uygulama listede yok. Uygulama kullanıcı tarafından ya da bir dağıtımla kaldırılmışsa da bilgisayar **Yok** sayılır. |
| **Bilinmiyor** | Bilgisayarın uygulama listesi bilinmiyor: SCCM'de bilgisayardan Store envanteri gelmemiş; Intune'da cihaz kurumsal değil ya da cihazın uygulama listesi okunamamış. Windows 10 ve Windows 11 hatlarında, Windows derlemesi bilinmeyen bilgisayar da **Bilinmiyor** sayılır. |

Karşılaştırmada SCCM, mimariye özel paketin sürümünü (katalogdaki **Sürüm**), Intune paket (bundle) sürümünü bildirir; her kaynak kendi bildirdiği sürüm türüyle karşılaştırılır.

### Gerekenler

* **SCCM:** İstemci ayarlarının donanım envanterinde **Windows 8 Application** sınıfı (`SMS_Windows8Application`) açık olmalıdır (**Administration › Client Settings › Hardware Inventory › Set Classes**). Sınıf SCCM'de varsayılan olarak açıktır. Sınıf açık değilse SCCM sayıları "—" olur ve hücrenin açıklaması **SCCM donanım envanterinde Store uygulamaları (Windows 8 Application sınıfı) toplanmıyor.** der. Easy2Patch'in SCCM bağlantısı ve SCCM lisans yeteneği gerekir.
* **Intune:** Intune eşitlemesi açık olmalı ve cihaz ayrıntılarını okumalıdır (**Ayarlar › Bağlantı › [Intune](../ayarlar/baglanti-ayarlari/intune.md)**, **Cihaz ayrıntıları**). Intune, tam uygulama listesini yalnız **kurumsal** cihazlarda verir; kişisel ya da sahibi bilinmeyen cihazlar **Bilinmiyor** sayılır.

### Veri ne zaman güncellenir

* Sayıları **Store uygulama envanteri** görevi hesaplar. Görev saatte bir çalışır; çalışmaları **Kayıtlar › [Görevler](../kayitlar/gorevler.md)** sekmesinde görünür.
* SCCM en çok 3 saatte bir okunur. SCCM'de yeni donanım envanteri gelmediyse ve katalog değişmediyse okuma atlanır; veri yine de günde bir kez yeniden okunur.
* Kaynakların kendi gecikmesi vardır: SCCM istemcileri donanım envanterini varsayılan olarak 7 günde bir gönderir; Intune algılanan uygulamaları cihaz başına yaklaşık 7 günde bir yeniler. Bir kurulumun ya da kaldırmanın sayılara yansıması bu süreyi bulabilir.
* Son 60 günde görünmeyen bilgisayarlar sayılmaz (SCCM'de etkin ve istemcisi olan bilgisayar, Intune'da son 60 günde eşitlenen cihaz).
* Hücredeki saat simgesi verinin güncel olmayabileceğini gösterir: kaynak son okumada okunamadı ve son başarılı veri gösteriliyor, ya da sayılar hattın önceki katalog sürümüne göre hesaplandı. Üzerine gelince son başarılı verinin zamanı yazar.

### "—" ne demek

Sayı yoksa hücrede "—" görünür; üzerine gelince ya da tıklayınca nedeni yazar:

| Açıklama | Ne yapmalı |
|---|---|
| Bu kaynağın kanalını görme yetkiniz yok. | Bkz. [İzinler](#izinler). |
| SCCM donanım envanterinde Store uygulamaları (Windows 8 Application sınıfı) toplanmıyor. | SCCM'de sınıfı açın; istemciler sonraki donanım envanterini gönderince sayılar gelir. |
| Intune eşitlemesi kapalı. / Intune eşitlemesi cihaz ayrıntısını okumuyor. | Intune bağlantı ayarlarında eşitlemeyi ve cihaz ayrıntılarını açın. |
| Lisans bu kaynağı kapsamıyor. | Lisansınız bu kaynağı kapsamıyor. |
| Envanter henüz okunmadı. / Bu hat henüz sayılmadı. | Görevin sonraki çalışmasını bekleyin. |
| Okunamadı: … | Kaynak okunamadı; bağlantıyı denetleyin. Önceden başarılı bir okuma varsa sayılar son başarılı veriyle ve saat simgesiyle görünür. |
| Katalog bu ürünün yayıncısını vermiyor; Intune’da sayılmaz. | Intune, uygulamayı yayıncısıyla birlikte bildirir; katalog yayıncıyı vermeyen ürünü Intune'da saymaz. SCCM sayıları gelir. |
| Çerçeve ve eski sürüm satırları sayılmaz. | Çerçeveler ve **Eski sürüm** etiketli satırlar için sayı yoktur; hat, güncel sürüm satırında sayılır. |

### Bilgisayar listesi

Bir sayıya tıklayınca, SCCM listelerindeki cihaz penceresi açılır ve o kaynakta o durumdaki bilgisayarları listeler: bilgisayar adı, en son görülme zamanı, kurulu sürüm ve varsa not (**bir kullanıcı yeni sürümü sonraki oturum açışında alacak**, **kurumsal olmayan cihaz**). Arama bilgisayar adında yapılır. Liste, sayılarla aynı son okumadan gelir; yalnız sayısı olan güncel sürüm satırında açılır (çerçeve ve **Eski sürüm** satırlarında liste yoktur).

### İzinler

Sayıları görmek için `sw.store.view` izni yeterlidir; her kaynağın sayıları ve bilgisayar listesi için o kaynağın kanalını görme izni de gerekir: SCCM için `sw.app.view`, Intune için `sw.iapp.view` ya da `sw.iupd.view`. İzin yoksa o kaynağın hücresi "—" olur.

## Ayrıntı penceresi

Uygulama adına tıklayınca, satıra çift tıklayınca ya da klavyede satırda **Enter**'a basınca sağda ayrıntı paneli açılır. Panel, SCCM ve Intune ürünlerinin ayrıntı paneliyle aynı genişlikte ve düzendedir. Panelin başında uygulamanın adı, yayıncısı ve hat, Store kimliği, CVE etiketleri yer alır; altında şu bilgiler bulunur:

* **Cihazlar.** Kaynak başına (SCCM, Intune) bir satırda **Güncel**, **Eski**, **Yok** ve **Bilinmiyor** sayıları ve altında her kaynağın veri zamanı ya da sayı olmama nedeni; sayıya tıklayınca bilgisayar listesi açılır. Bkz. [Cihaz sayıları](#cihaz-sayıları).
* Store kimliği, yayıncı, paket (bundle) sürümü, dosya, SHA-256, katalog sürümü ve paket ailesi adı.
* **Gereken çerçeveler.** Katalogda olmayan bir çerçeve "Katalogda yok" diye işaretlenir; bu durumda yayın yapılamaz.
* **CVE'ler.** Microsoft Güvenlik Yanıt Merkezi'nin (MSRC) bu uygulama için bildirdiği açıklar listelenir. Her satırın ilk satırında CVE numarası, durum etiketi ve varsa **Sömürülüyor** etiketi; altında önem ve **Düzeltildiği sürüm** yer alır. Durum etiketi üç değer alır: **Kapatıldı** (düzeltme bu sürümde var), **Açık** (düzeltme daha yeni bir sürümde), **Belirsiz** (düzeltildiği sürüm bildirilmemiş).
* **Yayınla** bölümü, **Plan** listesi ve **Yayın geçmişi**.
* **İşlem satırı.** **Plana ekle** (ya da **Planı güncelle** ve **Plandan çıkar**) ve **Yayınla** düğmeleri, SCCM ve Intune ürünlerinde olduğu gibi panelin altındaki sabit satırdadır; ayrıntılar kayarken de görünür kalır. Yayının başladığı, hata ve kip çakışması uyarıları da bu satırın üstünde görünür. Yazma izniniz yoksa bu satır görünmez.

## Hedef

**Yayınla** bölümündeki **Hedef** alanı uygulamanın nereye gideceğini belirler: **Intune (Win32 uygulaması)** ya da **SCCM (uygulama)**. Yalnız yazma izniniz ve lisansınız olan hedefler listelenir. Aynı ürün iki hedefe de yayınlanabilir; **Yayın geçmişi**'ndeki her satır yayının nereye gittiğini hedef ve kip olarak gösterir.

Aynı ürün hattında aynı anda tek yayın ya da hedeften kaldırma çalışır. Hedef farklı olsa da ikinci istek sıraya girmez; "Bu ürün hattında yayın ya da hedeften kaldırma sürüyor" iletisini alır.

### Yayın ilerlemesi

Ekrandan başlatılan yayın (ayrıntı panelindeki **Yayınla** ve listedeki **Şimdi yayınla**) SCCM ve Intune listelerindeki yayın gibi izlenir. Yayın, yöntemin kanalında bir yayın işi olarak çalışır: SCCM yayını **SCCM uygulamaları**, Intune yayını kipe göre **Intune uygulamaları** ya da **Intune güncellemeleri** kanalında.

* **Liste penceresi:** **Şimdi yayınla** penceresi yayının ilerlemesini gösterir: genel çubuk, o anda yayınlanan uygulama ve adımı (hazırlık, indirme, oluşturma, atama ya da dağıtım) ve her uygulamanın sonucu. Birden çok uygulama tek işte sırayla yayınlanır. Yayın bitince pencere sonucu bildirir ve kapanır; başlatılamayan uygulama listelendiyse pencere açık kalır.
* **Arka planda sürdür:** Pencereyi kapatır; yayın sayfanın üstündeki şeritte izlenmeye devam eder. Bildirimdeki **İlerlemeyi aç** ilerleme penceresini yeniden açar.
* **Ayrıntı paneli:** **Yayınla** düğmesi yayını başlatınca yayın üst şeritte izlenir; bildirimdeki **İlerlemeyi aç** ilerleme penceresini açar.
* **Sırası gelen uygulama:** Uygulamaların hattı sırası gelince ayrılır. O anda hattında başka bir yayın (ör. planın zamanlanmış çalışması) ya da hedeften kaldırma sürüyorsa uygulama atlanır, satırı nedenini yazar ve sıradaki uygulamaya geçilir.
* **Kanal kilidi:** Listedeki **Şimdi yayınla** ve ayrıntı panelindeki **Yayınla**, yayının gittiği kanalın yayın kilidini tutar: SCCM yöntemlerinde **Uygulamalar**, **Intune · Kur**'da **Intune Uygulamaları**, **Intune · Güncelle**'de **Intune Güncellemeleri** kanalı. O kanalda başka bir yayın ya da planın çalışması sürüyorsa yayın başlamaz; **Kanal kilitli: bu kanalda yayın sürüyor** uyarısı çıkar ve pencere açık kalır. İşlem bitince yeniden deneyin. Store yayını sürerken o kanalın SCCM / Intune listesindeki elle yayın da aynı uyarıyı alır; kilit şeridi Store yayınını da gösterir.
* **Durdurma:** İlerleme penceresindeki ya da kilit şeridindeki **Durdur** düğmesi o kanalın yayınını, **Ayarlar › Genel › Bakım** sayfasındaki **Yayın kilitlerini kaldır** bütün kanalları durdurur. İkisi de Store yayınını durdurur: o anda yayınlanan uygulama yayınını bitirir, sırası gelmemiş uygulamalar **durduruldu** olur, yayın işi başarısız kapanır ve kilit yayın durunca kalkar. **Durdur** yalnız bakım işlemi izni (`settings.maintenance.run`) olan kullanıcıya görünür. Bkz. [Bakım](../ayarlar/genel-ayarlar/bakim.md) ve [Yayın penceresi ve kilit](yayin-penceresi-ve-kilit.md).
* **İzin:** Yayının gittiği kanalın listesini görme izni de gerekir (`sw.app.view`, `sw.iapp.view` ya da `sw.iupd.view`), çünkü ilerleme o kanalın yayın biletinden izlenir. İzin yoksa yayın başlamaz. Pencere ilerlemeyi okuyamazsa bekleme durur ve hata yazar; sonuç listede ve **Yayın geçmişi**'nde görünür.

Her uygulamanın sonucu ayrıca **Yayın geçmişi**'ne yazılır. Store yayınları ve hedeften kaldırmaları gittikleri kanalın yayın biletleri arasında sayılır: [Yayın kayıtları](../kayitlar/yayin-kayitlari.md), [Giriş bilgi ekranı](../arayuz/giris-bilgi-ekrani.md) ve [Ortam skoru](../panel/ortam-skoru.md)'ndaki yayın başarısı onları o kanalın işi olarak gösterir.

Yayınlar, diğer kanallarla aynı gönderim korumalarından geçer. Koruma yayının başında devreye girerse hedefe **hiçbir şey** yüklenmez ve mevcut uygulama değişmez:

* [Acil durdurma](devre-kesici.md#acil-durdurma) etkinse yayın **Başarısız** görünür ve nedeni yazar. Grup ya da koleksiyon seçilmemiş yayınlar da durur. Durdurma kaldırıldıktan sonra ürünü yeniden yayınlayın. Durdurma, uygulama hedefe yüklendikten sonra açılırsa seçtiğiniz gruplara ya da koleksiyonlara atama veya dağıtım yapılmaz; yüklenen sürüm hedefte kalır. Uygulamanın mevcut atama ve dağıtımlarına ne olduğu için bkz. [Mevcut atama ve dağıtımlar](#mevcut-atama-ve-dağıtımlar).
* [Etki onayı](../ayarlar/yonetim/onay-akisi.md) gerekiyorsa satır **Onay bekliyor** görünür. Onay verildikten sonra **24 saat içinde** ürünü aynı seçimlerle yeniden yayınlayın; yayın kendiliğinden başlamaz. Onay reddedilirse başka hedef seçin ya da daha yeni sürümü yayınlayın.

Etki onayı yalnız yeni sürümü alacak hedefleri hesaba katar (bkz. [Mevcut atama ve dağıtımlar](#mevcut-atama-ve-dağıtımlar)). **Varolan dağıtımları koru** (SCCM) ya da **Varolan atamaları koru** (Intune) kapalıyken bunlar seçtiğiniz gruplar ya da koleksiyonlardır (mevcut atama ve dağıtımlar kaldırılır). Seçenek açıkken ve uygulama bu hedefte daha önce başarıyla yayınlandıysa uygulamanın mevcut atama ve dağıtımları sayılır, seçtiğiniz hedefler sayılmaz; hiçbir hedef seçmeseniz de onay istenebilir. Uygulamanın ilk yayınında seçtiğiniz hedefler sayılır; ilk yayın yarıda kaldıysa sonraki yayında uygulamanın o arada edindiği atama ve dağıtımlar da yeni sürümü alır ve onlar da sayılır. Intune'da **Tüm cihazlar** ya da **Tüm kullanıcılar** ataması varsa cihaz sayısı bilinmez; atama zorunluysa ve etki onayı ayarı açıksa onay istenir. Hesaba katılan hedeflerden biri zorunluysa yayının tamamı zorunlu sayılır. Mevcut atama ya da dağıtımlar okunamazsa yayın yapılmaz.

### Mevcut atama ve dağıtımlar

Yeni sürüm her zaman aynı uygulamanın üzerine yazılır; Store yayınında emekliye ayırma yoktur. Uygulamanın mevcut atama ve dağıtımlarına ne olacağını, klasik ürünlerde olduğu gibi hedefin dağıtım ayarı belirler: SCCM'de **Ayarlar › Dağıtım Ayarları › Uygulama** sayfasındaki **Varolan dağıtımları koru**, Intune'da **Ayarlar › Dağıtım Ayarları › Intune** sayfasındaki **Varolan atamaları koru**. Yayının ekrandan, plandan ya da CVE ile otomatik yayından başlaması fark etmez.

| Seçenek | Ne olur |
|---|---|
| Kapalı (varsayılan) | Uygulamanın mevcut atama ve dağıtımlarının hepsi kaldırılır. Uygulama yalnız seçtiğiniz gruplara ya da koleksiyonlara atanır veya dağıtılır; hiçbirini seçmediyseniz atamasız ve dağıtımsız kalır. |
| Açık | Mevcut atama ve dağıtımlar kalır ve yeni sürümü alır. Seçtiğiniz gruplar ya da koleksiyonlar **eklenmez**; yayın satırı bunu yazar. |

* **Yayınlamadan önce:** Uygulama hedefte zaten varsa ürün ayrıntısındaki **Yayınla** bölümü ile listedeki **Şimdi yayınla**, **Zamanlanmış plana ekle** ve **Plandaki kaydı değiştir** pencereleri, grup ya da koleksiyon seçiminin altında ne olacağını yazar: seçeneğin o anki değerini ve mevcut atama ve dağıtımlara ne olacağını. Seçenek kapalıyken hiçbir grup ya da koleksiyon seçmezseniz sarı uyarı çıkar: mevcut atama ve dağıtımların hepsi kaldırılır, hiçbiri kalmaz. Seçenek açıkken grup ya da koleksiyon seçerseniz de sarı uyarı çıkar: seçtikleriniz eklenmez. Birden çok ürün seçtiyseniz pencere hedefte zaten olan ürünlerin sayısını yazar, ötekilerin ilk yayın kuralıyla seçtiklerinize gideceğini ya da dağıtılmayacağını ayrıca belirtir. Uygulama hedefte henüz yoksa yayın ilk yayındır ve uyarı çıkmaz. Seçenek kapalıyken ürün o hedef ve kiple grup ya da koleksiyon olmadan plandaysa ya da **Zamanlanmış plana ekle** / **Plandaki kaydı değiştir** penceresinde hiçbir grup ya da koleksiyon seçmediyseniz yine sarı uyarı çıkar, çünkü plandaki ilk yayından sonraki her yayın uygulamanın atama ve dağıtımlarını kaldırır. Plandaki yayın, çalıştığı andaki seçeneğe uyar. Uyarı Easy2Patch'in yayın kayıtlarına göre yazılır: uygulama SCCM konsolunda elle silindiyse yayın onu yeniden oluşturur, ilk yayın gibi davranır ve seçtiğiniz koleksiyonlara dağıtır.

* **İlk yayın:** Uygulama hedefte henüz yoksa korunacak bir şey yoktur. Uygulama, seçenek ne olursa olsun seçtiğiniz gruplara ya da koleksiyonlara gider. Ürünün bu hedefteki bu kipi uygulamayı hiç başarıyla yayınlamadıysa (ilk yayın yarıda kaldıysa) sonraki yayın da ilk yayın sayılır: uygulamanın atama ve dağıtımlarına dokunulmaz, onlar da yeni sürümü alır ve etki onayında sayılır; seçtikleriniz eklenir.
* **Kaldırma zamanı:** SCCM'de dağıtımlar, SCCM yeni sürümü kaydettiğini bildirir bildirmez, içerik dağıtım noktalarına gönderilmeden önce kaldırılır. Intune'da atamalar, Intune yeni sürümün bilgilerini kaydeder kaydetmez, içerik yüklenmeden önce kaldırılır. **Kayıtlar**'da kaldırma 1203 (kaldırılan sayısıyla), kaldırılamama SCCM'de 5220, Intune'da 5203, koruma 1205 olarak görünür.
* **Kaldırılamazsa:** Seçtiğiniz gruplara ya da koleksiyonlara atama veya dağıtım yapılmaz ve satır **Başarısız** görünür. Kaldırılamayan atama ve dağıtımlar yeni sürümü dağıtabilir. Nedeni giderip ürünü yeniden yayınlayın.
* **Onaydan sonra bulunan uygulama:** Etki onayı uygulama hedefte yokken sorulduysa ve uygulama yayın anında bulunursa (ör. o arada konsolda yeniden etkinleştirildiyse), uygulamanın mevcut dağıtımları da yeni sürümü alır; seçtiğiniz hedefler eklenir.
* **SCCM'de emekliye ayırma kipi:** **Katalogda yeni sürüm geldiğinde** için **Eskisini emekliye ayır, yeni SCCM uygulaması oluştur** seçili olsa da Store uygulamasının üzerine yazılır ve **Varolan dağıtımları koru** seçeneğinin kayıtlı değeri geçerlidir. Seçenek bu kipte ekranda devre dışı görünür.
* Kuralın klasik ürünlerdeki ayrıntısı: [Uygulama dağıtımı › Üzerine yazma ve emekliye ayırmada dağıtımlar](../ayarlar/dagitim-ayarlari/uygulama.md#üzerine-yazma-ve-emekliye-ayırmada-dağıtımlar).

### Güncelleme yarıda kalırsa

Mevcut bir uygulama değiştirildikten sonra yayın durursa ya da başarısız olursa satır **Başarısız** görünür ve satırın altındaki ayrıntı uygulamanın değiştiğini yazar. Hedef yanıt vermediyse Easy2Patch uygulamanın sürümünü hedefe yeniden sorar; bu da okunamazsa uygulama değişmiş sayılır ve satır değişmiş olabileceğini yazar. Ani kapanmada satır yalnız "the publication did not finish" yazar; uygulama o durumda da değişmiş olabilir. **Varolan dağıtımları koru** (SCCM) ya da **Varolan atamaları koru** (Intune) kapalıyken dağıtım ve atamalar, hedef yeni sürümü kaydeder kaydetmez kaldırılır; yayın bundan sonra yarıda kalırsa uygulama dağıtımsız ya da atamasız kalır ve satırın sonundaki not bunu yazar. Hedef yanıt vermediyse ve yeni sürümün kaydedildiği doğrulanamadıysa dağıtım ve atamalar yerinde kalır. Nedeni giderip ürünü aynı seçimlerle yeniden yayınlayın; yayın aynı uygulamayı tamamlar.

| Hedef | Ayrıntı | Hedefte kalan |
|---|---|---|
| Intune | the application in Intune was changed (ya da: may have been changed), but the new version was not completed; publish it again: … | Uygulama yeni sürümün numarasını ve algılama kuralını taşır, içeriği eski sürümdür ("may have been" yazıyorsa bu kesin değildir). Atamaların kaldığı yerde (**Varolan atamaları koru** açık, ilk yayın, kaldırma başarısız ya da yanıt belirsiz) cihazlar eski içeriği kurar ve yeni sürümü algılayamaz; yeniden yayına kadar kurulum başarısız görünebilir. |
| SCCM | published to SCCM, but … | Uygulama yeni sürümdedir, içeriği dağıtım noktalarına gönderilmemiştir. Cihazlar içeriği yeniden yayından sonra indirebilir. |
| SCCM | it is not known whether SCCM took the new version; publish it again: … | SCCM yardımcısı yanıt vermedi; uygulamanın sürümü okunamadı ya da henüz değişmemiş görünüyor. Uygulama yeni sürümde olabilir ya da birazdan olabilir. |
| Intune | published to Intune, but it is not known whether the groups were assigned; publish it again: … | Uygulama yeni sürümdedir. Atama isteğine açık bir yanıt alınamadı (bağlantı kesildi, Intune sunucu hatası verdi ya da yayın o sırada durduruldu); seçtiğiniz gruplar atanmış olabilir. |

### Hedefte yok

Easy2Patch'in yayınladığı Store uygulaması SCCM ya da Intune konsolundan elle silinirse bir sonraki denetimde yöntem **Hedefte yok** olarak işaretlenir ve **3191** olayı yazılır.

* **Ne zaman:** SCCM'de **SCCM durum uzlaştırması** görevi (30 dakikada bir, bkz. [Satır durumları](satir-durumlari.md)), Intune'da **Halka dışı dağıtım tespiti** görevi (30 dakikada bir; Intune'daki Win32 uygulama listesi bir kez okunur). Halkası olan ürün olmasa da Intune denetimi çalışır.
* **Neye bakılır:** Yalnız uygulamanın kendisine. Easy2Patch'in kendi kaldırmaları (**Hedeften kaldır**, bakım penceresi) beklenen sayılır; olay yazılmaz. Okuma o sırada biten bir yayından önce yapıldıysa o yayın hesaba katılmaz.
* **Güvenlik kilidi:** Okuma boş gelirse hiçbir şey değişmez. İzlenen uygulamaların olağan dışı bir kısmı birden bulunamazsa klasik ürünlerdeki güvenlik kilidi Store yöntemlerini de bir sonraki tura kadar son bilinen durumda tutar; bu durum günlüğe yazılır.
* **Sonra ne olur:** Plandaki yöntem sonraki zamanlanmış çalışmada yeniden yayınlanır; CVE kuralı da yöntemi yeniden dener. Yayın hedefte yeni bir uygulama oluşturur. Plandaki yöntemin satırı **Hedefte yok** olarak kalır, yayın bitince **Güncel** olur. Planda olmayan yöntemi **Şimdi yayınla** ile yeniden yayınlayın.
* **Uygulama geri gelirse:** Uygulama hedefte yeniden bulunursa etiket kalkar; olay yazılmaz.

## Uygulama açıkken

Ürün ayrıntısındaki **Yayınla** bölümünün en üstünde, hedeften bağımsız olarak **Uygulama açıkken** alanı bulunur. Yeni sürüm kurulurken kullanıcıda açık olan uygulamaya ne olacağını belirler.

| Seçenek | Ne olur |
|---|---|
| **Katalog varsayılanı (…)** | Katalogdaki değer geçerlidir; parantezde değeri yazar. Varsayılan Easy2Patch yöneticisi tarafından ürün için belirlenir ve Store kataloğuyla gelir. |
| **Dokunma** | Açık uygulamaya dokunulmaz. Oturumu açık kullanıcılar yeni sürümü bir sonraki oturum açışlarında alır. |
| **Kapanınca güncelle** | Kurulumdan sonra, eski sürümü olan oturumu açık kullanıcılar uygulamayı kapattıklarında yeni sürüme geçer. Kimsenin işi kesilmez. Uygulama 12 saat içinde kapatılmazsa kullanıcı yeni sürümü sonraki oturum açışında alır. |
| **Kapat ve güncelle** | Kurulum başarıyla bitince, eski sürümü olan oturumu açık kullanıcılarda uygulama kapatılır ve yeni sürüm hemen kaydedilir. |
| **Kullanıcıya sor** | Easy2Patch kendi penceresiyle (E2PUI) kullanıcıya sorar ya da ertelemeye izin verir; kullanıcı onaylayınca ya da süre dolunca uygulama kapatılır ve güncellenir. |

* **Hat başına:** Seçim ürünün hattı için geçerlidir (paket ailesi ve işletim sistemi hattı). **Yayınla** düğmesi, **Plan** ve CVE / KEV tabanlı otomatik yayın aynı değeri kullanır; hangi yoldan yayınlanırsa yayınlansın davranış aynıdır.
* **Hemen kaydedilir:** Alanı değiştirdiğinizde seçim kaydedilir. **Katalog varsayılanı** seçeneği değişikliği geri alır. Değişiklik **bir sonraki yayında** geçerli olur; daha önce yayınlanmış uygulamalar değişmez. Kaydetmek yayın başlatmaz.
* **Yetki:** Alanı değiştirmek için `sw.store.write` izni gerekir. İzniniz yoksa alan yalnız okunur.
* **Yayın geçmişi:** Davranışı belirtilmiş bir yayının satırındaki **Uygulama açıkken: …** etiketi, o yayında kullanılan **Uygulama açıkken** seçeneğidir (ör. **Uygulama açıkken: Dokunma**). Süreç adı okunamadığı için **Kullanıcıya sor** yerine **Kapanınca güncelle** uygulandıysa etiket uygulananı yazar. Dar pencerede uzun etiket kısaltılır; tamamı üzerine gelince görünür.
* **Hedef:** Dört seçenek de Intune'da (Win32 uygulaması) ve SCCM'de (uygulama) desteklenir.
* **Eski katalog betiği:** Ürünün katalog betiği bu seçeneği henüz taşımıyorsa alan kapalı görünür ve nedenini yazar; betik güncellenene kadar açık uygulamaya dokunulmaz. Betiği güncellenmiş yeni bir Store katalog sürümü eşitlenince alan açılır.
* **KEV:** Aktif sömürülen (KEV) açığı kapatan bir sürüm için de kapatma zorlanmaz; klasik ürünlerde olduğu gibi seçilen davranış aynen uygulanır.

### Kullanıcıya sor

**Kullanıcıya sor** seçiliyken alanın altında **Ayarlar › Dağıtım Ayarları › Process çakışması** sayfasına bir bağlantı görünür. Onay süresi, erteleme hakkı, erteleme sayısı ve süresi, son ertelemeden sonraki işlem ve kilitli oturumda ne yapılacağı o sayfadan gelir ([Process çakışması ayarları](../ayarlar/dagitim-ayarlari/process-cakismasi.md)); Store uygulamaları için ayrı bir değer yoktur. Davranışın kendisi (kullanıcıya sormak) bu sayfadaki alandan gelir, o sayfadaki **Devre dışı / Sonlandır / Onay iste** seçimi Store uygulamalarında kullanılmaz.

> [!NOTE]
> Uygulamanın hangi process'i çalıştırdığı Store kataloğunda yoktur; Easy2Patch bunu indirdiği paketin içindeki uygulama bildiriminden okur. Hiçbir process adı okunamazsa (ör. barındırılan ya da web uygulaması) **Kullanıcıya sor** uygulanamaz: o yayın **Kapanınca güncelle** gibi çalışır ve yayın satırı bunu bir notla yazar. Açık uygulamaya sormadan dokunulmaz.

## Plan

Store ürünü, klasik ürünlerdeki **Planda** ve **Elle** ayrımıyla aynı biçimde plana alınır. **Yayınla** düğmesi tek seferliktir ve planı değiştirmez. **Plana ekle** ise seçimi kaydeder; katalogda yeni sürüm geldikçe Store planının zamanlanmış çalışması ürünü yayınlar.

* **Yöntem:** Hedef ile kipin birleşimidir. Dört yöntem vardır: **SCCM · Kur**, **SCCM · Güncelle**, **Intune · Kur** ve **Intune · Güncelle**. Her biri ayrı plana alınır.
* **Plana ekle:** **Yayınla** bölümündeki hedef, kip, amaç ve alıcılar (koleksiyonlar ya da gruplar) plana kaydedilir. Ürün o anda yayınlanmaz.
* **Planı güncelle / Plandan çıkar:** Seçili yöntem zaten plandaysa düğme **Planı güncelle** olur ve yanında **Plandan çıkar** görünür. Düğmeler panelin altındaki işlem satırındadır.
* **İzin ve lisans:** Plana ekleme, o hedefe yayınla aynı izinleri ve lisans yeteneğini ister.

### Plan listesi

Liste **Yayın geçmişi**'nin üstündedir ve dört yöntemi hep aynı sırayla gösterir. Düzeni, SCCM ve Intune ürün panelindeki **Hedefteki sürümler** listesiyle aynıdır. Listenin parçalarının açıklaması **Plan** başlığının "?" ipucundadır.

| Satırdaki yer | Açıklama |
|---|---|
| İlk satır: **Yöntem** | Hedef ve kip; yanında yöntemi yayınlayan kanal (ör. **Intune · Güncelle → Intune Güncellemeleri**). Yayının kilit şeridi, ilerlemesi ve üst çubuktaki göstergesi bu kanalın adıyla görünür. |
| İlk satır: **Planda** etiketi | **Planda** ya da **Planda değil**. |
| İlk satır: durum etiketi | **Güncel**: katalogdaki son sürüm yayınlanmış. **Yeni sürüm bekliyor**: katalogda daha yeni sürüm var. **Yayınlanmadı**: bu yöntemle yayın yok. **Başarısız**: son yayın başarısız; neden için üzerine gelin. **Onay bekliyor**: ikinci onay istendi. **Hedefte yok**: bu yöntemle yayınlanan uygulama hedefte bulunamadı (bkz. [Hedefte yok](#hedefte-yok)); plan çalışması yöntemi yeniden yayınlar. |
| Alt satır: hedefler | Kayıtlı koleksiyon ya da grup sayısı. Adlar için üzerine gelin. Uyarı simgesi için bkz. [Kip çakışması](#kip-çakışması). |
| Alt satır: **Yayınlanan sürüm** | Bu yöntemle son yayınlanan sürüm. Yayın zamanı için üzerine gelin. |

Satırın sağındaki kalem simgesi, satırın kayıtlı amacını ve alıcılarını **Yayınla** bölümüne yükler. Seçimi düzenleyip **Planı güncelle** ya da **Plandan çıkar** düğmesini kullanın. Değiştirme izniniz olmayan satırlar salt okunur görünür; kalem simgesi yoktur.

### Hangi çalışma yayınlar

Plandaki bütün Store yöntemleri Store planının zamanlanmış çalışmasıyla (**Zamanlanmış yayın — Store uygulamaları**) gider. Her yöntem kendi kanalına gönderilir:

| Yöntem | Kanal |
|---|---|
| **SCCM · Kur**, **SCCM · Güncelle** | **Uygulamalar (SCCM)** |
| **Intune · Kur** | **Intune Uygulamaları** |
| **Intune · Güncelle** | **Intune Güncellemeleri** |

Zamanlama Store sayfasındaki [Store planı şeridinde](#store-planı-şeridi) ve **Ayarlar › [Zamanlama](../ayarlar/zamanlama.md#store-planı)** sayfasındadır. Çalışma, katalogda yayınlanandan daha yeni bir sürüm varsa ya da yöntemin uygulaması hedefte yoksa yayınlar. Bu bilgi ekranda **Plan** başlığının "?" ipucunda da yazar.

Kanalların zamanlaması ve **Otomatik yayın** anahtarı Store yöntemlerini etkilemez. Kanal sayfasındaki **Planı şimdi çalıştır** yalnız kanalın klasik ürünlerini gönderir. Store ekranındaki **Şimdi yayınla** ve ayrıntı panelindeki **Yayınla** zamanlamadan bağımsızdır.

Store planının çalışması kanalları sırayla dolaşır: önce Uygulamalar (SCCM), sonra Intune Uygulamaları, sonra Intune Güncellemeleri. Bir kanalın yöntemleri o kanalda ayrı bir yayın biletinde ve kanal kilidi altında, sırayla gönderilir. Bilet yalnız Store kalemlerini içerir (ör. **Paint (Win11) · Intune Güncelle**). İlerleme penceresi, kilit şeridi ve **Kayıtlar › Yayın** Store adımlarını gösterir; Store kalemi **Store Uygulamaları** ekranına açılır. Kanal sayfasındaki zamanlanmış yayın şeridi bu biletleri kanalın son çalışması saymaz.

Intune Uygulamaları ya da Intune Güncellemeleri sayfasındayken öteki Intune kanalında bir Store uygulaması yayınlanıyorsa sayfada tek satırlık bilgi çıkar (ör. **Bir Store uygulaması Intune Güncellemeleri kanalında yayınlanıyor.**); **İlerlemeyi aç** o yayının penceresini açar. Satır Store yöntemleri bitince kalkar.

* **Kanal meşgulse:** Kanalda başka bir yayın sürüyorsa çalışma en çok 2 dakika bekler. Kilit boşalmazsa o kanalın yöntemleri bu çalışmada gönderilmez; kanal boşalınca Store planı yalnız o kanal için bir kez daha çalışır. Bu sırada Store planı şeridinde son çalışma **Bekliyor — kanal boşalınca çalışacak** olarak görünür. Öteki kanalların yöntemleri beklemeden gönderilir.
* **Durdurma:** Bir kanalda **Durdur** ya da **Yayın kilitlerini kaldır** Store planının çalışmasını tümüyle durdurur. O anda gönderilen yöntem biter, o kanalda sırası gelmeyenler **durduruldu** olur. Sonraki kanallara geçilmez; onların yöntemleri sonraki çalışmada gönderilir. Görev **Kayıtlar › Görevler** sayfasında **İptal edildi** olarak kapanır. Görevin bu sayfadan iptal edilmesi de çalışmayı aynı biçimde durdurur.
* **Süre sınırı:** Zamanlanmış çalışma **Ayarlar › Genel**'deki zamanlanmış işlem süre sınırına ulaşırsa sırası gelmeyen yöntemler gönderilmez; sonraki çalışmada gönderilirler. **Planı şimdi çalıştır** ile başlayan çalışmada yöntemlere bu sınır uygulanmaz; çalışmanın tamamı yine en çok sınırın 15 dakika fazlası kadar sürer.
* **Yarıda kalma:** Yayın süreci çalışma sırasında durursa süren yöntem kesildi olarak kapanır ve sonraki çalışmada yeniden gönderilir.
* **Görev özeti:** Görev sonucu yöntem sayısını ve her kanalın sonucunu yazar. Sonuç **Kayıtlar › Görevler**'de görünür.
* **Yeni kurulum ve yükseltme:** Yeni kurulumda Store planının zamanlaması kapalı gelir. Yükseltmede, Store yöntemi olan açık bir kanal varsa zamanlama o kanalın zamanlamasıyla açılır. Böyle birden çok kanal varsa en erken çalışanınki alınır. Katalog eşitlemesinden sonra çalışan bir kanal için katalog eşitlemesinin zamanlaması 30 dakika sonraya alınarak kullanılır. Bu saat gece yarısını geçerse ertesi güne kayar: haftalık tekrarda ertesi hafta günü, aylık tekrarda ertesi gün. Ayın 28'i ya da sonrasındaki aylık eşitlemede katalog eşitlemesinin saati olduğu gibi alınır. Saatlik katalog eşitlemesinin zamanlaması değiştirilmeden kullanılır. Katalog eşitlemesi dakikalıksa Store planı saat başlarında çalışır; Store planının dakikalık tekrarı yoktur. Store planının zamanlaması bundan sonra yalnız elle değişir.
* **CVE / KEV kuralı:** CVE kuralının Store yayını da yöntemin kanalında yayın bileti açar ve kanal kilidini tutar. Kanal meşgulse en çok 2 dakika bekler; kilit boşalmazsa yöntem o çalışmada gönderilmez ve klasik ürünlerdeki gibi kanal boşalınca yeniden denenir.

### Kip çakışması

Aynı koleksiyon ya da grup, aynı hedefin hem **Kur** hem **Güncelle** yönteminde seçilmiş olabilir. Bu durumda satırın alt satırında, hedeflerin yanında uyarı simgesi görünür. **Kur** yöntemi o alıcıdaki cihazlara uygulamayı zaten kurup güncel tuttuğu için **Güncelle** yöntemi orada bir şey eklemez. Uyarı kaydı engellemez.

## Intune'a yayın

### Yayın için gerekenler

* **Lisans:**
  * **Yalnız kurulu cihazları güncelle** kipi Intune Güncellemeleri yeteneğini ister.
  * **Kur ve güncel tut** kipi Intune Uygulamaları yeteneğini ister.
  * İkisi de **Enterprise** ve **Demo** lisanslarındadır ([Lisansa göre özellikler](../lisans/lisansa-gore-ozellikler.md)).
* **İzin:** Rolünüzde hem `sw.store.write` hem `sw.iapp.write` izni olmalıdır. Biri eksikse Intune hedefi listelenmez. Yerleşik rollerden **Administrator** ve **Intune Manager** ikisini de taşır. Listeyi görmek için `sw.store.view` yeterlidir ([Roller ve görünürlük](../arayuz/roller-ve-gorunurluk.md)).
* **Intune bağlantısı:** **Ayarlar › Bağlantı Ayarları › Intune** tanımlı olmalıdır ([Intune bağlantısı](../ayarlar/baglanti-ayarlari/intune.md)).
* **Disk:** İçerik, **Genel Ayarlar**'daki geçici klasörün altında `StoreContent\<paket kimliği>` klasörüne indirilir. Geçici klasör tanımlı değilse Windows'un geçici klasörü kullanılır.
  * Büyük uygulamaların her mimari paketi yüzlerce MB tutabilir (Paint, Ekran Alıntısı Aracı).
  * İndirmeden önce diskte paket boyutu kadar ve 512 MB fazla boş yer aranır.
* **Erişim:** Paketler katalog paketlerinin sunucusundan vekil üzerinden iner. Intune'a yükleme `*.blob.core.windows.net` üzerinden yapılır ([Erişilmesi gereken adresler](../kurulum/erisilmesi-gereken-adresler.md)).

### Yayın kipi

| Kip | Ne yapar |
|---|---|
| **Yalnız kurulu cihazları güncelle** | Uygulama yalnız eski sürümü kurulu cihazlara gider. Uygulama hiç kurulu değilse ya da cihaz genelinde eski sürüm yoksa ve bütün kullanıcılarda hedef sürüm veya daha yenisi varsa (ör. kullanıcı Store'dan kurmuşsa) cihaz kapsam dışıdır. |
| **Kur ve güncel tut** | Uygulama, hedef sürüm kurulu olmayan her cihaza kurulur ve güncel tutulur. |

İki kip Intune'da **ayrı iki uygulamadır**. Aynı ürün hattı aynı kiple yeniden yayınlanırsa (ör. yeni sürüm geldiğinde) **aynı Intune uygulaması** yerinde güncellenir ve yeni içerik sürümü yüklenir. Mevcut atamalara ne olacağını **Varolan atamaları koru** belirler: [Mevcut atama ve dağıtımlar](#mevcut-atama-ve-dağıtımlar).

### Gruplar ve atama amacı

* **Entra ID grupları** seçilmezse uygulama Intune'a yüklenir ama atanmaz.
* Grup seçilirse **Atama amacı** sorulur: **Zorunlu** ya da **Kullanılabilir (Company Portal)**.
* Uygulama Intune'da zaten varsa: **Varolan atamaları koru** kapalıyken mevcut atamaların hepsi kaldırılır (kaldırma ve hariç tutma atamaları dahil) ve uygulama yalnız seçtiğiniz gruplara atanır; grup seçmediyseniz uygulama atamasız kalır. Açıkken mevcut atamalar kalır, seçtiğiniz gruplar eklenmez. Atama sırasında mevcut atamalar okunamazsa atama hiç değiştirilmez ve yayın satırı nedenini yazar.
* [Beklenmeyen yayılım](devre-kesici.md#beklenmeyen-yayılım) koruması her yayını ayrı izler ve yalnız yeni sürümü alan grupların üyelerini sayar: **Varolan atamaları koru** kapalıyken seçtiğiniz gruplar, açıkken uygulamanın mevcut atama grupları. Önceki izlemeler değişmez.

### Yayında ne olur?

1. Uygulamanın ve gereken çerçevelerin paketleri vekil üzerinden indirilir. Her dosya katalogdaki SHA-256 değeriyle doğrulanır. Yalnız gereken mimari paketleri alınır.
2. Intune paketi (.intunewin) hazırlanır. Uygulama Intune'da **"Uygulama adı (Hat)"** adıyla oluşturulur ya da güncellenir. Ad kısadır: katalog başlığındaki sürüm ve paket biçimi ekleri ("Paint 11.2410.24.0 (Windows 11) (MSIXBUNDLE)") yazılmaz, uygulama **Paint (Win11)** olur; önceden uzun adla yayınlanmış uygulama bir sonraki yayında bu adı alır.
   * Kategori, **Ayarlar › Dağıtım Ayarları › Intune** sayfasındaki uygulama ya da güncelleme kategorisidir.
   * İçerik yüklenemezse bu yayında oluşturulan uygulama Intune'dan geri silinir.
   * Uygulama zaten varsa ve **Varolan atamaları koru** kapalıysa mevcut atamaları, uygulama güncellenir güncellenmez, içerik yüklenmeden önce kaldırılır.
3. Grup seçildiyse atama yapılır; seçenek açıksa ve uygulama daha önce başarıyla yayınlandıysa seçilen gruplar eklenmez.
4. Sonuç **Yayın geçmişi** listesine yazılır: **Sürüyor**, **Tamam**, **Onay bekliyor** ya da **Başarısız**. Başarısızsa neden satırın altında yazar. Yayın sürerken liste kendiliğinden yenilenir.

Easy2Patch yayın sırasında durdurulursa satır başarısız görünür:

| Durma biçimi | Ayrıntı | Intune'da kalan |
|---|---|---|
| Düzgün durdurma (IIS havuzunun durdurulması ya da geri dönüşümü) | … the publication was cancelled | Bu yayında oluşturulan uygulama silinir. Silinemezse sonraki yayın onunla sürer. Mevcut uygulama değiştirilmişse bkz. [Güncelleme yarıda kalırsa](#güncelleme-yarıda-kalırsa). |
| Ani kapanma (sunucunun kapanması, sürecin sonlandırılması) | the publication did not finish | İçeriği eksik uygulama kalabilir. Aynı kiple yapılan sonraki yayın bu uygulamayı günceller ve kategorisini atar. Kapanma, uygulamanın Intune'da oluştuğu ana denk gelirse Easy2Patch uygulamayı tanımaz ve sonraki yayın yenisini oluşturur; eksik kalanı Intune'dan elle silin. |

### Cihazda ne olur?

* **Kurulum:** Intune betiği SYSTEM hesabıyla çalıştırır. Uygulama cihaz geneline kurulur (provision). Yeni ve mevcut kullanıcılar yeni sürümü alır.
* **Store kapalı ortamlar:** Cihaz Microsoft Store'a hiç bağlanmaz; içerik Intune'dan gelir. Bu yüzden Store'un GPO ile kapatıldığı ve vekil arkasındaki cihazlarda da çalışır.
* **64 bit:** Intune, kurulum ve kaldırma komutlarını 64 bit Windows'ta 32 bit PowerShell ile başlatır. Easy2Patch betikleri kendini 64 bit PowerShell'de yeniden çalıştırır. Algılama ve gereksinim betikleri doğrudan 64 bit çalışır.
* **Algılama:** Hedef sürüm cihaza kurulmuşsa (provision) uygulama kurulu sayılır. Eski sürümü kayıtlı kullanıcılar yeni sürümü sonraki oturum açışlarında alır. Store uygulaması kullanıcı oturumu olmadan çalışmadığı için algılama onları beklemez. Bu yüzden oturumu kapalı ya da artık kullanılmayan bir kullanıcı profili, başarılı kurulumu "kurulumdan sonra algılanmadı" (SCCM 0x87D00324, Intune 0x87D1041C) diye göstermez. Geride kalan kullanıcılar cihazdaki `%ProgramData%\Easy2PatchLog\StoreApps.log` günlüğünde (`old-for-users`) ve [bilgisayar listesinde](#bilgisayar-listesi) not olarak görünür.
* **Gereksinim kuralı:** Gereksinim betiği yayın kipine ve uygulamanın en düşük OS sürümüne bakar.
* **Uygulama açıksa:** Seçilen [Uygulama açıkken](#uygulama-açıkken) davranışı uygulanır. **Kullanıcıya sor**'da kullanıcı güncellemeyi ertelerse kurulum 1602 koduyla biter; paket kullanımdaysa ya da başka bir kurulum sürüyorsa, **Kapat ve güncelle**'de oturum açmış kullanıcılar 3 dakika içinde yeni sürüme geçmezse ya da **Kullanıcıya sor**'da açık uygulama kapatılamazsa 1618 koduyla biter. İkisinde de Intune kurulumu daha sonra yeniden dener. **Dokunma** ve **Kapanınca güncelle**'de algılama kullanıcıları beklemez: kurulum bitince uygulama kurulu sayılır. Oturumu açık kullanıcılar yeni sürüme uygulamayı kapatınca (**Kapanınca güncelle**, en çok 12 saat beklenir) ya da sonraki oturum açışlarında geçer. **Kapat ve güncelle**'deki 1618 sonrası yeniden denemede uygulama cihaza kurulmuş olduğundan algılama onu kurulu sayar; yeniden deneme kurulumu tekrar çalıştırmadan bitebilir. O kullanıcılar yeni sürümü en geç sonraki oturum açışlarında alır.
* **Çerçeveler:** Uygulamanın içeriğine konur. Betik cihazın mimarisine uyan çerçeve paketlerini kurar. Cihazda daha yeni bir çerçeve varsa eskisi atlanır.
* **Çerçevesi katalogda olmayan mimari:** Store kataloğu çerçeveleri yalnız x64 ve arm64 için taşır. Uygulamanın x86 paketi olsa da (ör. Not Defteri, Ekran Alıntısı Aracı) x86 cihazların gerektirdiği çerçeve katalogda yoksa yayın x64 ve arm64 cihazlar için yapılır, x86 dışarıda kalır. Yayın **Tamam** olur ve **Yayın geçmişi** satırının altında hangi mimarinin hangi çerçeve yüzünden dışarıda kaldığı yazar (`left out — x86 devices: the framework … has no x86 or neutral package in the catalog`). Hiçbir mimari kalmazsa yayın eskisi gibi başarısız olur ve neden yine aynı satırda yazar. SCCM'de **Kur ve güncel tut** uygulaması dışarıda kalan mimarideki cihaza hiç sunulmaz. **Yalnız kurulu cihazları güncelle** uygulamasında ve Intune'da böyle bir cihaz uygulamayı alırsa kurulum açık bir hatayla durur ("The content has no frameworks for x86 devices"); uygulama eksik çerçeveyle kurulmaz.

> [!WARNING]
> Cihazda **0x80073CFD** ("bu paket daha yeni bir Windows sürümü gerektiriyor") hatası görülmemelidir: gereksinim kuralı eski Windows'lu cihazı yayının dışında bırakır. Görülürse, katalogdaki hat ile OS eşlemesi hatalıdır. Yayının adını ve hattını destek ekibine iletin.

## SCCM'e yayın

### SCCM için gerekenler

* **Lisans:** İki kip de SCCM uygulama yeteneğini ister: **Advanced**, **Enterprise** ve **Demo** ([Lisansa göre özellikler](../lisans/lisansa-gore-ozellikler.md)).
* **İzin:** Rolünüzde hem `sw.store.write` hem `sw.app.write` izni olmalıdır. Yerleşik rollerden **Administrator** ve **Application Manager** ikisini de taşır.
* **Bağlantılar:** [SCCM](../ayarlar/baglanti-ayarlari/sccm.md) ve SCCM [veritabanı](../ayarlar/baglanti-ayarlari/veritabani.md) bağlantıları tanımlı olmalıdır.
* **Dağıtım ayarları:** **Ayarlar › Dağıtım Ayarları › [Uygulama](../ayarlar/dagitim-ayarlari/uygulama.md)** sayfasında **İçerik kaynak paylaşımı (UNC)** ve en az bir dağıtım noktası ya da dağıtım noktası grubu seçili olmalıdır. Seçilenlerden hiçbiri SCCM'de bulunamazsa yayın başlamaz.
* **Paylaşım izni:** Easy2Patch'in çalıştığı kimlik paylaşıma yazabilmeli ve oradan silebilmeli, SCCM site sunucusu okuyabilmelidir ([Gereksinimler ve izinler](../kurulum/gereksinimler-ve-izinler.md)).
* **Disk:** İçerik paylaşımda `StoreApps\<kurulum>\<paket kimliği>` klasöründe kalır; bu klasör SCCM uygulamasının içerik kaynağıdır, silmeyin. Yeni sürüm başarıyla yayınlanınca artık hiçbir uygulamanın kullanmadığı eski sürüm klasörü kendiliğinden silinir. Emekliye ayrılmış bir uygulamanın klasörü korunur. Hedeften kaldırılan uygulamanın klasörü kaldırma bitince silinir; görev dizisi kullandığı için kaldırılmayan uygulamanın klasörü korunur. Kalan eski klasörleri **Geçici klasörü temizle** siler ([Bakım › Store içerik klasörleri](../ayarlar/genel-ayarlar/bakim.md#store-içerik-klasörleri)).

Eksik bir ayar varsa hiçbir paket indirilmez; yayın satırı neyin eksik olduğunu yazar.

### Uygulama, koleksiyonlar ve dağıtım amacı

* Uygulama SCCM'de **"Uygulama adı (Hat)"** adıyla oluşturulur (ör. **Paint (Win11)**; katalog başlığındaki sürüm ve paket biçimi ekleri yazılmaz); **Yalnız kurulu cihazları güncelle** kipinin uygulaması **"(Update)"** ekini alır. İki kip ayrı iki uygulamadır.
* Aynı ürün hattı aynı kiple yeniden yayınlanırsa **aynı SCCM uygulaması** yerinde güncellenir. Mevcut dağıtımlara ne olacağını **Varolan dağıtımları koru** belirler: kapalıyken hepsi kaldırılır ve uygulama yalnız seçtiğiniz koleksiyonlara dağıtılır; açıkken dağıtımlar kalır, seçtiğiniz koleksiyonlar eklenmez ([Mevcut atama ve dağıtımlar](#mevcut-atama-ve-dağıtımlar)). Uygulama konsolda silinmiş ya da emekliye ayrılmışsa yenisi oluşturulur ve seçtiğiniz koleksiyonlara dağıtılır.
* **Cihaz koleksiyonları** seçilmezse uygulama yayınlanır ve dağıtım noktalarına gönderilir ama dağıtılmaz.
* Koleksiyon seçilirse **Dağıtım amacı** sorulur: **Zorunlu** ya da **Kullanılabilir (Software Center)**.
* **Varolan dağıtımları koru** kapalıyken kaldırılan dağıtımlar arasında uygulamanın **kaldırma** dağıtımları ve SCCM konsolunda **devre dışı** bırakılmış dağıtımları da vardır. Açıkken Easy2Patch hiçbir dağıtıma dokunmaz; devre dışı dağıtımı da açmaz.
* Konsol klasörleri açıksa uygulama `Applications\Easy2Patch\Microsoft Store` altına yerleşir.
* Görev dizilerinden kuruluma izin, **Uygulama** sayfasındaki ayardan gelir ve yalnız **Kur ve güncel tut** uygulamasında geçerlidir. Easy2Patch görev dizilerini değiştirmez.

### Cihazda ne olur?

* **Gereksinim:** **Yalnız kurulu cihazları güncelle** uygulaması yalnız eski bir sürümün bulunduğu (cihaz genelinde ya da en az bir kullanıcıda) ve hedef sürümün cihaza henüz kurulmadığı (provision edilmediği) cihazlarda uygulanabilir. Uygulama yalnız kullanıcılara kuruluysa ve hepsinde hedef sürüm ya da daha yenisi varsa kurulum yapılmaz; SCCM uygulamayı bu cihazda uygulanamaz gösterir. Aynı ürün hattı yeni sürümle yeniden yayınlanınca gereksinim betiği de yeni sürüme geçer; SCCM yeni betiği kaydetmezse yayın başarısız olur. **Kur ve güncel tut** uygulaması cihazın Windows sürümüne (düzeltme numarasıyla) ve mimarisine bakar.
* **Kurulum, algılama ve çerçeveler** Intune yayınıyla aynıdır: betikler SYSTEM hesabıyla çalışır, uygulama cihaz geneline kurulur, cihaz Microsoft Store'a bağlanmaz.
* **Dönüş kodları:** SCCM ve Intune'da Easy2Patch varsayılanı geçerlidir: 0, 1707, 3010 ve 1641 başarı sayılır, cihaz yeniden başlatılmaz; 1618 ve 1602 yeniden denenir (bkz. [Özel ayarlar › Dönüş kodları](ozel-ayarlar.md#dönüş-kodları)).
* **Uygulama açıksa:** Seçilen [Uygulama açıkken](#uygulama-açıkken) davranışı uygulanır. **Kullanıcıya sor**'da kullanıcı güncellemeyi ertelerse kurulum 1602 koduyla biter; paket kullanımdaysa ya da başka bir kurulum sürüyorsa, **Kapat ve güncelle**'de oturum açmış kullanıcılar 3 dakika içinde yeni sürüme geçmezse ya da **Kullanıcıya sor**'da açık uygulama kapatılamazsa 1618 koduyla biter. İkisinde de SCCM kurulumu daha sonra yeniden dener. **Dokunma** ve **Kapanınca güncelle**'de algılama kullanıcıları beklemez: kurulum bitince uygulama kurulu sayılır. Oturumu açık kullanıcılar yeni sürüme uygulamayı kapatınca (**Kapanınca güncelle**, en çok 12 saat beklenir) ya da sonraki oturum açışlarında geçer. **Kapat ve güncelle**'deki 1618 sonrası yeniden denemede uygulama cihaza kurulmuş olduğundan algılama onu kurulu sayar; yeniden deneme kurulumu tekrar çalıştırmadan bitebilir. O kullanıcılar yeni sürümü en geç sonraki oturum açışlarında alır. **Kullanıcıya sor**'da dağıtımın çalışma süresi, kullanıcının yanıt ve erteleme süresini kapsayacak biçimde uzatılır; SCCM'in üst sınırı olan 720 dakikayı aşamaz (Intune'da 60–1440 dakika). Erteleme ayarları bu sınırı aşan bir süre gerektiriyorsa SCCM kurulumu sınırda keser; erteleme sayısını ya da süresini azaltın.
* **İmza:** Betikler, **Sertifika** sayfasında seçilen kod imzalama sertifikasıyla imzalanır. Sertifika yoksa yayın imzasız sürer ve 3131 olayı yazılır; istemci ilkesi yalnız imzalı betik çalıştırıyorsa uygulama cihazda algılanamaz.

## Olaylar

Olaylar yöntemin kanalıyla yazılır: SCCM yöntemleri **Uygulamalar**, **Intune · Kur** **Intune Uygulamaları**, **Intune · Güncelle** **Intune Güncellemeleri**. Plan çalışmasından, CVE kuralından ya da ekrandan başlatılan yayının olayları o çalışmanın yayın biletinin kimliğini taşır. Ürün kimliği `store:<paket ailesi adı>` biçimindedir.

| Olay | Anlamı |
|---|---|
| **1102** | Uygulama yayınlandı. |
| **1260** | Atamanın hedefleri belirlendi. |
| **1201** | Atama / dağıtım yapıldı. |
| **1202** | İçerik dağıtım noktalarına gönderildi (SCCM). |
| **1203** | Uygulamanın mevcut atama ya da dağıtımları kaldırıldı (**Varolan … koru** kapalı). |
| **1205** | Uygulamanın mevcut atama ya da dağıtımları korundu (**Varolan … koru** açık). |
| **1206** | Koleksiyonda aynı ayarlı dağıtım zaten vardı (SCCM). |
| **3130 / 3131** | Betikler imzasız yayınlandı (SCCM). |
| **5101 / 5121** | SCCM yayını başarısız oldu / uygulamanın içerik paketi bulunamadı. |
| **5201** | Atama / dağıtım yapılamadı. |
| **5202** | İçerik dağıtım noktalarına gönderilemedi (SCCM). |
| **5203 / 5220** | Mevcut atamalar (Intune) / dağıtımlar (SCCM) kaldırılamadı. |
| **5162 / 5163 / 5164** | Intune yayınının bir adımı başarısız oldu. |
| **1190 / 1191** | Kanal çalışmasının Store aşaması başladı / bitti: gönderilecek yöntem sayısı, bitişte sonuç sayıları. Kanal günlüğüne de satır olarak yazılır. |
| **1192 / 1193** | Store paketi hazırlanıyor / hazırlandı: boyut, indirme kaynağı, indirilen dosya ve süre. |
| **3190** | Store paketinin hazırlanması eşik süreyi aştı; yayın sürer. Sık görülürse vekil sunucuyu ve ağ hızını denetleyin. |
| **3191** | Store uygulaması hedefte bulunamadı: Easy2Patch dışında silinmiş olabilir (bkz. [Hedefte yok](#hedefte-yok)). |

**Store uygulama envanteri** görevinde bir kaynak okunamazsa **4467** (Store uygulama envanteri okunamadı) bir kez yazılır; kaynak **SCCM Store uygulama envanteri** ya da **Intune Store uygulama envanteri** olarak geçer. Kaynağın önceden başarılı bir okuması varsa liste o okumanın sayılarını gösterir; yoksa olay bunu ayrıca yazar. Okuma hatası sürdükçe olay yeniden yazılmaz; kaynak düzeldikten sonra yeniden okunamazsa yeni bir **4467** yazılır. Görevin kendisi başarısız olursa zamanlayıcı **5302** (görev başarısız oldu) yazar.

Ayrıntı: [Olay kataloğu](../kayitlar/olay-katalogu.md).
