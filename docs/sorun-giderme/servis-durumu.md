# Easy2Patch servisinin durumu

[English](../../docs-en/sorun-giderme/servis-durumu.md)

Zamanlanmış yayınlar, katalog eşitleme, envanter güncellemesi, CVE tabanlı otomatik yayın, denetim mühürleme ve diğer arka plan işleri **zamanlayıcı** (Easy2Patch servisi) tarafından yürütülür. Easy2Patch 4.1.12 ve sonrasında zamanlayıcı web uygulamasının içinde çalışır ve IIS sitesiyle birlikte başlar; ayrı bir Windows servisi yoktur. Zamanlayıcı durmuşsa web arayüzü çalışmaya devam eder ama bu işler yapılmaz.

## Servisin durumunu nereden görürüm?

| Yer | Ne gösterir |
|---|---|
| **Ayarlar › Zamanlama › Servis** kartı | **Çalışıyor** / **Durduruldu** / **Bilinmiyor**, sürüm, sunucu, çalışma başlangıcı, **Son sinyal**, çalışan görev sayısı, son çalışan görevler ([Zamanlama](../ayarlar/zamanlama.md)). |
| **Kayıtlar › Görevler** sekmesi | Servis durumu ve görevlerin son çalışmaları ([Görevler](../kayitlar/gorevler.md)). |
| **Hakkında › Bileşenler** | **Zamanlayıcı** satırı: **Çalışıyor**, **Yanıt vermiyor**, **Durdu**; servis sürümü web uygulamasından farklıysa **Sürüm farklı**. |
| `https://<Easy2Patch adresi>/api/v2/health/worker` | Zamanlayıcı son 90 saniye içinde sinyal göndermişse başarılı; göndermemişse HTTP 503. |

## Servis durmuş

Zamanlayıcı web uygulamasıyla başladığı için ayrı bir servis başlatmanız gerekmez; önce web uygulamasının çalıştığından emin olun.

1. **Ayarlar › Zamanlama › Servis** kartında **Başlat**'a tıklayın (zamanlama değiştirme yetkisi gerekir).
2. Düğme işe yaramıyorsa IIS'te `Easy2Patch` uygulama havuzunun ve sitenin çalıştığını kontrol edin. Havuzun **AlwaysRunning**, boşta kalma **0**, düzenli geri dönüşüm **kapalı** ve uygulamada **ön yükleme** açık olmalıdır; Windows özelliği **Application Initialization** kurulu olmalıdır. Denetim ve düzeltme betikleri: [Kurulum ön koşulları — PowerShell betikleri](../kurulum/on-kosullar-powershell.md).
3. Eski bir kurulumdan kalan `Easy2PatchWorker` servisi çalışıyorsa durdurun ve devre dışı bırakın; aynı işlerin iki yerde çalışmaya çalışması sorun çıkarır (betik: aynı sayfanın 6. bölümü).
4. Hâlâ çalışmıyorsa:
   * Olay Görüntüleyicisi'nde **Uygulamalar ve Hizmet Günlükleri › Easy2Patch** (kayıtlı değilse **Uygulama**) günlüğüne bakın.
   * Arayüzde veritabanı durum ekranı görünüyorsa ya da olay 6488 yazıldıysa zamanlanmış işler veritabanı yanıt verene kadar başlamaz: [Veritabanı yanıt vermiyor](veritabani-yanit-vermiyor.md).
   * `Logs` klasöründeki `Easy2Patch.Exceptions.log` ve zamanlayıcı günlüklerini (`Easy2Patch.Worker.*.log`) inceleyin.

## Zamanlayıcı çalışıyor ama "Yanıt vermiyor"

