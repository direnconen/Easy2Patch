# Görevler

[English](../../docs-en/kayitlar/gorevler.md)

**Kayıtlar › Görevler** sekmesi Easy2Patch servisinin yürüttüğü zamanlanmış görevleri ve her görevin çalışma geçmişini gösterir.

![Kayıtlar sayfasının Görevler sekmesi](../.gitbook/assets/kayitlar-gorevler.png)

## Servis durumu

Sekmenin üstünde **Servis** durumu yazar: **Çalışıyor**, **Durduruldu** veya **Bilinmiyor**. Servis durmuşsa zamanlanmış yayınlar ve görevler çalışmaz ([Easy2Patch servisinin durumu](../sorun-giderme/servis-durumu.md)).

## Görev listesi

| Sütun | Anlamı |
|---|---|
| **Görev** | Görevin adı. Devre dışı görevler **Devre dışı** etiketi taşır. |
| **Durum** | Son çalışmanın sonucu: **Başarılı**, **Başarısız**, **Çalışıyor**, **Sırada**, **Planlandı**, **İptal edildi**, **Atlandı**. |
| **Tekrar** | Görevin ne sıklıkla çalıştığı (ör. "Her 3 saatte", "Her gün 02:00"). Kanal planlarının görevleri planın özetini gösterir (ör. "Her ayın 3. çarşambası 03:00", "Her ayın 2. salısından 1 gün sonra 03:00"). |
| **Son çalışma** / **Sonraki çalışma** | Zamanlar sizin saatinizle gösterilir. |
| **Süre** | Son çalışmanın süresi. |

## Görevler ve varsayılan zamanları

