# Bildirim gönderilemiyor

[English](../../docs-en/sorun-giderme/bildirim-gonderilemiyor.md)

E-posta ya da Teams bildirimleri gelmiyorsa önce hatanın ayrıntısına bakın. Ayrıntı üç yerde görünür:

1. **Test sonucu** — **Ayarlar › Uyarılar › Bildirim Kanalları** sayfasında form içindeki ya da satırdaki **Test e-postası gönder** / **Test iletisi gönder**. Sonuçtaki **Ne yapmalı** kutusu sorunun adını ve çözümünü, **Adımlar** hatanın hangi aşamada (bağlantı, şifreli bağlantı, oturum açma, gönderim) oluştuğunu, **Sunucuyla yazışma** sunucunun tam yanıtını gösterir. Parolalar, gizli anahtarlar ve erişim belirteçleri `********` olarak gizlendiği için bu bölümü destek talebine ekleyebilirsiniz ([Bildirim kanalları](../ayarlar/uyarilar/bildirim-kanallari.md)).
2. **Teslim geçmişi** — aynı sayfanın altında. **Son hata** sütunu son denemedeki yanıtı ve **Ne yapmalı** başlığını, **Deneme** ve **Sonraki deneme** sütunları yeniden denemelerin durumunu gösterir.
3. **Windows Olay Günlüğü** — Olay Görüntüleyicisi'nde **Uygulamalar ve Hizmet Günlükleri › Easy2Patch** altında bildirim olayları ([Windows Event Log](../ayarlar/gunluk-ve-entegrasyonlar/windows-event-log.md)).

| Olay | Seviye | Anlamı |
|---|---|---|
| 2001 | Bilgi | Bildirim gönderildi. |
| 2002 | Bilgi | Test iletisi gönderildi. |
| 4001 | Uyarı | Bildirim gönderilemedi; yeniden denenecek. |
| 6001 | Hata | Bildirim gönderilemedi; tüm denemeler başarısız oldu. |
| 6002 | Hata | E-posta sunucusu testi başarısız. |
| 6003 | Hata | Teams testi başarısız. |

Windows Event Log'un varsayılan en düşük seviyesi **Warning** olduğundan bilgi olayları (2001, 2002) yalnız seviye düşürülürse yazılır. Tüm bildirim olayları için: [Olay kataloğu](../kayitlar/olay-katalogu.md).

Aşağıdaki tablolarda ilk sütun, test sonucunda ve teslim geçmişinde görünen **Ne yapmalı** başlığı ile sunucunun tipik yanıtıdır.

## E-posta (SMTP)

