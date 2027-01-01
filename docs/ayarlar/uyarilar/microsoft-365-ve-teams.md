# Microsoft 365 ve Teams ayarları

[English](../../../docs-en/ayarlar/uyarilar/microsoft-365-ve-teams.md)

Bu sayfa, Easy2Patch'in bir Microsoft 365 posta kutusundan e-posta göndermesi ve Teams kanallarına bildirim iletmesi için Microsoft 365 ve Entra ID tarafında yapılacak ayarları anlatır. Easy2Patch'teki alanların açıklaması için [Bildirim kanalları](bildirim-kanallari.md) sayfasına bakın.

## Hangi yöntemi seçmeli?

| Teslim yöntemi | Microsoft 365 tarafında gerekenler | Not |
|---|---|---|
| **Microsoft 365 – Microsoft Graph (önerilen)** | Uygulama kaydı, `Mail.Send` uygulama izni ve yönetici onayı | SMTP kimlik doğrulaması gerekmez; SMTP'nin kapalı olduğu kiracılarda da çalışır. |
| **Microsoft 365 – uygulama kaydıyla SMTP** | Uygulama kaydı, `SMTP.SendAsApp` izni, Exchange Online'da hizmet sorumlusu ve posta kutusu izni, posta kutusunda SMTP kimlik doğrulaması | SMTP kullanmak zorundaysanız seçin. |
| **SMTP sunucusu (kullanıcı adı ve parola)** | Posta kutusunda **Kimliği doğrulanmış SMTP** | Microsoft temel kimlik doğrulamayı kullanımdan kaldırıyor; yeni kurulumlarda önerilmez. |

Easy2Patch sunucusundan şu adreslere çıkış izni gerekir:

| Adres | Port | Kullanıldığı yer |
|---|---|---|
| `login.microsoftonline.com` | 443 | Microsoft 365 yöntemlerinde erişim belirteci |
| `graph.microsoft.com` | 443 | Microsoft Graph ile gönderim |
| `smtp.office365.com` | 587 | Microsoft 365 SMTP yöntemleri |
| Teams iş akışı adresleri | 443 | Teams bildirimleri |

## Microsoft Graph (önerilen)

### 1. Uygulama kaydı oluşturun

1. Microsoft Entra yönetim merkezinde **Entra ID › Uygulama kayıtları › Yeni kayıt**'a gidin.
2. Bir ad verin (ör. "Easy2Patch Bildirim"), hesap türü olarak **Yalnızca bu kuruluş dizinindeki hesaplar**ı seçin. Yönlendirme adresi gerekmez. **Kaydet**'e tıklayın.
3. Kaydın **Genel bakış** sayfasındaki **Uygulama (istemci) kimliği** (Client ID) ve **Dizin (kiracı) kimliği** (Tenant ID) değerlerini not edin.

### 2. Mail.Send iznini verin

1. Uygulama kaydında **API izinleri › İzin ekle › Microsoft Graph › Uygulama izinleri**'ni seçin.
2. `Mail.Send` iznini işaretleyip **İzin ekle**'ye tıklayın.
3. **Yönetici onayı ver**'e tıklayın ve iznin durumunun **Verildi** olduğunu doğrulayın.

> [!WARNING]
> **Temsilci izinleri** değil, **Uygulama izinleri** seçilmelidir. Easy2Patch bir kullanıcı adına değil, uygulama olarak gönderir.

### 3. İstemci gizli anahtarı (client secret) oluşturun

1. **Sertifikalar ve gizli anahtarlar › İstemci gizli anahtarları › Yeni istemci gizli anahtarı**'na tıklayın.
2. Bir açıklama ve geçerlilik süresi seçin, **Ekle**'ye tıklayın.
3. Oluşan anahtarın **Değer** sütununu hemen kopyalayın; sayfadan ayrıldıktan sonra bir daha gösterilmez. **Gizli anahtar kimliği** değil, **Değer** kullanılmalıdır.
4. Son kullanma tarihini not edin. Süre dolmadan yeni bir anahtar oluşturup Easy2Patch'te **Client secret** alanına girin; süresi dolan anahtarla gönderim durur.

### 4. Easy2Patch'e girin

**Ayarlar › Uyarılar › Bildirim Kanalları › E-posta sunucusu ekle**:

| Alan | Değer |
|---|---|
| **Teslim yöntemi** | **Microsoft 365 – Microsoft Graph (önerilen)** |
| **Tenant ID** | Dizin (kiracı) kimliği |
| **Client ID** | Uygulama (istemci) kimliği |
| **Client secret** | 3. adımda kopyaladığınız değer |
| **Gönderen posta kutusu** | Bildirimlerin gönderileceği posta kutusu (ör. `easy2patch@contoso.com`) |

**Test e-postası gönder** ile deneyin; **Test başarılı** görününce **Kaydet**'e tıklayın.

### 5. Gönderimi belirli posta kutularıyla sınırlayın (önerilen)

`Mail.Send` uygulama izni, uygulamanın kiracıdaki **her** posta kutusundan gönderebilmesine izin verir. Uygulamayı yalnız Easy2Patch'in kullandığı posta kutusuyla sınırlamanız önerilir:

