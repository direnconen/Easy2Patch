# Günlük ayarları

[English](../../../docs-en/ayarlar/gunluk-ve-entegrasyonlar/gunluk-ayarlari.md)

**Ayarlar › Günlük ve Entegrasyonlar › Günlük ayarları** sayfası Easy2Patch'in sunucudaki günlük dosyalarını yapılandırır. Seçilen seviye ve üstündekiler yazılır.

![Günlük ayarları](../../.gitbook/assets/ayarlar-gunluk.png)

## Ayarlar

| Alan | Varsayılan | Sınırlar | Açıklama |
|---|---|---|---|
| **Günlük seviyesi** | Information | Error · Warning · Information · Verbose · Debug · Trace | Günlük dosyalarına yazılacak varsayılan en düşük seviye (her dosya **Günlük dosyaları** tablosunda kendi seviyesini seçebilir). Verbose, Debug ve Trace sorun giderme içindir ve günlüğü hızla büyütür. |
| **Dosya biçimi** | CMTrace | CMTrace · Düz metin · JSON (yapılandırılmış) | **CMTrace**: dosyalar CMTrace / OneTrace ile açılabilir (bileşen, iş parçacığı, tarih-saat sütunları). **Düz metin** her düzenleyicide okunur. **JSON** günlük toplayan araçlar içindir. |
| **Günlük klasörü** | Kurulum klasörü\Logs | Tam klasör yolu | Günlük dosyalarının yazılacağı yerel sürücü veya paylaşım yolu (ör. `D:\Logs\Easy2Patch` veya `\\sunucu\paylaşım\Logs`). Boş bırakılırsa kurulum klasöründeki `Logs` klasörü kullanılır. Performans ve hata günlükleri de buraya yazılır; Easy2Patch hizmet hesaplarının bu klasöre yazma yetkisi olmalıdır. |
| **Döndürme** | Boyuta göre | Boyuta göre · Günlük · Günlük ve boyuta göre | Günlük dosyasının ne zaman yenisine geçileceği. |
| **Dosya boyutu (KB)** | 2048 KB | 100–10240 | Boyuta göre döndürmede bir dosyanın ulaşabileceği en büyük boyut. |
| **Saklama (gün)** | 14 gün | 1–3650 | Döndürülen eski günlük dosyalarının saklanacağı gün sayısı; daha eskileri silinir. |
| **Yavaş işlem eşiği (ms)** | 3000 ms | 100–600000 | Bu süreyi aşan istek ve işlemler performans günlüğünde "yavaş" olarak işaretlenir. |
| **Günlük dili** | English | Türkçe · English · Deutsch | Günlük dosyalarına yazılan metinlerin varsayılan dili (her dosya **Günlük dosyaları** tablosunda kendi dilini seçebilir). Alan adları her dilde aynı kalır. |
| **Hata günlüğü dili** | English | Türkçe · English · Deutsch | Hata günlüğü dosyasına yazılan metinlerin dili. |
| **SQL sorgularını yaz** | Kapalı | — | Açıkken veritabanı komutları genel günlüğe yazılır. "Günlük hızla büyüyebilir." Açıkken genel günlük dosyası, bir koşu çok sayıda dosyaya bölünmesin diye en az 10 MB'ta (10240 KB) döndürülür; daha büyük bir dosya boyutu ayarlandıysa o kullanılır, seçenek kapanınca ayarlanan boyuta dönülür. Sorun giderirken açın, iş bitince kapatın. |
| **HTTP istek/yanıtlarını yaz** | Kapalı | — | Açıkken isteklerin ayrıntıları genel günlüğe yazılır; hassas alanlar maskelenir. Sorun giderirken açın. |
| **Hassas alanları maskele** | Açık | — | Açıkken parola ve anahtar gibi hassas değerler günlüğe yazılmadan önce gizlenir. Kapatılması önerilmez. |

"Performans ölçümleri ve hata kayıtları her zaman yazılır; bunlar için yalnızca klasör ve hata günlüğü dili geçerlidir."

## Yayın geçmişi saklama

Sayfanın altındaki **Yayın geçmişi** kartı, ayrıntılı yayın geçmişinin ne kadar saklanacağını belirler. Kartın kendi **Kaydet** düğmesi vardır; günlük ayarlarından bağımsız kaydedilir ve **Ayarlar › Günlük ve Entegrasyonlar** yazma izni gerektirir.