* Zamanlayıcı sinyallerini web uygulamasına ayar dosyasındaki adres üzerinden gönderir. Bu adresin sertifikadaki adla eşleştiğinden ve sunucunun kendi kendine bu adla ulaşabildiğinden emin olun (sunucu sertifikasının kökü sunucuda güvenilir olmalıdır).
* Uygulama havuzu geri dönüştürülmüş ya da boşta kapanmış olabilir: **AlwaysRunning**, boşta kalma **0** ve ön yükleme ayarlarını yukarıdaki sayfadaki denetim betiğiyle kontrol edin.
* **Yeniden başlat** ile zamanlayıcıyı yeniden başlatın.

## Katalog eşitlemesi kesiliyor ya da tamamlanmıyor

Uygulama havuzu geri dönüştürüldüğünde (ya da durdurulduğunda) süren katalog eşitlemesi yarıda kesilir. Bu yüzden havuzun zamanlı geri dönüşüm saati (Specific Times) **katalog eşitleme penceresinin dışında** olmalıdır. Pencere, Zamanlama ekranındaki **Katalog eşitleme** kartındaki saatten başlar ve işin en uzun süresi (3 saat) kadar sürer; varsayılan plan 03:00 için pencere 03:00–06:00'dır (gece yarısını aşan pencere de sayılır).

* **Ayarlar › Zamanlama › Servis** kartındaki IIS denetimi geri dönüşüm saatini bu pencereye göre değerlendirir. Saat penceredeyse uyarı listesinde "katalog eşitleme penceresinde" satırı ve düzeltme komutu görünür (olay 3305). Düzeltme: `E2P-IIS-Hardening.ps1 -Apply -RecycleAt <pencere dışında bir saat> -CatalogAt <plan saati> -CatalogHours <süre>` ([Kurulum ön koşulları — PowerShell betikleri](../kurulum/on-kosullar-powershell.md)).
* Aynı denetim web bahçesini (**Maximum Worker Processes** 1'den büyük) uyarı olarak; **Idle Time-out Action = Suspend** ve **Disable Overlapped Recycle = False** ayarlarını bilgi notu olarak gösterir.
* Katalog eşitlemesi uygulama kapanışında kesildiğinde olay **5302** (görev başarısız) nedeniyle birlikte günde bir kez yazılır; "Görev başarısız" uyarı kuralı bu olayla tetiklenir.
* Katalog eşitlemesi etkin olduğu hâlde planına göre beklenen süre içinde (günlük planda 26 saat) tamamlanan ya da atlanan çalışması yoksa olay **3306** günde bir kez yazılır.
* Giriş bilgi ekranı, otomatik eşitleme açıkken son çalışma iptal edildiyse ya da kesildiyse ya da son başarılı eşitleme 26 saatten eskiyse "Son katalog güncellemesi başarısız" satırını gösterir.

IIS ayarlarının okunabilmesi için uygulama havuzu kimliğinin havuzun yapılandırma dosyasını okuyabilmesi gerekir; okuyamazsa kart ayarları elle denetlenecek olarak listeler ve geri dönüşüm saati değerlendirilmez.

## Sürüm farklı

**Hakkında** sayfasında "Sürüm farklı" uyarısı, zamanlayıcının yükseltmeden sonra yeniden başlatılmadığını ya da eski bir servis olarak (eski bir klasörden) çalıştığını gösterir. Eski `Easy2PatchWorker` servisini durdurup devre dışı bırakın, uygulama havuzunu yeniden başlatın ([Site klasörü, IIS ve Easy2Patch servisi](../kurulum/site-klasoru-ve-iis.md)).

## Servisi durdurmanız gerekirse

Bakım veya güncelleme için servisi durdurmanız gerekiyorsa **Durdur**'u kullanın: "Servis durdurulursa zamanlanmış yayınlar ve görevler servis yeniden başlatılana kadar çalışmaz." Sürmekte olan görevler yarıda kalabilir; mümkünse kanal kilidi olmadığı bir zamanı seçin.

"Servis durduruldu" ve "Zamanlayıcı yanıt vermiyor" hazır uyarı kurallarıyla bu durumlardan otomatik haberdar olabilirsiniz ([Uyarı kuralları](../ayarlar/uyarilar/uyari-kurallari.md)).