1. Exchange yönetim merkezinde posta etkin bir güvenlik grubu oluşturun (ör. `easy2patch-gonderenler@contoso.com`) ve gönderen posta kutusunu bu gruba ekleyin.
2. Exchange Online PowerShell'de bir uygulama erişim ilkesi oluşturun ve sınayın:

```powershell
Connect-ExchangeOnline
New-ApplicationAccessPolicy -AppId <ClientId> -PolicyScopeGroupId easy2patch-gonderenler@contoso.com -AccessRight RestrictAccess -Description "Easy2Patch yalnız bu posta kutularından gönderir"
Test-ApplicationAccessPolicy -AppId <ClientId> -Identity easy2patch@contoso.com
```

`Test-ApplicationAccessPolicy` gönderen posta kutusu için **Granted**, gruba üye olmayan bir posta kutusu için **Denied** döndürmelidir. İlke değişikliklerinin etkinleşmesi bir saatten uzun sürebilir; bu sürede test geçici olarak `403` ile başarısız olabilir.

> [!NOTE]
> Microsoft, uygulama erişim ilkelerinin yerine Exchange Online'da **Uygulamalar için RBAC** (RBAC for Applications) kullanılmasını önermektedir. Bu yöntemde izin Exchange Online'da bir yönetim kapsamıyla verilir (`New-ManagementScope`, `New-ManagementRoleAssignment -Role "Application Mail.Send"`). Entra ID'de verilen `Mail.Send` onayı ile Exchange Online'daki rol ataması toplanır; kapsam sınırının işlemesi için Entra ID'deki kiracı genelindeki `Mail.Send` onayını kaldırın.

## Microsoft 365 – uygulama kaydıyla SMTP

Bu yöntemde Easy2Patch `smtp.office365.com` sunucusuna parola yerine uygulama kaydından alınan belirteçle (OAuth) oturum açar.

### 1. Uygulama kaydı ve gizli anahtar

Yukarıdaki **Microsoft Graph (önerilen)** bölümünün 1. ve 3. adımlarını uygulayın: uygulama kaydını oluşturun, Tenant ID ve Client ID'yi not edin, bir istemci gizli anahtarı oluşturun.

### 2. SMTP.SendAsApp iznini verin

1. Uygulama kaydında **API izinleri › İzin ekle › Kuruluşumun kullandığı API'ler**'i seçin ve `Office 365 Exchange Online`'ı bulun.
2. **Uygulama izinleri** altında `SMTP.SendAsApp` iznini işaretleyip **İzin ekle**'ye tıklayın.
3. **Yönetici onayı ver**'e tıklayın.

### 3. Exchange Online'da hizmet sorumlusunu kaydedin ve posta kutusu izni verin

Uygulamanın Exchange Online'da tanınması için hizmet sorumlusu kaydı gerekir. **Kurumsal uygulama nesne kimliği**, **Entra ID › Kurumsal uygulamalar** altında aynı adlı uygulamanın **Genel bakış** sayfasındaki **Nesne Kimliği**'dir (uygulama kaydının nesne kimliği değildir).

```powershell
Connect-ExchangeOnline
New-ServicePrincipal -AppId <ClientId> -ObjectId <Kurumsal uygulama nesne kimliği> -DisplayName "Easy2Patch"
Get-ServicePrincipal | Format-Table DisplayName, AppId, ObjectId, Identity
Add-MailboxPermission -Identity easy2patch@contoso.com -User <hizmet sorumlusu kimliği> -AccessRights FullAccess
```

`<hizmet sorumlusu kimliği>` için `Get-ServicePrincipal` çıktısındaki **Identity** değerini kullanın.

### 4. Posta kutusunda SMTP kimlik doğrulamasını açın

```powershell
Set-CASMailbox -Identity easy2patch@contoso.com -SmtpClientAuthenticationDisabled $false
Get-CASMailbox -Identity easy2patch@contoso.com | Format-List SmtpClientAuthenticationDisabled
```

Posta kutusu ayarı kiracı genelindeki ayarın önüne geçer; kiracıda SMTP kimlik doğrulaması kapalı olsa da bu posta kutusu için açılmış olur.

### 5. Easy2Patch'e girin

| Alan | Değer |
|---|---|
| **Teslim yöntemi** | **Microsoft 365 – uygulama kaydıyla SMTP** |
| **Sunucu adı** | `smtp.office365.com` |
| **Port** | 587 |
| **Bağlantı güvenliği** | **STARTTLS (port 587)** |
| **Posta kutusu** | 3. adımda izin verdiğiniz posta kutusu (ör. `easy2patch@contoso.com`) |
| **Tenant ID** / **Client ID** | Uygulama kaydının kimlikleri |
| **Client secret** | Uygulama kaydında oluşturduğunuz değer |
| **Gönderen adresi** | Aynı posta kutusu |

**Test e-postası gönder** ile deneyin. Test sonucundaki **Oturum açma** adımı `235 2.7.0 Authentication successful` göstermelidir.

## SMTP kullanıcı adı ve parola (Microsoft 365)

