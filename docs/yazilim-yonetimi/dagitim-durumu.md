# Dağıtım durumu

[English](../../docs-en/yazilim-yonetimi/dagitim-durumu.md)

Bir ürünün bir kanaldaki dağıtımının cihazlardaki sonucunu gösteren sayfa: hangi cihazda kuruldu, hangisinde sürüyor, hangisinde hata verdi ve hatanın olası nedeni ne. Sayfa yalnız izleme içindir; SCCM'e ya da Intune'a hiçbir şey yazmaz.

## Sayfayı açma

**Yazılım Yönetimi › Dağıtım kayıtları** listesinde:

- ürün adına tıklayın, ya da
- satır menüsünden **Dağıtım durumu**'nu seçin.

Satırın kendisine tıklamak eskisi gibi **Kurallar / Geçmiş** alanını açar. Sayfa şu kanallarda açılır: **Uygulamalar (SCCM)**, **Intune Uygulamaları**, **Intune Güncellemeleri**. **Güncellemeler (WSUS)** satırlarında bağlantı yoktur (sonraki sürümde eklenecek).

Sayfayı görmek için kanalın görüntüleme izni ve kanalın lisansı gerekir; ek izin gerekmez.

## Sayfanın bölümleri

| Bölüm | Ne gösterir |
|---|---|
| Üst şerit | Ürün, üretici, kanal, hedef sürüm. **Tüm sürümler** açıkken ürünün önceki sürümlerinin dağıtımları da sayılır (varsayılan: yalnız güncel hedef sürüm). SCCM'de koleksiyon seçici: tek koleksiyonun cihazlarını gösterir. **Yenile**, **CSV indir**, ürün halkalı dağıtımdaysa **Halka koşusu**. |
| Veri zamanı | Gösterilen verinin ne kadar önce okunduğu. Yeşil nabız: güncel; sarı yanıp sönme: veri bayat (son okuma başarısız oldu ya da Intune verisi 24 saatten eski); kırmızı: veri gösterilemiyor — kaynak yapılandırılmamış ya da okunamıyor (nedeniyle birlikte); deniz mavisi: ürünün bu kapsamda dağıtımı yok (bkz. [Dağıtım bulunamadığında](#dağıtım-bulunamadığında)). |
| Özet | Durumların halka grafiği ve sayıları: Başarılı, Sürüyor, Hatalı, Uygulanamaz, Doğrulanamadı, Çevrimdışı, Geri dönmeyen. **Geri dönmeyen:** son gönderimden (dağıtım / güncelleme) sonraki 7 gün içinde, gönderimden önce görülmüş ama o andan bu yana sonuç bildirmeyen ve 24 iş saatidir sessiz olan cihaz. Sonucu bilinen (başarılı, hatalı, uygulanamaz) cihaz geri dönmeyen sayılmaz. |
| Koleksiyonlar / gruplar | Dağıtımın hedeflediği her koleksiyon (Intune'da grup): amaç (Zorunlu / Kullanılabilir), kurma ya da kaldırma, son tarih, durum çubuğu (cihazın o koleksiyonun dağıtımındaki sonucu). SCCM'de karta tıklamak listeyi o koleksiyona süzer. Intune'da cihazın hangi gruptan hedeflendiği bilgisi olmadığından grup sayıları "—" görünür ve kartlar süzgeç değildir. |
| En sık olası nedenler | Cihazlarda en sık görülen olası nedenler; tıklamak listeyi o nedene süzer. |
| Durum sekmeleri | **Başarılı · Sürüyor · Hata · Gereksinim karşılanmadı · Bilinmiyor** (Bilinmiyor: doğrulanamadı, çevrimdışı ve geri dönmeyen; içinde alt süzgeç). Sayfa ilk açılışta sorunlu sekmelerden ilk dolu olanı seçer (Hata, Sürüyor, Gereksinim karşılanmadı, Bilinmiyor, Başarılı). |
| Kategoriler (solda) | Seçili sekmedeki cihazların grupları: **Hata**'da hata kodu başına, **Sürüyor**'da alt durum başına (içerik indiriliyor, bakım penceresi bekleniyor, yeniden başlatma bekleniyor …), **Gereksinim karşılanmadı**'da neden başına, **Bilinmiyor**'da sebep başına (çevrimdışı, ilke alınmadı, hiç raporlamadı, geri dönmeyen). Her kategoride cihaz sayısı ve en sık olası neden. |
| Cihazlar (sağda) | Seçili kategorinin cihazları; en sorunlu cihazlar önce. Arama cihaz adında arar. |
| Cihaz ayrıntısı | Cihaza tıklayınca açılır: hata kodu ve açıklaması, olası nedenler ve dayandıkları değerler (kanıt), önerilen eylem, koleksiyonlar, alt durum, işletim sistemi, mimari, sistem sürücüsündeki boş alan, envanterdeki sürüm, revizyon, son değişim. |

Durum ışıkları: yeşil yavaşça parlar (başarılı), sarı yanıp söner (sürüyor), kırmızı hızlı yanıp söner (hata), gri sabit (bilinmiyor / uygulanamaz). Süren kurulumlarda küçük oklar akar. Windows'ta "animasyonları azalt" ayarı açıksa hareket yoktur.

## Dağıtım bulunamadığında

**Tüm sürümler** kapalıyken sayfa ürünün güncel hedef sürümünün uygulamasına bakar. Bu uygulamanın hiçbir koleksiyona dağıtımı yoksa sayfa bunu hata olarak değil bilgi olarak (deniz mavisi) gösterir:

| İleti | Anlamı | Ne yapılır |
|---|---|---|
| "X sürümü yayınlandı ama hiçbir koleksiyona dağıtılmadı. Dağıtım Y sürümünde." | Güncel sürüm yayınlı ama dağıtımsız; dağıtım ürünün önceki bir sürümünde. | **Tüm sürümleri göster** ile önceki sürümün dağıtımının cihazları görünür. Güncel sürümü cihazlara göndermek için ürünü dağıtın. |
| "X sürümü yayınlandı ama hiçbir koleksiyona dağıtılmadı." | Hiçbir sürümün dağıtımı yok. | Ürünü dağıtın (**Şimdi yayınla ve dağıt** ya da **Dağıt**). |

Sayfa önceki sürüme kendiliğinden geçmez; **Tüm sürümler** anahtarı ya da **Tüm sürümleri göster** düğmesiyle geçilir. Ürün listesinde aynı durum, yeni sürümün yayını uygulamayı oluşturduktan sonra düştüyse **Başarısız · yarım kaldı** olarak görünür (bkz. [Satır durumları](satir-durumlari.md)).

## Olası nedenler: Muhtemel ve Olası

Olası nedenler hata kodundan ve cihazdan okunan değerlerden çıkarılır; **kesin teşhis değildir**, nereye bakılacağını gösterir.

- **Muhtemel:** hata kodu ve onu destekleyen bir değer birlikte tutuyor. Örnek: hata "uygulama kurulumdan sonra algılanmadı" ve cihazın envanterinde hedef sürüm kurulu görünüyor → algılama kuralı yanlış sonuç veriyor olabilir.
- **Olası:** yalnız hata kodu ya da zayıf bir işaret var.

Bir neden yalnız gerçekten okunan değerlerle gösterilir; okunamayan değer (ör. envanteri olmayan cihazın sürümü) nedene ve kanıta yazılmaz. Başlıca nedenler:

| Neden | Ne zaman |
|---|---|
| Algılama yanlış dönüyor | "Kurulumdan sonra algılanmadı" hatası, envanterde hedef sürüm var |
| Paket 32 bit, sistem 64 bit (algılama 64 bit yolu arıyor) | Aynı hata, paket x86, cihaz x64 |
| Kurulum başarı döndü ama uygulama kurulmamış olabilir | Aynı hata, envanterde kayıt yok |
| Algılama eski sürümü de "kurulu" sayıyor | Başarılı görünen cihazda envanterdeki sürüm hedeften eski |
| Paket bu sisteme uygun değil (mimari) | Gereksinim karşılanmadı, paket ve cihaz mimarisi farklı |
| İşletim sistemi paketin en düşük sürümünün altında | Gereksinim karşılanmadı, işletim sistemi eski |
| Başka bir kurulum sürüyordu | MSI 1618 ve benzerleri (sonraki değerlendirmede yeniden denenir) |
| Disk / istemci önbelleği dolu, disk alanı yetersiz | Disk hataları ya da sistem sürücüsünde az boş alan |
| İçerik dağıtım noktasında bulunamadı | İçerik hataları ya da uzun süre "içerik bekleniyor" |
| Zaman aşımı / iptal; komut satırı geçersiz | ConfigMgr zaman aşımı ve komut satırı hataları |
| Bakım penceresi, yeniden başlatma, oturum açma bekleniyor | Bu alt durumlar |
| Bağımlı uygulama kurulamadı; başka dağıtımla çakışma; eski sürüm kaldırılamadı | Bu alt durumlar |
| Cihaz eski revizyonu değerlendirdi | Cihazın değerlendirdiği revizyon güncel revizyondan eski |
| Cihaz uzun süredir iletişim kurmuyor / ilke henüz alınmadı | Sonucu olmayan cihazlar |
| İmza sertifikası güvenilir değil; paket özeti uyuşmuyor | Güven ve bütünlük hataları |
| Kaldırıcı sessiz çalışmadı (yanıt bekledi); kaldırma sonrası kayıt duruyor; kaldırma süresi doldu; kaldırma şablonu çözülemedi | Easy2Patch dağıtım aracının kaldırma çıkış kodları `19301`–`19304` (Intune `0x80074B65`–`0x80074B68`); ayrıntı: [Kaldırma tamamlanmıyor](../sorun-giderme/yayin-basarisiz.md#kaldırma-tamamlanmıyor) |

Hiçbir kural tutmazsa hata kodunun sözlükteki anlamı gösterilir.

## Veri ve tazelik

- **SCCM:** SCCM site veritabanından okunur (dağıtım sonuçları, koleksiyon üyeleri, donanım ve yazılım envanteri). Mimari, işletim sistemi, boş alan ve envanter sürümü yalnız sorunlu ya da şüpheli cihazlar için okunur.
- **SCCM kaldırma dağıtımları:** ürünün kaldırma (Uninstall) dağıtımlarından yalnız hata alan cihazlar listelenir ve **Hata** sayılır; başarılı, süren ya da sonucu olmayan kaldırma hedefi sayılara girmez (kaldırılmış cihaz "kurulu" görünmesin). Koleksiyon seçicide bu koleksiyonların eylemi kaldırmadır. Cihaz ürünün bir kurulum dağıtımında başarılıysa en iyi durum geçerli olur: cihaz **Kurulu** sayılır ve kaldırma hatası o cihaz için görünmez.
- **Intune:** Easy2Patch veritabanındaki Intune anlık görüntüsünden okunur; sayfa Intune'a ayrıca bağlanmaz. Veri zamanı anlık görüntünün zamanıdır.
- Sayfa açıkken 30 saniyede bir sunucuya sorar (sekme arka plandayken durur). Sunucu kaynağı aynı ürün için en çok dakikada bir yeniden okur ve sonucu bütün kullanıcılarla paylaşır; yeniden okuma sürerken son okunan veri gösterilir. Yani gösterilen veri birkaç dakikaya kadar eski olabilir; ne zaman okunduğu **Veri zamanı**'nda yazar. Ek bilgiler (mimari, işletim sistemi, boş alan, envanter sürümü) 5 dakika tutulur. Kimse bakmadığında sunucu kaynağı okumaz.
- Sayfa açılırken son bilinen durum ("Son bilinen durum" işaretiyle) hemen gösterilir; yeni veri gelene kadar sıfır ya da varsayılan bir değer gösterilmez.
- **CSV indir:** ekranda seçili görünümün cihazları — seçili sekme / kategori, koleksiyon, neden ve arama süzgeçleriyle (en çok 50.000 satır). Bütün cihazlar için önce süzgeçleri temizleyin.

## Gereksinimler

- SCCM: Easy2Patch'in SCCM veritabanına bağlandığı hesabın `CM_<kod>` üzerinde **`db_datareader`** izni (raporlarla aynı izin; bkz. [Gereksinimler ve izinler](../kurulum/gereksinimler-ve-izinler.md)). Kullanılan görünümler: `v_ApplicationAssignment`, `v_CIAssignment` (dağıtım saatlerinin UTC mi yerel saat mi olduğu), `vAppDeploymentResultsPerClient`, `vAppDeploymentErrorAssetDetails`, `vAppDeploymentAssetDetails`, `v_FullCollectionMembership`, `v_R_System`, `v_CH_ClientSummary`, `v_CombinedDeviceResources`, `v_GS_COMPUTER_SYSTEM`, `v_GS_OPERATING_SYSTEM`, `v_GS_LOGICAL_DISK`, `v_GS_INSTALLED_SOFTWARE`. Yerel saatle tanımlanmış dağıtımlarda son tarih Easy2Patch sunucusunun saat dilimine göre çevrilir. İzin yoksa sayfa kırmızı "kaynak okunamıyor" uyarısını gösterir ve olay **3086** (Dağıtım durumu okunamadı) yazılır; teknik hata ayrıntısı ekranda değil olayın içindedir.
- Intune: Intune anlık görüntüsünün toplanıyor olması (Intune bağlantısı yapılandırılmış). Anlık görüntü 24 saatten eskiyse veri zamanı sarı görünür.
- İstemci mimarisi, işletim sistemi ve disk bilgisi için SCCM donanım envanteri, envanter sürümü için yazılım envanteri açık olmalıdır; kapalıysa bu değerlere dayanan nedenler gösterilmez.
