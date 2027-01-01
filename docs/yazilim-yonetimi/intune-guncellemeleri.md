# Intune Güncellemeleri

[English](../../docs-en/yazilim-yonetimi/intune-guncellemeleri.md)

**Yazılım Yönetimi › Intune Güncellemeleri** kanalı, katalogdaki üçüncü parti **güncelleme** paketlerini Microsoft Intune'a Win32 uygulaması olarak yayınlar. Bu kanal **Enterprise** ve **Demo** lisanslarında görünür. Uygulama kanalından ayrı bir plana, ayrı bir yayın kilidine ve ayrı bir kayıt geçmişine sahiptir.

## Intune Uygulamaları kanalından farkı

| Konu | Intune Uygulamaları | Intune Güncellemeleri |
|---|---|---|
| Katalog içeriği | Uygulama paketleri | Güncelleme paketleri |
| Company Portal kategorisi | **Uygulama kategorisi** (varsayılan "Easy2Patch Application") | **Güncelleme kategorisi** (varsayılan "Easy2Patch Update") |
| **Şimdi yayınla ve dağıt** | Var | Yok; atama, **Intune dağıtımı** ayarlarındaki otomatik atama ile yapılır |
| **CVE kuralı** sütunu | Yok | Var (Enterprise ve Demo) |
| Özel uygulama ekleme | Var | Yok |

Ön koşullar, yeni sürüm davranışı, otomatik atama, atama amacı ve bildirimler [Intune Uygulamaları](intune-uygulamalari.md) kanalıyla aynı ayarları kullanır (**Ayarlar › Dağıtım Ayarları › Intune**).

## Listedeki sütunlar

**Ürün**, **Sürüm**, **Boyut**, **Risk (CVSS)**, **Kurulu (son sürüm)**, **Gerekli** ve **Eski sürüm yüklü** ([Liste ve filtreler](liste-ve-filtreler.md#cihaz-kapsamı-sütunları)), **Hatalı**, **CVE kuralı**, **Plan** ve **Durum**.

## Kanala özgü işlemler

| İşlem | Açıklama |
|---|---|
| **Eşitle** | Intune'daki Easy2Patch güncelleme uygulamalarını yeniden okur ve kayıtları Intune'daki gerçek durumla eşitler ([Eşitle ve eşleşme adayları](#eşitle-ve-eşleşme-adayları)). |
| **N eşleşme adayı** (rozet) | Damgası olmayan Easy2Patch izli Intune uygulamalarını gösterir; pencereden sahiplenebilir ya da **Benim değil** diyebilirsiniz. |
| **Easy2Patch 3 Intune takip dosyasını içe aktar** | Easy2Patch 3'ün Intune'da açtığı uygulamaları dosyadaki eşlemeyle ürünlere bağlar ([içe aktarma](#easy2patch-3-intune-takip-dosyasını-içe-aktarma)). **Bakım** penceresinde ve **Eşleşme adayları** penceresinde bulunur. |
| **Süresini doldur** | Atamaları kaldırır; istemciler artık bu sürümü almaz. Nesne Intune'da kalır. |
| **Uygulamayı Intune'dan kaldır** | Yayınlanan uygulamayı Intune'dan siler. Geri alınamaz. |
| **Dağıtımı Intune'dan kaldır** | Yalnız atamaları kaldırır. |
| **CVE kuralına dahil et** / **CVE kuralından çıkar** | Ürünü CVE tabanlı otomatik yayın kuralına dahil eder veya kuraldan çıkarır ([CVE kuralı kapsamı](cve-kurali-kapsami.md)). |

## Eşitle ve eşleşme adayları

**Eşitle** düğmesi ve **Eşleşme adayları** penceresi [Intune Uygulamaları](intune-uygulamalari.md#eşitle-ve-eşleşme-adayları) kanalındakiyle aynıdır; fark yalnız kapsamdır: bu kanalda ürünün **güncelleme** ağacındaki takipsiz Intune uygulamaları listelenir. **Sahiplen** ve **Benim değil** kararları yalnız bu kanalı etkiler, atamalara dokunulmaz ve Intune'dan hiçbir şey silinmez.

Zayıf iz, başka kurulum damgası, belirsiz eşleşme, belirlenemeyen yayın kolu ve doğrulanamayan sürüm satırı olan adaylar yalnız tek tek ve açık onayla sahiplenilir; ayrıntı [Intune Uygulamaları](intune-uygulamalari.md#eşitle-ve-eşleşme-adayları) sayfasındadır.

* **İzin:** Eşitle düğmesi, rozet ve pencere kanalın yazma izniyle (`sw.iupd.write`) görünür.
* **Intune erişimi:** Yayında olduğu gibi Intune bağlantısı tanımlı olmalı ve uygulamaya **DeviceManagementApps.ReadWrite.All** izni verilmiş olmalıdır ([Intune bağlantısı](../ayarlar/baglanti-ayarlari/intune.md)).

### Eşleşme bekliyor: yayın kapısı

Ürünün **güncelleme** ağacında takip kaydı yoksa ve Intune'da aynı ürüne ait olduğu **güçlü izle** anlaşılan takipsiz bir uygulama varsa Easy2Patch yeni uygulama oluşturmaz; ürün sarı **Eşleşme bekliyor** olur, yayın biletinde satır **Atlandı** görünür (satır kodu `intune.adoption_pending`) ve **Eşleşme adayları** penceresinde ürünün satırında **Yayın bekletildi** rozeti çıkar. Bu bir hata değildir. Kararı **Sahiplen** ya da **Benim değil** ile verince yayın devam eder. Nedeni, ne zaman durduğu, Intune listesi okunamadığında ne olduğu ve izlenecek adımlar [Intune Uygulamaları › Eşleşme bekliyor: yayın kapısı](intune-uygulamalari.md#eşleşme-bekliyor-yayın-kapısı) sayfasındadır; bu kanalda yalnız **güncelleme** ağacındaki adaylar yayını durdurur.

## Easy2Patch 3 Intune takip dosyasını içe aktarma

**Easy2Patch 3 Intune takip dosyasını içe aktar** düğmesi ve penceresi [Intune Uygulamaları](intune-uygulamalari.md#easy2patch-3-intune-takip-dosyasını-içe-aktarma) kanalındakiyle aynıdır: `intuneTrackingFile.json` dosyası iki yayın kolunu birlikte taşıdığı için tek içe aktarma iki kanalın satırlarını da yazar, satırlar kendi kollarına (**Yayın kolu** sütunu) bağlanır ve iki Intune listesi birlikte yenilenir. Her satır kendi yayın kolunun yazma iziyle yazılır (`sw.iapp.write` ya da `sw.iupd.write`); izni olmayan koldaki satırlar **İzin yok** olarak atlanır.

## Ürün özel ayarları

**⋯ › Özel ayarlar** penceresinde **Genel** ve **Intune** bölümleri ile **Process çakışması** sekmesi bulunur ([Özel ayarlar](ozel-ayarlar.md)).

## İlgili ayarlar

Durum kartındaki **İlgili ayarlar** menüsü: **Dağıtım Ayarları · Intune**, **Bağlantı Ayarları · Intune** ve **Genel Ayarlar · Bakım**.