> [!WARNING]
> Microsoft, SMTP'de kullanıcı adı ve parolayla oturum açmayı (temel kimlik doğrulama) kullanımdan kaldırmaktadır. Bu yöntem bir süre daha çalışabilir, ancak yeni kurulumlarda **Microsoft Graph** ya da uygulama kaydıyla SMTP yöntemini kullanın (yukarıdaki bölümler); mevcut kurulumları da bu yöntemlerden birine taşıyın.

| Alan | Değer |
|---|---|
| **Teslim yöntemi** | **SMTP sunucusu (kullanıcı adı ve parola)** |
| **Sunucu adı** | `smtp.office365.com` |
| **Port** | 587 |
| **Bağlantı güvenliği** | **STARTTLS (port 587)** |
| **Kullanıcı adı** | Posta kutusunun tam adresi (ör. `alerts@contoso.com`) |
| **Parola** | Posta kutusunun parolası ya da uygulama parolası |
| **Gönderen adresi** | Aynı posta kutusu ya da bu hesabın **Farklı Gönder** (Send As) izni olan bir adres |

Bu yöntemin çalışması için:

* Posta kutusunda **Kimliği doğrulanmış SMTP** açık olmalıdır: Exchange yönetim merkezinde **Alıcılar › Posta kutuları** → posta kutusu → **E-posta uygulamalarını yönet** → **Kimliği doğrulanmış SMTP**. PowerShell ile: `Set-CASMailbox -Identity alerts@contoso.com -SmtpClientAuthenticationDisabled $false`.
* Kiracıda SMTP kimlik doğrulaması kapalıysa ve posta kutusunda ayrıca açılmadıysa, ya da kiracıda **Güvenlik Varsayılanları** açıksa oturum açılamaz; test `535 5.7.139` hatası verir.
* Hesapta çok faktörlü kimlik doğrulama (MFA) açıksa parola yerine bir **uygulama parolası** gerekir; kuruluşunuzun uygulama parolalarına izin vermesi gerekir. Koşullu erişim ilkeleri temel kimlik doğrulamayı engelliyorsa bu yöntem çalışmaz.

## Teams iş akışları

Microsoft, Teams'teki Office 365 bağlayıcılarını (**Gelen Web Kancası** dahil) kullanımdan kaldırdı. Easy2Patch bildirimleri için her kanalda Teams **İş akışları** ile bir adres oluşturun:

1. Teams'te bildirim gönderilecek kanalı açın ve **•••** (Diğer seçenekler) menüsünden **İş akışları**'nı seçin.
2. **Web kancası isteği alındığında bir kanala gönder** (Post to a channel when a webhook request is received) seçeneğini seçin.
3. İş akışına bir ad verin, istenirse bağlantıyı onaylayın, ekibi ve kanalı doğrulayıp adımları tamamlayın.
4. Sonda gösterilen adresi kopyalayın.
5. Easy2Patch'te **Ayarlar › Uyarılar › Bildirim Kanalları › Teams ekle**'ye tıklayın, adresi **Web kancası adresi** alanına yapıştırın ve **Test iletisi gönder** ile deneyin. Test sonucundaki **Sunucu yanıtı** adımı `HTTP 202 Accepted` göstermelidir.

Easy2Patch adresin türünü kendiliğinden tanır ve kartı buna göre gönderir:

| Adres | Tür | Gönderilen kart |
|---|---|---|
| `*.logic.azure.com`, `*.powerplatform.com`, `*.powerautomate.com` | **İş akışı** | Adaptive Card |
| `*.webhook.office.com` | **Eski bağlayıcı** | Bağlayıcının kart biçimi; bağlayıcı kapatıldığında çalışmaz |

* Yalnız `https://` ile başlayan ve yukarıdaki alan adlarından birine ait adresler kabul edilir. Özel ağ adreslerine (iç IP adresleri, sunucu adları) gönderim yapılmaz.
* Teams'e gönderimde **Ayarlar › Genel Ayarlar › Proxy** sayfasındaki vekil sunucu ayarı kullanılır ([Proxy](../genel-ayarlar/proxy.md)); vekil sunucu yukarıdaki adreslere izin vermelidir.
* İş akışı, onu oluşturan kullanıcının bağlantısıyla çalışır. Kullanıcının hesabı kapatılırsa iş akışı durur; iş akışını bir hizmet hesabıyla oluşturun ya da iş akışına ikinci bir sahip ekleyin.
* Bir iş akışını silerseniz ya da kapatırsanız adresi geçersiz olur; Teams testi `404` verir. Yeni bir iş akışı oluşturup adresi Easy2Patch'te güncelleyin.

Teams kartındaki **Easy2Patch'te aç** düğmesi sitenin IIS adresiyle gider; hangi adresin seçildiği ve bağlantı açılmadığında yapılacaklar için [Bildirim bağlantıları hangi adresle gider](bildirim-kanallari.md#bildirim-bağlantıları-hangi-adresle-gider) bölümüne bakın.

Sorun yaşıyorsanız: [Bildirim gönderilemiyor](../../sorun-giderme/bildirim-gonderilemiyor.md).
