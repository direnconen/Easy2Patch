# Ayarları dışa / içe aktarma

[English](../../docs-en/ayarlar/ayarlari-disa-ice-aktarma.md)

Easy2Patch ayarlarını bir dosyaya aktarabilir, bu dosyayı başka bir Easy2Patch 4 sunucusuna (veya aynı sunucuya) geri yükleyebilir ya da **Easy2Patch 3** ayar dosyasını içe aktarabilirsiniz. Düğmeler **Ayarlar › Genel Ayarlar › Genel** sayfasının altındadır ve yalnız **Administrator** rolüne görünür (`settings.config.transfer`); Root bu düğmeleri görmez.

## Neler aktarılır, neler aktarılmaz?

Aktarılabilen bölümler:

| Bölüm | İçerik |
|---|---|
| **Genel** | İndirme, zaman aşımı ve giriş kilidi ayarları |
| **Proxy** | Proxy sunucusu |
| **Giriş ve doğrulama** | 2FA, captcha, yerel hesap |
| **Kimlik (etki alanı, Entra ID)** | Dizin bağlantıları |
| **Dağıtım** | Process çakışması, uygulama, güncelleme ve Intune dağıtım ayarları ile CVE tabanlı otomatik yayın ayarı (eski sürümlerden alınmış bir dosyadaki Defender bölümü içe aktarmada yok sayılır; Defender ayarı artık yoktur) |
| **Bağlantılar** | Veritabanı, SCCM, WSUS, Intune ve katalog kaynağı bağlantıları (eski sürümlerden alınmış bir dosyadaki "CVE değerlendirmesi" ayarı hatasız atlanır) |
| **Zamanlama ve yayın planları** | Kanal planları, plandaki ürünler, plandaki Microsoft Store yöntemleri ve görev zamanları |
| **Bildirimler (e-posta, Teams, alıcılar)** | E-posta sunucuları, Teams web kancaları, alıcı listeleri |
| **Uyarı kuralları** | Tüm uyarı kuralları |
| **Zamanlanmış raporlar** | Rapor zamanlamaları |
| **Günlük ve entegrasyonlar** | Günlük, Windows Event Log, SIEM ayarları ve olay gönderimleri |
| **Sertifika ve zaman damgası** | İmza sertifikası seçimi ve zaman damgası sunucuları |
| **Rol üyelikleri** | Rollerin üyeleri |
| **Ürün özel ayarları** | Ürün düzeyindeki kurulum, dağıtım ve Process çakışması ayarları; Microsoft Store ürün hatlarının **Uygulama açıkken** ayarı |

**Microsoft Store uygulamaları:** Plandaki yöntemler (hedef, kip, atama amacı, koleksiyon ya da gruplar) ve ürün hattı ayarları ürün hattıyla (paket ailesi ve işletim sistemi hattı) eşlenir; koleksiyon ve grup kimlikleri, ürün dağıtım ayarlarındaki gibi olduğu gibi taşınır. Bu sunucunun Store kataloğunda olmayan hat **Atlanacak** sayılır ve nedeni **Bu sunucunun Store kataloğunda bu ürün hattı yok** diye yazar; **Değiştir** kipinde de o hattın bu sunucudaki kaydı silinmez. Katalog hattı aldıktan sonra dosyayı yeniden içe aktarın. Store yayın geçmişi ve yöntemlerin son çalışma bilgisi aktarılmaz.

**Aktarılmayanlar:** kayıtlar, yayın biletleri, envanter, katalog verisi ve kullanıcıların iki adımlı doğrulama kayıtları. Ayar dosyası veritabanı yedeğinin yerini tutmaz ([Yedekleme önerileri](../kurulum/yedekleme.md)).

## Dışa aktarma

1. **Ayarları dışa aktar**'a tıklayın.
2. **Bölümler** listesinden aktarılacak bölümleri seçin (varsayılan: tümü).
3. Gizli bilgileri de aktarmak istiyorsanız **Gizli bilgileri dahil et (parola ve anahtarlar)** seçeneğini açın:
   * Açıkken parolalar, istemci sırları, erişim anahtarları ve web kancası adresleri de dosyaya yazılır ve dosyanın içeriği belirlediğiniz parolayla şifrelenir. **Dosya parolası** en az 12 karakter olmalıdır; **Dosya parolası (tekrar)** ile doğrulanır ve parola gücü gösterilir. Parola sunucuda saklanmaz; **kaybolursa dosya açılamaz**, parolayı dosyadan ayrı saklayın.
   * Kapalıyken bu değerler dosyaya yazılmaz; içe aktarılan sunucudaki mevcut değerler korunur.
