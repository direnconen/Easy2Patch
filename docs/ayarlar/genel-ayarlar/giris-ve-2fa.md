# Giriş (Captcha / 2FA)

[English](../../../docs-en/ayarlar/genel-ayarlar/giris-ve-2fa.md)

**Ayarlar › Genel Ayarlar › Giriş (Captcha / 2FA)** sayfası oturum açmayı güvenli hâle getiren ayarları içerir: iki adımlı doğrulama, captcha, hesap kilitleme, oturum süreleri ve yerleşik yerel hesap. Hesap kilitleme ve oturum alanları önceden **Genel** sayfasındaydı; artık yalnız bu sayfadadır, değerleri korunur ve ayar dışa / içe aktarma dosyasının biçimi değişmez.

Sayfa `settings.login.view` ile görüntülenir, `settings.login.write` ile değiştirilir. Root bu sayfayı görür ve değiştirir ([Root hesabı](../../arayuz/roller-ve-gorunurluk.md#root-hesabı)).

![Giriş ayarları: 2FA, Captcha ve yerel hesap](../../.gitbook/assets/ayarlar-giris.png)

## 2FA ayarları

| Alan | Varsayılan | Sınırlar | Açıklama |
|---|---|---|---|
| **Girişte 2FA kullan** | Kapalı | — | Açıkken kullanıcılar parolanın ardından kimlik doğrulayıcı uygulamadaki tek kullanımlık kodu da girer. Kimlik doğrulayıcısı olmayan kullanıcıdan sonraki girişte kurulum istenir. |
| **Başarısız deneme** | 3 kez | 3–10 | Doğrulama kodunun art arda kaç kez yanlış girilebileceği. Sınıra ulaşan kullanıcı, sıfırlama süresi dolana kadar kod giremez. |
| **Sıfırlama süresi (dk)** | 1 dk | 1–10 | Yanlış kod denemelerinin sayıldığı süre; sınıra ulaşan kullanıcı da bu süre kadar bekler. |

**Kullanıcıları yönet** düğmesi kullanıcıların 2FA kayıt durumunu gösteren **Kullanıcılar ve 2FA** sayfasını açar ([Kullanıcılar ve 2FA](../yonetim/kullanicilar-ve-2fa.md)). Belirli kullanıcıları 2FA'dan muaf tutmak ya da zorunlu kılmak o sayfadan yapılır.

Kullanıcı tarafındaki kurulum ve kurtarma kodları için [İlk giriş](../../baslarken/ilk-giris.md) sayfasına bakın.

## Captcha ayarları

Captcha, otomatik parola deneme saldırılarına karşı giriş ekranında görsel bir doğrulama kodu ister. Kod Easy2Patch sunucusunda üretilir ve doğrulanır; dış bir hizmet kullanılmaz.

| Alan | Varsayılan | Sınırlar | Açıklama |
|---|---|---|---|
| **Captcha gösterimi** | Kapalı | — | **Her girişte**, **Başarısız denemelerden sonra** veya **Kapalı**. |
| **Başarısız deneme eşiği** | 2 kez | 1–10 | **Başarısız denemelerden sonra** seçiliyken: aynı hesap ve adresten bu sayıda başarısız giriş olduktan sonra captcha istenir. |
| **Captcha süresi (sn)** | 60 sn | 60–300 | Gösterilen kodun geçerli kaldığı süre. Süre dolarsa yeni kod istenir. |
| **Kod uzunluğu** | 4 karakter | 4–8 | Görseldeki karakter sayısı. Uzun kod daha güvenlidir ama okunması zorlaşır. |

## Hesap kilitleme

| Alan | Varsayılan | Sınırlar | Açıklama |
|---|---|---|---|
| **Giriş deneme sayısı** | 4 kez | 1–20 | Hesap kilitlenmeden önce art arda yapılabilecek hatalı giriş sayısı. Başarılı bir giriş sayacı sıfırlar. |
| **Kilitlenme süresi (dk)** | 60 dk | 0–1440 | Hatalı giriş hakkı dolan hesabın kilitli kalacağı süre. **0 = hesap kilitlenmez.** Yönetici kilidi **Kullanıcılar ve 2FA** sayfasından daha erken açabilir. |

## Oturum

Oturumun ne kadar açık kalacağını belirler. Süre dolduğunda uyarı penceresi gösterilmez: oturum kapanır, kullanıcı giriş sayfasına yönlendirilir ve giriş sayfasında oturumun neden kapandığı tek satırla yazılır. Yeniden giriş yapınca kullanıcı kaldığı sayfaya döner. Aynı tarayıcıdaki tüm sekmeler birlikte kapanır.

| Alan | Varsayılan | Sınırlar | Açıklama |
|---|---|---|---|
| **Erişim geçerlilik süresi (dk)** | 15 dk | 5–60 | Her isteği yetkilendiren erişim izninin geçerli kaldığı süre. Süre bitince izin arka planda sessizce yenilenir; kullanıcı bunu fark etmez. |
| **Boşta kalma zaman aşımı (dk)** | 30 dk | 5–480 | Fare, klavye veya dokunma girdisi olmadan geçen bu süreden sonra oturum kapanır. Sayfanın kendi kendine yaptığı arka plan yenilemeleri (bildirimler, panolar, günlük sayaçları) etkinlik sayılmaz. Aynı tarayıcının bir sekmesindeki etkinlik diğer sekmeleri de açık tutar. |
| **En uzun oturum süresi (saat)** | 12 sa | 1–24 | Girişten itibaren oturumun en uzun süresi. Kullanıcı sürekli çalışıyor olsa da bu süre dolunca yeniden giriş istenir. |
| **İşlem yapıldıkça oturumu uzat** | Açık | — | Açıkken her yenileme oturumun bitişini ileri taşır (en uzun oturum süresini hiçbir zaman aşmadan); tarayıcı kapalı ya da bilgisayar uykudayken boşta kalma süresi geçerse oturuma dönülemez. Kapalıyken oturumun bitişi girişte en uzun oturum süresine sabitlenir. Boşta kalma zaman aşımı iki durumda da uygulanır. |

**Root** oturumunda boşta kalma süresi en çok 15 dakika, en uzun oturum süresi en çok 1 saattir; buradaki değerler daha kısaysa onlar geçerlidir.

Değişiklikler her oturumun bir sonraki yenilemesinde uygulanır: süreler kısaltılırsa yeni sınırı aşmış açık oturumlar bir sonraki yenilemede kapanır.

**Beni hatırla** seçeneği oturumu uzatmaz; yalnız tarayıcı kapatılıp açıldığında oturumun korunmasını sağlar. Boşta kalma ve en uzun oturum süresi bu seçenekle de geçerlidir.

Sunucu da her yenilemede denetler: en uzun oturum süresi dolmuşsa ya da tarayıcının bildirdiği boşta kalma süresi ayarı aşmışsa yenileme reddedilir. Sunucu tarafındaki denetim yenileme anında yapıldığı için boşta kalan bir oturum, tarayıcı kapalıysa en geç boşta kalma süresi ile erişim geçerlilik süresinin büyüğü + 5 dakika sonra sona erer.

Oturum süre dolumuyla kapandığında denetim kaydına ve (açıksa) Syslog'a bir kez yazılır: **1410 Oturum boşta kaldığı için kapandı**, **1411 Oturum süresi doldu** (kullanıcı, adres ve ayardaki süre). Ayar değişiklikleri ayar değişikliği denetim kaydıyla izlenir ([Olay kataloğu ayarları](../gunluk-ve-entegrasyonlar/olay-katalogu-ayarlari.md)).

Varsayılanların dayanağı:

* NIST SP 800-63B (AAL2): rev. 3'te en geç 12 saatte bir yeniden kimlik doğrulama ve 30 dakika boşta kalma; rev. 4'te (2025) en geç 24 saat ve en çok 1 saat boşta kalma.
* OWASP Session Management Cheat Sheet: düşük riskli uygulamalarda 15–30 dakika boşta kalma; ofis kullanımında 4–8 saat mutlak süre yaygındır.
* Easy2Patch tüm uç noktalara yazılım dağıtan ayrıcalıklı bir yönetim konsoludur; bu yüzden varsayılanlar AAL2'nin sıkı ucundadır: erişim 15 dk, boşta kalma 30 dk, en uzun oturum 12 saat, oturumu uzatma açık.

## Yerel hesap

Bu kart yalnız yönetim ayarlarını görme yetkisi olan kullanıcılara görünür. Dizin bağlantısından bağımsız yerleşik yerel yönetici hesabını yönetir.

| Alan | Açıklama |
|---|---|
| **Kullanıcı adı** | Yerleşik hesabın kullanıcı adı (`root`); değiştirilemez. Dizin bağlantısı çalışmadığında da bu hesapla giriş yapılabilir. |
| **Yeni parola** | Parolayı değiştirmek için yeni parolayı yazın (en az 8 karakter). Boş bırakılırsa mevcut parola korunur. Parola sunucuda geri çevrilemez biçimde saklanır ve hiçbir zaman ekranda gösterilmez. |
| **İlk girişte parola değiştirilmeli** | Açıkken hesap bir sonraki girişte önce parolasını değiştirir. |

> [!WARNING]
> Yerel hesap acil durum erişimi içindir. Güçlü bir parola belirleyin, parolayı güvenli bir kasada saklayın ve hesabı günlük işler için kullanmayın. Root girişi ve Root'un her değişikliği Kritik olay olarak yazılır (**7403**, **7404**).
