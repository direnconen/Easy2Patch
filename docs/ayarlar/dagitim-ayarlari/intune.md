# Intune dağıtımı

[English](../../../docs-en/ayarlar/dagitim-ayarlari/intune.md)

**Ayarlar › Dağıtım Ayarları › Intune** sayfası, Intune'a yayınlanan Win32 uygulamalarının nasıl atanacağını belirler. Ayarlar hem **Intune Uygulamaları** hem **Intune Güncellemeleri** kanalında geçerlidir. Değerler varsayılandır; ürün bazında **Özel ayarlar** ile değiştirilebilir. Bu sayfa **Enterprise** ve **Demo** lisanslarında görünür.

![Intune dağıtımı ayarları](../../.gitbook/assets/ayarlar-intune-dagitim.png)

| Alan | Varsayılan | Açıklama |
|---|---|---|
| **Yayından sonra gruplara otomatik ata** | Kapalı | Açıkken yayınlanan her Win32 uygulaması seçili Entra ID gruplarına atanır. Kapalıyken uygulama Intune'a yüklenir, atamayı elle yaparsınız. |
| **Atama yapılacak Entra ID grupları** | — | Intune atamasının yapılacağı gruplar; liste Entra ID'den okunur ("Entra ID'den okundu"). Otomatik atama açıkken en az bir grup gerekir. |
| **Dağıtım eylemi** | Kur | **Kur**: uygulama gruptaki cihazlara kurulur ya da sunulur. **Kaldır (yalnız zorunlu)**: Intune'da kaldırma ataması (uninstall) yapılır; **Atama amacı** kilitlenir. Kaldırma her zaman "E2PDTTool.exe /u" ile gider; ürünün kaldırma komutu boşsa DT Tool ürünün kaldırma komutunu kayıt defterinden bulur. Yalnız kaldırma komutu boş bir doğrudan komut (`~`) olarak ayarlıysa çalıştırılacak bir şey yoktur: SCCM gibi kaldırma ataması gönderilmez, ürün atlanır (**Kayıtlar**'da 3207) ve mevcut atamalara dokunulmaz; ürün özelleştirmesinde böyle bir ürüne **Kaldır** kaydedilemez. Geçersiz bir eylem değeri (Kur / Kaldır dışı) kaydedilmez. Ürün bazında **Özelleştirme › Intune › Dağıtım** bölümünden, tek bir gönderim için **Şimdi yayınla** penceresinden değiştirilebilir. Ayrıntı: [Şimdi yayınla › Dağıtım eylemi](../../yazilim-yonetimi/simdi-yayinla.md). |
| **Atama amacı** | Kullanılabilir (Company Portal) | **Kullanılabilir (Company Portal)**: uygulama Company Portal'da sunulur, kullanıcı kurar. **Zorunlu**: uygulama gruptaki cihazlara kendiliğinden kurulur. |
| **Son kullanıcı bildirimleri** | Tüm bildirimleri göster | **Tüm bildirimleri göster**, **Yeniden başlatma bildirimlerini göster**, **Bildirimleri gizle**. |
| **Yeni sürüm geldiğinde** | Aynı Intune uygulamasını güncelle | **Aynı Intune uygulamasını güncelle**: aynı Win32 uygulamasının içeriği yenilenir. **Eskisini kaldır, yeni uygulama oluştur**: önceki uygulama silinir, yeni sürüm ayrı bir uygulama olarak oluşturulur (Intune'da her ürünün tek bir sürümü bulunur). |
| **Varolan atamaları koru** | Kapalı | Uygulamanın yerinde güncellendiği her yayında (yeni sürüm, **Tekrar gönder**, aynı sürümün özelleştirme değişikliği; elle, zamanlanmış ya da plan): açıkken mevcut atamalara dokunulmaz ve hedef gruplara atama eklenmez (**Şimdi yayınla ve dağıt** dahil; kalem iletisi "… is on. Use Deploy (deploy only) to add the assignment." der); kapalıyken mevcut atamaların hepsi kaldırılır, otomatik atama açık (ya da **Şimdi yayınla ve dağıt**) ve hedef grup varsa uygulama yalnız onlara yeniden atanır, yoksa atamasız kalır. |
| **Uygulama kategorisi** | Easy2Patch Application | Intune'a yayınlanan uygulamalara eklenen kategori; Company Portal'da uygulamalar bu kategori altında listelenir. |
| **Güncelleme kategorisi** | Easy2Patch Update | Intune'a yayınlanan güncellemelere eklenen kategori. |
| **Masaüstü kısayolu** | Değiştirme | **Değiştirme**: kurucu ne yapıyorsa o olur. **Kaldır**: kurucunun masaüstüne koyduğu kısayollar kurulum, güncelleme ve onarımdan sonra silinir, artıklar kaldırmada temizlenir. **Oluştur**: kurucu koymadıysa ortak masaüstüne kısayol konur, kaldırmada silinir. Ürün bazında **Özel ayarlar** ile değiştirilir. Değişiklik yeni yayınlarda ve yeni sürümlerde geçerlidir; yayınlanmış ürünler için **Tekrar gönder** gerekir. Kurallar: [Masaüstü kısayolu](../../yazilim-yonetimi/ozel-ayarlar.md#masaüstü-kısayolu). |

### Atama ayarı değişikliği yalnız yeni sürümlere uygulanır

**Yayından sonra gruplara otomatik ata** ayarını açmak ya da kapatmak, Intune'da zaten yayınlı olan sürümlerin atamasını değiştirmez:

* Ayar kapalıyken atamasız yayınlanan sürüm, ayar sonradan açılsa da zamanlanmış çalışmada ve **Planı şimdi çalıştır** ile atanmaz (**Kayıtlar**'da 1207).
* Ayar açıkken atanmış sürümün ataması, ayar kapatılınca kaldırılmaz.
* Katalogda yeni sürüm geldiğinde yeni sürüm o anki ayara göre atanır ya da atanmaz.
* Aynı sürüm ürün özelleştirmesi değiştiği için yeniden yayınlanırsa yerinde güncellemede yalnız **Varolan atamaları koru** karar verir (yukarıdaki tablo satırı); **Eskisini kaldır, yeni uygulama oluştur** kipinde yeni uygulama yalnız önceki uygulamanın ataması varsa atanır. Önceki uygulamanın ataması okunamazsa ya da önceki uygulamanın ataması olduğu hâlde yeni uygulama atanamayacaksa (hedef grup yok) önceki uygulama silinmez, yeniden yayın o çalışmada ertelenir (**Kayıtlar**'da 3208).
* Aynı sürümde ürün özelleştirmesiyle hedef gruplar değiştirilirse özelleştirme değiştiği için sonraki çalışma uygulamayı yeniden yayınlar: yerinde güncellemede **Varolan atamaları koru** kapalıyken mevcut atamaların hepsi kaldırılır, otomatik atama açıksa uygulama yalnız yeni listeye atanır; açıkken mevcut atamalar kalır, yeni gruplar eklenmez. Yeniden yayınlamadan yeni gruplara atama eklemek için **Kurma dağıtımına geri dön** kullanın: yeni gruplara atama eklenir, listeden çıkarılan gruptaki atama silinmez (kaldırmak için **Dağıtımı sil**). **Tekrar gönder** de aynı kurala uyar.
* Bir sürümün ilk yayınında atama istendiyse ve atama başarısız olduysa, sonraki her zamanlanmış çalışma atamayı bir kez yeniden dener (ayar sonradan kapatılmış olsa da; **Kayıtlar**'da 1208). Atamasız yayınlanmış sürüm yeniden denenmez.

Zaten yayınlı bir sürümü atamak için ürünü **Şimdi yayınla ve dağıt** ile gönderin; bu açık eylem ve **Tekrar gönder** bu kuraldan etkilenmez, uygulama yeniden yayınlanırsa **Varolan atamaları koru** kuralı geçerlidir.

## Öneriler

* Atamayı önce küçük bir pilot grupla deneyin; dağıtım durumunu ürün ayrıntısındaki **Dağıtım durumu** bölümünden izleyin.
* **Zorunlu** atama, uygulamanın kullanıcı onayı olmadan kurulacağı anlamına gelir; Process çakışması ayarını buna göre seçin.
* Intune bağlantısı yapılandırılmamış ya da gizli anahtarın süresi dolmuşsa grup listesi alınamaz; sayfanın üstündeki bağlantı şeridini kontrol edin ([Intune bağlantısı](../baglanti-ayarlari/intune.md)).