| Alan | Varsayılan | Sınırlar | Açıklama |
|---|---|---|---|
| **Yayın geçmişi saklama (gün)** | 180 gün | 30–3650 | Ayrıntılı yayın geçmişinin (yayın çalışmaları ile ürün ve dağıtım satırları) saklanacağı gün sayısı. Daha eski kayıtlar **Saklama temizliği** görevinde silinir (varsayılan her gün 02:00); sürmekte olan bir yayın çalışmasına dokunulmaz. |

Temizlik sınırlı gruplar halinde (her seferde en çok 5000 satır) çalışır; çok büyük bir geçmiş birikmişse ilk çalışma birkaç dakika sürebilir ve veritabanını uzun süre kilitlemez. Silinen satır sayıları görevin iletisinde ve denetim kaydında yer alır. Her ürünün (kanal başına) en yeni yayın ve dağıtım kaydı, ne kadar eski olursa olsun silinmez; böylece ürün satırındaki son durum ve paneldeki yayın bilgisi bu ayardan etkilenmez. Ürün detayındaki **Yayın geçmişi** ve **Kayıtlar › Yayın** sekmesinde ise saklama süresinden eski çalışmalar görünmez olur. Microsoft Store uygulamalarının yayın kayıtları da bu süreyle budanır: yalnız hedefte nesnesi olmayan eski kayıtlar silinir; yöntemin en yeni kaydı, en yeni hedeften kaldırma işareti, son başarılı yayın ve ondan sonrakiler, hedefte nesnesi olan kayıtlar ve süren yayın kalır. Bu yüzden Store ekranındaki durum, plan ve kaldırma bilgisi değişmez. Zamanlanmış işlem süre sınırından eski ve hattı o anda tutulmayan bir **Yayınlanıyor** kaydı kesildi olarak kapanır. Sayılar görevin iletisinde ve denetim kaydında ayrı yazar. **Etkinlik** (denetim) kayıtları hiçbir zaman silinmez. Aynı satırdaki diğer saklama süreleri (görev çalışmaları, komutlar, yayın biletleri) bu sayfada değiştirilmez; olduğu gibi korunur.

> [!WARNING]
> **SQL sorgularını yaz** ve **HTTP istek/yanıtlarını yaz** her veritabanı komutunu ve her isteği diske yazar. Açık bırakıldığında günlük dosyaları çok hızlı büyür, disk G/Ç yükü artar ve ekranlar belirgin şekilde yavaşlar. Yalnız destek ekibi istediğinde, kısa süre için açın ([Yavaşlık](../../sorun-giderme/yavaslik.md)).

## Günlük dosyaları

Her yayın kanalı kendi dosyasına yazar; Microsoft Store uygulamalarının satırları (yayın Intune'a ya da SCCM'e gitse de) **Microsoft Store uygulamaları** dosyasına, kanal dışı satırlar **Genel** dosyasına gider. Tabloda her dosya için ayrı **Günlük seviyesi** ve **Günlük dili** seçilebilir; **Genel seviye (…)** / **Genel dil (…)** seçili dosya yukarıdaki genel değeri izler (varsayılan Information, English). Döndürme, dosya boyutu (2048 KB), saklama süresi (14 gün), biçim, klasör ve maskeleme tüm dosyalarda ortaktır. Lisansınızın kapsamadığı kanalların satırları gösterilmez.

| Satır | Dosya |
|---|---|
| **SCCM uygulama** | `Easy2Patch.Application.log` |
| **WSUS güncelleme** | `Easy2Patch.Update.log` |
| **Intune uygulama** | `Easy2Patch.IntuneApplication.log` |
| **Intune güncelleme** | `Easy2Patch.IntuneUpdate.log` |
| **Microsoft Store uygulamaları** | `Easy2Patch.Store.log` (Store uygulamaları özelliğini içeren lisansta) |
| **Genel** | `Easy2Patch.General.log` |

Önceki sürümden gelen ayarlarda dosya satırları boştur; tüm dosyalar genel seviye ve dili kullanır.

## Rapor sorgu günlüğü

