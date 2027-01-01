# WSUS SSL

[English](../../../docs-en/ayarlar/yonetim/wsus-ssl.md)

**Ayarlar › Yönetim › WSUS SSL** sayfası Easy2Patch'in WSUS (ve SCCM kullanıyorsanız yazılım güncelleştirme noktası) ile HTTPS üzerinden çalışmasını birkaç tıkla kurar ve gerekirse HTTP'ye geri döndürür. Sayfa WSUS sunucusunu ve SCCM yapılandırmasını **değiştirir**; hiçbir değişiklik kendiliğinden yapılmaz, her değişiklik sizin onayınızla başlar.

Sayfayı **görmek** için `settings.wsusssl.view` izni gerekir: **Read-Only**, **Update Manager** ve **Administrator** rollerinde vardır. Bu izinle durum özeti, son denetim ve süren ya da son işlemin adımları salt okunur görünür; düğmeler kapalıdır. Durumu yenilemek, ayar kaydetmek, akışı yürütmek, **Düzelt**, PFX içe aktarma, betik paketi ve **HTTP'ye geri dön** için ayrıca `settings.wsusssl.manage` izni gerekir; bu izin yalnız **Administrator** rolündedir. WSUS yeteneği içeren her lisans yeterlidir; SCCM'e ait bölümler (güncelleştirme noktası, 3. taraf ayarları, istemci imza güveni, eşitleme ve tarama durumu) için **Advanced**, **Enterprise** ya da **Demo** lisansı gerekir; SCCM lisansı yoksa bu bölümler görünmez. Ayrıntı: [Lisansa göre görünen özellikler](../../lisans/lisansa-gore-ozellikler.md).

> [!NOTE]
> Hesap, WinRM, port, sertifika, SCCM konsolu ve veritabanı gereksinimleri [Gereksinimler ve izinler › WSUS SSL](../../kurulum/gereksinimler-ve-izinler.md#12-wsus-ssl) bölümündedir. Ön koşulları önceden denetlemek için [Kurulum ön koşulları › WSUS SSL denetimi](../../kurulum/on-kosullar-powershell.md#8-wsus-ssl-ön-koşul-denetimi-salt-okunur) betiğini kullanabilirsiniz.

## Sayfa nasıl çalışır?

Sayfa açıldığında **son bilinen durum hemen** görünür (son denetim Easy2Patch veritabanında saklanır). Son denetim beş dakikadan eskiyse durum arka planda yenilenir; bu sırada eski değerler ve zamanı ekranda kalır, "Yenileniyor…" yazar.

Özet beş satırdır:

| Satır | Anlamı |
|---|---|
| **WSUS** | WSUS'un durumu: **HTTPS (8531)**, **HTTP (8530)**, **Kısmen** (bazı ayarlar SSL'de, bazıları değil) ya da **Bilinmiyor** (sunucu okunamadı). |
| **SCCM güncelleştirme noktası** | Bu WSUS sunucusundaki yazılım güncelleştirme noktasının HTTPS / HTTP durumu (yalnız SCCM lisansında ve WSUS bağımsız değilse). |
| **Easy2Patch bağlantısı** | Easy2Patch'in WSUS'a bağlandığı adres ve protokol ([Bağlantı › WSUS](../baglanti-ayarlari/wsus.md)). |
| **SCCM 3. taraf güncellemeler** | Güncelleştirme noktası bileşeninde ve varsayılan istemci ayarlarında 3. taraf güncellemelerin durumu (**Açık**, **Kapalı**, **Kısmen**). |
| **İstemci imza güveni** | WSUS imza sertifikasının istemcilere SCCM ile dağıtılıp dağıtılmadığı; sertifika değiştiyse **Güncel değil** ve **Güncelle** düğmesi. |

Ana düğme duruma göre değişir:

* WSUS HTTP'deyse **SSL'e geçir**, kısmen SSL'deyse **Tamamla**: dört adımlı akışı açar.
* WSUS HTTPS'teyse **Yeniden doğrula** (doğrudan 4. adım) ve **Sertifikayı değiştir** (2. adımdan başlar).
* **⋯** menüsünde **HTTP'ye geri dön** ve **Elle yapılacaklar (betik paketi)** bulunur.

**Son işlem** satırı son işlemin adını, sonucunu ve zamanını gösterir; **Ayrıntı** adımları açar. **Teknik ayrıntı** bölümünde IIS HTTPS bağlaması, SSL zorunluluğu (5 web hizmetinden kaçında açık), HTTP kalan dizinler ve WSUS SSL ayarı (kayıt defteri) satırları vardır.

Akış dört adımdır: **Ön kontrol → Sertifika → Uygula → Doğrula**. Akışı istediğiniz an **Kapat** ile kapatabilirsiniz; ayarlar alan alan kaydedildiği için hiçbir şey kaybolmaz. Akışın kaldığı adım Easy2Patch veritabanında saklanır: sayfa akış açıkken kapandıysa yeniden açıldığında doğrudan o adımda açılır; **Kapat** ile kapattıysanız **SSL'e geçir** / **Tamamla** akışı kaldığı adımdan sürdürür. **Doğrula** adımında **Bitir** kaydı siler.

