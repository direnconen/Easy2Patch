# Sorun giderme ve SSS

[English](../../docs-en/sorun-giderme/README.md)

Bu bölüm sık karşılaşılan durumları belirtiden yola çıkarak anlatır. Bir sorunu incelerken genel sıra şudur:

1. **Hakkında** sayfasındaki **Bileşenler** listesine bakın: hangi bileşen sorunlu? ([Hakkında](../arayuz/hakkinda.md))
2. **Kayıtlar** sayfasında **Hatalar**, **Yayın** ve **Görevler** sekmelerini inceleyin ([Kayıtlar ve Denetim](../kayitlar/README.md)).
3. Gerekirse sunucudaki günlük dosyalarına bakın ([Günlük dosyalarının yeri](gunluk-dosyalari.md)).

## Belirtiye göre

| Belirti | Sayfa |
|---|---|
| Kanal sayfasında "Bağlantı sorunu", işlemlerde "… bağlantısı yapılandırılmamış." | [Bağlantı yapılandırılmamış](baglanti-yapilandirilmamis.md) |
| SCCM veya WSUS işlemleri HTTP 500 veriyor, "WSUS yardımcı API'ye ulaşılamadı" | [SCCM/WSUS yardımcısı ve API adresi](sccm-wsus-yardimcisi.md) |
| Kanal "Yayınlama sürüyor" durumunda takılı kaldı | [Yayın kilitli kaldı](yayin-kilitli.md) |
| Ürün yayını **Başarısız** oluyor | [Yayın başarısız oluyor](yayin-basarisiz.md) |
| Katalog eşitlenmiyor, yeni sürümler görünmüyor | [Katalog eşitleme sorunları](katalog-esitleme.md) |
| Ekranlar yavaş açılıyor | [Yavaşlık](yavaslik.md) |
| Kartta "… okunamadı: …", "Son güncelleme: …" ya da soluk veri; "boş" ile "okunamadı" farkı | [Kartlarda ve listelerde veri durumları](veri-durumlari.md) |
| Zamanlanmış planlar çalışmıyor, **Zamanlayıcı** "Yanıt vermiyor" | [Easy2Patch servisinin durumu](servis-durumu.md) |
| Arayüzde "veritabanı yanıt vermiyor" durum ekranı, API HTTP 503 `db_unavailable`, olay 6488 | [Veritabanı yanıt vermiyor](veritabani-yanit-vermiyor.md) |
| Kullanıcı giriş yapamıyor, hesap kilitli, 2FA kodu kayıp | [Giriş sorunları](giris-sorunlari.md) |
| Bir betik ya da araç HTTP 410 ve `endpoint_removed` kodu alıyor, olay 4423 | [Eski (v1) API uçları kaldırıldı](eski-api-kaldirildi.md) |
| E-posta veya Teams bildirimleri gelmiyor, bildirim testi "Test başarısız" diyor, teslim geçmişinde **Başarısız** iletiler var | [Bildirim gönderilemiyor](bildirim-gonderilemiyor.md) |
| Günlük dosyaları nerede? | [Günlük dosyalarının yeri](gunluk-dosyalari.md) |
| Destek talebi açacağım | [Destek için toplanacak bilgiler](destek-icin-bilgi.md) |
| Diğer sorular | [Sık sorulan sorular](sss.md) |

## Kurulum ve açılış hataları

| Belirti | Neden ve çözüm |
|---|---|
| Tarayıcıda HTTP 500.30 / 500.37 (uygulama açılmıyor) | Uygulama başlatılamadı. `Logs\stdout_*.log` dosyasına ve Olay Görüntüleyicisi'nde Uygulama günlüğündeki "IIS AspNetCore Module V2" kayıtlarına bakın. Veritabanı yükseltmesi artık arka planda yapıldığından 500.37 yükseltme süresinden kaynaklanmaz; görülürse sunucunun yükünü ve `web.config` içindeki `startupTimeLimit` değerini (önerilen 3600) denetleyin. |
| Tarayıcıda **Easy2Patch güncelleniyor** sayfası | Veritabanı yükseltmesi ya da açılış hazırlıkları sürüyor; sayfa hazır olunca kendiliğinden açılır. Uzun sürüyorsa günlükte **4494** olayına (veritabanına bağlanılamıyor, yetki yetmiyor ya da başka bir sunucu yükseltme yapıyor; giderildiğinde kendiliğinden sürer) ve **4495** olayına (adı verilen bir arka plan hizmetinin başlatılması uzun sürüyor) bakın. [Veritabanı › İlk açılış süresi](../kurulum/veritabani.md#ilk-açılış-süresi) |
| Tarayıcıda **Easy2Patch başlatılamadı** sayfası | Veritabanı yükseltmesi (**8402**) ya da bir arka plan hizmeti (**8452**) başlatılamadı. Ayrıntıyı uygulama günlüğünde inceleyin, sorunu giderip uygulama havuzunu yeniden başlatın. |
| HTTP 500.19 | Sunucu çalışma zamanı modülü yüklü değil. Hosting Bundle'ı (IIS kurulduktan sonra) **Onar** ile yeniden kurun ve IIS'i yeniden başlatın. |
| `/api/v2/health/db` HTTP 503 | Uygulama veritabanına bağlanamıyor: SQL oturum izni / `db_owner`, uzak SQL'de Windows kimliğiyle bağlanılıyorsa sunucunun bilgisayar hesabı. |
| Özel uygulama yüklemesi HTTP 404.13 / 413 hatası | Easy2Patch'in önündeki ters vekil veya web güvenlik duvarı istek boyutunu sınırlıyor; sınırı en az 5 MB yapın. |
| Olay günlüğünde "izin verin" / "erişilemedi" önerisi ya da lisans kopyası uyarısı (olay 3720) | [Gereksinimler ve izinler](../kurulum/gereksinimler-ve-izinler.md#11-sık-görülen-olaylar--gereksinim): olay numarasından gereksinime giden tablo |
| Canlı akış "Bağlantı kurulamadı" | WebSocket bağlantısı engelleniyor; IIS'te WebSocket özelliğini ve ters vekil ayarlarını kontrol edin. |
