# Zamanlama

[English](../../docs-en/ayarlar/zamanlama.md)

**Ayarlar › Zamanlama** sayfası dört kanalın zamanlanmış yayın planlarını yan yana, Easy2Patch servisinin yürüttüğü zamanlanmış görevleri ve servisin durumunu tek ekranda gösterir. Her kanalın kendi planı vardır; bir kanalın planı veya elle yayını diğerlerini etkilemez.

![Zamanlama sayfası](../.gitbook/assets/ayarlar-zamanlama.png)

> [!NOTE]
> Plan saatleri **sunucunun saat dilimine** göredir (sayfanın üstünde yazar); son ve sonraki çalışma zamanları sizin bilgisayarınızın saatiyle gösterilir.

## Kanal planları

> [!NOTE]
> **Varsayılanlar (yeni kurulum):** dört kanalın zamanlanmış yayın planı da **kapalı** gelir (SCCM uygulamaları, WSUS güncellemeleri, Intune uygulamaları, Intune güncellemeleri); plan kartındaki **Zamanlamayı etkinleştir** anahtarını siz açarsınız. **CVE tabanlı otomatik yayın** kartının zamanlaması da kapalı gelir. Store planının zamanlaması (**Zamanlanmış yayın — Store uygulamaları**) da yeni kurulumda kapalı gelir. Veri işleri ise açık gelir: kurulu sürümlerin CVE değerlendirmesi, aktif sömürülen açıklar listesi (KEV), güvenlik bülteni ve envanter. **Katalog eşitlemesi** ise **açık** gelir ve her gün **03:00**'te (sunucu saatiyle) çalışır. Yükseltmede daha önce kaydettiğiniz planlara ve katalog eşitleme zamanına dokunulmaz.

Lisansınızın kapsadığı her kanal için bir plan kartı bulunur: **Uygulamalar (SCCM)**, **Güncellemeler (WSUS)**, **Intune Uygulamaları**, **Intune Güncellemeleri**. Kartta:

| Öğe | Açıklama |
|---|---|
| **N ürün planda** | Kanal planındaki ürün sayısı. Kanalda yayın sürüyorsa **Yayın sürüyor** etiketi. |
| **Zamanlamayı etkinleştir** anahtarı | Açıkken plan seçilen tekrara göre çalışır ve plandaki ürünler yayınlanır. Kapalıyken plan çalışmaz; elle yayın bundan etkilenmez. Varsayılan kapalı. |
| **Katalog eşitlemesinden sonra çalış** anahtarı | Açıkken kanalın kendi saati kullanılmaz; kanal, katalog eşitlemesi bitince sırayla çalışır (WSUS → SCCM → Intune Güncellemeler → Intune Uygulamalar). Kanal sayfasındaki **Planı düzenle** penceresiyle aynı bileşendir: anahtar, kapalıyken tekrar / saat alanları ve doğrulama kuralları iki yerde aynıdır, birinde kaydedilen değişiklik ötekinde yenilemeden görünür ([ayrıntı](../yazilim-yonetimi/zamanlanmis-plan.md#katalog-eşitlemesinden-sonra)). |
| **Tekrar** | **Saatlik** (**Kaç saatte bir**, 1–23), **Günlük**, **Haftalık** (**Günler**; en az bir gün) veya **Aylık** (**Ayın günü**, 1–31). Varsayılan: her gün 03:00. Aylık planda gün, ayın tarihi yerine ayın belirli bir haftanın günü olarak da seçilebilir (aşağıdaki **Aylık tekrar** bölümü). |
| **Saat** | Çalışma saati (SS:dd, 24 saat). |
| Özet satırı | Ayarların altında planın ne zaman çalışacağı tek cümleyle yazar (ör. "Her gün 03:00", "Her ayın 3. çarşambası 03:00"). Aynı metin kanal sayfasındaki plan şeridinde ve zamanlanmış görevler listesinde de görünür. |
| **Sonraki çalışma** | Planın bir sonraki çalışma zamanı; plan kapalıysa **Plan kapalı**. Ayarı değiştirdiğinizde hemen yeniden hesaplanır. **Katalog eşitlemesinden sonra** kipinde bu, katalog eşitlemesinin başlangıç saatidir; yayın eşitleme bitince başlar. Kanal sayfasındaki plan şeridi aynı zamanı gösterir. |
| **Son çalışma** | Planın son çalışma zamanı ve sonucu (**Başarılı**, **Başarısız** …). |
| **Kaydet** | Plan değişikliklerini kaydeder. |
| **Şimdi çalıştır** | Planı hemen çalıştırır: "'…' planı hemen çalışacak; kapsamdaki N ürün yayınlanır." Kanal kilitliyken görünmez. Yalnız **zamanlama yazma** iznine ek olarak o kanalın **yazma** iznine de sahip rollerde görünür (ör. yalnız güncelleme kanalını yönetebilen bir rol uygulama planını tetikleyemez). |
| **Plandaki ürünler** | Kanal sayfasını **Zamanlanmış** ürünlere süzülmüş olarak açar. |

### Aylık tekrar

**Tekrar** alanında **Aylık** seçildiğinde planın ayın hangi günü çalışacağını iki yoldan biriyle belirlersiniz:

| Seçenek | Alanlar | Örnek özet |
|---|---|---|
| **Ayın günü** | **Ayın günü** (1–31) ve **Saat**. | Her ayın 15. günü 03:00 |
| **Haftanın günü** | **Sıra** (**1.**, **2.**, **3.**, **4.** veya **Son**), **Gün** (Pazartesi … Pazar), isteğe bağlı **Gün kaydırma** (0–30) ve **Saat**. | Her ayın 3. çarşambası 03:00 |

* **Ayın günü** seçeneğinde 29, 30 veya 31 seçerseniz bu günü olmayan aylar atlanır; plan o ay çalışmaz. Örneğin 31 seçili bir plan 30 gün çeken aylarda ve şubatta çalışmaz.
* **Son**, seçilen günün o aydaki son tekrarıdır: ayda o günden dört tane de olsa beş tane de olsa plan sonuncusunda çalışır (ör. ayın son cuması).
* **Gün kaydırma**, çalışmayı seçilen günden belirttiğiniz sayıda gün sonraya alır; 0 seçilen günün kendisidir. Kaydırma ayın sonunu aşarsa çalışma sonraki aya geçer. Örneğin **Son**, **Cuma** ve **Gün kaydırma** 3 seçildiğinde Ekim 2026'nın son cuması 30 Ekim olduğu için o ayın çalışması 2 Kasım pazartesi günü yapılır.

Örnekler:

| Ayarlar | Özet satırı | Ne zaman çalışır |
|---|---|---|
| **Sıra** 3., **Gün** Çarşamba, **Saat** 03:00 | Her ayın 3. çarşambası 03:00 | Her ayın üçüncü çarşambası saat 03:00'te. |
| **Sıra** Son, **Gün** Cuma, **Saat** 22:00 | Her ayın son cuması 22:00 | Her ayın son cuması saat 22:00'de; ayda beş cuma varsa beşincisinde. |
| **Sıra** 2., **Gün** Salı, **Gün kaydırma** 1, **Saat** 03:00 | Her ayın 2. salısından 1 gün sonra 03:00 | Ayın ikinci salısının ertesi günü (çarşamba) saat 03:00'te. Microsoft aylık güvenlik güncellemelerini her ayın ikinci salısı yayımlar; bu ayarla yayınlarınızı o günün ertesine planlayabilirsiniz. |

**Sonraki çalışma** seçtiğiniz ayara göre hesaplanan tarihi gösterir. Plan sunucu saat dilimine göre çalışır; sonraki çalışma zamanı sizin saatinizle gösterilir.

Aynı planı kanal sayfasındaki plan şeridinden (**Planı düzenle**) de aynı şekilde düzenleyebilirsiniz; iki ekran aynı kaydı yazar ([Zamanlanmış plan](../yazilim-yonetimi/zamanlanmis-plan.md#katalog-eşitlemesinden-sonra)).

## Katalog eşitleme kartı

Kart, katalog eşitlemesinin zamanlamasını ve son durumunu gösterir. Store Uygulamaları kataloğu da bu eşitlemeyle, aynı zamanlamayla indirilir; ayrı bir Store görevi yoktur ([Store Uygulamaları](../yazilim-yonetimi/store-uygulamalari.md#store-kataloğu)).

| Alan | Açıklama |
|---|---|
| **Katalog sürümü** | Bu sunucudaki klasik katalogun sürümü. |
| **Store kataloğu** | Store Uygulamaları kataloğunun sürümü ve içindeki uygulama sayısı. Lisansınızda Store Uygulamaları yoksa ya da henüz Store kataloğu alınmadıysa satır görünmez. |

**Kataloğu şimdi eşitle** düğmesi onay sorduktan sonra katalog eşitlemesini sıraya alır: "Katalog eşitlemesi sıraya alındı". Servis duruyorsa "… servis çalıştığında yapılacak", eşitleme zaten sürüyorsa "… süren eşitleme bitince bir kez daha çalışacak" yazar. Eşitleme sürerken kart yüzdeyi ve o anki adımı gösterir (ör. "Katalog eşitleniyor · %38 · Güncelleme paketi boyutları okunuyor"); katalog zaten güncelse paket indirilmez ve eşitleme birkaç saniyede biter ([Katalog eşitleme sorunları](../sorun-giderme/katalog-esitleme.md#katalog-güncelse-paket-indirilmez)).

## CVE tabanlı otomatik yayın kartı

Advanced, Enterprise ve Demo lisansında beşinci kart **CVE tabanlı otomatik yayın** görevini (`cve.autopublish`) gösterir ([kuralın sayfası](dagitim-ayarlari/cve-tabanli-otomatik-yayin.md)). Kartın zamanlaması yeni kurulumda kapalı gelir; aşağıdaki koşu saatleri zamanlama açıkken geçerlidir. Kart, kanal kartlarıyla aynı tekrar düzenleyicisini kullanır. Saatlik tekrarda koşu saatleri **sunucu saatiyle 00:00'dan** sayılır (6 saatte bir: 00:00, 06:00, 12:00, 18:00); kural ayrıca her başarılı kurulu sürüm değerlendirmesinden (`cve.evaluate`) sonra, evaluate bittiği anda bir kez daha çalışır (varsayılan zamanlamalarda saat dilimi başına normalde iki koşu; ikincisi çoğunlukla yeni bir şey bulmaz). Kartta:

- **Kuralın durumu** başlığın yanında etiket olarak görünür: **Kapalı**, **Duraklatıldı**, **Kuru koşu** ya da **Yayında**. Görevin zamanlama anahtarı kuralın anahtarı değildir: görev açık olsa da kural kapalıysa ya da duraklatılmışsa koşu atlanır.
- **Sonraki çalışma** yanında uygun olduğunda **— atlanacak (kural kapalı)**, **— atlanacak (kural duraklatıldı)** ya da kural yayında ve onaydan sonra henüz gerçek koşu olmadıysa **— ilk gerçek yayın** yazar.
- **Son çalışma** bitmiş bir kuru koşu için **Başarılı** yerine **Tamamlandı (kuru koşu)** der.
- **Son koşu (geçmiş)** bölümü görevin son koşusu değişince kendiliğinden yenilenir (liste 30 saniyede bir okunur). Atlanan, kaçırılan ya da başarısız saatler görevin durumu ve mesajıyla görünür.
- **Şimdi çalıştır** görevi hemen sıraya alır (zamanlama yazma + kuralın yazma izni).

## Store planı

Store lisansında görev listesinde **Zamanlanmış yayın — Store uygulamaları** satırı (`store.publish`) bulunur. Bu, Store planının kendi zamanlamasıdır. Plandaki Store yöntemlerini kendi kanallarına gönderir: SCCM yöntemleri **Uygulamalar (SCCM)** kanalına, **Intune · Kur** **Intune Uygulamaları** kanalına, **Intune · Güncelle** **Intune Güncellemeleri** kanalına. Kanal planlarının zamanlaması ve **Zamanlamayı etkinleştir** anahtarı Store yöntemlerini etkilemez.

* **Açma, düzenleme, şimdi çalıştırma:** **Yazılım Yönetimi › Store Uygulamaları** sayfasındaki Store planı şeridinden yapılır ([ayrıntı](../yazilim-yonetimi/store-uygulamalari.md#store-planı-şeridi)). Şerit, kanal sayfalarındaki zamanlanmış yayın şeridiyle aynıdır. Store planının "katalog eşitlemesinden sonra" kipi ve dakikalık tekrarı yoktur.
* **Yeni kurulum:** Zamanlama kapalı gelir.
* **Yükseltme:** Store yöntemi olan açık bir kanal planı varsa zamanlama o planın zamanlamasıyla açılır. Böyle birden çok plan varsa en erken çalışanınki alınır. Katalog eşitlemesinden sonra çalışan bir plan için katalog eşitlemesinin zamanlaması 30 dakika sonraya alınarak kullanılır; saat gece yarısını geçerse ertesi güne kayar (ayrıntı: [Store Uygulamaları](../yazilim-yonetimi/store-uygulamalari.md#hangi-çalışma-yayınlar)). Böyle bir plan yoksa zamanlama kapalı gelir. Sonraki açılışlarda kaydettiğiniz zamanlamaya dokunulmaz.
* **İzinler:** Zamanlamayı değiştirmek **zamanlama yazma** iznini ister. **Şimdi çalıştır** buna ek olarak Store yayın iznini ister.

## Zamanlanmış görevler

Sayfanın alt bölümündeki tablo Easy2Patch servisinin yürüttüğü görevleri listeler: **Görev**, **Tekrar**, **Son çalışma**, **Sonraki çalışma**, **Son durum** ve **Süre**. Devre dışı görevler **Pasif** etiketi taşır. Görevlerin listesi ve varsayılan zamanları [Görevler](../kayitlar/gorevler.md) sayfasındadır; görevleri hemen çalıştırmak veya iptal etmek **Kayıtlar › Görevler** sekmesinden yapılır.

**Uygulama kapalıyken geçen çalışmalar:** Güncelleme ya da IIS yeniden başlatması sırasında uygulama ve zamanlayıcısı kapalıdır. Bu sürede çalışma zamanı geçen görev açılışta gecikmesine göre bir kez geç çalıştırılır ya da (gecikme tekrar aralığının iki katını aştıysa) atlanıp sonraki zamana geçer. Katalog eşitlemesi açılışta geç çalıştırılmaz, sonraki zamanında eşitlenir. Yayın dışı görev geç de olsa çalıştıysa, en az saatte bir çalışan bir görevse ya da katalog eşitlemesiyse bu durum uyarı değildir: **Görev çalışması uygulama kapalıyken geçti** (1359) bilgi ayrıntı satırı yazılır ve işlem gerekmez. Şu durumlar **Görev çalışması kaçırıldı** (3353) uyarısı olarak kalır:

* yayın görevinin kaçırılması,
* daha uzun aralıklı bir görevin (ör. günlük görev ya da katalog eşitlemesi, gecikme tekrar aralığının iki katını aştığında) hiç çalışmadan atlanması,
* uygulama açıkken zamanlayıcının gecikmesi.

**Katalog eşitleme görevi kapalıysa** katalog kendiliğinden güncellenmez: **Katalog eşitleme** kartı **Kapalı** gösterir ve son katalog güncellemesinin tarihini yazar. Görev kapalıyken katalog 7 günden eskiyse günde bir uyarı olayı **3307** yazılır. Görevi **Ayarlar aktarımı** ile içe aktarılan bir dosya kapattıysa önizlemede "Katalog eşitleme görevi kapatılacak" uyarısı görünür ve içe aktarma sonrası olay **3308** yazılır; görevi bu sayfadan yeniden açabilirsiniz.

## Servis

**Servis** kartı Easy2Patch servisinin durumunu gösterir:

| Öğe | Açıklama |
|---|---|
| Durum | **Çalışıyor**, **Durduruldu** veya **Bilinmiyor**; yanında servis sürümü. |
| **Sunucu** | Servisin çalıştığı sunucu. |
| **Çalışma başlangıcı** | Servisin son başlatıldığı zaman. |
| **Son sinyal** | Servisin gönderdiği son "canlıyım" sinyali. |
| **Çalışan görev** | O anda çalışan görev sayısı. |
| **Son çalışan görevler** | En son çalışan görevler, zamanları ve süreleri. |

Zamanlama ayarlarını değiştirme yetkiniz varsa:

* **Başlat** — durmuş servisi başlatır ("Servis başlatıldı").
* **Durdur** — servisi durdurur. Onay penceresi uyarır: "Servis durdurulursa zamanlanmış yayınlar ve görevler servis yeniden başlatılana kadar çalışmaz."
* **Yeniden başlat** — servisi durdurup başlatır: "Servis durdurulup yeniden başlatılacak; sürmekte olan görevler yarıda kalabilir."

Servis bu sunucuda kurulu değilse ya da web uygulamasının servisi denetleme yetkisi yoksa "Servis bu sunucuda kurulu değil; buradan başlatılıp durdurulamaz." uyarısı görünür ve düğmeler gizlenir ([Easy2Patch servisinin durumu](../sorun-giderme/servis-durumu.md)).

## Kim değiştirebilir?

Planları ve servisi Administrator, Application Manager, Update Manager ve Intune Manager değiştirebilir; Read-Only görüntüler.
