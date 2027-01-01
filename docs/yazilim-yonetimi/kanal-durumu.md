# Kanal durumu nasıl okunur

[English](../../docs-en/yazilim-yonetimi/kanal-durumu.md)

Bir yazılım kanalı sayfasının (Uygulamalar (SCCM), Güncellemeler (WSUS), Intune Uygulamaları, Intune Güncellemeleri) üstündeki **durum kartı** ve **plan şeridi**, sayfa açılır açılmaz görünür. Ağır hesaplar (ürün sayıları, süzgeç listeleri) ayrı ve paralel okunur; üst bölüm onları beklemez.

## Sayfa açılırken ne görürsünüz

* **Plan şeridi**: veri gelene kadar yerinde bir yer tutucu görünür. **Otomatik yayın KAPALI**, ürün sayısı **0** ya da **Tekrar tanımlı değil** gibi bir durum, ancak plan gerçekten öyleyse yazar. Plan okunamazsa şeritte **—** ve **Yeniden dene** düğmesi çıkar.
* **Bağlantı çipi**: durum henüz bilinmiyorsa boş bir yer tutucu görünür.
* Bir önceki ziyaretten bilinen son durum varsa (24 saate kadar) sayfa onu hemen, **soluk** olarak çizer. Sunucu yanıt verdiğinde gerçek durum onun yerine geçer ve solukluk kalkar.

## Son bilinen durum

Bağlantı yeniden sınanırken (uygulama yeniden başladıktan sonra ya da bir sınama geciktiğinde) çip, bilinen son sonucu saatiyle birlikte soluk gösterir ve yanında küçük bir **güncelleniyor** simgesi döner:

| Çip | Anlamı |
|---|---|
| **Bağlantı sağlıklı · son kontrol 21:04** (soluk) | Son kesin sonuç sağlıklıydı; yeniden doğrulanıyor. |
| **Bağlantı sorunu · son kontrol 21:04** (soluk) | Son kesin sonuç sorunluydu; yeniden doğrulanıyor. |
| **Yayınlama hazır · doğrulanıyor** | Son bilinen durum hazır; doğrulama sürüyor. |
| **Yayınlanamaz · bağlantı yok · doğrulanıyor** | Son bilinen durum bağlantısızdı; doğrulama sürüyor. |
| **Bağlantı sınanıyor** | Henüz hiçbir sonuç bilinmiyor (ilk kurulum). |

Yayın düğmeleri yalnız bağlantı kesin olarak kurulamadığında pasif olur; soluk (henüz doğrulanmamış) bir durum düğmeleri kapatmaz. Yayın sürüyorsa **Yayınlama sürüyor** ve kanal kilidi her zaman sunucudan gelir; tarayıcıda saklanan son durumdan çizilmez.

## Bağlantı ne sıklıkla sınanır

Easy2Patch, her kanalın bağlantısını sayfa açık olmasa da arka planda 60 ile 120 saniye arasında bir aralıkla (varsayılan 90 sn) hafifçe sınar. Böylece sayfayı açtığınızda sonuç hazırdır; sayfa açmak sınamayı başlatmaz ve beklemez. Kanalın hedefi tanımlı değilse ya da lisans kapsamında değilse ona hiç istek gönderilmez. Aralık `Connections:KeepAlive:IntervalSeconds` ayarıyla (60–120) değiştirilir; `Connections:KeepAlive:Enabled` ayarı kapatır.

Her sınamanın süresi Performance günlüğüne `probe <kanal> status=ok|failed|transient ms=… trigger=keepalive|warmup|manual|request` satırı olarak yazılır; 5 saniyeden uzun süren sınama **SLOW** işaretlenir. Yanıt geciken bir sınama **Bağlantı sorunu** sayılmaz; üç dakika boyunca **sınanıyor** görünür.

## Durum ucunun hızı

Durum bölümü sunucu belleğinden gelir ve veritabanını beklemez: plan ve hedef bilgisi 30 saniye bellekte tutulur, plan kaydedilince ya da bu sayfadan bir değişiklik yapılınca hemen yenilenir; kilit 3 saniyede bir tazelenir. Veritabanı yoğunken bile sayfa üst bölümü hızlı açılır. Sunucu henüz plan bilgisini okuyamadıysa (örneğin uygulama yeni başladıysa) üst bölüm yer tutucu olarak kalır ve birkaç saniyede bir yeniden sorulur.
