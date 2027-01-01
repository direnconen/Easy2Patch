# Yedekleme önerileri

[English](../../docs-en/kurulum/yedekleme.md)

Easy2Patch'in durumu büyük ölçüde kendi veritabanında tutulur. Aşağıdaki öğeleri düzenli olarak yedeklemeniz, bir sunucu arızasında ya da taşıma sırasında kurulumu kısa sürede geri getirmenizi sağlar.

## Ne yedeklenmeli?

| Öğe | Neden | Nasıl |
|---|---|---|
| **Easy2Patch veritabanı** | Ayarlar, kanal planları, ürün özel ayarları, özel uygulamalar, yayın geçmişi, denetim kayıtları, rapor zamanlamaları burada tutulur. | Kurumunuzun SQL Server yedekleme politikasıyla (tam yedek ve gerekiyorsa işlem günlüğü yedekleri). |
| **Ayar dosyaları** | `appsettings.json` (şifreli veritabanı bağlantı dizesi ve oturum anahtarı) ile `appsettings.Production.json`. | Site kökündeki iki dosyanın kopyası; erişimi kısıtlı bir konumda saklayın. |
| **Ayar dışa aktarma dosyası** | Ayarları başka bir sunucuya hızlıca uygulamak için. | **Ayarlar › Genel Ayarlar › Genel › Ayarları dışa aktar**. Gizli bilgileri dahil ederseniz dosya belirlediğiniz parolayla şifrelenir ([Ayarları dışa / içe aktarma](../ayarlar/ayarlari-disa-ice-aktarma.md)). |
| **İmza sertifikası** | Yayınları imzalayan sertifika kaybolursa yeni sertifika istemcilere yeniden dağıtılmak zorunda kalır. | **Ayarlar › Yönetim › Sertifika › Sertifikayı dışa aktar (.pfx)** ile parolalı bir PFX dosyası alın ([Sertifika](../ayarlar/yonetim/sertifika.md)). |
| **Özel uygulama kurulum dosyaları** | Yüklediğiniz kurulum dosyaları indirme sürücüsündeki `Download` klasöründe (ör. `E:\Download\<yükleme kimliği>\`) tutulur. | `Download` klasörünü dosya yedeğinize dahil edin ya da kaynak dosyaları ayrıca saklayın. `Download\Temporary` önbellektir; yedeklenmesi gerekmez. |
| **Arama sözlüğü eklemeleri** | Rapor aramasına eklediğiniz eş anlamlılar ve rapora bağlı ifadeler. | **Arama sözlüğü › Dışa / içe aktar › JSON olarak indir** ([Doğal dil arama](../raporlar/dogal-dil-arama.md)). |
| **Denetim kayıtları arşivi** | Uyumluluk denetimleri için değiştirilemez kanıt. | **Kayıtlar** sayfasındaki **İmzalı dışa aktar** ([Bütünlük doğrulama ve imzalı dışa aktarma](../kayitlar/butunluk-dogrulama.md)). |

## Yükseltmeden önce

Uygulama yükseltme sırasında veritabanı yedeği almaz. Her yükseltmeden önce Easy2Patch veritabanının tam yedeğini kendiniz alın; yükseltme beklendiği gibi gitmezse geri dönüş yolu bu yedektir ([Yükseltme › Geri alma](yukseltme.md#geri-alma)).

Önceki sürümlerin SQL Server yedek klasörüne bıraktığı `Easy2Patch_premigrate_<tarih-saat>.bak` dosyaları kendiliğinden silinmez; yükseltme doğrulandıktan sonra kurumunuzun saklama kuralına göre temizleyin.

## Geri yükleme sırası

1. Uygulama havuzlarını durdurun (eski `Easy2PatchWorker` servisi varsa onu da).
2. Veritabanını geri yükleyin.
3. Site klasörünü ve ayar dosyalarını yerine koyun.
4. İmza sertifikasını sunucunun yerel bilgisayar **Kişisel** deposuna aktarın (gerekirse **Sertifika** sayfasındaki **Sertifika içe aktar (.pfx)** ile).
5. Uygulama havuzlarını başlatın; **Hakkında** sayfasında bileşenlerin sorunsuz olduğunu kontrol edin.

> [!WARNING]
> Ayar dışa aktarma dosyası veritabanı yedeğinin yerini tutmaz. Kayıtlar, yayın biletleri, envanter, katalog verisi ve kullanıcıların iki adımlı doğrulama kayıtları bu dosyaya yazılmaz.