İşlem sürerken WSUS SSL ayarları kaydedilmez (sunucu "Başka bir WSUS SSL işlemi sürüyor" yanıtını verir, alanlar kilitlenir); işlem bitince yeniden düzenlenebilir.

## Ön kontrol

Kullanıcı bir şey yazmaz. WSUS sunucusunun adı **Bağlantı › WSUS** ayarından bulunur (kısa ad ise DNS'teki tam adı kullanılır). Easy2Patch, WSUS bu sunucudaysa işlemleri burada; değilse uzak bağlantıyla (WinRM) ve kendi hesabıyla (Kerberos) çalıştırır. **Değiştir** yalnız sunucu adını açar; öneriler Easy2Patch'in WSUS bağlantısından, DNS'ten, WSUS sunucusunun kendi adından ve sertifikalardaki adlardan gelir.

Her denetim bir satırdır: yeşil (tamam), sarı (uyarı; ilerlemeyi engellemez) ya da kırmızı (sorun; **İleri** kapalı kalır). Kırmızı ve sarı satırların yanında **Nasıl?** bu sayfadaki ilgili bölümü açar.

Uzak sunucu bağlantıyı reddederse (erişim reddedildi, uzak bağlantı kurulamadı, hesap yönetici değil) aynı satırda **Hesap girin** açılır: hesabı (`ETKİALANI\kullanıcı`) ve parolasını yazıp **Kaydet ve yeniden dene**'ye basın. Parola şifreli saklanır, ekrana ve günlüklere yazılmaz.

### Yönetici yetkisi

İşlemi yapan hesap WSUS sunucusunda yerel **Administrators** grubunda olmalıdır: WSUS bu sunucudaysa Easy2Patch uygulama havuzunun kimliği, uzaktaysa Easy2Patch'in kendi hesabı ya da girdiğiniz uzak bağlantı hesabı. Denetim: WSUS sunucusunda `Get-LocalGroupMember Administrators`.

### WinRM erişimi

Uzak WSUS sunucusu PowerShell uzak bağlantısıyla (WinRM) yönetilir. WSUS sunucusunda bir kez yönetici olarak çalıştırın:

```powershell
Enable-PSRemoting -Force
```

Easy2Patch sunucusundan sınayın: `Test-WSMan wsus01.contoso.local` ve `Test-NetConnection wsus01.contoso.local -Port 5985` (HTTPS dinleyici kullanıyorsanız 5986). Etki alanında sunucuyu **tam adla** yazın (IP ile Kerberos çalışmaz). Etki alanı dışındaki sunucularda Easy2Patch sunucusunun `TrustedHosts` listesine WSUS sunucusu eklenmelidir. Uzak bağlantı HTTPS kullanacaksa **Gelişmiş › Uzak bağlantıda HTTPS** seçeneğini açın.

### WSUS ve IIS

WSUS rolü kurulu ve **WSUS Administration** IIS sitesi bulunmalıdır. IIS ya da site bulunamazsa WSUS kurulumunu onarın (`Sunucu Yöneticisi › Rol ve özellik ekle`).

### SSL portu

SSL portu (varsayılan **8531**) boş olmalı ya da zaten WSUS sitesine bağlı olmalıdır. Başka bir IIS sitesi bu portu kullanıyorsa o sitenin bağlamasını değiştirin ya da **Gelişmiş › SSL portu** ile başka bir port seçin. Portta başka bir sertifika bağlıysa sarı uyarı görünür; **Uygula** seçilen sertifikayı bağlar.

Güvenlik duvarında 8531'i açmak için (WSUS sunucusunda):

```powershell
New-NetFirewallRule -DisplayName 'WSUS SSL 8531' -Direction Inbound -Protocol TCP -LocalPort 8531 -Action Allow
```

### Ad çözümleme

WSUS sunucu adı hem WSUS sunucusunda hem Easy2Patch sunucusunda DNS'te çözümlenmelidir. `Resolve-DnsName wsus01.contoso.local` ile denetleyin; gerekiyorsa DNS'e A kaydı ekleyin. Ad sunucunun kendi adı değilse (takma ad, yük dengeleyici) sarı uyarı görünür; sertifikada bu ad bulunduğu sürece sorun değildir.

### SCCM güncelleştirme noktası

SCCM lisansında, bu WSUS sunucusunda bir yazılım güncelleştirme noktası (SUP) bulunursa **Uygula** onu da HTTPS'e geçirir. Bulunamazsa sarı uyarı görünür ve SUP adımı atlanır. Güncelleştirme noktası başka bir adla kayıtlıysa **Gelişmiş › SCCM güncelleştirme noktası sunucusu** alanına o adı yazın; site kodu boşsa SCCM bağlantısından bulunur.

### ConfigMgr konsolu

SCCM adımları (güncelleştirme noktası, 3. taraf ayarları, istemci imza güveni, eşitleme durumu) Easy2Patch sunucusundaki **ConfigMgr konsolunun** PowerShell modülüyle yapılır. Konsol yoksa kurun ya da onarın; `$env:SMS_ADMIN_UI_PATH` değişkeni dolu olmalıdır. Konsolu kuramıyorsanız betik paketindeki SCCM betiklerini konsolu olan bir bilgisayarda çalıştırın.

### Alt WSUS sunucuları

Bu WSUS sunucusundan eşitleyen alt (downstream) WSUS sunucuları varsa sarı uyarıda adları yazar. SSL'e geçtikten sonra her alt sunucuda eşitleme HTTPS'e çevrilmelidir. Alt sunucuda yönetici olarak:

```powershell
Set-WsusServerSynchronization -UssServerName wsus01.contoso.local -PortNumber 8531 -UseSsl
```

WSUS yönetim konsolları da sunucuya **Sunucuya bağlan › SSL kullan › Port 8531** ile bağlanmalıdır.

### Özel istemci ayarları

SCCM'de yazılım güncelleştirmelerini yapılandıran **özel istemci ayarları** varsa, atandıkları koleksiyonlarda varsayılan istemci ayarının yerine geçer. **Göster** adlarını, önceliklerini ve koleksiyonlarını listeler. Easy2Patch bu özel ayarları **değiştirmez**; 3. taraf güncellemelerin bu koleksiyonlarda çalışması için ilgili özel ayarda **Yazılım güncelleştirmeleri › Üçüncü taraf yazılım güncelleştirmelerini etkinleştir = Evet** ayarını SCCM konsolundan kendiniz yapın.

## Sertifika

Liste WSUS sunucusunun bilgisayar deposundan (`LocalMachine\My`) okunur; yalnız **sunucu kimlik doğrulaması** amaçlı (Enhanced Key Usage: `1.3.6.1.5.5.7.3.1`) sertifikalar görünür.

* **Uygun sertifikalar** kart olarak listelenir. Tek uygun sertifika varsa **kendiliğinden seçilir**; birden çoksa adı WSUS sunucu adıyla birebir eşleşen, CA'nın verdiği ve en uzun geçerli olan seçilir. Başka bir kartı seçtiğinizde seçim hemen kaydedilir; ayrı "Kaydet" yoktur.
* Kartta veren, bitiş tarihi ve kalan gün ile kısa denetimler yazar: **Ad eşleşiyor**, **Özel anahtar**, **Zincir**, **Anahtar uzunluğu**, **İmza**, **Geçerlilik**. **Ayrıntı** sertifikadaki adları, parmak izini ve şablonu açar.
* **Uygun olmayan** sertifikalar kapalı bölümdedir; her biri tek satırda nedeniyle yazar (özel anahtar yok, süresi dolmuş, ad sertifikada yok, Easy2Patch sunucusu kök sertifikaya güvenmiyor, anahtar kısa, MD5 imza, CA sertifikası).

Sertifikanın karşılaması gerekenler: özel anahtar WSUS sunucusunda; geçerlilik tarihleri içinde; WSUS sunucu adı sertifikadaki adlar (SAN) arasında (tek düzey joker kabul edilir: `*.contoso.local`, `wsus01.contoso.local` adını kapsar); zincir hem WSUS sunucusunda hem Easy2Patch sunucusunda güvenilir; RSA en az 2048 bit (ECDSA en az 256 bit); imza SHA-256 ya da üstü (SHA-1 uyarı, MD5 kabul edilmez); CA sertifikası değil.

### Sertifika alma

Kurumsal CA (AD CS) kullanıyorsanız WSUS sunucusunda **certlm.msc › Kişisel › Tüm Görevler › Yeni Sertifika İste** ile **Web Sunucusu** (ya da kurumunuzun SSL) şablonundan sertifika isteyin. **Konu Diğer Adı** bölümüne **DNS = wsus01.contoso.local** (istemcilerin kullandığı ad) ekleyin. Komut satırından isteğe bağlı yol:

```ini
; wsus-ssl.inf
[NewRequest]
Subject = "CN=wsus01.contoso.local"
KeyLength = 2048
MachineKeySet = TRUE
Exportable = FALSE
[RequestAttributes]
CertificateTemplate = WebServer
SAN = "dns=wsus01.contoso.local"
```

```powershell
certreq -new wsus-ssl.inf wsus-ssl.req
certreq -submit wsus-ssl.req wsus-ssl.cer
certreq -accept wsus-ssl.cer
```

Sertifika başka bir yerde üretildiyse **PFX içe aktar** ile sayfadan alabilirsiniz. Easy2Patch AD CS'den kendiliğinden sertifika istemez.

### Özel anahtar

Sertifikanın özel anahtarı WSUS sunucusunda olmalı ve okunabilmelidir. Seçili sertifikanın özel anahtarı **okunamıyorsa** kartta **Düzelt** görünür: onayınızla WSUS sunucusunda anahtar dosyasına WSUS IIS havuzu (`IIS AppPool\WsusPool`) için **okuma** izni eklenir. Önceki izinler değiştirilmeden önce `%ProgramData%\Easy2Patch\WsusSsl\key-acl-<tarih>.txt` dosyasına (dosya yolu ve SDDL) yazılır ve Easy2Patch kaydında saklanır. Geri almak için WSUS sunucusunda:

```powershell
$file = 'C:\ProgramData\Microsoft\Crypto\Keys\<dosya>'      # key-acl-<tarih>.txt dosyasının ilk satırı
$sddl = '<ikinci satır>'
$acl = Get-Acl -LiteralPath $file; $acl.SetSecurityDescriptorSddlForm($sddl); Set-Acl -LiteralPath $file -AclObject $acl
```

Anahtar dosyası bu hesapla da açılamıyorsa **Düzelt** "Özel anahtar dosyası bu hesapla açılamıyor" der ve hiçbir şey değiştirmez. Bu durumda WSUS sunucusunda **certlm.msc › sertifika › Tüm Görevler › Özel Anahtarları Yönet** ile **Administrators** ve **IIS AppPool\WsusPool** için okuma izni verin.

### Güven zinciri

Easy2Patch, SSL'e geçtikten sonra WSUS'a HTTPS ile bağlanır; bu yüzden Easy2Patch sunucusu sertifikanın kök sertifikasına güvenmelidir. Güvenmiyorsa sertifika uygun olmayanlar arasında "Easy2Patch sunucusu kök sertifikaya güvenmiyor" nedeniyle görünür ve satırda **Düzelt** bulunur: onayınızla, WSUS sunucusunda kurulan zincirin kök sertifikası (**yalnız açık anahtar**) Easy2Patch sunucusunun **Güvenilen Kök Sertifika Yetkilileri** deposuna eklenir. Yalnız kendinden imzalı kök eklenir; eklenen kök Easy2Patch kaydında ve olay günlüğünde (3592) bulunur. Geri almak için Easy2Patch sunucusunda **certlm.msc › Güvenilen Kök Sertifika Yetkilileri** altından o sertifikayı silin.

WSUS sunucusu zincire güvenmiyorsa (kök ya da ara CA eksik) kök ve ara sertifikaları WSUS sunucusuna kurun. **İstemcilerin** de kök sertifikaya güvenmesi gerekir; kurumsal CA kökü normalde etki alanı grup ilkesiyle zaten dağıtılır. Kendinden imzalı WSUS SSL sertifikası kullanıyorsanız kökü istemcilere grup ilkesiyle (**Bilgisayar Yapılandırması › İlkeler › Windows Ayarları › Güvenlik Ayarları › Ortak Anahtar İlkeleri › Güvenilen Kök Sertifika Yetkilileri**) dağıtın.

### PFX içe aktarma

**PFX içe aktar** bir `.pfx` ya da `.p12` dosyasını (en çok 20 KB) ve parolasını ister:

* Dosya önce Easy2Patch sunucusunda yalnız bellekte açılır; parola yanlışsa, dosyada özel anahtar yoksa ya da sertifika sunucu kimlik doğrulaması için değilse WSUS sunucusuna hiçbir şey gönderilmez.
* Sertifika WSUS sunucusunun bilgisayar deposuna (`LocalMachine\My`) **dışa aktarılamaz** olarak alınır. Dosyadaki ara CA sertifikaları **Ara Sertifika Yetkilileri** deposuna eklenir; kök sertifikalar hiçbir depoya eklenmez.
* Parola ve dosya içeriği hiçbir yerde saklanmaz, günlüğe ve denetim kaydına yazılmaz (denetim kaydında maskelenir); WSUS sunucusuna yalnız işlem anında, uzak bağlantıda şifreli kanal üzerinden iletilir.
* İçe aktarılan sertifika seçilir ve durum yenilenir.

## Uygula

**Yapılacaklar** listesi sunucunun planından gelir:

* **WSUS:** 8531 portunda HTTPS bağlaması ve seçilen sertifika, SSL zorunluluğu, WSUS SSL ayarı ve yeniden başlatma (**yaklaşık 1 dakika WSUS kesintisi**).
* **SCCM güncelleştirme noktası:** HTTPS 8531 (bulunduysa).
* **Easy2Patch bağlantısı:** `wsus01.contoso.local:8531` HTTPS.
* **SCCM 3. taraf güncellemeleri aç** (SCCM lisansında, varsayılan işaretli).
* **İstemcilere imza güveni dağıt** (SCCM lisansında, varsayılan işaretli) ve **Koleksiyon** (varsayılan **All Desktop and Server Clients**).

**Etkilenenler** bölümünde bu sunucuyu HTTPS ile kullanacak SCCM istemcisi sayısı (sayı, koleksiyon üyeleri raporunu açar), grup ilkesiyle bağlanan istemciler için **Değerleri kopyala** ve alt WSUS sunucuları görünür.

**Uygula** onay penceresinde aynı listeyi gösterir. Onaydan sonra işlem **sunucuda arka planda** çalışır; aynı alanda adımlar canlı olarak işlenir (sürüyor, tamam, başarısız, geri alındı) ve süren adımın süresi sayılır. Adım durumu işlem sürerken birkaç saniyede bir veritabanına da yazılır. **Sayfayı kapatsanız da işlem sürer**; sayfayı yeniden açtığınızda akış "Uygula" adımında kaldığı yerden görünür.

Aynı anda yalnız bir WSUS SSL işlemi çalışır; bu kural Easy2Patch uygulama havuzu geri dönüştüğünde (eski ve yeni süreç bir süre birlikte çalışırken) ve birden çok Easy2Patch sunucusunda da geçerlidir. İşlemi yürüten süreç (`MAKİNE:PID`) işlem kaydına yazılır ve işlem boyunca SQL Server'da bir uygulama kilidi (`E2P.WsusSsl.Run`, `sp_getapplock`) tutulur. Başka bir yönetici o sırada işlem başlatırsa, ayar kaydederse ya da **HTTP'ye geri dön**'ü çalıştırırsa "Başka bir WSUS SSL işlemi sürüyor" yanıtı alır. Kilit için ek veritabanı izni gerekmez (`public` rolü yeterlidir).

SSL geçişi tek bir birimdir ve sırası şöyledir:

1. **Yedek.** IIS yapılandırması (`appcmd add backup E2P-WSUS-SSL-<tarih>`), dokuz sanal dizinin SSL ayarları, HTTPS bağlaması ve `http.sys` sertifikası, WSUS kayıt değerleri (`UsingSSL`, `ServerCertificateName`), güncelleştirme noktasının ayarı ve Easy2Patch'in WSUS bağlantısı saklanır (`%ProgramData%\Easy2Patch\WsusSsl\backup-<tarih>.json` ve `latest.json`). HTTP durumundan ilk geçişin anlık görüntüsü ayrıca saklanır ve HTTP'ye dönüşte kullanılır.
2. **IIS HTTPS bağlaması** ve **sertifika bağlama** (HTTP 8530 bağlaması korunur).
3. **SSL zorunluluğu** yalnız beş web hizmetinde: `ApiRemoting30`, `ClientWebService`, `DSSAuthWebService`, `ServerSyncWebService`, `SimpleAuthWebService`. `Content`, `Inventory`, `ReportingWebService` ve `SelfUpdate` Microsoft'un önerdiği gibi **HTTP kalır**.
4. **WSUS SSL ayarı** (`wsusutil configuressl <ad>`), ardından **WSUS yeniden başlatma** (WsusPool geri dönüşümü, WsusService).
5. **SCCM güncelleştirme noktası** HTTPS'e geçer.
6. **Easy2Patch bağlantısı** `ad:8531` HTTPS olur.
7. **HTTPS sınaması** ve **WSUS bağlantı sınaması** Easy2Patch sunucusundan yapılır.

Bu adımlardan biri başarısız olursa **SSL geçişi kendiliğinden geri alınır** (ters sırada: Easy2Patch bağlantısı, güncelleştirme noktası, WSUS sunucusu); adımlar "Geri alındı" olur ve kırmızı satırda neden ile **Nasıl?** görünür. Ham hata metni **Ayrıntı** altındadır.

**SCCM 3. taraf güncellemeler** ve **istemci imza güveni** SSL geçişinden sonra çalışan **ayrı birimlerdir**: başarısız olurlarsa SSL geçişi geri alınmaz, satırda **Yeniden dene** çıkar. SSL geçişi başarısız olursa bu birimler hiç çalıştırılmaz.

* **3. taraf güncellemeler:** önce mevcut değerler yedeklenir; güncelleştirme noktası bileşeninde üçüncü taraf güncellemeler açılır ve sertifika yönetimi **sertifikayı Easy2Patch yönetir** kipine alınır (SCCM konsolunda "Manually manage the certificate"); **Varsayılan istemci ayarları › Yazılım güncelleştirmeleri › Üçüncü taraf yazılım güncelleştirmelerini etkinleştir = Evet** yapılır. "Configuration Manager manages the certificate" kipi seçilmez, çünkü o kipte ConfigMgr WSUS imza sertifikasını kendi sertifikasıyla değiştirir ve Easy2Patch'in yayın imzası bozulur ([Sertifika](sertifika.md)). Özel istemci ayarlarına dokunulmaz. Biri başarısız olursa iki ayar da yedekteki değerlere döner.
* **İstemci imza güveni:** WSUS imza sertifikasının açık anahtarı alınır; **Easy2Patch - WSUS signing certificate trust** adlı yapılandırma öğesi ve uyumluluk paketi (baseline) oluşturulur ya da güncellenir ve seçilen koleksiyona düzeltme açık olarak dağıtılır. Sertifika istemcide **Güvenilir Yayımcılar** deposuna, kendinden imzalıysa **Güvenilen Kök** deposuna da eklenir. Easy2Patch yalnız açıklamasında "Created by Easy2Patch" yazan nesneleri günceller ya da siler; aynı adlı başka bir nesne varsa işlem durur.

### Grup ilkesiyle bağlanan istemciler

SCCM tarafından yönetilmeyen, WSUS'a grup ilkesiyle bağlanan istemcilerde adres SSL'e çevrilmelidir; Easy2Patch grup ilkesini **değiştirmez**. **Değerleri kopyala** şu iki satırı panoya alır:

```
WUServer=https://wsus01.contoso.local:8531
WUStatusServer=https://wsus01.contoso.local:8531
```

Grup İlkesi Yönetimi'nde: **Bilgisayar Yapılandırması › İlkeler › Yönetim Şablonları › Windows Bileşenleri › Windows Update › Intranet Microsoft güncelleştirme hizmeti konumunu belirt** ilkesini açın; **Güncelleştirmeleri algılamak için intranet güncelleştirme hizmetini ayarla** ve **İntranet istatistik sunucusunu ayarla** alanlarına `https://wsus01.contoso.local:8531` yazın. İstemcide `gpupdate /force` sonrası `Get-ItemProperty 'HKLM:\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate'` ile denetleyin. HTTP'ye geri dönerseniz aynı alanlara `http://...:8530` yazın. SCCM yönetimli istemcilerde güncelleştirme noktası ayarı yeterlidir.

## Doğrula

Adım açıldığında bir kez çalışır ve yalnız okur (son doğrulama saklanır):

| Satır | Ne gösterir |
|---|---|
| **HTTPS bağlantısı** | Easy2Patch sunucusundan WSUS'a HTTPS el sıkışması (ad ve güven zinciri). |
| **WSUS bağlantı sınaması** | Easy2Patch'in WSUS bağlantısının yeni ayarlarla çalışması. |
| **SCCM güncelleştirme noktası** | HTTPS / HTTP. |
| **SCCM eşitlemesi** | Güncelleştirme noktasının son eşitleme durumu ve son başarılı eşitleme zamanı (salt okunur). |
| **İstemci taramaları** | Son 24 saatte bu WSUS sunucusundan tarama yapıp hata alan istemci sayısı; **Göster** istemcileri, hata kodlarını ve anlamlarını listeler (en çok 50). |
| **Grup ilkesiyle bağlanan istemciler** | **Değerleri kopyala** ve bu sayfadaki tarif. |

**Bitir** özete döner. Easy2Patch eşitleme başlatmaz; eşitleme SCCM'in kendi zamanlamasıyla ya da konsoldan yapılır.

### SCCM eşitlemesi

Durum SCCM'in `SMS_SUPSyncStatus` bilgisinden okunur. Başarısızsa hata kodu yazar; SCCM konsolunda **İzleme › Yazılım Güncelleştirme Noktası Eşitleme Durumu** ve site sunucusunda `wsyncmgr.log`, güncelleştirme noktasında `WCM.log` / `WSUSCtrl.log` dosyalarına bakın. SSL'e geçişten sonraki ilk eşitlemede sık görülen nedenler: güncelleştirme noktası sunucusunun sertifikanın köküne güvenmemesi ve sertifikadaki adın güncelleştirme noktası adıyla uyuşmaması.

### Tarama hataları

Sayı mevcut SCCM veritabanı bağlantısından (`v_UpdateScanStatus`, salt okunur) okunur. Sık görülen kodlar:

| Kod | Anlamı | Ne yapılır |
|---|---|---|
| `0x800B0109` | Kök sertifikaya güvenilmiyor | Kök sertifikayı istemcilere grup ilkesiyle dağıtın. |
| `0x800B010F` | Sertifikadaki ad sunucu adıyla eşleşmiyor | İstemcilerin kullandığı adı sertifikanın SAN alanına ekleyin. |
| `0x800B0101` | Sertifikanın süresi dolmuş | Sertifikayı yenileyin, **Sertifikayı değiştir** ile yeniden uygulayın. |
| `0x80072F8F` | Güvenli bağlantı kurulamadı | İstemcinin saatini ve sertifika zincirini denetleyin. |
| `0x80072F0D` | Sertifikayı veren CA geçersiz ya da güvenilmiyor | Kök ve ara CA'ları istemcilere dağıtın. |
| `0x80072EFD`, `0x80072EE2`, `0x8024401C` | Bağlanılamadı / zaman aşımı | 8531 portunu güvenlik duvarında ve ağda açın. |

## HTTP'ye geri dön

Özetteki **⋯ › HTTP'ye geri dön** tek, korumalı bir işlemdir. Pencere yapılacakları (SSL zorunluluğu kalkar, HTTP 8530, yeniden başlatma; güncelleştirme noktası HTTP 8530; Easy2Patch bağlantısı önceki adına ve 8530'a) ve etkilenenleri (SCCM istemci sayısı, grup ilkesi değerleri) gösterir. İki isteğe bağlı seçenek **varsayılan olarak kapalıdır**:

* **SCCM 3. taraf ayarlarını da önceki değerlere döndür** (yalnız daha önce Easy2Patch yapılandırdıysa görünür).
* **İstemci imza güveni dağıtımını da kaldır** (yalnız Easy2Patch dağıttıysa görünür). İstemcilere daha önce alınmış sertifikalar istemcilerde kalır.

Bu seçenekler kapalı bırakılır, çünkü 3. taraf ayarları ve imza güveni SSL'den bağımsız olarak Easy2Patch yayınları için gereklidir.

**Geri dön** düğmesi ancak **sunucu adını** (ör. `wsus01.contoso.local`) yazdığınızda açılır. İşlem arka planda çalışır ve özet canlı adımları gösterir. Sıra: yedek; beş web hizmetinde SSL zorunluluğu kalkar; WSUS SSL ayarı kapatılır (`UsingSSL=0`); yeniden başlatma; güncelleştirme noktası HTTP'ye döner; Easy2Patch bağlantısı **ilk SSL geçişinden önceki adına** ve HTTP portuna döner; WSUS bağlantı sınaması. Bir adım başarısız olursa aynı otomatik geri alma çalışır.

**8531 portundaki HTTPS bağlaması ve sertifika yerinde kalır**; yalnız SSL zorunluluğu kalkar. Böylece yeniden SSL'e geçmek hızlıdır ve WSUS HTTP'de normal çalışır. Bağlamayı da kaldırmak isterseniz betik paketindeki `geri-al.ps1` son yedeği birebir geri yükler.

