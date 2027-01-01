# İlk kurulum adımları

[English](../../docs-en/baslarken/ilk-kurulum-adimlari.md)

Kurulumdan sonra Easy2Patch'i ilk yayına hazırlamak için aşağıdaki sırayı izleyin. Her adımın ayrıntısı ilgili ayar sayfasında anlatılır.

IIS sitesi, veritabanı, Active Directory bağlantısı, `root` parolası ve yöneticiler [Kurulum sihirbazı](../kurulum/kurulum-sihirbazi.md) ile ayarlanmış olmalıdır. Sihirbazda girdiğiniz etki alanı ve yöneticiler aşağıdaki 2. adımda hazır gelir.

> [!NOTE]
> Ayar sayfalarındaki **Sına** düğmesi girdiğiniz değerleri kaydetmeden dener. Bir bağlantıyı önce sınayın, başarılıysa **Kaydet**'e tıklayın.

## 1. Lisansı etkinleştirin

**Lisans** sayfasında Easy2Patch lisans hesabınızın e-posta adresi ve parolasıyla **Lisansı etkinleştir**'e tıklayın. Hesabınız yoksa **Şimdi kayıt olun** bağlantısıyla kayıt olun; deneme için demo lisansı isteyebilirsiniz. Lisans etkinleşmeden kanallar ve katalog eşitlemesi çalışmaz.

* Ayrıntı: [Lisans etkinleştirme](../lisans/etkinlestirme.md), [Kayıt, e-posta doğrulama ve demo](../lisans/kayit-ve-demo.md)
* Sunucu internete bir proxy üzerinden çıkıyorsa önce **Ayarlar › Genel Ayarlar › Proxy** sayfasını doldurun ([Proxy](../ayarlar/genel-ayarlar/proxy.md)).

## 2. Kimlik ve rolleri ayarlayın

1. **Ayarlar › Genel Ayarlar › Kimlik (LDAP / Entra ID)** sayfasında Active Directory etki alanınızı ve/veya Entra ID kaydınızı ekleyin ([Kimlik](../ayarlar/genel-ayarlar/kimlik.md)).
2. **Ayarlar › Yönetim › Roller** sayfasında yöneticileri ve operatörleri uygun rollere ekleyin ([Roller](../ayarlar/yonetim/roller.md)).
3. İsterseniz **Ayarlar › Genel Ayarlar › Giriş (Captcha / 2FA)** sayfasında iki adımlı doğrulamayı ve captcha'yı açın ([Giriş ve 2FA](../ayarlar/genel-ayarlar/giris-ve-2fa.md)).

## 3. Bağlantıları tanımlayın

Kullandığınız kanallara göre bağlantıları girin. SCCM ve WSUS sayfalarındaki **Keşfet** düğmesi sunucu ve veritabanı bilgilerini sizin yerinize bulmaya çalışır ([Otomatik keşif](../ayarlar/baglanti-ayarlari/otomatik-kesif.md)).

| Kanal | Sayfa |
|---|---|
| Uygulamalar (SCCM) | **Ayarlar › Bağlantı Ayarları › SCCM** ve **Veritabanı** (SCCM veritabanı) |
| Güncellemeler (WSUS) | **Ayarlar › Bağlantı Ayarları › WSUS** ve **Veritabanı** (WSUS veritabanı) |
| Intune Uygulamaları / Güncellemeleri | **Ayarlar › Bağlantı Ayarları › Intune** |

SCCM ve WSUS sayfalarındaki **API adresi** alanı Easy2Patch'i açtığınız adresten otomatik oluşturulur; yardımcı hizmet aynı sunucudaysa değiştirmeniz gerekmez ([SCCM](../ayarlar/baglanti-ayarlari/sccm.md), [WSUS](../ayarlar/baglanti-ayarlari/wsus.md)).

## 4. İmza sertifikasını hazırlayın