**Günlük dosyaları** tablosunun altındaki **Rapor sorgu günlüğü** bölümü, rapor sorgularının `Easy2Patch.Reporting.Performance.log` dosyasına ne kadar ayrıntıyla yazılacağını belirler. Değerler sayfanın **Kaydet** düğmesiyle diğer günlük ayarlarıyla birlikte kaydedilir ve yeniden başlatmadan uygulanır. Tanılama modu bu değerleri geçici olarak yükselttiyse alanlar mod süresince kilitlidir ve mod kapanınca önceki değerlere döner ([Tanılama günlüğü](#tanılama-günlüğü)). Önceki sürümden gelen ayarlarda bu alanlar boştur; aşağıdaki varsayılanlar geçerlidir.

| Alan | Varsayılan | Seçenekler | Açıklama |
|---|---|---|---|
| **Sorgu istatistikleri** | Yalnız yavaş ya da hatalı sorguda | Kapalı · Yalnız yavaş ya da hatalı sorguda · Her sorguda | Varsayılanda sorgulara ek ölçüm eklenmez; yavaş sorgu satırına bağlantı sayaçları (gidiş-dönüş, alınan bayt, sunucu süresi) eklenir. **Her sorguda** her sorgudan önce okunan sayfa ve işlemci süresi ölçümünü açar (tablo başına okuma satırları); raporları bir miktar yavaşlatır, yalnız tanılama için seçin. |
| **Sorgu metni** | Kapalı | Kapalı · İlk görüldüğünde · Her zaman | Kapalıyken satırda yalnız sorgu özeti (`sqlHash`) ile rapor ve veri kümesi adı yer alır; hatalı sorguda da metin yazılmaz. Rapor sorguları üründe sabittir, metne özet ile her zaman ulaşılabilir. **İlk görüldüğünde** her sorgunun metnini bir kez, **Her zaman** her çalışmada yazar; günlük hızla büyür. |
| **Parametre değerleri** | Maskeli | Maskeli · Açık | Maskeliyken tarih, sayı, evet/hayır ve liste kodları olduğu gibi; kullanıcı ve bilgisayar adı, arama metni gibi metin değerleri yalnız uzunluk ve kısa özet (`len=…,hash=…`) olarak yazılır. Aynı değer her zaman aynı özeti verir; değerin kendisi okunmaz. **Açık** seçildiğinde ekranda "kişisel veri günlüğe yazılır" uyarısı çıkar. |

Kullanıcı sayfadan ayrıldığında yarıda kalan sorgu **QUERY CANCELLED** bilgi satırı olarak yazılır; hata sayılmaz ve raporun hatalı veri kümesi sayısına girmez. Döndürülen rapor sorgu günlüğü dosyaları 30 günden eski olunca silinir.

**Ne zaman açılmalı:** Bir rapor sürekli yavaşsa destek ekibi kısa süre için **Sorgu istatistikleri › Her sorguda** ve **Sorgu metni › İlk görüldüğünde** isteyebilir. Sorun çözülünce varsayılanlara dönün. **Parametre değerleri › Açık** yalnız belirli bir süzgeç değeriyle oluşan sorunu yeniden üretmek için ve kısa süre kullanılmalıdır; günlük dosyaları başka sistemlere (ör. SIEM) aktarılıyorsa kişisel veri de oraya gider.

## Tanılama günlüğü

**Rapor sorgu günlüğü** bölümünün altındaki **Tanılama günlüğü** kartı; donma, kilitlenme ya da belirgin yavaşlama yaşandığında nedeni, SQL Server'dan veya Windows'tan ayrıca günlük istemeden, Easy2Patch'in kendi gördükleriyle kanıtlamak içindir. Kayıtlar `Easy2Patch.Diagnostics.log` dosyasına (CMTrace biçiminde, genel günlük klasöründe; 10 MB'ta döndürülür, 10 dosya ve 14 gün saklanır) yazılır. Tüm lisanslarda kullanılabilir.

Kart iki katmandan oluşur:

| Katman | Ne zaman çalışır | Ne yazar |
|---|---|---|
| **Donma bekçisi** | Her zaman (varsayılan açık) | Normalde diske hiçbir şey yazmaz; yalnız bellekte son 10 dakikanın ölçümlerini tutar. Uygulama 5 saniyeden uzun donarsa ya da bir istek veya iş 60 saniyeyi aşarsa o anki durum ve son 10 dakikanın ölçümleri tanılama günlüğüne dökülür. |
| **Tanılama modu** | Yönetici **Başlat** ile açar; seçilen süre dolunca kendiliğinden kapanır | Seçilen toplayıcıların ölçümlerini seçilen aralıkla sürekli yazar. |

### Ne zaman açılır

- Ekranlar ya da raporlar zaman zaman donuyor, "yanıt vermiyor" hatası alınıyor veya yayın işleri beklenmedik biçimde uzuyorsa.
- Destek ekibi bir olayın kök nedenini incelemek için istediğinde.

Modu açın, sorunu yeniden üretin (ya da yaşanmasını bekleyin), sonra **Paketi indir** ile kayıtları alın. Unutulsa bile mod süre sonunda kapanır; normal kullanımda açık bırakmaya gerek yoktur.

### Kart

- **Durum:** **Kapalı** ya da **Açık — hh:mm sonra kapanır** (geri sayım). Mod açıkken kart 15 saniyede bir yenilenir; başlangıç zamanı, başlatan kullanıcı ve her toplayıcının durumu (çalışıyor ya da neden çalışmadığı) gösterilir.
- **Başlat:** süre, toplayıcılar, örnekleme aralığı, uzun işlem eşiği ve isteğe bağlı olarak rapor sorgu günlüğünün geçici yükseltilmesi seçilir.
- **Şimdi kapat:** modu süresi dolmadan kapatır.
- **Paketi indir:** seçilen zaman aralığının kayıtlarını tek dosya olarak indirir.
- **Donma bekçisi** anahtarı ve **son algılanan donma** (zaman, süre, türü, döküm sayısı, dosya adı). **Bu dönemin paketini indir**, donmanın 15 dakika öncesinden 5 dakika sonrasına kadarki aralığı hazır seçer.

**Başlat**, **Şimdi kapat** ve **Paketi indir** günlük ayarlarına yazma izni ister. Yalnız görme izni olan kullanıcılar kartta durumu ve son donmayı görür, düğmeleri görmez. **Donma bekçisi** anahtarı sayfanın **Kaydet** düğmesiyle kaydedilir; mod düğmeleri hemen uygulanır.

| Alan | Varsayılan | Sınırlar | Açıklama |
|---|---|---|---|
| **Süre (dk)** | 120 dk (2 sa) | 15–1440 dk | Modun açık kalacağı süre. Bitiş zamanı sunucuda tutulur; sunucu yeniden başlasa da süre korunur, süre geçmişse mod kapalı başlar. |
| **Örnekleme aralığı (sn)** | 15 sn | 5–60 sn | Sayaçların kaç saniyede bir yazılacağı. 15 saniye ölçülebilir bir yük getirmez; kısa aralık daha ayrıntılı kayıt ama biraz daha fazla yük ve daha büyük dosya demektir. |
| **Uzun işlem eşiği (sn)** | 10 sn | 1–300 sn | Bu süreyi aşan veritabanı işlemleri ve sorgular uzun sayılır ve ayrıntısıyla yazılır. |
| **Toplayıcılar** | Hepsi seçili | En az biri | Aşağıdaki tabloya bakın. |
| **Rapor sorgu günlüğünü geçici olarak yükselt** | Kapalı | Sorgu istatistikleri · Sorgu metni · Parametre değerleri | Açıkken mod süresince rapor sorgu günlüğü seçilen değerlere (varsayılan: Her sorguda · İlk görüldüğünde · Maskeli) yükseltilir. Mod kapanınca (elle ya da süre dolunca, yeniden başlatmadan sonra da) önceki değerler geri yazılır. Bu sürede **Rapor sorgu günlüğü** alanları kilitli görünür. |
| **Donma bekçisi** | Açık | — | Kapatılması önerilmez: beklenmedik bir saatte olan donmada tek kanıt kaynağıdır ve normalde diske yazmaz. |

### Toplayıcılar

| Toplayıcı | Ne toplar | Gereken izin | Kişisel veri |
|---|---|---|---|
| **İş parçacıkları** | İş parçacığı sayısı, sırada bekleyen iş, kilit çekişme sayısı, zamanlayıcı sayısı | Yok | Yok |
| **Veritabanı bağlantı havuzu** | Etkin, boşta ve bekleyen bağlantı sayıları (uygulama ve rapor havuzu ayrı) | Yok | Yok |
| **Uzun veritabanı işlemleri** | Easy2Patch'in kendi açtığı ve eşiği aşan işlemler: sahibi (iş adı ya da istek), süresi, açıkken çalışan komut sayısı | Yok | Yok |
| **Veritabanı kilitlenmeleri** | Kilit zincirleri, uzun açık işlemler, sürüm deposu kullanımı, oturum yalıtım düzeyleri; mod açılırken bir kez Easy2Patch, ConfigMgr ve WSUS veritabanlarının satır sürümleme ayarları | SQL Server'da `VIEW SERVER STATE` (isteğe bağlı) | Easy2Patch oturumları için yalnız sorgu özeti ve ilk 200 karakter; ConfigMgr ve WSUS oturumlarında sorgu metni yazılmaz, yalnız uygulama adı, bekleme türü, kaynak ve süre |
| **Zamanlanmış işler** | İşlerin başlangıç, bitiş, kira ve kalp atışı kayıtları, atlama nedeni, başarısızlıkta hata özeti | Yok | Yok |
| **Bellek** | Bellek kullanımı, büyük nesne alanı, bellek temizleme sayısı ve duraklama oranı | Yok | Yok |
| **Dış çağrılar** | Dış sunuculara yapılan her çağrının hedef sunucusu, süresi ve durum kodu | Yok | İçerik ve adresteki sorgu dizgisi yazılmaz |
| **Windows olay günlüğü** | Mod açılırken ve her donma dökümünde bu sunucunun Uygulama ve Sistem günlüğünden ±10 dakikalık ilgili olaylar (IIS, uygulama çalışma ortamı ve uygulama hataları, Easy2Patch, varsa yerel SQL Server) | Olay günlüğünü okuma (isteğe bağlı; **Event Log Readers** grubu) | Sistem olaylarının metni olduğu gibi |
| **Yavaş sorgular** | Eşiği aşan her Easy2Patch sorgusu: kaynağı, süresi, (veritabanı kilitlenmeleri açıksa) bekleme türü | Yok | Parametre değeri yazılmaz |

**Veritabanı kilitlenmeleri** yalnız okuma yapar (kısa kilit bekleme süresiyle; kendisi kilit beklemez ve kimseyi bekletmez) ve hiçbir veritabanı ayarını değiştirmez. Gereken izin yoksa toplayıcı kendini kapatır ve kartta "SQL Server izni yok (VIEW SERVER STATE) — bu toplayıcı çalışmıyor" yazar; diğer toplayıcılar çalışmaya devam eder, uzun işlem bilgisi **Uzun veritabanı işlemleri** toplayıcısından gelir. Olay günlüğü okuma izni yoksa **Windows olay günlüğü** için de benzer bir satır görünür.

### İsteğe bağlı izinler

Toplayıcıların çoğu ek izin istemez. Daha ayrıntılı kanıt için:

- **`VIEW SERVER STATE`** (SQL Server): Easy2Patch'in veritabanına bağlandığı hesaba, Easy2Patch, ConfigMgr ve WSUS veritabanlarının bulunduğu her SQL Server örneğinde verilir. Örnek: `GRANT VIEW SERVER STATE TO [<etki alanı>\<hizmet hesabı>];` (SQL Server 2022 ve sonrasında `VIEW SERVER PERFORMANCE STATE` de yeterlidir).
- **Event Log Readers** (Windows): Easy2Patch uygulama havuzu kimliği ve hizmet hesabı bu sunucunun yerel **Event Log Readers** grubuna eklenir. Değişiklik uygulama havuzu ve hizmet yeniden başlatılınca geçerli olur.

İzinler verildikten sonra modu kapatıp yeniden başlatın; izin denetimi mod açılırken yapılır.

### Paketi indirme ve iletme

**Paketi indir** zaman aralığı sorar. Varsayılan başlangıç, mod açıksa modun başladığı an, değilse 2 saat öncesidir; bitiş boş bırakılırsa şu an alınır. Aralık en çok 14 gündür. Paket (zip) şunları içerir:

- seçilen aralığa değen Easy2Patch günlük dosyaları (tanılama, performans, hata, uygulama, kanal ve rapor günlükleri; servis sürecinin dosyaları dahil) ve donma bekçisinin son 10 dakikalık ölçümleri;
- maskelenmiş ayar özeti (parola ve gizli alanlar gizli, bağlantı dizelerinde yalnız sunucu ve veritabanı adı);
- sürüm ve ortam bilgisi (işlemci çekirdeği, bellek, çalışma zamanı, IIS uygulama havuzu ayarları).

Bu tek dosyayı destek ekibine iletin; müşteri sistemlerinden ayrıca günlük toplamaya gerek yoktur. Paket indirme denetim kaydına yazılır.

### Kişisel veri

Tanılama günlüğüne kullanıcı adı, parola, sorgu parametresi ya da rapor süzgeç değeri yazılmaz; istek yolları maskelenir. Bellekteki son 10 dakikalık ölçümler de dökümde aynı maskelemeyle yazılır. Yalnız **Rapor sorgu günlüğünü geçici olarak yükselt** altında **Parametre değerleri › Açık** seçilirse rapor süzgeç değerleri mod süresince performans günlüğüne olduğu gibi yazılır (ekranda uyarı çıkar).

### Olay günlüğü kayıtları

Windows **Easy2Patch** olay günlüğüne şu olaylar yazılır:

| Olay | Anlamı |
|---|---|
| **1578** | Tanılama modu açıldı (kim, süre, toplayıcılar) |
| **1579** | Tanılama modu elle kapatıldı |
| **1580** | Tanılama modunun süresi doldu, kendiliğinden kapandı |
| **4491** | Donma algılandı (süreç ya da iş parçacığı havuzu gecikmesi); son 10 dakikanın ölçümleri tanılama günlüğüne döküldü |
| **4492** | Bir istek 60 saniyeden uzun sürdü; o anki durum ve son 10 dakikanın ölçümleri tanılama günlüğüne yazıldı (60 saniyeyi aşan işler yalnız tanılama günlüğüne yazılır) |

Dökümler arasında en az 5 dakika bırakılır; aynı uzun istek ya da iş bir saat içinde ikinci kez dökülmez. Başlatma, kapatma ve indirme ayrıca denetim kaydına yazılır.

## Bileşen bazında seviye

Sağdaki tablo belirli bileşenler için genel seviyeden farklı bir seviye seçmenizi sağlar (ör. **Yayın (SCCM)** için Debug, diğerleri Information). **Genel seviye (…)** seçili bileşen genel ayarı izler.

| Bileşen | Kapsadığı |
|---|---|
| **Portal** | Web uygulaması |
| **Servis** | Easy2Patch servisi |
| **Katalog** | Katalog eşitleme |
| **Yayın (SCCM)** | SCCM uygulama yayını |
| **Yayın (WSUS)** | WSUS güncelleme yayını |
| **Intune** | Intune yayını |
| **Defender** | Defender verisi okuma (ortam skoru, CVE bilgisi) |
| **Zamanlayıcı** | Zamanlanmış görevler |
| **Raporlar** | Raporlama |
| **Veritabanı** | Veritabanı erişimi |

Biçim **CMTrace** iken tablonun altında örnek bir **CMTrace satır biçimi** gösterilir.

## Günlük dosyaları

Varsayılan klasörde şu dosyalar bulunur ([Günlük dosyalarının yeri](../../sorun-giderme/gunluk-dosyalari.md)):

| Dosya | İçerik |
|---|---|
| `Easy2Patch.Application.log` | Yalnız SCCM uygulama kanalı (yayın, dağıtım, özelleştirme, kaldırma, SCCM yardımcısı). |
| `Easy2Patch.Update.log` | WSUS güncelleme kanalı. |
| `Easy2Patch.IntuneApplication.log` | Intune uygulama kanalı. |
| `Easy2Patch.IntuneUpdate.log` | Intune güncelleme kanalı. |
| `Easy2Patch.Store.log` | Microsoft Store uygulamaları: Store kataloğu eşitlemesi, Store yayınları (Intune'a ya da SCCM'e), Store planı, CVE / KEV kurallarıyla yayınlanan Store uygulamaları, Store Uygulamaları sayfasının istekleri. |
| `Easy2Patch.General.log` | Kanal dışı her şey (giriş, ayarlar, katalog, envanter, CVE, raporlar, zamanlayıcı, uyarılar); olay kimliği her dosyada `[E1234]` biçiminde. |
| `Easy2Patch.Exceptions.log` | Web uygulamasının hata kayıtları. |
| `Easy2Patch.Performance.log` | İstek, yayın çalışması ve görev süreleri; yavaş işlemler. |
| `Easy2Patch.Reporting.Performance.log` | Rapor sorgularının süreleri; ayrıntısı yukarıdaki **Rapor sorgu günlüğü** ayarlarına göre. |
| `Easy2Patch.Diagnostics.log` | Tanılama günlüğü: donma bekçisinin dökümleri ve tanılama modu açıkken toplayıcıların ölçümleri (yukarıdaki **Tanılama günlüğü**). |
| `Easy2Patch.SccmReconcile.log` | SCCM durum uzlaştırmasının ayrıntısı: tur başı / sonu, okunan uygulama ve dağıtım sayıları, ürün başına durum değişikliği ve nedeni, güvenlik kilidi, hatalar ([Satır durumları](../../yazilim-yonetimi/satir-durumlari.md)). |
| `Easy2Patch.Worker.Application.log`, `.Update.log`, `.IntuneApplication.log`, `.IntuneUpdate.log`, `.Store.log`, `.General.log`, `.Exceptions.log`, `.Performance.log` | Easy2Patch servisinin aynı türden günlükleri. |