## Gelişmiş

Ön kontrol adımındaki **Gelişmiş** bölümü kapalı gelir; değerler alan bırakıldığında hemen kaydedilir:

| Alan | Açıklama |
|---|---|
| **SSL portu** / **HTTP portu** | Varsayılan 8531 / 8530; aynı olamaz. |
| **İşlemlerin çalışacağı yer** | **Otomatik** (varsayılan: WSUS bu sunucudaysa burada, değilse uzak bağlantı), **Bu sunucu**, **Uzak sunucu (WinRM)**, **Yalnız betik (elle)** (sunucuda hiçbir şey çalıştırılmaz). |
| **Uzak bağlantı hesabı** / **Hesap parolası** | Boşsa Easy2Patch'in kendi hesabı (Kerberos) kullanılır. Parola şifreli saklanır, maskeli görünür. |
| **Uzak bağlantıda HTTPS** | 5985 yerine 5986. |
| **SCCM site kodu**, **SCCM güncelleştirme noktası sunucusu** | Boşsa otomatik bulunur. |
| **SCCM güncelleştirme noktasını da değiştir** | Kapatılırsa SSL geçişi ve dönüşü güncelleştirme noktasına dokunmaz. |
| **Elle yapacağım: betik paketini indir** | Aşağıdaki betik paketi. |