| Ne yapmalı / sunucu yanıtı | Neden | Çözüm |
|---|---|---|
| **Sunucu oturum açılmasını bekliyor** — `530 5.7.57 Client not authenticated to send mail` | Sunucu oturum açmadan gönderime izin vermiyor: **Kullanıcı adı** boş ya da oturum açılmadı. | Kullanıcı adı ve parolayı girin, **Bağlantı güvenliği** olarak **STARTTLS (port 587)** seçin. Microsoft 365'te **Microsoft 365 – Microsoft Graph (önerilen)** yöntemini kullanın. |
| **SMTP AUTH kapalı** — `535 5.7.139 Authentication unsuccessful, SmtpClientAuthentication is disabled for the Tenant` (ya da `… basic authentication is disabled`) | Kiracıda ya da posta kutusunda SMTP kimlik doğrulaması kapalı, temel kimlik doğrulama devre dışı ya da kiracıda **Güvenlik Varsayılanları** açık. | Posta kutusunda **Kimliği doğrulanmış SMTP**'yi açın (`Set-CASMailbox -Identity <posta kutusu> -SmtpClientAuthenticationDisabled $false`) ya da teslim yöntemini **Microsoft 365 – Microsoft Graph (önerilen)** yapın. Güvenlik Varsayılanları açıkken kullanıcı adı ve parolayla SMTP çalışmaz ([Microsoft 365 ve Teams ayarları](../ayarlar/uyarilar/microsoft-365-ve-teams.md)). |
| **Gönderen adresine izin verilmiyor** — `550 5.7.60 SMTP; Client does not have permissions to send as this sender` | **Gönderen adresi** oturum açan hesaptan farklı ve hesabın bu adres için **Farklı Gönder** (Send As) izni yok. | Gönderen adresini oturum açan posta kutusuyla aynı yapın ya da Exchange'de hesaba bu adres için Send As izni verin. |
| **Kullanıcı adı ya da parola reddedildi** — `535 5.7.3 Authentication unsuccessful` / `535 5.7.8 Error: authentication failed` | Kullanıcı adı veya parola hatalı; çok faktörlü kimlik doğrulaması olan hesapta normal parola kullanıldı. | Kullanıcı adını posta kutusunun tam adresi olarak yazıp parolayı yeniden girin. MFA'lı hesaplarda uygulama parolası ya da Microsoft 365 uygulama kaydı kullanın. |
| **Oturum açmadan önce şifreleme gerekiyor** — `530 5.7.0 Must issue a STARTTLS command first` | Sunucu oturum açmayı yalnız şifreli bağlantıda kabul ediyor; **Bağlantı güvenliği** olarak **Şifresiz** seçili. | **Bağlantı güvenliği** olarak **STARTTLS (port 587)** seçin. |
| **Şifresiz oturum açma** / **Sunucu oturum açma sunmadı** | Kullanıcı adı ve parola şifrelenmeden gönderilecekti ya da sunucu şifrelenmemiş bağlantıda oturum açma seçeneği sunmadı. | **STARTTLS (port 587)** ya da **SSL/TLS (port 465)** seçin. Sunucu oturum açmadan aktarıyorsa **Kullanıcı adı**nı boş bırakın. |
| **Şifreli bağlantı kurulamadı** / **Sunucu sertifikasına güvenilmiyor** — TLS el sıkışması ya da sertifika hatası | Port ile bağlantı güvenliği uyumsuz (587 = **STARTTLS**, 465 = **SSL/TLS**) ya da sunucu sertifikası güvenilir değil (kurum içi sertifika yetkilisi, süresi dolmuş sertifika, sertifikadaki adla **Sunucu adı** farklı). | Portu ve bağlantı güvenliğini eşleştirin. Kurum içi sertifikada sertifika yetkilisinin kök sertifikasını Easy2Patch sunucusunun güvenilen kök sertifika deposuna ekleyin; **Sunucu adı**nı sertifikadaki adla aynı yazın. |
| **Sunucu adı bulunamadı** / **Sunucuya ulaşılamıyor** / **Zamanında yanıt gelmedi** | Sunucu adı veya port yanlış; güvenlik duvarı ya da ağ sağlayıcısı bağlantıyı engelliyor (bazı ağlarda 25 numaralı port kapalıdır). | Adı ve portu doğrulayın. Easy2Patch sunucusunda PowerShell ile deneyin: `Test-NetConnection smtp.office365.com -Port 587`. Güvenlik duvarında çıkışa izin verin. |
| **Aktarmaya izin verilmiyor** — `550 5.7.54 SMTP; Unable to relay recipient in non-accepted domain` / `550 5.7.64 TenantAttribution; Relay Access Denied` | Sunucu dış alıcılara aktarıma (relay) izin vermiyor: oturum açılmadan gönderildi ya da Easy2Patch sunucusunun IP adresi aktarım bağlayıcısında tanımlı değil. | Kimlik doğrulamalı gönderime geçin ya da e-posta yöneticinizden Easy2Patch sunucusunun IP adresine izin veren bir aktarım bağlayıcısı tanımlamasını isteyin. |
| **Alıcı reddedildi** / **Gönderen adresi reddedildi** / **İleti çok büyük** | Sunucu alıcı ya da gönderen adresini kabul etmedi veya ileti boyut sınırını aştı. | Adresleri denetleyin; gönderen olarak genellikle oturum açan posta kutusunun adresini kullanın. Boyut sınırı için ekleri azaltın ya da e-posta yöneticinize sorun. |
| **Ayarlar eksik** | Zorunlu alanlardan biri boş. | Sonuçtaki iletinin adını verdiği alanları doldurup yeniden test edin. |

## Microsoft 365 oturum açma ve Microsoft Graph

| Ne yapmalı / sunucu yanıtı | Neden | Çözüm |
|---|---|---|
| **Microsoft 365 oturumu açılamadı** — `AADSTS7000215` (ya da `AADSTS7000222`) | Client secret geçersiz ya da süresi dolmuş; istemci gizli anahtarının **Değer**'i yerine **Gizli anahtar kimliği** girilmiş. | Uygulama kaydında yeni bir istemci gizli anahtarı oluşturun, **Değer**'i kopyalayıp **Client secret** alanına girin. |
| **Microsoft 365 oturumu açılamadı** — `AADSTS700016` | Uygulama (istemci) kimliği bu kiracıda bulunamadı. | **Tenant ID** ve **Client ID**'yi uygulama kaydının **Genel bakış** sayfasından yeniden kopyalayın. |
| **Microsoft 365 oturumu açılamadı** — `AADSTS90002` | Kiracı bulunamadı. | **Tenant ID**'yi kontrol edin. |
| **Microsoft 365 oturumu açılamadı** — `AADSTS65001` | Uygulama için yönetici onayı verilmemiş. | Uygulama kaydında **API izinleri › Yönetici onayı ver**'e tıklayın. |
| **Microsoft 365 uygulama oturumunu reddetti** — erişim belirteci alındığı hâlde `535 5.7.3` (**Microsoft 365 – uygulama kaydıyla SMTP**) | Exchange Online'da hizmet sorumlusu kaydı (`New-ServicePrincipal`) ya da posta kutusu izni (`Add-MailboxPermission`) eksik, posta kutusunda SMTP kimlik doğrulaması kapalı ya da **Posta kutusu** alanı yanlış. | [Microsoft 365 ve Teams ayarları](../ayarlar/uyarilar/microsoft-365-ve-teams.md) sayfasındaki uygulama kaydıyla SMTP adımlarını tamamlayın. |
| **Microsoft Graph oturumu reddetti** — HTTP `401 Unauthorized` | Belirteç kabul edilmedi: izin **Uygulama izinleri** altında verilmemiş ya da yönetici onayı yok; Tenant ID, Client ID ya da Client secret hatalı. | **API izinleri**'nde Microsoft Graph **Uygulama izinleri** altında `Mail.Send` ekleyin, **Yönetici onayı ver**'e tıklayın; kimlikleri ve Client secret'ı denetleyin. |
| **Microsoft Graph göndermeyi reddetti** — HTTP `403 Forbidden` | Uygulamanın bu posta kutusundan gönderme izni yok: `Mail.Send` onayı eksik ya da uygulama erişim ilkesi / Uygulamalar için RBAC kapsamı bu posta kutusunu içermiyor. | Onayı verin; posta kutusunu ilkenin grubuna ekleyin ve `Test-ApplicationAccessPolicy` ile doğrulayın. İlke değişikliklerinin etkinleşmesi bir saatten uzun sürebilir. |
| **Gönderen posta kutusu bulunamadı** — HTTP `404 Not Found` | **Gönderen posta kutusu** yok ya da bir Exchange Online posta kutusu değil. | Adresi doğrulayın; posta kutusunun Exchange Online'da bulunduğunu kontrol edin. |
| **Hizmet geçici olarak kullanılamıyor** — HTTP `503` | Microsoft 365 geçici olarak yanıt vermiyor. | Bir şey yapmanız gerekmez; bekleyen iletiler otomatik olarak yeniden gönderilir. |

