# Kurulu sürümler

[English](../../docs-en/cve/kurulu-surumler.md)

**CVE › Kurulu sürümler** sekmesi, bir açığın yalnız ürün hattını değil, **ortamınızda kurulu olan sürümleri** gerçekten etkileyip etkilemediğini gösterir. Her ürün için kurulu sürümlerde açık kalan CVE'ler, aktif sömürülen açıklar (KEV) ve yayındaki sürüme güncellemenin kapatacağı açıklar listelenir.

## Ön koşul: lisans ve kurulu sürüm değerlendirmesi

Kurulu sürüm değerlendirmesi SCCM ya da Intune envanterinden okunur; bu nedenle sekme, sayfa ve ürün CVE penceresindeki "Kurulu sürümlerde" özeti **Advanced** ve üstü lisanslarda bulunur. Free ve Standard lisansta sekme görünmez ve ilgili uçlar `license_capability` (403) yanıtı verir; CVE listesi ve kayıt ayrıntısı her geçerli lisansta açıktır.

**Kurulu sürümler** sekmesi, katalog kaynağı kurulu sürüm değerlendirmesi için gereken CVE sürüm aralıklarını verebildiğinde sekme şeridinde görünür. Ayrı bir ayar, adres ya da erişim anahtarı **yoktur**: değerlendirme, katalog eşitlemesinin kullandığı katalog kaynağı bağlantısıyla arka planda (6 saatte bir ve **Şimdi değerlendir** ile) yapılır. Katalog paket (zip) modunda kullanılıyorsa ya da katalog kaynağı bağlantısı tanımlı değilse sürüm aralığı verisi yoktur:

* CISA KEV listesi güncelse (son 7 gün içinde indirildiyse) değerlendirme **ürün hattı düzeyinde** yapılır ve sekme görünür. Ürünlerin durumu **Ürün hattı (yaklaşık)** olur: **Açık CVE** ürün hattının katalogdaki CVE sayısı, **Açık KEV** bunlardan CISA KEV listesinde olanlardır. **Kesin olanlar:** hangi kurulu ürünün ürün hattında KEV açığı olduğu, KEV kimlikleri, CISA son tarihleri ve kurulum sayıları. **Yaklaşık olan:** açığın sizin kurulu sürümünüzde hâlâ bulunup bulunmadığı — kurulu sürüm bazı açıkları zaten kapatmış olabilir; bu yüzden bu durumda "güncelleme kapatır" bilgisi ve güncelleme önerisi verilmez, paneldeki "Kurulu sürümde açık" satırı da gösterilmez.
* KEV listesi de yoksa sayfa "Kurulu sürüm değerlendirmesi yapılamıyor" yazar ve nedenini gösterir; CVE ekranları ürün hattı düzeyindeki bilgiyi göstermeye devam eder.

![Kurulu sürüm değerlendirmesi kapalıyken Kurulu sürümler sekmesi](../.gitbook/assets/cve-kurulu-surumler.png)

Değerlendirme açıkken envanterdeki ürünlerin kurulu sürümleri **6 saatte bir** katalog hizmetine gönderilir. Gönderilen bilgi yalnız ürün kimliği ve kurulu sürümdür; cihaz adları gönderilmez.

## Üst bilgi

| Alan | Anlamı |
|---|---|
| **Son değerlendirme** | Kurulu sürümlerin katalog hizmetiyle en son değerlendirildiği zaman. |
| **Ürün sürümü: N · değerlendirilen: M** | Envanterdeki farklı ürün sürümü sayısı ve bunlardan değerlendirilenler. |
| **Şimdi değerlendir** | Değerlendirmeyi 6 saati beklemeden sıraya alır; sonuçlar birkaç dakika içinde güncellenir. |

Son değerlendirme tamamlanamadıysa nedeni gösterilir (ör. "Erişim anahtarı geçersiz", "Katalog hizmetine ulaşılamadı"); ayrıntı için ayar sayfasındaki bağlantı sınamasını kullanın.

## Özet kutuları

| Kutu | Anlamı |
|---|---|
| **Değerlendirilen ürün** | Kurulu sürümleri değerlendirilen ürün sayısı. |
| **Kurulu sürümde açık KEV olan ürün** | Kurulu sürümünde aktif sömürülen (KEV) açığı hâlâ açık olan ürün sayısı. |
| **Güncellemesi açık kapatan ürün** | Yayındaki sürüme güncellemenin en az bir açığı kapattığı ürün sayısı. |

