# WSUS'ta eski sürümleri kapatma

[English](../../docs-en/yazilim-yonetimi/wsus-eski-surumler.md)

Bir ürünün yeni sürümü WSUS'a yayınlandığında, önceki sürümler WSUS'ta "canlı" kalabilir: yerine geçilmemiş, süresi dolmamış ve reddedilmemiş oldukları için istemcilere hâlâ sunulabilirler. **Güncellemeler (WSUS)** kanalında ürün ayrıntısındaki **Yerini aldığı eski sürümler** bölümü bu sürümleri gösterir ve kapatmanızı sağlar.

## Eski sürümlerin durumu

Bölümün başında WSUS'taki durum özetlenir: "WSUS'ta canlı N eski sürüm" (veya "WSUS'ta canlı eski sürüm yok") ve durum sayıları (yerine geçilmiş, süresi doldu, reddedildi, WSUS'ta yok, başka kaynaktan). Her eski sürümün yanında WSUS'taki durumu yazar:

| Durum | Anlamı |
|---|---|
| **Onaylı** | WSUS'ta onaylı ve canlı; istemcilere sunuluyor. |
| **Yayında** | WSUS'ta yayında ve canlı; onaylanırsa istemcilere sunulur. |
| **Yerine geçilmiş** | WSUS'ta daha yeni bir sürüm bu sürümün yerini aldı. |
| **Süresi doldu** | WSUS'ta süresi dolmuş; istemcilere sunulmuyor. |
| **Reddedildi** | WSUS'ta reddedilmiş; istemcilere sunulmuyor. |
| **WSUS'ta yok** | Bu sürüm WSUS'ta bulunmuyor. |
| **Başka kaynak** | WSUS'taki kayıt Easy2Patch tarafından yayınlanmamış; bu kayda dokunulmaz. |
| **Bilinmiyor** | WSUS durumu okunamadı. |

## Eski sürümleri kapatmak için

1. **Güncellemeler (WSUS)** kanalında ürünün ayrıntısını açın.
2. **Yerini aldığı eski sürümler** bölümündeki **Eski sürümleri yerine geçilmiş yap (N)** düğmesine tıklayın.
3. Açılan pencerede **Etkilenecek sürümler** listesinden kapatılacak sürümleri seçin (**Tümünü seç** ile hepsi).
4. **Yöntem** seçin:
   * **Yerine geçir (önerilen):** En güncel sürümün WSUS kaydı, seçilen sürümlerin yerini aldığını belirtecek şekilde yenilenir; kurulum içeriği yeniden yüklenmez. Değişiklik SCCM'de bir sonraki eşitlemeden sonra görünür.
   * **Süresi dolmuş yap:** Seçilen sürümler WSUS'ta süresi dolmuş olarak işaretlenir ve istemcilere artık sunulmaz. **Bu işlem geri alınamaz;** süresi dolmuş yapılan bir güncelleme WSUS'ta yeniden etkinleştirilemez.
5. **Yerine geçir (N)** veya **Süresi dolmuş yap (N)** düğmesine tıklayın.

İşlem sırasında her sürümün durumu (**Sırada**, **Yerine geçildi**, **Süresi doldu**, **Atlandı**, **Başarısız**) gösterilir. Sonunda özet yazılır: "Yerine geçildi: … · süresi doldu: … · atlandı: … · başarısız: …".

Easy2Patch tarafından yayınlanmamış güncellemelere hiçbir durumda dokunulmaz.

## Yerine geçirme ne zaman kullanılamaz?

| İleti | Neden ve çözüm |
|---|---|
| "Bu ürünün en güncel sürümü WSUS'ta bulunmadığı için yerine geçirme kullanılamıyor." | Önce en güncel sürümü yayınlayın ya da eski sürümleri süresi dolmuş yapın. |
| "… en güncel sürümü Easy2Patch tarafından yayınlanmadığı için yerine geçirme kullanılamıyor." | Eski sürümleri süresi dolmuş yapın. |
| "… en güncel sürümünün WSUS'taki süresi dolduğu için yerine geçirme kullanılamıyor." | Eski sürümleri süresi dolmuş yapın ya da güncel sürümü yeniden yayınlayın. |
| "WSUS durumu okunamadığı için yerine geçirme şu anda kullanılamıyor." | WSUS bağlantısını denetleyip yeniden deneyin. |

## Atlanan sürümler

Bir sürüm şu nedenlerle atlanabilir: WSUS'ta bulunmuyor, Easy2Patch tarafından yayınlanmamış, zaten yerine geçilmiş, süresi zaten dolmuş, WSUS'ta reddedilmiş, en güncel sürümün kaydında zaten yer alıyor ya da en güncel sürümün kendisi.

## Otomatik temizlik

Her yayından sonra eskimiş güncellemelerin otomatik silinmesi ve WSUS temizliği için **Ayarlar › Dağıtım Ayarları › Güncelleme** sayfasındaki **Eskimiş güncellemeleri sil** ve **WSUS temizliği** seçeneklerini kullanabilirsiniz ([Güncelleme dağıtımı](../ayarlar/dagitim-ayarlari/guncelleme.md)). WSUS'taki genel hijyen için "WSUS Temizlik Adayları" raporu yararlıdır ([Rapor kataloğu](../raporlar/rapor-katalogu.md)).
