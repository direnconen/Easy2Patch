# Katalog eşitleme sorunları

[English](../../docs-en/sorun-giderme/katalog-esitleme.md)

Easy2Patch kataloğu Easy2Patch servisinin **Katalog eşitleme** görevi tarafından varsayılan olarak **her gün 03:00'te** eşitlenir (**Ayarlar › Zamanlama** sayfasındaki **Katalog eşitleme** kartından değiştirilir). Store Uygulamaları kataloğu da aynı eşitlemede indirilir ([Store Uygulamaları](../yazilim-yonetimi/store-uygulamalari.md#store-kataloğu)). Eşitlenen yeni sürümler ürün listelerinde görünür ve planlar bir sonraki çalışmada bu sürümleri yayınlar.

## Katalog durumunu görme

**Hakkında** sayfasındaki **Katalog durumu** bölümü son eşitleme zamanını, eşitleme modunu ve kataloğun güncel olup olmadığını gösterir ([Hakkında](../arayuz/hakkinda.md)). **Bileşenler** listesindeki **Katalog** satırı **Güncel değil** ya da **Yeni sürüm var** gösteriyorsa yerel katalog çevrim içi sürümün gerisindedir.

## Hemen eşitleme

* **Hakkında › Şimdi eşitle** (yalnız değişenler) veya **Tam eşitleme** (baştan indirir),
* **Ayarlar › Zamanlama › Katalog eşitleme** kartındaki **Kataloğu şimdi eşitle**,
* komut paletinde **Kataloğu eşitle** işlemi.

Eşitleme zaten sürüyorsa "Katalog eşitleme zaten çalışıyor." yazar; bitmesini bekleyin. Elle başlatılan eşitleme ile zamanlanmış eşitleme hiçbir zaman üst üste çalışmaz.

## Katalog güncelse paket indirilmez

Paket kipinde (katalog hizmetinden indirilen katalog) eşitleme önce katalog hizmetine yayındaki katalog sürümünü sorar. Kurulu katalog bu sürümle aynıysa, aynı lisans türüyle alınmışsa ve paket son 24 saat içinde kurulu paketle karşılaştırılmışsa katalog paketi indirilmez: "Katalog güncel" (1004) olayı yazılır ve eşitleme birkaç saniyede biter.

* Sürüm farklıysa (yeni sürüm ya da geri alınmış sürüm) paket indirilir ve aktarılır.
* Sürüm aynı olsa da paket en geç 24 saatte bir indirilip kurulu paketle karşılaştırılır. Aynı sürüm numarasıyla yeniden yayınlanan katalog (ör. düzeltilmiş içerik) böylece en geç bir gün içinde gelir; paket aynıysa yalnız karşılaştırma yapılır, katalog yeniden aktarılmaz.
* Lisans türünüz değiştiyse sürüm aynı olsa da paket indirilir; her lisans türünün katalog içeriği farklıdır.
* Easy2Patch'i yükselttikten sonraki, lisans türü değiştikten sonraki ve veritabanı kipinden paket kipine dönüldükten sonraki ilk eşitleme paketi bir kez indirir; bu eşitleme birkaç dakika sürebilir.
* Sürüm sorgusu yanıt vermezse (ör. vekil sorguyu engelledi) eşitleme durmaz: paket indirilir ve kurulu paketle karşılaştırılır; sorgu hatası "İsteğe bağlı katalog adımı atlandı" (1061, adım `online-version`) olarak yazılır.
* **Tam eşitleme** (**Hakkında** sayfası) sürüm aynı olsa da paketi her zaman indirir ve kataloğu baştan aktarır. Kataloğun bozulduğundan şüpheleniyorsanız bunu kullanın ([Hakkında](../arayuz/hakkinda.md)).

Sorgu ve indirme uygulamanın vekil (proxy) ayarıyla yapılır ([Proxy](../ayarlar/genel-ayarlar/proxy.md)).

## Eşitleme ilerlemesi