**Ayarlar › Yönetim › Sertifika** sayfasında yayın paketlerini imzalayacak kod imzalama sertifikasını seçin ya da oluşturun. WSUS kullanıyorsanız aynı sayfada WSUS sunucusunun yerel yayın imza sertifikasını ayarlayın ve sertifikayı istemcilerin **Güvenilir Kök** ve **Güvenilir Yayımcılar** depolarına grup ilkesiyle dağıtın. İstemciler imzaya güvenmezse güncellemeleri kurmaz ([Sertifika](../ayarlar/yonetim/sertifika.md)).

## 5. Dağıtım varsayılanlarını belirleyin

| Sayfa | Ne ayarlanır |
|---|---|
| **Ayarlar › Dağıtım Ayarları › Uygulama** | SCCM içerik paylaşımı, dağıtım noktaları, otomatik dağıtım ve hedef koleksiyonlar ([Uygulama](../ayarlar/dagitim-ayarlari/uygulama.md)) |
| **Ayarlar › Dağıtım Ayarları › Güncelleme** | WSUS yayınından sonra eşitleme ve temizlik adımları ([Güncelleme](../ayarlar/dagitim-ayarlari/guncelleme.md)) |
| **Ayarlar › Dağıtım Ayarları › Intune** | Otomatik atama, Entra ID grupları, atama amacı ([Intune](../ayarlar/dagitim-ayarlari/intune.md)) |
| **Ayarlar › Dağıtım Ayarları › Process Çakışması** | Güncellenecek uygulama açıksa ne yapılacağı ([Process çakışması](../ayarlar/dagitim-ayarlari/process-cakismasi.md)) |

## 6. Kataloğun eşitlendiğini doğrulayın

Easy2Patch servisi kataloğu saatte bir eşitler. **Hakkında** sayfasındaki **Katalog durumu** bölümünde son eşitleme zamanını görürsünüz. Beklemek istemiyorsanız **Şimdi eşitle**'ye ya da **Ayarlar › Zamanlama** sayfasındaki **Kataloğu şimdi eşitle** düğmesine tıklayın ([Hakkında](../arayuz/hakkinda.md)).

## 7. İlk yayını deneyin

1. **Yazılım Yönetimi** altında bir kanal açın (ör. **Güncellemeler (WSUS)**).
2. Durum kartında bağlantının **Bağlantı sağlıklı** olduğunu kontrol edin.
3. Küçük bir test ürünü seçin, satırdaki **⋯** menüsünden **Şimdi yayınla**'ya tıklayın ve **Hemen gönder** ile onaylayın.
4. Yayın penceresinde ilerlemeyi izleyin; bittiğinde satırın durumu **Yayınlandı** olur.
5. Hedef sistemde (SCCM konsolu, WSUS konsolu veya Intune yönetim merkezi) nesnenin oluştuğunu kontrol edin.

Ayrıntı: [Şimdi yayınla](../yazilim-yonetimi/simdi-yayinla.md).

## 8. Otomasyonu açın

* Her kanalın zamanlanmış planını **Ayarlar › Zamanlama** sayfasından ya da kanal sayfasındaki plan şeridinden ayarlayın ve **Otomatik yayın** anahtarını açın ([Zamanlanmış plan](../yazilim-yonetimi/zamanlanmis-plan.md)).
* Yayın hatalarından haberdar olmak için **Ayarlar › Uyarılar › Bildirim Kanalları** sayfasında e-posta sunucusu veya Teams web kancası ekleyin, ardından **Uyarı Kuralları** sayfasındaki **Hazır kurallar**'dan "Yayın başarısız" gibi kuralları ekleyin ([Bildirim kanalları](../ayarlar/uyarilar/bildirim-kanallari.md), [Uyarı kuralları](../ayarlar/uyarilar/uyari-kurallari.md)).
* Olayları SIEM sisteminize veya Windows Olay Günlüğü'ne göndermek için **Ayarlar › Günlük ve Entegrasyonlar** sayfalarını kullanın ([Günlük ve entegrasyonlar](../ayarlar/gunluk-ve-entegrasyonlar/README.md)).
* Ayarlarınızı yedeklemek için **Ayarlar › Genel Ayarlar › Genel** sayfasındaki **Ayarları dışa aktar** düğmesini kullanın ([Ayarları dışa / içe aktarma](../ayarlar/ayarlari-disa-ice-aktarma.md)).
