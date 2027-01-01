# Proxy

[English](../../../docs-en/ayarlar/genel-ayarlar/proxy.md)

**Ayarlar › Genel Ayarlar › Proxy** sayfası, Easy2Patch'in internete giden **bütün** bağlantılarının hangi vekil sunucu (proxy) üzerinden gideceğini belirler. Kurumunuzda internete doğrudan çıkış yoksa bu sayfayı lisansı etkinleştirmeden önce doldurun ve **Vekili test et** ile denetleyin.

![Proxy ayarları](../../.gitbook/assets/ayarlar-proxy.png)

| Alan | Varsayılan | Açıklama |
|---|---|---|
| **Proxy kullan** | Kapalı | Açıkken internete giden bütün bağlantılar bu vekil üzerinden gider. Kapalıyken işletim sisteminin vekil ayarı kullanılır (sunucularda genellikle yoktur, yani doğrudan bağlantı). |
| **Sunucu** | — | Vekil sunucunun adı veya IP adresi (ör. `proxy.corp.local`). Proxy açıkken zorunludur; boş, boşluk içeren ya da 253 karakterden uzun ad kaydedilmez. `http://proxy:3128` biçiminde yazılırsa yalnız ad alınır. İşletim sisteminin vekili kullanılacaksa **Proxy kullan** kapalı bırakılır. |
| **Port** | 8080 | Vekilin dinlediği port. Zorunlu; 1–65535 dışındaki değer kaydedilmez. |
| **Kimlik doğrulama** | Uygulama havuzu kimliği | Aşağıdaki tabloya bakın. |
| **Kullanıcı adı** | — | Kullanıcı adı ve parola türlerinde zorunlu (ör. `svc_proxy` ya da `ETKİALANI\svc_proxy`). |
| **Parola** | — | Sunucuda şifreli saklanır, hiçbir günlüğe yazılmaz. Kayıtlı parola maskeli görünür ve altında **Kayıtlı** yazar; değiştirmediğiniz sürece korunur. **Sunucu, port ya da kullanıcı adı değiştirilirse kayıtlı parola yeni değerlerle kullanılmaz:** alanın altında "parolayı yeniden girin" yazar, kaydetme ve test parola yeniden girilene kadar yapılmaz (sunucu da aynı kuralı uygular; kayıtlı parola başka bir vekile gönderilmez). |
| **Etki alanı** | — | NTLM ve Kerberos için hesabın Windows etki alanı (ör. `CORP`). Kullanıcı adında `ETKİALANI\kullanıcı` yazılmışsa gerekmez. |
| **Vekilsiz erişilecek adresler** | — | Doğrudan (vekilsiz) erişilecek yerel ağ adresleri; `;` ya da satır sonuyla ayrılır. Biçimler: `sunucu.corp.local`, `*.corp.local` (alan ve altındaki her ad), `10.*`, `192.168.1.*`, `10.0.0.0/8`, `fd00::/8`, tek adres, `<local>` (noktasız adlar). Tanınmayan girdi kaydı engeller. |
| **Noktasız sunucu adlarına vekilsiz eriş** | Açık | `sccm01` gibi nokta içermeyen adlar yerel ağ sayılır. |

Kaydederken sunucu da denetler: port 1–65535, proxy açıkken sunucu adı, atlama listesindeki her girdinin tanınması ve alan uzunlukları (sunucu 260, kullanıcı adı ve etki alanı 256, parola 512, atlama listesi 4000 karakter). Uymayan değer kaydedilmez ve nedeni ilgili alanla birlikte bildirilir.

## Gerekli izinler

| İşlem | İzin |
|---|---|
| Sayfayı ve **Erişilmesi gereken adresler** listesini görmek | Genel ayarları görüntüleme (`settings.general.view`) |
| Kaydetmek ve **Vekili test et** | Genel ayarları değiştirme (`settings.general.write`) |

Rollerin hangi izinleri taşıdığı: [Roller](../yonetim/roller.md).

Uygulamanın kendi adresi (`localhost`, `127.0.0.1`, `::1`) her zaman doğrudan gider. SQL Server, SMS Provider, WSUS ve Syslog bağlantıları vekil kullanmaz (yerel ağ).

## Kimlik doğrulama türleri