## Elle yapılacaklar (betik paketi)

Kayıtlı değerlerle doldurulmuş `easy2patch-wsus-ssl-<ad>.zip` paketi Easy2Patch WSUS sunucusuna ulaşamadığında ya da değişikliği kendiniz yapmak istediğinizde kullanılır. Betiklerde parola yoktur; yönetici olarak açılmış Windows PowerShell 5.1'de çalıştırılır.

| Dosya | Ne yapar | Nerede |
|---|---|---|
| `OKUBENI.txt` | Doldurulmuş adım listesi | — |
| `1-yedek.ps1` | IIS yedeği ve anlık görüntü | WSUS sunucusu |
| `2-iis-ssl.ps1` | HTTPS bağlaması, sertifika, SSL zorunluluğu | WSUS sunucusu |
| `3-wsusutil.ps1` | `wsusutil configuressl`, yeniden başlatma | WSUS sunucusu |
| `4-sccm-sup.ps1` | Güncelleştirme noktası HTTPS | ConfigMgr konsolu olan bilgisayar |
| `5-sccm-3rdparty.ps1` | 3. taraf güncellemeler ve varsayılan istemci ayarı | ConfigMgr konsolu olan bilgisayar |
| `6-istemci-sertifika.ps1` | İstemci imza güveni | ConfigMgr konsolu olan bilgisayar |
| `7-non-ssl.ps1` | HTTP'ye dönüş (8531 bağlaması kalır) | WSUS sunucusu |
| `geri-al.ps1` | `latest.json` yedeğini birebir geri yükler | WSUS sunucusu |
| `denetim.ps1` | Salt okunur durum ve HTTPS sınaması | WSUS sunucusu |

