# Yavaşlık

[English](../../docs-en/sorun-giderme/yavaslik.md)

Easy2Patch ekranları gerçekçi veri hacimlerinde bir saniyenin altında açılacak şekilde tasarlanmıştır. Ekranlar belirgin şekilde yavaşsa aşağıdaki kontrolleri sırasıyla yapın.

## 1. Ayrıntılı günlükler kapalı mı?

**Ayarlar › Günlük ve Entegrasyonlar › Günlük ayarları** sayfasında:

* **SQL sorgularını yaz** — **kapalı** olmalıdır. Açıkken her veritabanı komutu diske yazılır; günlük dosyası çok hızlı büyür ve her istek yavaşlar.
* **HTTP istek/yanıtlarını yaz** — **kapalı** olmalıdır.
* **Günlük seviyesi** — **Information** (veya Warning) olmalıdır. **Verbose**, **Debug** ve **Trace** yalnız sorun giderme için kısa süreli kullanılmalıdır. Bileşen bazında seviyeleri de kontrol edin.

Bu ayarlar genellikle destek sırasında açılıp unutulur. Kapattıktan sonra fark hemen görülür ([Günlük ayarları](../ayarlar/gunluk-ve-entegrasyonlar/gunluk-ayarlari.md)).

## 2. Yavaş olan ne?

`Logs\Easy2Patch.Performance.log` dosyası istek, yayın çalışması ve görev sürelerini tutar; **Yavaş işlem eşiği (ms)** (varsayılan 3000 ms) aşan işlemler "yavaş" olarak işaretlenir. Hangi ekranın / işlemin yavaş olduğunu bu dosyada görebilirsiniz ([Günlük dosyalarının yeri](gunluk-dosyalari.md)).

## 3. Arka plan işleri çakışıyor mu?

Bazı arka plan işleri kısa süreli yük oluşturur:

* **Katalog delta eşitleme** varsayılan olarak saat başında çalışır.
* **Envanter anlık görüntüsü** ve **Ürün istatistikleri** üç saatte bir çalışır.
* **Rapor önbelleği ısıtma** saatte bir ağır raporları ve en çok kullanılan filtre setlerini hazırlar; kaynak verisi değişmeyen raporlar yeniden hesaplanmaz ([Sonuçlar ne kadar güncel?](../raporlar/rapor-goruntuleme.md#sonuçlar-ne-kadar-güncel)).

Yavaşlık yalnız bu saatlerde görülüyorsa **Kayıtlar › Görevler** sekmesinde görev sürelerine bakın ([Görevler](../kayitlar/gorevler.md)).

## 4. Hedef sistem yavaş mı?

**Bakım** penceresi (hedefteki nesneler) ve **Hedeften oku** gibi işlemler SCCM, WSUS veya Intune'a canlı sorgu gönderir; süre hedef sistemin yanıt hızına bağlıdır. Liste kısa süre önbellekte tutulur, bu yüzden ikinci açılış hızlıdır.

## 5. Veritabanı

* SQL Server'ın bellek ve disk kaynaklarını kontrol edin. Sunucu aşırı yüklüyse ya da yanıt vermiyorsa: [Veritabanı yanıt vermiyor](veritabani-yanit-vermiyor.md).
* Easy2Patch veritabanının dizinleri yükseltme sırasında otomatik eklenir; **Ayarlar › Genel Ayarlar › Bakım › Veritabanı şeması** bölümünde **Eksik dizin** tutarsızlığı olmamalıdır ([Bakım](../ayarlar/genel-ayarlar/bakim.md)).
* Raporlar SCCM ve WSUS veritabanlarını okur; bu sunucuların yükü rapor sürelerini etkiler.
* Rapor başlığında sık sık **Güncelleniyor** görünüyorsa raporun okuduğu kaynak veri sık değişiyordur (ör. istemci etkinlik zamanları); önceki sonuç beklemeden gösterilir. **Veri zamanı** görünüyorsa değişiklik denetimi o kaynak için yapılamıyordur; `Easy2Patch.Performance.log` dosyasında `_data-version` satırları denetim süresini gösterir.

## 6. Tarayıcı

Çok sayıda sekmede açık Easy2Patch sayfası ve eski bir tarayıcı sürümü de yavaşlığa yol açabilir. Tarayıcınızı güncelleyin.