| Tür | Ne gönderilir | Ne zaman seçilir |
|---|---|---|
| **Uygulama havuzu kimliği (Windows tümleşik) ya da anonim** | Kullanıcı adı gönderilmez. Vekil Windows tümleşik kimlik (NTLM / Kerberos) isterse IIS uygulama havuzunun hesabı yanıtlar. | Anonim vekil ya da havuz hesabına (ör. `CORP\svc_e2p` veya bilgisayar hesabı) izin veren vekil. 4.0'daki "anonim" seçeneği de budur. |
| **Kullanıcı adı ve parola (vekilin sunduğu yöntem)** | Vekilin sunduğu en güçlü yöntem: Kerberos (Negotiate), NTLM, Digest, Basic. | Vekil birden fazla yöntem sunuyorsa ya da hangisini sunduğundan emin değilseniz. |
| **Kullanıcı adı ve parola: Basic** | Yalnız Basic. | Basic dışında yöntem sunmayan vekil. Parola vekile kodlanmış (şifresiz) gider; vekil bağlantısını yerel ağda tutun. |
| **Kullanıcı adı ve parola: NTLM** | Yalnız NTLM (parola vekile hiç gönderilmez). | NTLM kullanan vekil; Basic'e düşülmesi istenmiyorsa. |
| **Kullanıcı adı ve parola: Kerberos (Negotiate)** | Yalnız Negotiate (Kerberos; olmazsa SSPI içinde NTLM). | Kerberos kullanan vekil. Vekil sunucu için `HTTP/<vekil adı>` SPN'i tanımlı olmalı; vekil IP adresiyle yazılırsa Kerberos yerine NTLM kullanılır. |

Vekil kimliği reddederse (HTTP 407) olaylarda ve test tablosunda neden **vekil kimlik doğrulaması** olarak ayrı görünür.

## Vekili test et

**Vekili test et** düğmesi formdaki (kaydedilmemiş olabilir) değerlerle her hedef sınıfı için uygulamanın kuracağı bağlantıyı dener ve tablo gösterir: hedef, adres, kullanılan vekil (ya da *doğrudan*), sonuç ve süre.

Hedefler lisansınıza ve yapılandırmanıza göre oluşur ve **Erişilmesi gereken adresler** listesiyle aynıdır: Microsoft Defender satırı (ortam skoru için) yalnız Defender yeteneği olan lisansla, Intune içerik yükleme yalnız Intune lisansıyla, Microsoft oturum açma ve Graph yalnız Intune ya da Defender yeteneği olan lisansla (ya da Microsoft Graph ile e-posta tanımlıysa) görünür; süresi dolmuş lisansta bu satırlar yoktur.

| Hedef | Denenen |
|---|---|
| Lisans, Katalog | `license.arksoft.com.tr:443` |
| Microsoft oturum açma | `login.microsoftonline.com:443` |
| Microsoft Graph | `graph.microsoft.com:443` |
| Microsoft Defender (ortam skoru) | `api.securitycenter.microsoft.com:443` |
| Intune içerik yükleme | `*.blob.core.windows.net:443` için deneme adı. Gerçek yükleme adresleri yalnız yükleme sırasında oluştuğundan sonuç **Vekil izin verdi (deneme adı yok)** olabilir; bu beklenen sonuçtur. **Vekil engelledi** ise vekilde `*.blob.core.windows.net` iznini verin. |
| Zaman damgası sunucusu | Sertifika ayarlarında seçili sunucuya gerçek bir RFC 3161 zaman damgası isteği. |
| E-posta sunucusu | Tanımlı her SMTP sunucusu için vekil üzerinden `CONNECT sunucu:port` (Microsoft Graph ile gönderen sunucular Graph satırındadır). |
| Teams bildirimi | Tanımlı webhook adreslerinin yalnız sunucu adı (adresin gizli bölümü kullanılmaz, ileti gönderilmez). |
| Telegram bildirimi | `api.telegram.org:443` (Telegram kanalı tanımlıysa; ileti gönderilmez). |
| Üretici indirme sunucusu | Plandaki ürünlerin kurulum dosyası adreslerindeki en sık kullanılan en çok 10 sunucu (yalnız sunucu adı ve port). |
| CISA KEV listesi | `www.cisa.gov:443` — aktif sömürülen açıklar listesi (isteğe bağlı; erişilemezse KEV bilgisi gösterilmez). |

Sonuçlar: **Erişildi**, **Vekil kimliği reddetti** (HTTP 407), **Vekil engelledi** (vekilin HTTP durum koduyla), **Erişilemedi**, **Zaman aşımı**, **Vekil ayarı okunamadı**.

## Vekilin kullanıldığı yerler

Proxy açıkken istisnasız şu bağlantıların tamamı vekil üzerinden gider:

* Lisans etkinleştirme, yeniden kontrol, kayıt, demo isteği, sürüm denetimi, geri bildirim,
* Katalog eşitlemesi (katalog paketinin indirilmesi),
* Kurulum dosyalarının üretici adreslerinden indirilmesi, özel uygulamalarda **URL'den indir** ve adres doğrulaması,
* Intune ve Entra ID belirteç alma (`login.microsoftonline.com`), Microsoft Graph çağrıları, Intune içerik yükleme ve dışa aktarma indirmeleri (Azure Blob),
* Entra ID ile oturum açma doğrulaması (OpenID meta verisi, imza anahtarları, kullanıcı / grup arama),
* Microsoft Defender for Endpoint (yalnız ortam skoru),
* Zaman damgası: SCCM betik imzası ve denetim kaydı mührü,
* E-posta bildirimleri: Microsoft Graph ile gönderim ve SMTP (vekil üzerinden `CONNECT`), Microsoft 365 / Google oturum açma,
* Teams ve Telegram bildirimleri, zamanlanmış raporların Teams iletileri.

