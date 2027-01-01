# Bütünlük doğrulama ve imzalı dışa aktarma

[English](../../docs-en/kayitlar/butunluk-dogrulama.md)

Easy2Patch denetim kayıtlarının sonradan değiştirilmediğini veya silinmediğini kanıtlayabilmeniz için kayıtları bir **hash zinciri** olarak tutar ve zinciri düzenli olarak **mühürler**.

## Nasıl çalışır?

* **Zincir:** Her denetim kaydı, kendinden önceki kaydın hash değerini taşır. Bir kayıt değiştirilir ya da silinirse sonraki tüm kayıtların zinciri bozulur.
* **Mühür:** Easy2Patch servisi zincirin o anki durumunu varsayılan olarak saatte bir mühürler. Her mühür, Easy2Patch sunucusunun kendi denetim imza anahtarıyla imzalanır ve güvenilir bir zaman damgası sunucusundan (RFC 3161) alınan imzalı bir zaman damgasıyla desteklenir. Zaman damgası sunucusuna o an ulaşılamazsa mühür yine oluşturulur ve zaman damgası daha sonra yeniden denenerek eklenir. Zaman damgası sunucusu **Ayarlar › Yönetim › Sertifika** sayfasında seçilir ([Sertifika](../ayarlar/yonetim/sertifika.md)).
* **Yalnız ekleme:** Kayıtlar arayüzden veya uygulamadan silinemez ve değiştirilemez. Easy2Patch veritabanındaki denetim tabloları da veritabanı düzeyinde korunur: kayıt ve mühürler silinemez, tablolar boşaltılamaz, mühürlenmiş kayıtlar değiştirilemez. Bu koruma veritabanı yöneticisi tarafından kapatılsa bile yapılan değişiklik hash zinciri, imzalı mühürler ve zaman damgalarıyla ortaya çıkar.

## Bütünlük şeridi

**Kayıtlar** sayfasının üstündeki şerit şunları gösterir:

| Öğe | Anlamı |
|---|---|
| **Bütünlük: doğrulandı** | Zincirde değiştirilmiş ya da silinmiş kayıt bulunmadı. Diğer durumlar: **doğrulanmadı**, **denetleniyor**, **bilgi alınamadı**. |
| **N kayıt** ve zaman aralığı | Zincirdeki kayıt sayısı, ilk ve son kaydın zamanı. |
| **son mühür** | Zincirin son mühürlendiği zaman; hiç mühür yoksa "henüz mühür yok". |
| **RFC 3161** | Mühürlerin alındığı zaman damgası sunucusu. |

## Zinciri doğrulama

**Zinciri doğrula** düğmesi tüm zinciri baştan sona denetler:

* "Zincir doğrulandı: N kayıt, kopukluk yok" — kayıtlar bütün.
* "Zincirde kopukluk var: N kayıt denetlendi, ilk sorunlu kayıt #…" — belirtilen kayıttan itibaren zincir bozuk. Bu durumda veritabanına doğrudan erişimi olan hesapları gözden geçirin ve destek ekibiyle iletişime geçin.

"Denetim zinciri bozuk" ve "Denetim mührü gecikti" hazır uyarı kurallarıyla bu durumlardan otomatik haberdar olabilirsiniz ([Uyarı kuralları](../ayarlar/uyarilar/uyari-kurallari.md)). Mühürleme başarısız olursa bildirim zilinde de bildirim oluşur.

## İmzalı dışa aktarma

**İmzalı dışa aktar** düğmesi (yalnız Administrator) denetim kayıtlarını bağımsız olarak doğrulanabilen bir arşiv olarak indirir. **Etkinlik** sekmesinde **Başlangıç** / **Bitiş** tarihleri seçiliyse yalnız o aralık aktarılır.

Arşiv (zip) şunları içerir:

| Dosya | İçerik |
|---|---|
| `events.jsonl` | Seçilen aralıktaki denetim kayıtları. |
| `seals.json` | İlgili mühürler ve zaman damgaları. |
| `keys.json` | Mühürleri ve arşivi doğrulamak için gereken açık anahtarlar ve sertifikalar. |
| `manifest.json` ve `manifest.sig` | Arşivin içeriği ve imzası. |
| `README.txt` | Arşivin nasıl doğrulanacağına dair açıklama. |

Arşiv çevrim dışı doğrulanabilir; denetçilere veya uyumluluk ekiplerine kanıt olarak verilebilir. Uzun süreli saklama için arşivleri düzenli olarak alıp kurumunuzun değiştirilemez depolama alanında saklamanız önerilir.
