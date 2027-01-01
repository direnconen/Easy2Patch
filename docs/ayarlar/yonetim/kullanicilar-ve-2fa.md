# Kullanıcılar ve 2FA

[English](../../../docs-en/ayarlar/yonetim/kullanicilar-ve-2fa.md)

**Ayarlar › Yönetim › Kullanıcılar ve 2FA** sayfası Easy2Patch'e en az bir kez giriş yapmış kullanıcıları listeler: 2FA kaydı, kilit durumu, son giriş ve açık oturumlar. Buradan 2FA sıfırlanır, kilit açılır ve oturumlar sonlandırılır. İşlemler yalnız **Administrator** ve **Root** rollerinde görünür; diğer yetkili roller listeyi yalnız görüntüler.

> [!NOTE]
> **Root** bu sayfayı yetkili hesapların erişimini geri vermek için kullanır: kilitli bir yöneticinin kilidini açar, kaybolan doğrulayıcı uygulamanın 2FA kaydını sıfırlar ya da şüpheli oturumları sonlandırır. Root'un her işlemi **7404 Root hesabıyla değişiklik yapıldı** Kritik olayıyla, işlem yapılan kullanıcının adıyla yazılır. Root oturumu en çok 15 dakika boşta kalabilir ve en çok 1 saat sürer. Ayrıntı: [Root hesabı](../../arayuz/roller-ve-gorunurluk.md#root-hesabı).

![Kullanıcılar ve 2FA sayfası](../../.gitbook/assets/ayarlar-kullanicilar.png)

## Özet kutuları

| Kutu | Anlamı |
|---|---|
| **Kullanıcı** | Portala en az bir kez giriş yapmış kullanıcı sayısı. |
| **Kayıtlı** | Kimlik doğrulayıcı uygulamasını (2FA) kaydetmiş kullanıcılar. |
| **İlk girişte kurulacak** | Bir sonraki girişte 2FA kurulumu istenecek kullanıcılar. |
| **Kilitli** | Hatalı giriş hakkını doldurduğu için kilitli kullanıcılar; kilit **Giriş** ayarlarındaki süre kadar sürer ya da buradan açılır. |

## Liste

**Kullanıcı ara…** ile arayabilir, **Tümü** / **2FA yok** / **Kilitli** süzgeciyle daraltabilirsiniz.

| Sütun | Anlamı |
|---|---|
| **Kullanıcı** | Görünen ad ve kullanıcı adı. |
| **Kaynak** | **Active Directory**, **Yerel hesap** veya **Entra ID**. |
| **Roller** | Kullanıcının üyesi olduğu roller. |
| **2FA** | **Kayıtlı**, **İlk girişte kurulacak**, **2FA muaf** veya **Kayıtlı değil**; altında kalan kurtarma kodu sayısı (2 veya daha azsa sarı). |
| **Son giriş** | Son başarılı giriş zamanı. |
| **Başarısız deneme** | Art arda yapılan hatalı giriş sayısı. |
| **Durum** | **Aktif** ya da "kilitli · … zamanına kadar". |
| **Oturum** | Kullanıcının açık oturum sayısı. |

## İşlemler

| İşlem | Ne yapar |
|---|---|
| **2FA sıfırla** | Kullanıcının kimlik doğrulayıcı kaydını siler; bir sonraki girişte 2FA yeniden kurulur. Kullanıcı telefonunu kaybettiğinde ya da kurtarma kodları bittiğinde kullanın. |
| **Kilidi aç** | Kilitli hesabın kilidini süre dolmadan açar. |
| **Oturumları sonlandır** | Kullanıcının tüm oturumlarını sonlandırır; yeniden giriş gerekir. Rol değişikliği, şüpheli etkinlik veya ayrılan personel için kullanın. |
| **2FA muaf tut** / **2FA zorunlu kıl** | Kullanıcıyı iki adımlı doğrulamadan muaf tutar ya da muafiyeti kaldırır. Hizmet hesapları gibi istisnalar için kullanın; muafiyeti sınırlı tutun. |
| **Seçilenlerin 2FA'sını sıfırla** | İşaretli kullanıcıların kayıtlarını topluca siler. |

Rol üyeliği değişikliği, **2FA sıfırla** ve hesabın kilitlenmesi kullanıcının açık oturumlarını da iptal eder; kullanıcı yeniden giriş yapmak zorundadır.

**2FA sıfırla** ve **Oturumları sonlandır**, kullanıcının **Bu cihaza 30 gün güven** ile güvenilir işaretlediği tarayıcıları da iptal eder; kullanıcıdan bir sonraki girişte her cihazda kod yeniden istenir ([Bu cihaza 30 gün güven](../../baslarken/ilk-giris.md#bu-cihaza-30-gün-güven)).

Her işlem onay ister ve **Kayıtlar › Etkinlik** sekmesine yazılır.

> [!NOTE]
> 2FA'nın kendisi **Ayarlar › Genel Ayarlar › Giriş (Captcha / 2FA)** sayfasında açılıp kapatılır ([Giriş ve 2FA](../genel-ayarlar/giris-ve-2fa.md)).