**Ayarlar › Zamanlama** sayfasındaki **Katalog eşitleme** kartı eşitleme sürerken yüzdeyi ve o anki adımı gösterir (ör. "Katalog eşitleniyor · %38 · Güncelleme paketi boyutları okunuyor"). Paket kipinde adımlar sırasıyla şöyledir:

| Adım | Açıklama |
|---|---|
| Çevrimiçi sürüm denetleniyor | Yayındaki sürüm sorulur; katalog güncelse eşitleme burada biter. |
| Katalog paketi indiriliyor | Paket katalog hizmetinden indirilir ("Katalog paketi alındı", 1020). |
| Katalog paketi açılıyor | Zip ve cab paketi açılır ("Katalog paketi açıldı", 1021). |
| Defender verisi aktarılıyor | Defender CVE verisi yazılır. |
| Güncelleme paketi boyutları okunuyor | Çoğu zaman en uzun adımdır; boyutu yalnız değişen ürünler için sorulur, değişmeyenlerin boyutu önceki katalogdan alınır. |
| Ürün eşlemeleri, ürün ağaçları, katalog dosyaları, uygulama listesi, işlem çakışmaları aktarılıyor | Katalog tabloları yazılır. |
| CVE verisi ürün ağacına bağlanıyor | CVE kayıtları ürünlere bağlanır. |
| Değişiklikler kaydediliyor | Ürün eşlemelerinden CVE bağlantısına kadarki adımlar tek seferde kaydedilir; bu adımlardan biri başarısız olursa önceki ürün kataloğu kullanılmaya devam eder. |
| Eski sürüm listeleri aktarılıyor | Ürünlerin yerine geçilen sürüm listeleri yazılır. |

Aktarımın her adımı süresi ve satır sayısıyla "Katalog aktarım adımı tamamlandı" (1022) olayı olarak günlüğe yazılır (on adım). Eşitleme uzun sürüyorsa hangi adımın uzun sürdüğünü bu olaylardan görebilirsiniz. Bir yayın sürerken başlayan eşitleme kartta "Süren yayının bitmesi bekleniyor" gösterir.

## Katalog eşitlemesi ve yayın birbirini bekler

Katalog eşitlemesi katalog verisini yeniden yazar; aynı anda süren bir yayın yarım yazılmış ürün bilgisi okumasın diye ikisi birbirini bekler:

* **Eşitleme yayını bekler.** Herhangi bir kanalda (SCCM, WSUS, Intune) yayın sürerken zamanlanmış eşitleme başlamaz; 30 saniyede bir yeniden bakar ve "Katalog eşitlemesi yayının bitmesini bekliyor" (1005) olayını yazar. Yayın 30 dakika içinde bitmezse katalog geride kalmasın diye eşitleme yine de başlar ve "Katalog eşitlemesi yayın sürerken başlatıldı" (3003) uyarısı yazılır.
* **Elle eşitleme de bekler.** Yayın sürerken **Şimdi eşitle** ya da **Tam eşitleme** istenirse istek kabul edilir ve "Bir yayın sürüyor; eşitleme yayın bitince başlayacak." iletisi gösterilir; eşitleme yayın bitince kendiliğinden başlar.
* **Yayın eşitlemeyi bekler.** Eşitleme katalog verisini yazarken başlatılan yayın, yayın penceresinde **Katalog eşitlemesinin bitmesi bekleniyor** adımını gösterir ve en çok 5 dakika bekler; eşitleme biter bitmez yayın başlar ("Yayın katalog eşitlemesini bekledi", 1119). 5 dakika dolarsa yayın yine başlar ("Yayın katalog eşitlemesi sürerken başladı", 3115).

Bekleme, web uygulaması ile ayrı Easy2Patch servisi arasında da geçerlidir (durum veritabanında tutulur). Yayın sürerken ağır arka plan görevleri (ortam skoru, ürün istatistikleri, rapor önbelleği ısıtma vb.) de en çok 2 saat bekletilir; **Zamanlama** sayfası bunları gecikmiş saymaz.

