# Roller ve görünürlük

[English](../../docs-en/arayuz/roller-ve-gorunurluk.md)

Easy2Patch'te ne görebileceğinizi ve neyi değiştirebileceğinizi iki şey belirler: **rolünüz** ve **lisansınız**. Erişiminiz olmayan menü öğeleri ve düğmeler gizlenir; pasif olarak gösterilmez.

## Roller

Roller sabittir; yeni rol tanımlanmaz. Kullanıcılar, etki alanı grupları veya Entra ID nesneleri rollere **Ayarlar › Yönetim › Roller** sayfasından eklenir ([Roller](../ayarlar/yonetim/roller.md)). Bir kullanıcı birden fazla role üye olabilir; bu durumda rollerin izinleri birleşir.

| Rol | Kısaca |
|---|---|
| **Root** | Yerleşik `root` hesabı; kapı açma (acil erişim) hesabıdır, süper yönetici değildir. Yalnız yedi sayfa açıktır: Kimlik, Giriş, Proxy, Roller, Kullanıcılar ve 2FA, Lisans (görür ve değiştirir) ile Hakkında (yalnız görür). Ayrıntı: [Root hesabı](#root-hesabı). |
| **Administrator** | Tüm ayarlar ve tüm kanallar. |
| **Application Manager** | SCCM uygulamaları, SCCM bağlantısı, SCCM veritabanı, uygulama dağıtım ayarları ve CVE tabanlı otomatik yayın (kanal kutuları hariç). |
| **Update Manager** | WSUS güncellemeleri, WSUS bağlantısı, WSUS veritabanı (SUSDB), güncelleme dağıtım ayarları ve CVE tabanlı otomatik yayın (WSUS kanalı). |
| **Intune Manager** | Intune uygulama ve güncellemeleri, Intune bağlantısı, CVE tabanlı otomatik yayın (Intune kanalı). |
| **Report Operator** | Panel ve raporlar. CVE listesini görmez. |
| **Read-Only** | Her şeyi görür, değişiklik yapamaz. |
| **Service** | Yalnızca hizmet hesapları için; arayüze giriş yapmaz. |

## Rollere göre erişim

Tabloda **D** = görüntüler ve değiştirir, **G** = yalnız görüntüler, **—** = erişemez.

| Alan | Administrator | Root | Application Manager | Update Manager | Intune Manager | Report Operator | Read-Only |
|---|---|---|---|---|---|---|---|
| Panel | G | — | G | G | G | G | G |
| Hakkında | G | G | G | G | G | G | G |
| Geri bildirim gönderme | D | — | D | D | D | D | — |
| CVE listesi ve kurulu sürümler | G | — | G | G | G | — | G |
| Uygulamalar (SCCM) | D | — | D | — | — | — | G |
| Güncellemeler (WSUS) | D | — | — | D | — | — | G |
| Intune Uygulamaları ve Güncellemeleri | D | — | — | — | D | — | G |
| Store Uygulamaları (SCCM'e yayın ayrıca Uygulamalar, Intune'a yayın Intune Uygulamaları yazma iznini ister; yalnız izinli hedefler listelenir) | D | — | D | — | D | — | G |
| Özel uygulama ekleme / düzenleme | D | — | D | — | D | — | — |
| Katalog eşitlemeyi başlatma | D | — | D | D | D | — | — |
| Raporlar (görüntüleme ve çalıştırma) | D | — | — | — | — | D | G |
| Zamanlanmış raporlar | D | — | — | — | — | D | — |
| Kayıtlar | G | — | — | — | — | — | G |
| Kayıtları imzalı dışa aktarma | D | — | — | — | — | — | — |
| Ayarlar › Genel Ayarlar › Genel | D | — | G | G | G | — | G |
| Ayarlar › Genel Ayarlar › Kimlik, Proxy, Giriş | D | D | G | G | G | — | G |
| Ayarlar › Bakım işlemleri | D | — | D | D | D | — | G |
| Ayarlar › Zamanlama | D | — | D | D | D | — | G |
| Ayarlar › Dağıtım › Process Çakışması | D | — | D | D | D | — | G |
| Ayarlar › Dağıtım › Uygulama | D | — | D | — | — | — | G |
| Ayarlar › Dağıtım › Güncelleme | D | — | — | D | — | — | G |
| Ayarlar › Dağıtım › Intune | D | — | — | — | D | — | G |
| Ayarlar › Dağıtım › CVE tabanlı otomatik yayın (Advanced, Enterprise ve Demo; her rol yalnız kendi kanal kutusunu değiştirir, SCCM kutusu yalnız Administrator) | D | — | D | D | D | — | G |
| Ayarlar › Bağlantı › Veritabanı › SCCM veritabanı (Enterprise, Advanced ve Demo) | D | — | D | — | — | — | G |
| Ayarlar › Bağlantı › Veritabanı › WSUS veritabanı | D | — | — | D | — | — | G |
| Ayarlar › Bağlantı › SCCM | D | — | D | — | — | — | G |
| Ayarlar › Bağlantı › WSUS | D | — | — | D | — | — | G |
| Ayarlar › Bağlantı › Intune | D | — | — | — | D | — | G |
| Ayarlar › Günlük ve Entegrasyonlar › Günlük ayarları | D | — | — | — | — | — | G |
| Ayarlar › Günlük ve Entegrasyonlar › Windows Event Log, SIEM / Syslog, Olay kataloğu | D | — | — | — | — | — | G |
| Ayarlar › Yönetim › Roller, Kullanıcılar ve 2FA | D | D | — | — | — | — | G |
| Ayarlar › Yönetim › Sertifika | D | — | — | — | — | — | G |
| Ayarlar › Yönetim › WSUS SSL | D | — | — | G | — | — | G |
| Ayarlar › Uyarılar (Bildirim Kanalları, Uyarı Kuralları) | D | — | — | — | — | — | G |
| Lisans | D | D | — | — | — | — | G |
| Ayarları dışa / içe aktarma | D | — | — | — | — | — | — |

Notlar:

* Kullanıcıların iki adımlı doğrulamasını sıfırlama, kilit açma ve oturum sonlandırma yalnız **Administrator** ve **Root** rollerindedir.
* **Root** yalnız girişi, kimlik kaynaklarını ve lisansı düzeltmek içindir; ayrıntı aşağıdaki [Root hesabı](#root-hesabı) bölümündedir. Yazılım yayını, raporlar ve CVE için kullanıcıları **Administrator** veya ilgili yönetici rolüne ekleyin.
* **Ayarlar › Bağlantı › Veritabanı** sayfasında her kart kendi kanalına bağlıdır: SCCM veritabanı kartı SCCM bağlantısını, WSUS veritabanı kartı WSUS bağlantısını görebilen rollere görünür. Rolünüzün ve lisansınızın kapsadığı kart yoksa sayfa menüde yer almaz.
* Ayarları dışa / içe aktarma düğmeleri yalnız **Administrator** rolüne görünür (`settings.config.transfer`).
* **Geri bildirim gönder** (`feedback.send`) Root ve Read-Only dışındaki tüm rollerde vardır.
* Kimlik, Giriş ve Proxy sayfalarının ayrı izinleri vardır: `settings.identity.view` / `.write`, `settings.login.view` / `.write`, `settings.proxy.view` / `.write`. Application Manager, Update Manager ve Intune Manager bu üç sayfayı görüntüler (`.view`), Read-Only tüm `.view` izinlerini alır, Administrator ve Root değiştirir.
* Girişten sonra her kullanıcı menüde izinli olduğu ilk sayfaya açılır: Panel yetkisi olanlar Panel'e, Root **Kimlik** sayfasına.
* **Report Operator** rolünde CVE izni yoktur: CVE menüsü, panel ve komut paletindeki CVE bağlantıları ile CVE aramaları gizlenir. CVE bilgisi gerekiyorsa kullanıcıya ayrıca **Read-Only**, **Application Manager**, **Update Manager** veya **Intune Manager** rolü ekleyin.
* Panelin **Üçüncü parti güncellik** kartı kaynağı yetkiye göre gösterir: SCCM envanteri için uygulamaları görüntüleme (SCCM), Intune envanteri için Intune uygulamalarını görüntüleme yetkisi gerekir; yetkisiz kaynak kartta sunulmaz.
* **Özel uygulama ekleme / düzenleme / silme** için rolünüzün özel uygulama yazma yetkisi ile ilgili kanalın (SCCM uygulamaları veya Intune uygulamaları) yazma yetkisi birlikte gerekir; kanal yetkisi olmayan kullanıcı o kanala özel uygulama ekleyemez. Listede **Sil** yalnız "Özel uygulama ekle" ile eklenen uygulamalar için etkindir.
* **Oturum tazeliği:** Rol üyeliği değişince, bir kullanıcının 2FA kaydı sıfırlanınca ya da hesap kilitlenince o kullanıcının açık oturumları sunucuda iptal edilir; kullanıcı yeniden giriş yapar ve yeni yetkileriyle çalışır. Oturum yenilenirken roller veritabanından yeniden okunur, kilitli ya da silinmiş hesap yenileyemez.
* **Service** rolü arayüze giriş için değil, Easy2Patch'i başka bir sistemden çağıran hizmet hesapları içindir.

## Root hesabı

`root`, Easy2Patch'in tek yerleşik yerel hesabıdır. Yetkili hesaplarla giriş yapılamadığında kimlik kaynaklarını ve girişi düzeltip gerçek yöneticilerin erişimini geri vermek için vardır; günlük iş için kullanılmaz.

| Sayfa | Root |
|---|---|
| Ayarlar › Genel Ayarlar › Kimlik | Görür ve değiştirir |
| Ayarlar › Genel Ayarlar › Giriş (oturum ve kilitleme alanları dahil) | Görür ve değiştirir |
| Ayarlar › Genel Ayarlar › Proxy | Görür ve değiştirir |
| Ayarlar › Yönetim › Roller | Görür ve değiştirir |
| Ayarlar › Yönetim › Kullanıcılar ve 2FA | Görür ve değiştirir |
| Lisans | Görür ve değiştirir |
| Hakkında | Yalnız görür |

* **Görmedikleri:** Panel ve ortam skoru, yazılım kanalları ve yayın kayıtları, Raporlar, CVE, Kayıtlar, Genel, Bakım, Günlük ayarları (tanılama kipi dahil), Dağıtım ayarları, Bağlantı ayarları, Sertifika, WSUS SSL, Bildirim kanalları, Uyarı kuralları, Zamanlama, Entegrasyonlar, ayarları dışa / içe aktarma, bildirim zili ve **Geri bildirim gönder**. Genel arama yalnız bu yedi sayfayı önerir.
* **Sınır sunucudadır:** Menüden gizlemenin yanında sunucu Root'a varsayılan olarak her şeyi reddeder; yukarıdaki sayfaların dışındaki her istek "Bu alana erişim yetkiniz yok" ile döner. Root canlı veri akışlarına (yayın ilerlemesi, iş durumu, bildirimler) katılmaz; oturum bilgisi yalnız kimlik, izinler ve lisans durumunu içerir.
* **Açılış sayfası:** Root girişten sonra **Kimlik** sayfasına açılır.
* **Kısa oturum:** Root oturumunda boşta kalma süresi en çok 15 dakika, en uzun oturum süresi en çok 1 saattir. **Giriş** sayfasındaki genel süreler daha kısaysa onlar geçerlidir.
* **Alarm:** Root girişi ve Root'un yaptığı her değişiklik Kritik olay olarak Windows Event Log'a (**Easy2Patch** günlüğü) ve açıksa SIEM / Syslog'a yazılır: **7403 Root hesabıyla giriş yapıldı**, **7404 Root hesabıyla değişiklik yapıldı**. İletide değişen ayar, rol ya da kullanıcı, kaynak IP ve sonuç yer alır. Beklemediğiniz bir Root girişi görürseniz Root parolasını değiştirin ve yetkili hesapların girişlerini denetleyin ([Olay kataloğu](../kayitlar/olay-katalogu.md)).
* **Rol değil, sabit hesap:** Root, Roller listesinde bir satır değildir; ona üye (kullanıcı ya da grup) eklenemez, kullanıcı adı değiştirilemez. Yalnız parolası **Giriş › Yerel hesap** kartından değiştirilir. Root oturumu başka bir rolle birleşmez.
* **Lisans geçersizken:** Lisansın süresi dolmuşsa ya da lisans etkin değilse Root **Lisans** ve **Proxy** sayfalarını açabilir; böylece lisans (gerekirse proxy üzerinden) etkinleştirilir. Kimlik, Giriş, Roller ve Kullanıcılar ve 2FA geçerli lisans ister.
* Root bir grubu Roller sayfasında **Administrator** yapabilir; bu hesabın amacına uygundur ve 7404 olayıyla görünür olur.

## Salt okunur görünüm

Bir sayfayı görüntüleme yetkiniz olup değiştirme yetkiniz yoksa sayfanın üstünde "Salt okunur görünüm: değişiklik yapamazsınız" uyarısı görünür; kaydetme, sınama ve işlem düğmeleri gizlenir.

## Erişim ve lisans iletileri

| İleti | Anlamı |
|---|---|
| **Bu alana erişim yetkiniz yok** | Rolünüz bu sayfayı görüntüleyemez. Erişim için yöneticinize başvurun. |
| **Bu özellik lisansınızda yok** | Rolünüz yetkili ama lisansınız bu bölümü kapsamıyor. Lisans türünüzü **Lisans** sayfasında görebilir, daha kapsamlı bir lisansa geçebilirsiniz. |
| **Geçerli bir lisans yok** | Lisans etkinleştirilmemiş, süresi dolmuş ya da devre dışı. **Lisans** sayfasından etkinleştirin. |

Lisans türlerinin hangi kanalları açtığı için [Lisans türleri ve kapsadıkları](../baslarken/lisans-turleri.md) sayfasına bakın.
