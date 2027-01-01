# Hakkında

[English](../../docs-en/arayuz/hakkinda.md)

**Hakkında** sayfası kurulumunuzun özetini gösterir: sürümler, bileşenlerin durumu, katalog durumu, lisans ve destek bilgileri. Bir sorunu bildirmeden önce ilk bakılacak yer burasıdır.

## Sürüm bilgileri

| Alan | Anlamı |
|---|---|
| **Sürüm** | Kurulu Easy2Patch sürümü (ör. 4.2.0.1421). Aynı numara sol menünün üstünde de yazar. |
| **Sürüm · Çevrimiçi** | Yayımlanmış en yeni Easy2Patch sürümü; kurulu sürümden yeniyse **Yeni sürüm var** görünür. Lisans hizmeti yayımlanmış sürümü derleme numarası olmadan verdiği için dördüncü hane şimdilik 0 görünür (ör. 4.2.0.0). Katalog sürümü burada değil, **Katalog durumu** kartındadır. |
| **Derleme tarihi** | Kurulu paketin derlendiği tarih. |
| **Paket kaynağı** | Kurulu paketin kaynak kimliği: paket türü ve kısa kimlik (ör. `store.1a2b3c4d`); yerel derlemede `local`. Aynı sürüm numarasını taşıyan iki paketi ayırt etmek için destekle paylaşın. Aynı değer uygulama açılış olayında (**2401**) ve zamanlayıcı açılış olayında (**1309**) da yazılır. |
| **Easy2Patch servisi** | Zamanlanmış işleri yürüten servisin sürümü. Web uygulamasının sürümünden farklıysa **Sürüm farklı** uyarısı görünür; bu durum servisin yükseltmeden sonra yeniden başlatılmadığını ya da eski bir klasörden çalıştığını gösterir. |
| **Veritabanı şema sürümü** | Veritabanına uygulanmış son şema güncellemesi ([Veritabanı oluşturma ve yükseltme](../kurulum/veritabani.md)). |
| **Bağımsız kurulum** | WSUS veya Intune bağlantısında "Bağımsız" seçeneği açıksa belirtilir. |

## Bileşenler

Her bileşenin durumu renkli bir etiketle gösterilir:

| Bileşen | Neyi gösterir |
|---|---|
| **Portal** | Web uygulamasının kendisi. |
| **Veritabanı şeması** | Şemanın güncel olup olmadığı. |
| **Katalog** | Yerel katalog sürümü; çevrim içi katalogda daha yeni sürüm varsa **Güncel değil** veya **Yeni sürüm var**. |
| **Zamanlayıcı** | Easy2Patch servisinin çalışıp çalışmadığı. **Yanıt vermiyor** veya **Durdu** görüyorsanız [Easy2Patch servisinin durumu](../sorun-giderme/servis-durumu.md) sayfasına bakın. |
| **SCCM bağlantısı**, **WSUS bağlantısı**, **Intune** | İlgili bağlantının yapılandırılıp yapılandırılmadığı. Kullanmadığınız kanallar için **Yapılandırılmadı** görmeniz normaldir. |
| **Easy2Patch (çevrimiçi sürüm)** | Yayımlanmış en yeni Easy2Patch sürümü; kurulu sürümden yeniyse **Yeni sürüm var**. |

Durum etiketlerinin renkleri: **Sorunsuz**, **Çalışıyor**, **Yapılandırıldı** yeşil; **Yapılandırılmadı**, **Bilinmiyor** gri; **Güncel değil**, **Güncelleme bekliyor**, **Yeni sürüm var**, **Yanıt vermiyor**, **Sürüm farklı** sarı; **Sorunlu**, **Yok**, **Durdu** kırmızı.

## Katalog durumu

| Alan | Anlamı |
|---|---|
| **Mevcut** | Bu sunucudaki kataloğun sürümü. |
| **Çevrimiçi** | Yayımlanmış en yeni katalog sürümü. |
| **Son eşitleme** | Kataloğun son başarıyla eşitlendiği zaman. |
| **Sonraki eşitleme** | Easy2Patch servisinin bir sonraki planlı eşitlemesi (varsayılan: her gün 03:00; **Zamanlama** sayfasından değiştirilir). |
| **Eşitleme modu** | **Delta (yalnızca değişenler)** veya **Tam**. |
| Durum | **Katalog güncel**, **Yeni sürüm var** veya **Eşitleme sürüyor**. |
| **Son denetim** | Çevrim içi katalogda yeni sürüm olup olmadığının en son denetlendiği zaman ("Henüz denetlenmedi" veya "Son denetim başarısız" da olabilir). Sayfa açılınca son bilinen sürümler hemen görünür, yenileri arka planda sorulur; sayfa açık kaldıkça 5 dakikada bir yeniden sorulur. Geçerli bir lisans yoksa çevrimiçi sürüm sorulmaz. Sunucu internete çıkamıyorsa son bilinen sürümler kalır ve "Son denetim başarısız" görünür. |

Katalog eşitleme yetkiniz varsa üç düğme daha görünür:

* **Şimdi denetle:** Çevrimiçi sürümleri hemen sorar ("Çevrimiçi sürüm denetlendi"). Yalnız yeni sürüm olup olmadığına bakar, eşitleme başlatmaz.
* **Şimdi eşitle:** Yayımlanmış en yeni kataloğu alır ve yalnız değişenleri uygular. Önce **Şimdi denetle** düğmesine basmak gerekmez.
* **Tam eşitleme:** Kataloğu baştan indirir. "Katalog baştan indirilecek; işlem birkaç dakika sürebilir." onayından sonra başlar. Yalnız katalogda tutarsızlık olduğunu düşündüğünüzde kullanın.

Eşitleme sürerken **Şimdi eşitle** ve **Tam eşitleme** düğmeleri pasif olur. Katalog eşitlemesi yalnız geçerli bir lisansla çalışır ([Katalog eşitleme sorunları](../sorun-giderme/katalog-esitleme.md)).

## Lisans ve sayılar

| Alan | Anlamı |
|---|---|
| **Lisans sahibi**, **Lisans**, **İstemci hakkı** | Etkin lisansın özeti; ayrıntı **Lisans** sayfasındadır. |
| **Makine kimliği** | Bu Easy2Patch sunucusunun kimliği; lisans bu makineye bağlanır. **Kopyala** ile panoya alıp destek ekibiyle paylaşabilirsiniz. |
| **Toplam ürün**, **Özel ürün** | Katalogdaki ürün sayısı ve eklediğiniz özel uygulama sayısı. |
| **Yönetilen cihaz** | Envanterdeki farklı yönetilen cihaz sayısı (lisans kullanımında da bu sayı esas alınır). |
| **Kanal başına** | Her kanalda listelenen ürün sayısı. |

## Destek

**Destek** bölümünde destek e-posta adresi ve belge bağlantısı bulunur. Destek talebi açarken hangi bilgilerin gönderileceği için [Destek için toplanacak bilgiler](../sorun-giderme/destek-icin-bilgi.md) sayfasına bakın.

Her sayfanın en altında, ortada "Easy2Patch x.y · ARKSOFT" sürüm satırı yer alır: sayfa kısaysa ekranın altına yaslanır, uzunsa içeriğin sonunda görünür; içeriğin üstüne binmez.