Elle yaptıktan sonra Easy2Patch'in WSUS bağlantısını [Bağlantı › WSUS](../baglanti-ayarlari/wsus.md) sayfasından güncelleyin ve bu sayfada **Yenile**'ye basın.

## Olaylar ve denetim

Sayfanın işlemleri **settings** kategorisinde WSUS SSL olaylarıdır: 1590–1598 (SSL'e geçiş, HTTP'ye dönüş, 3. taraf ayarları, istemci güveni, adım ayrıntısı, PFX içe aktarma, özel anahtar izni), 3590–3592 (geri alındı, özel istemci ayarları, kök sertifika güveni eklendi), 5590–5595 (işlem / denetim / SCCM durumu / düzeltme / PFX başarısız, işlem yarıda kaldı) ve 7545 (geri alma başarısız). Olaylarda parola, PFX içeriği ve özel anahtar yoktur. Değiştiren her işlem ayrıca denetim kaydına işleyenin adıyla düşer. Liste: [Olay kataloğu](../../kayitlar/olay-katalogu.md).

## Sorun giderme

| Belirti | Neden ve çözüm |
|---|---|
| **Uzaktan bağlanılamadı (WinRM)** | Bkz. [WinRM erişimi](#winrm-erişimi). |
| **Erişim reddedildi** / **Hesap yönetici değil** | Ön kontrolde **Hesap girin** ile WSUS sunucusunda yönetici olan bir hesap girin; bkz. [Yönetici yetkisi](#yönetici-yetkisi). |
| **ConfigMgr konsolu bulunamadı** | Bkz. [ConfigMgr konsolu](#configmgr-konsolu). |
| **HTTPS bağlantısı kurulamadı** | Sertifikadaki ad ya da Easy2Patch sunucusunun kök güveni; bkz. [Güven zinciri](#güven-zinciri). SSL geçişi kendiliğinden geri alınmıştır. |
| **Yeni ayarlarla WSUS bağlantısı kurulamadı** | SSL geçişi geri alındı. Adımlarda başarısız satırın **Ayrıntı**'sına bakın, 8531 portunu ve sertifikayı denetleyip yeniden uygulayın. |
| **Geri alma tamamlanamadı** | WSUS yarım durumda olabilir. WSUS sunucusunda betik paketindeki `geri-al.ps1`'i yönetici olarak çalıştırın (`%ProgramData%\Easy2Patch\WsusSsl\latest.json`), sonra `denetim.ps1` ile doğrulayın. Gerekirse `appcmd restore backup E2P-WSUS-SSL-<tarih>`. |
| **İşlem yarıda kaldı** | İşlemi yürüten Easy2Patch süreci durdu (uygulama havuzu kapandı ya da sunucu yeniden başladı); otomatik geri alma çalışmadı. İşlem yalnız yürüten süreç artık yoksa (veritabanı kilidi boşaldıysa; kilit okunamıyorsa süreç bu makinede yaşamıyorsa ya da işlem kaydı iki dakikadır güncellenmediyse) "yarıda kaldı" sayılır; eski süreç hâlâ çalışıyorsa işlem "sürüyor" görünür ve bitmesi beklenir. Uyarıda **Tamamla** (aynı işlemi yeniden çalıştırır: SSL'e geçişte akış kaldığı adımdan açılır) ya da **Geri dön** (SSL'e geçişte **HTTP'ye geri dön**, HTTP'ye dönüşte yeniden SSL'e geçiş) seçin. Adımlar yarıda kaldıkları andaki durumlarıyla görünür; yedek adı işlem ayrıntısında yazar. |
| **Başka bir WSUS SSL işlemi sürüyor** | Bitmesini bekleyin; süren işlem özette canlı görünür. |
| **Aynı adlı bir SCCM nesnesi var** | Easy2Patch'in oluşturmadığı aynı adlı yapılandırma öğesini ya da uyumluluk paketini yeniden adlandırın veya kaldırın, sonra **Yeniden dene**. |
| **WSUS imza sertifikası okunamadı** | Önce [Sertifika](sertifika.md) sayfasında WSUS imza sertifikasını uygulayın, sonra **Yeniden dene**. |
| **PFX dosyası açılamadı** | Parolayı ve dosyayı denetleyin; dosyada özel anahtar ve sunucu kimlik doğrulaması amacı olmalıdır. |
| **Özel anahtar dosyası bu hesapla açılamıyor** | Bkz. [Özel anahtar](#özel-anahtar). |
| **SCCM veritabanı okunamadı** (tarama hataları) | [SCCM bağlantısı](../baglanti-ayarlari/sccm.md) sayfasındaki veritabanı ayarını ve hesabın okuma iznini denetleyin. |

Genel hata kodları için [Olay kataloğu](../../kayitlar/olay-katalogu.md) ve [SCCM/WSUS yardımcısı ve API adresi](../../sorun-giderme/sccm-wsus-yardimcisi.md) sayfalarına bakın.