Henüz hiç değerlendirme yapılmadıysa kutular **0 değil "—"** gösterir ve altında nedeni yazar ("İlk değerlendirme bekleniyor" ya da "Katalog kaynağı sürüm aralığı verisi vermiyor"). KEV kutusu ve **Açık KEV** sütunu yalnız CISA KEV listesi güncelken (son başarılı indirme 7 günden eski değilken) ve son değerlendirme bu listeyle yapıldıysa görünür; aksi hâlde hiç gösterilmez. Liste yeni indirildiyse değerlendirme kendiliğinden bir kez daha çalışır ve KEV sütunları birkaç dakika içinde gelir.

Değerlendirme verisi okunamazsa (ör. veritabanı yanıt vermiyor) sekme gizlenmez ve tablo boş görünmez: okunamayan bağlantı ile nedeni ve **Yeniden dene** gösterilir; ürün CVE penceresinde de aynı uyarı çıkar.

## Sütunlar

| Sütun | Anlamı |
|---|---|
| **Ürün** | Katalog ürünü. Ürün adına tıklandığında **Gönder menüsü** açılır ([Gönder menüsü](../yazilim-yonetimi/gonder-menusu.md)). |
| **Kurulu sürümler** | Envanterde görülen sürümler; altında katalogda yayımlanan sürüm ("Yayındaki sürüm: …"). |
| **Kurulum** | Bu sürümlerin kurulum sayısı (cihaz × ürün). |
| **Açık CVE** | Kurulu sürümleri kesin etkileyen CVE sayısı. |
| **Açık KEV** | Kurulu sürümlerde açık olan ve aktif sömürülen CVE sayısı; önceliklendirmenin en güçlü işareti. |
| **Kapatılabilir CVE** | Yayındaki sürüme güncellemenin kapattığı CVE sayısı ("N CVE'yi kapatır") ve aralarındaki KEV'ler. Güncellemeden sonra da açık kalan CVE'ler bu sayıya katılmaz; bu yüzden **Açık CVE** sütunundan küçük olabilir. CVE kuralının (CVE tabanlı otomatik yayın) kapatabileceği sayı budur. |
| **Durum** | Değerlendirme durumu (aşağıya bakın). |

### Değerlendirme durumları

| Durum | Anlamı |
|---|---|
| **Değerlendirildi** | Kurulu sürümler değerlendirildi. |
| **Kısmen değerlendirildi** | Kurulu sürümlerin bir kısmı değerlendirildi; diğerleri için bilgi yok. |
| **CVE kaynağı yok** | Bu ürüne CVE kaynağı atanmamış; açık olmadığı anlamına gelmez. |
| **Taranmadı** | Ürünün CVE taraması henüz yapılmamış; açık olmadığı anlamına gelmez. |
| **Kaynakta bulunamadı** | CVE kaynağı bu ürünü tanımıyor; açık olmadığı anlamına gelmez. |
| **Kaynak hatası** | Ürünün son CVE taraması başarısız oldu. |
| **Sürüm okunamadı** | Kurulu sürüm okunamadığı için değerlendirilemedi. |
| **Katalogda yok** | Ürün katalog hizmetinde bulunamadı. |

> [!WARNING]
> **Değerlendirildi** dışındaki durumlarda boş liste "açık yok" anlamına gelmez. Bu ürünlerin riskini CVE listesindeki ürün hattı bilgisiyle değerlendirin.

## Nasıl kullanılır?

1. Listeyi **Açık KEV** sütununa göre azalan sıralayın; en üstteki ürünler önceliklidir.
2. **Güncelleme** sütunu, yayındaki sürüme geçmenin açıkları gerçekten kapatıp kapatmadığını gösterir.
3. Ürünü **Yazılım Yönetimi**'nde açıp yayınlayın; panelin **Güvenlik durumu** kartındaki "Kurulu sürümde açık" satırı ve **Açık kapatma** kartı ilerlemeyi gösterir.

Henüz değerlendirme yapılmadıysa "İlk değerlendirme bekleniyor", adres ve anahtar eksikse "Değerlendirme için adres ve erişim anahtarı gerekli" yazar.