Vekil ayarı kaydedildiği anda sonraki bağlantıda geçerli olur (uygulamayı yeniden başlatmak gerekmez). Ayar veritabanı geçici olarak okunamazsa son bilinen ayar kullanılır; ayar hiç okunamamışsa bağlantı **doğrudan denenmez**, hata olarak bildirilir.

## Erişilmesi gereken adresler

Sayfanın altındaki **Erişilmesi gereken adresler** tablosu, sunucunun erişmesi gereken bütün dış adresleri salt okunur listeler: hedef ve amacı, adres, port ve **Gerekli** / **İsteğe bağlı**. Liste lisansınıza ve tanımlı bildirim kanallarınıza göre oluşur; **Vekili test et** aynı listeyi dener. Ayrıntılı tablo ve engellenirse ne olacağı: [Erişilmesi gereken adresler](../../kurulum/erisilmesi-gereken-adresler.md).

## Vekil yöneticisine verilecek adres listesi

Vekilde aşağıdaki hedeflere **HTTPS (CONNECT 443)** izni verilmelidir:

| Adres | Ne için |
|---|---|
| `license.arksoft.com.tr` | Lisans ve katalog |
| Üreticilerin kurulum dosyası adresleri (katalogdaki ürünlere göre değişir; HTTP 80 ve HTTPS 443) | Kurulum dosyası indirme |
| `login.microsoftonline.com` | Intune, Entra ID, ortam skoru, Microsoft 365 e-posta oturum açma |
| `graph.microsoft.com` | Intune, Entra ID, ortam skoru, Microsoft Graph e-posta |
| `*.blob.core.windows.net` | Intune içerik yükleme ve dışa aktarma indirmesi |
| `api.securitycenter.microsoft.com` | Ortam skoru: Microsoft Defender for Endpoint ölçütleri (kullanılıyorsa; yayın için değil) |
| Zaman damgası sunucuları (HTTP 80): seçili sunucu, `timestamp.digicert.com`, `timestamp.sectigo.com`, `timestamp.globalsign.com` | Betik imzası ve denetim mührü |
| SMTP sunucusu ve portu (ör. `smtp.office365.com:587`, `smtp.gmail.com:587`; CONNECT izni gerekir) | E-posta bildirimleri. Vekil SMTP portuna CONNECT izni vermiyorsa Microsoft 365 için **Microsoft Graph** gönderim yöntemini seçin (HTTPS 443). |
| `oauth2.googleapis.com` (Google ile gönderim kullanılıyorsa) | Google e-posta oturum açma |
| Teams webhook sunucuları (`*.logic.azure.com`, `*.powerplatform.com`, `*.powerautomate.com`, `*.webhook.office.com`) ve `api.telegram.org` | Bildirim kanalları |
| `www.cisa.gov` (isteğe bağlı) | CISA aktif sömürülen açıklar listesi (KEV), günde bir; erişilemezse KEV bilgisi gösterilmez |

## Vekil kullanılamayan bağlantılar

* **SQL katalog kaynağı:** katalog kaynağı paket (zip) yerine bir SQL Server veritabanına bağlanacak şekilde ayarlanmışsa bu bağlantı vekil üzerinden geçemez (SQL Server protokolü HTTP vekilini desteklemez). Bu SQL sunucusu yerel ağda olmalı ya da güvenlik duvarında ayrıca izin verilmelidir. Varsayılan paket (zip) modu vekili kullanır.
* **WSUS paket yayınının zaman damgası:** WSUS'a yerel yayında paketin imzası ve zaman damgası, SCCM/WSUS yardımcısının çalıştığı sunucuda Microsoft WSUS yönetim bileşeni tarafından alınır; bu bileşen Easy2Patch'in vekil ayarını değil, o sunucunun **WinHTTP vekil ayarını** kullanır. Vekil zorunlu ağlarda o sunucuda yönetici olarak `netsh winhttp set proxy proxy-server="proxy.corp.local:8080" bypass-list="<local>;*.corp.local"` çalıştırın (kimlik isteyen vekillerde WinHTTP, makine hesabıyla Windows tümleşik kimlik kullanır).
* **İşletim sistemi ve IIS** bileşenlerinin kendi bağlantıları (Windows Update, sertifika iptal listesi indirme) Windows'un vekil ayarını kullanır.

> [!NOTE]
> Proxy sunucunuz SSL denetimi (araya girme) yapıyorsa, proxy'nin kök sertifikası Easy2Patch sunucusunda güvenilir olmalıdır. Aksi hâlde **Yalnızca güvenilir SSL siteleri** açıkken bağlantılar sertifika hatasıyla başarısız olur.