Easy2Patch servisi çalışmıyorsa **Zamanlama** sayfasından verilen istek "Katalog eşitlemesi sıraya alındı; servis çalıştığında yapılacak." iletisiyle sıraya alınır. **Hakkında › Şimdi eşitle** ise eşitlemeyi web uygulaması içinde bir kez çalıştırır ve "Arka plan hizmeti çalışmıyor" (3020) uyarısını yazar. Her iki durumda da servisi en kısa sürede yeniden başlatın ([Easy2Patch servisinin durumu](servis-durumu.md)).

## Katalog eşitlenmiyor

| Neden | Belirti | Çözüm |
|---|---|---|
| **Lisans geçerli değil** | Lisans süresi dolmuş, devre dışı ya da hiç etkinleştirilmemiş. Bu durumda **ücretsiz katalog da dahil hiçbir katalog indirilmez**; elle eşitleme "Geçerli bir lisans olmadığı (süresi dolmuş, devre dışı ya da tanımsız) için katalog eşitlenmedi." iletisiyle reddedilir ve "Lisans geçerli değil; katalog eşitlenmedi" (3021) olayı yazılır. Önceki katalog kullanılmaya devam eder. | Lisansı etkinleştirin veya yenileyin ([Lisans](../lisans/README.md)). |
| Free lisans | Yalnız ücretsiz ürünler listeleniyor. | Bu beklenen davranıştır; tam katalog için Standard veya üstü lisans gerekir. |
| İnternet / proxy erişimi yok | "Katalog indirilemedi" olayı. | **Proxy** ayarını ve katalog hizmetine erişimi kontrol edin ([Proxy](../ayarlar/genel-ayarlar/proxy.md)). |
| Easy2Patch servisi çalışmıyor | Son eşitleme zamanı ilerlemiyor; **Zamanlayıcı** "Yanıt vermiyor". | Servisi başlatın ([Easy2Patch servisinin durumu](servis-durumu.md)). |
| Katalog imzası / bütünlüğü bozuk | "Katalog imzası geçersiz" (5003), "Katalog bütünlüğü bozuk" (7001) olayları. | **Tam eşitleme** çalıştırın; sorun sürerse destek ekibine başvurun. |
| Paket açılamıyor ya da veritabanına yazılamıyor | "Katalog paketi açılamadı" (5020), "Katalog aktarımı başarısız" (5002) veya "Katalog eşitlemesi başarısız" (5060) olayları. | Disk alanını ve indirme klasörünün yazılabilir olduğunu kontrol edin ([Genel](../ayarlar/genel-ayarlar/genel.md)); veritabanı bağlantısını denetleyin, sonra **Tam eşitleme** çalıştırın. |

Lisans türünüz değiştiğinde katalog kendiliğinden yeniden eşitlenir.

## Eşitleme başarısız olursa ya da yarıda kalırsa

* Zamanlanmış eşitleme başarısız biterse 30 dakika sonra yeniden denenir; aynı gün en çok 3 kez. Her yeniden deneme "Başarısız görev yeniden denenecek" (1358) olayıyla yazılır. Atlanan eşitleme (otomatik eşitleme kapalı, lisans geçerli değil, başka bir eşitleme sürüyor), zaman aşımına uğrayan eşitleme ve elle başlatılan eşitleme yeniden denenmez.
* Eşitleme uygulama havuzu geri dönüşümü ya da servisin durdurulması nedeniyle yarıda kalırsa yeni süreç açılınca, açılıştan sonraki birkaç dakikalık beklemeden sonra bir kez daha çalışır ([Görevler](../kayitlar/gorevler.md)).

## Bildirim almak

"Katalog eski", "Katalog indirilemedi" ve "Katalog eşitleme tamamlandı" hazır uyarı kurallarını kullanabilirsiniz ([Uyarı kuralları](../ayarlar/uyarilar/uyari-kurallari.md)). Katalog olaylarının kimlikleri 1001–1098 (bilgi), 3001–3098 (uyarı), 5001–5098 (hata), 7001–7098 (kritik) aralığındadır ([Olay kataloğu](../kayitlar/olay-katalogu.md)).