## Teams

| Ne yapmalı / sunucu yanıtı | Neden | Çözüm |
|---|---|---|
| **Teams iletiyi reddetti** — HTTP `400 Bad Request` | Kart reddedildi: iş akışı gelen kartı bir kanala göndermiyor ya da farklı bir şablonla oluşturulmuş. | İş akışını **Web kancası isteği alındığında bir kanala gönder** seçeneğiyle yeniden oluşturup adresi güncelleyin. |
| **İş akışı adresi artık geçerli değil** — HTTP `401` / `403` | İş akışı adresi kabul edilmiyor: kopyalanırken eksik kalmış ya da bozulmuş, iş akışının erişimi değişmiş. | Adresi Teams'teki iş akışından yeniden kopyalayıp **Web kancası adresi** alanına yapıştırın. |
| **İş akışı bulunamadı** — HTTP `404 Not Found` | İş akışı silinmiş ya da kapatılmış; eski bağlayıcı adresi artık yok. | İş akışını Teams'te ya da Power Automate'te açın veya yeniden oluşturun ve yeni adresi girin. |
| **Eski bağlayıcı adresi** — HTTP `410 Gone` | Adres, Microsoft'un kullanımdan kaldırdığı bir Office 365 bağlayıcısına ait. | Kanalda Teams **İş akışları** ile yeni bir adres oluşturup değiştirin ([Microsoft 365 ve Teams ayarları](../ayarlar/uyarilar/microsoft-365-ve-teams.md)). |
| **Gönderim yavaşlatıldı** — HTTP `429 Too Many Requests` | Teams kısa sürede çok fazla istek aldı. | Bir şey yapmanız gerekmez; ileti artan aralıklarla otomatik olarak yeniden gönderilir. Sık oluyorsa uyarı kurallarında özet teslimi ya da yeniden bildirim aralığı kullanın ([Uyarı kuralları](../ayarlar/uyarilar/uyari-kurallari.md)). |
| **Teams adresi değil** — "Bu bir Microsoft Teams ya da Power Automate adresi değil." | Adres `https://` ile başlamıyor ya da desteklenen Microsoft alan adlarından birine ait değil. | Teams'teki iş akışının gösterdiği adresi olduğu gibi kopyalayıp yapıştırın. |
| **Özel ağ adresi** | Adres bir iç ağ adresine çıkıyor; Easy2Patch bu adreslere göndermez. | Teams'teki iş akışının gösterdiği adresi kullanın. |
| **Sunucuya ulaşılamıyor** / **Zamanında yanıt gelmedi** | Easy2Patch sunucusu Teams adresine ulaşamıyor. | **Ayarlar › Genel Ayarlar › Proxy** ayarını ve güvenlik duvarını kontrol edin ([Proxy](../ayarlar/genel-ayarlar/proxy.md)). |

## Sorunu giderdikten sonra

* Önce **Bildirim Kanalları** sayfasında test edin; **Test başarılı** görününce ayarı kaydedin.
* **Teslim geçmişi**nde **Başarısız** durumundaki iletiler kendiliğinden yeniden denenmez; her birinde **Yeniden dene**'ye tıklayın. **Bekliyor** durumundaki iletiler **Sonraki deneme** zamanında yeniden gönderilmeye çalışılır.
* Hata sürüyorsa test sonucundaki **Sunucuyla yazışma** bölümünü ve Easy2Patch olay günlüğündeki ilgili kaydı destek talebinize ekleyin ([Destek için toplanacak bilgiler](destek-icin-bilgi.md)).