| Görev | Varsayılan | Ne yapar |
|---|---|---|
| **Zamanlanmış yayın — Uygulamalar (SCCM)** | Kanal planına göre (varsayılan kapalı, 03:00) | Kanal planındaki ürünleri SCCM'e yayınlar / dağıtır. |
| **Zamanlanmış yayın — Güncellemeler (WSUS)** | Kanal planına göre | Kanal planındaki güncellemeleri WSUS'a yayınlar. |
| **Zamanlanmış yayın — Intune Uygulamaları** | Kanal planına göre | Kanal planındaki uygulamaları Intune'a yayınlar / atar. |
| **Zamanlanmış yayın — Intune Güncellemeleri** | Kanal planına göre | Kanal planındaki güncellemeleri Intune'a yayınlar / atar. |
| **Zamanlanmış yayın — Store uygulamaları** | Yeni kurulumda kapalı (açılınca her gün 03:30); yükseltmede Store yöntemi olan açık bir kanal planının zamanlamasıyla açılır | Store planındaki yöntemleri kendi kanallarına (Uygulamalar (SCCM), Intune Uygulamaları, Intune Güncellemeleri) yayınlar. Kanal meşgulse kanal boşalınca o kanal için bir kez daha çalışır. Store lisansı gerekir ([ayrıntı](../yazilim-yonetimi/store-uygulamalari.md#hangi-çalışma-yayınlar)). |
| **Envanter anlık görüntüsü** | 3 saatte bir | SCCM, WSUS ve Intune envanterini yeniler; sonunda risk ölçümü alır (panelin açık kapatma eğilimi). |
| **Ürün istatistikleri (kurulu/gerekli)** | Envanterden hemen sonra | Ürün başına kurulu cihaz sayılarını ve dağıtım durumlarını hesaplar (yalnız lisanslı kanallar). |
| **Katalog eşitleme** | Her gün 03:00 (**Ayarlar › Zamanlama** sayfasındaki **Katalog eşitleme** kartından değiştirilir) | Lisans sunucusunda yeni katalog sürümü varsa indirip içe aktarır; sürüm aynıysa indirme yapmaz. Geçersiz lisansta çalışmaz; Free lisansta yalnız ücretsiz ürünler eşitlenir. Başarısız olursa 30 dakika sonra yeniden denenir (günde en çok 3 kez). |
| **CVE tabanlı otomatik yayın** | Yeni kurulumda kapalı; açılınca 6 saatte bir ve CVE değerlendirmesinden hemen sonra | CVE kuralına uyan ürünleri seçili kanallara yayınlar (Advanced, Enterprise ve Demo; kural kapalıysa ya da kullanılabilir envanter yoksa "Atlandı" ve nedeni, ör. Bağımsız WSUS kipi, SCCM bağlantısı tanımlı değil, SCCM envanteri henüz alınmadı). Ayrıntı: [CVE tabanlı otomatik yayın](../ayarlar/dagitim-ayarlari/cve-tabanli-otomatik-yayin.md#zamanlama-ve-koşu-cveautopublish). Eski **Defender taraması** görevi kaldırıldı; eski zamanlama satırı yok sayılır ve listelerde görünmez. |
| **Güvenlik bülteni eşitleme** | Saatte bir uyanır; asıl sıklık **Ayarlar › Entegrasyonlar › Güvenlik kaynakları** eşitleme aralığıdır (varsayılan 6 saat) | Güvenlik bülteni kaynaklarını vekil ayarıyla çeker ve yerel bülten deposuna yazar; eşitleme kapalıysa atlanır. **Varsayılanlar (yeni kurulum):** eşitleme açık gelir. Uygulama her açıldığında bülten deposu **boşsa** eşitleme 6 saatlik aralık beklenmeden hemen sıraya alınır (açılıştan yaklaşık bir dakika sonra, açılış başına en çok bir kez; iş zaten sırada ya da çalışıyorsa ikinci istek yazılmaz). Eşitlemeyi ayardan ya da bu sayfadan kapattıysanız bu istek de yapılmaz; depo doluysa zamanlama aynen sürer. |
| **Haftalık özet anlık görüntüsü** | Her gün 06:00 | Biten haftanın Haftalık özetini kayda alır; hafta bittikten sonraki 7 gün boyunca her gün yeniden hesaplayıp geç gelen katalog kalemlerini ekler, sonra kesinleştirir. Haftalık bildirim yalnız ilk yazımda gider. Ayrıntı: [Haftalık özet](../panel/haftalik-ozet.md). |
| **Saklama temizliği** | Her gün 02:00 | Eski görev çalışmalarını, yayın biletlerini ve rapor önbelleğini saklama kurallarına göre budar. |
| **Denetim kaydı mühürleme** | Saatte bir | Denetim kayıt zincirini zaman damgasıyla mühürler. |
| **Zaman damgası sunucu kontrolü** | 6 saatte bir | Zaman damgası sunucularının erişilebilirliğini ve gecikmesini denetler. |
| **Rapor önbelleği ısıtma** | Saatte bir | Ağır raporları varsayılan parametrelerle önceden çalıştırır; raporlar daha hızlı açılır. Her turun başında raporların kaynak veri sürümünü bir kez denetler, sonra yalnız verisi değişen raporları yeniden hesaplar; aynı turda denetim tekrarlanmaz. |
| **Rapor zamanlamaları** | Varsayılan kapalı | Zamanı gelen rapor zamanlamalarını çalıştırır. Varsayılan kurulumda zamanlanmış raporları web uygulaması çalıştırdığı için bu görev kapalıdır. |
| **Kurulu sürümlerin CVE değerlendirmesi** | 6 saatte bir | Kurulu sürümlerin CVE ve KEV durumunu katalog kaynağındaki CVE sürüm aralıklarına göre hesaplar (ayrı ayar gerekmez). Katalog paket modundaysa ya da katalog kaynağı bağlantısı yoksa, KEV listesi güncelse ürün hattı düzeyinde (yaklaşık) hesaplar; KEV listesi de yoksa atlanır. KEV listesi değiştiğinde ayrıca bir kez çalışır. |
| **Aktif sömürülen açıklar listesi (KEV)** | Her gün 05:30 | CISA'nın KEV listesini `www.cisa.gov` adresinden vekil ayarıyla indirir (değişmediyse indirmez). Erişilemezse görev "başarısız" sayılmaz; hata serisi başına bir uyarı olayı yazılır. Son başarılı indirme 7 günden eskiyse KEV bilgisi ekranlarda gösterilmez. Bkz. [Erişilmesi gereken adresler](../kurulum/erisilmesi-gereken-adresler.md#cisa-kev-listesi-wwwcisagov). |
| **Zamanlayıcı sağlık kontrolü** | Dakikada bir | Zamanlayıcının canlı olduğunu doğrular. |

## Görev işlemleri

Zamanlama ayarlarını değiştirme yetkiniz varsa bir görevin satırından:

* **Şimdi çalıştır** — görevi beklemeden çalıştırır ("… başlatıldı"); kanal yayın görevlerinde (ör. *Uygulama yayını*) o kanalın **yazma** izni de gerekir, izin yoksa düğme görünmez,
* **İptal et** — çalışan görevi iptal eder,
* **Çalışma geçmişi** — görevin önceki çalışmalarını, başlangıç / bitiş zamanlarını, sürelerini, durumlarını ve iletilerini gösterir.

## Aynı görev zaten çalışıyorsa

Bir görev çalışırken aynı görev için gelen yeni tetik (zamanı gelen çalışma, zincirleme tetik ya da **Şimdi çalıştır**) sıraya alınmaz, **atlanır**:

* Çalışma geçmişinde **Atlandı** durumunda, "Zaten çalışıyor: …" iletili bir satır görünür. Bu bir hata değildir; uyarı postası gönderilmez ve zamanlayıcı izleyicisi görevi "vadesi geçti" saymaz.
* Tetik, süren çalışma başladıktan **sonra** geldiyse görev, süren çalışma bitince **bir kez daha** çalışır (birden çok tetik gelse de tek kez). Böylece arada değişen veri kaybolmaz ve bekleyen çalışmalar birikmez. Kaynak verisi değişmeyen raporlar ve yayınlar bu ek çalışmada yeniden hesaplanmaz.
* Tetik, süren çalışma başlamadan önce gelmişse süren çalışma o isteği de kapsar; ek çalışma yapılmaz.
* **Şimdi çalıştır** ile atlanan istekte ekranda "zaten çalışıyor; süren çalışma bitince bir kez daha çalışacak" bildirimi görünür.

Ağır görevler (envanter, istatistik, katalog eşitlemesi, CVE değerlendirmesi, ortam skoru, rapor önbelleği ısıtma, panel yama uyumu satırları) bir kanalda yayın sürerken (en çok 2 saat) ve uygulama açıldıktan sonraki ilk birkaç dakikada bekletilir. Bekletme bitince bekleyen görevler topluca değil **tek tek** başlar: biri bitmeden sıradaki başlamaz (en uzun bekleyen önce).

## Görev yarıda kalırsa

* Uygulama havuzu geri dönüştürülürken ya da Easy2Patch servisi durdurulurken çalışan zamanlanmış görev **İptal edildi** ("Zamanlayıcı durduruldu.") olarak kapanır. Süreç kapanış süresi içinde bitmeyip sonlandırılırsa çalışma bir sonraki açılışta **Başarısız** ("Zamanlayıcı yeniden başlatıldı; çalışma kesildi.") olarak kapatılır.
* Her iki durumda görev hemen yeniden planlanır ve yeni süreç açılınca bir kez daha çalışır; ağır görevler açılıştan sonraki birkaç dakikalık beklemeden sonra başlar. Olay: "Kesilen görev yeniden planlandı" (1357). Aynı görev için günde en çok iki kez yapılır; sonra görev bir sonraki planlı zamanında çalışır.
* Zamanlanmış yayın görevleri ve CVE tabanlı otomatik yayın yeniden planlanmaz; bunlarda en çok 60 dakika gecikmeyle çalıştırılma kuralı geçerlidir. Elle başlatılan (**Şimdi çalıştır**) çalışmalar da yeniden planlanmaz.
* Yeniden çalışan katalog eşitlemesi ya da CVE değerlendirmesi başarıyla bitince ardından çalışan yayınlar, ilk yarıda kalan çalışmanın başlangıcından en çok 60 dakika sonraya kadar başlatılır; daha geç kalındıysa yayının çalışma geçmişine **Kaçırıldı** yazılır ve yayın sonraki planlı çalışmada yapılır.
* Bu davranış **Ayarlar › Zamanlama** sayfasındaki **Katalog eşitleme** kartında bulunan **Yeniden çalışan eşitlemeden sonra yayınla** anahtarıyla yönetilir (varsayılan: açık). Anahtar kapalıysa yeniden çalışmadan sonra katalog sonrası yayınlar ve CVE değerlendirmesinden sonraki otomatik yayın hiç başlatılmaz; katalog yine güncellenir, yayının çalışma geçmişine **Kaçırıldı** yazılır ("Görev çalışması kaçırıldı", 3353) ve yayın sonraki planlı çalışmada yapılır. Yeniden çalışma olmayan eşitlemeler bu anahtardan etkilenmez. Anahtarı değiştirmek için zamanlama ayarlarını değiştirme yetkisi gerekir; değişiklik denetim kaydına yazılır.

Kanal planlarının saatleri ve servis denetimi (başlat / durdur / yeniden başlat) **Ayarlar › Zamanlama** sayfasından yönetilir ([Zamanlama](../ayarlar/zamanlama.md)).