4. **İndir**'e tıklayın. Dosya `easy2patch-config-<sunucu>-<tarih-saat>.json` adıyla indirilir.

## İçe aktarma

1. **Ayarları içe aktar**'a tıklayın.
2. **Ayar dosyası** alanında dosyayı seçin (`.json`, en çok 16 MB). Dosya parola korumalıysa "Bu dosya parola ile korunuyor." yazar; **Dosya parolası**nı girin.
3. **Önizle**'ye tıklayın. Önizlemede dosyanın **Kaynak sunucu**, **Dışa aktarma zamanı**, **Sürüm** ve **İçerik** (gizli bilgiler dahil / hariç) bilgileri ile her bölüm için bir satır gösterilir:

| Sütun | Anlamı |
|---|---|
| **Bölüm** | Bölümü uygulamaya dahil etmek için işaretleyin. |
| **Eklenecek** / **Değişecek** / **Aynı** / **Atlanacak** / **Kaldırılacak** | Bu bölüm uygulandığında kaç kaydın ekleneceği, değişeceği, aynı kalacağı, atlanacağı ve kaldırılacağı. |
| **Uygulama** | **Birleştir**: dosyadaki kayıtlar eklenir ya da güncellenir, bu sunucudaki diğer kayıtlar korunur. **Değiştir**: bölüm dosyadaki hâline getirilir; dosyada olmayan kayıtlar kaldırılır. Yalnız destekleyen bölümlerde seçilebilir. |
| **Ayrıntılar** | Değişecek alanlar ("gizli bilgi değişecek" dahil) ve atlanma nedenleri. |

Atlanma nedenlerine örnekler: "Başvurduğu bir kayıt bu sunucuda yok; o başvuru atlanır", "Bu sunucuda zaten bir etki alanı tanımlı", "İmzalamada kullanılıyor; kaldırılmaz", "Yerel kullanıcı bu sunucuda yok", "Bu sürümde yok".

4. **Uygula**'ya tıklayın ve onaylayın: "N bölüm uygulanacak: … ekleme, … değişiklik, … kaldırma. Tek seferde yapılır; bir hata olursa hiçbir ayar değişmez."
5. Sonuç: "Ayarlar içe aktarıldı: … eklendi, … değişti, … kaldırıldı".

İçe aktarma tek bir işlem olarak yapılır: bir hata olursa **hiçbir ayar değişmez** ("Ayarlar içe aktarılamadı; hiçbir değişiklik yapılmadı").

## Easy2Patch 3 ayar dosyası

Easy2Patch 3'ten alınmış bir ayar dosyası seçildiğinde önizlemede "Easy2Patch 3 ayar dosyası" yazar: "Bu dosyanın tamamı uygulanır ve aşağıdaki ayarların üzerine yazılır; bölüm seçilemez." Onayda "Easy2Patch 3 dosyasındaki ayarlar bu sunucudaki ayarların üzerine yazılacak." uyarısı gösterilir. İşlem bitince "Easy2Patch 3 ayarları içe aktarıldı" iletisi görünür.

## Hata iletileri

| İleti | Neden |
|---|---|
| Parola yanlış ya da dosya değiştirilmiş | Dosya parolası hatalı veya dosya bozulmuş / değiştirilmiş. |
| Dosya parola ile korunuyor; parolayı girin | Şifreli dosya için parola girilmedi. |
| Dosya geçerli bir ayar dosyası değil | Seçilen dosya Easy2Patch ayar dosyası değil. |
| Dosya bu sürümün okuyamadığı bir biçimde | Dosya daha yeni bir Easy2Patch sürümünden alınmış; bu sunucuyu güncelleyin. |
| Dosya 16 MB sınırını aşıyor | Dosya çok büyük. |
| Önizlemenin süresi doldu; dosyayı yeniden seçin | Önizleme ile uygulama arasında çok zaman geçti. |
| En az bir bölüm seçin | Uygulanacak bölüm seçilmedi. |

Her dışa ve içe aktarma işlemi **Kayıtlar › Etkinlik** sekmesine yazılır.
