# Gereksinimler ve izinler

[English](../../docs-en/kurulum/gereksinimler-ve-izinler.md)

Bu sayfa, Easy2Patch'in **çalışırken** ihtiyaç duyduğu izinleri, hesapları, klasörleri, kayıt defteri anahtarlarını, sertifikaları, veritabanı haklarını ve ağ erişimlerini tek yerde toplar. Her satır şunu söyler: gereksinim nedir, karşılanmazsa hangi özellik bozulur, hangi belirtiyi (olay numarası) görürsünüz ve nasıl denetlenir ya da verilir.

Kurulum programı bu izinlerin çoğunu verir. Kurulumu elle yaptıysanız, hesabı sonradan değiştirdiyseniz ya da bir olay günlüğünde "izin verin" önerisi gördüyseniz bu sayfayı kullanın. Hepsini birden denetlemek için [Kurulum ön koşulları — PowerShell betikleri](on-kosullar-powershell.md) sayfasındaki [denetim betiğini](on-kosullar-powershell.md#7-denetim-betiği-salt-okunur) çalıştırın; betik hiçbir şeyi değiştirmez.

> [!NOTE]
> Olay numaralarını **Olay Görüntüleyicisi › Uygulama ve Hizmet Günlükleri › Easy2Patch** günlüğünde ve **Kayıtlar** sayfasında görürsünüz. Olayın sonundaki "Öneri" cümlesi çoğunlukla bu sayfadaki bir satıra karşılık gelir. Bkz. [Olay kataloğu](../kayitlar/olay-katalogu.md).

## Hesaplar: uygulama havuzu kimliği

Web uygulaması (ve içindeki zamanlayıcı) `Easy2Patch` uygulama havuzunun kimliğiyle, SCCM/WSUS yardımcısı ise `ConfigMgr` havuzunun kimliğiyle çalışır. Aşağıdaki tablolardaki "havuz kimliği" bu hesaptır:

| Kimlik türü | ACL / SQL adı | Not |
|---|---|---|
| ApplicationPoolIdentity (varsayılan) | `IIS AppPool\Easy2Patch` | Ağdaki sistemlerde (SQL, SCCM, WSUS, paylaşımlar) sunucunun bilgisayar hesabı olarak görünür: `ETKİALANI\SUNUCU$`. Uzak sistemlerde izin bu hesaba verilir. |
| Etki alanı hizmet hesabı | `ETKİALANI\svc-e2p` | Önerilen seçenek: ağdaki izinler tek hesaba verilir. |
| gMSA | `ETKİALANI\gmsa-e2p$` | Sondaki `$` işareti ACL ve SQL oturumu adında da yazılır. |
| LocalSystem | `NT AUTHORITY\SYSTEM` | Yerel kaynaklarda zaten tam yetkilidir; kayıt defteri ve klasör izni gerekmez. Uzak sistemlerde bilgisayar hesabı olarak görünür. |

## 1. Lisans: çevrim dışı kopya ve lisans sunucusu

| Gereksinim | Neden | Belirti | Denetim / verme |
|---|---|---|---|
| Lisans sunucusuna (`license.arksoft.com.tr`) giden **443/TCP** erişim; proxy varsa Ayarlar › Genel Ayarlar › [Proxy](../ayarlar/genel-ayarlar/proxy.md) tanımlı | Lisans doğrulaması ve katalog eşitleme için lisans gerekir | Olay **3722** (sunucuya geçici ulaşılamadı), **3721** (çevrim dışı kopya izin verilen süreden eski; ücretsiz özellik seti), **5720** (lisans okunamadı) | `Test-NetConnection license.arksoft.com.tr -Port 443`; [denetim betiği](on-kosullar-powershell.md#7-denetim-betiği-salt-okunur) |
| Geçerli lisans hesabı (e-posta ve parola) | Lisans sunucusu hesabı doğrular | Olay 5720, "lisans hesabını kontrol edin" önerisi | Ayarlar › Lisans sayfasında hesabı sınayın |
| Çevrim dışı kopya için yazma yeri (aşağıdaki bölüm) | Lisans sunucusuna ulaşılamayan sürede lisansın sürmesi | Olay **3720** | Aşağıya bakın |

### Çevrim dışı lisans kopyası ve havuz kimliği

Lisans doğrulandığında bir çevrim dışı kopya saklanır; lisans sunucusuna kısa süre ulaşılamazsa bu kopya sayesinde lisanslı özellikler çalışmaya devam eder. Kopyanın nereye yazıldığı sürüme göre değişir.

**4.1.13 ve öncesi: kayıt defteri (`HKLM\SOFTWARE\Easy2Patch`)**

Kopya `HKLM\SOFTWARE\Easy2Patch` anahtarına (`StableGuid` değeri) yazılır. Bu anahtara varsayılan olarak yalnızca **LocalSystem** (ve Administrators) yazabilir. Uygulama havuzu ApplicationPoolIdentity, etki alanı hizmet hesabı ya da gMSA ise yazma reddedilir:

* Lisans yine doğrulanır ve uygulama çalışır, ancak kopya yazılamadığı için olay **3720** ("Çevrim dışı lisans kopyası kaydedilemedi") oluşur.
* Sonuç: lisans sunucusuna ulaşılamadığı bir kesintide uygulama lisansı köprüleyemez; lisanslı özellikler kapanır.

Havuz kimliğine anahtar üzerinde **Değer ayarla (Set Value)** ve **Alt anahtar oluştur (Create Subkey)** izni verin. Betiği yönetici olarak çalıştırın; gMSA için kimliği `ETKİALANI\ad$` biçiminde yazın. İzin tekrar verilirse bir şey değişmez.

```powershell
# --- Degistirin ---
$Identity = 'IIS AppPool\Easy2Patch'     # ornekler: 'CORP\svc-e2p'   'CORP\gmsa-e2p$'   (LocalSystem icin gerekmez)
# ------------------
$key = 'HKLM:\SOFTWARE\Easy2Patch'
if (-not (Test-Path $key)) { New-Item -Path $key -Force | Out-Null }
$acl  = Get-Acl $key
$rule = New-Object System.Security.AccessControl.RegistryAccessRule(
          $Identity, 'SetValue,CreateSubKey,ReadKey', 'ContainerInherit', 'None', 'Allow')
$acl.AddAccessRule($rule)
Set-Acl -Path $key -AclObject $acl
Write-Host "Yazma izni verildi: $Identity -> $key"
```

Anahtar üst düzey `HKLM\SOFTWARE` altında olduğu için, anahtarı oluşturma izniniz yoksa yukarıdaki ilk satırlar yönetici olarak çalıştırılmalıdır. İzin verildikten sonra uygulama havuzunu yeniden başlatmanız gerekmez; bir sonraki başarılı lisans doğrulamasında kopya yazılır.

**4.1.14 ve sonrası: veritabanı (kayıt defteri izni gerekmez)**

Kopya Easy2Patch **veritabanında**, Windows DPAPI ile (makine kapsamında) şifrelenmiş olarak saklanır.

* Her havuz kimliğiyle çalışır (gMSA dahil); kayıt defteri izni ya da kullanıcı profili gerekmez. Veritabanı yazma hakkı zaten `db_owner` ile vardır.
* Her sunucu kendi kopyasını tutar; web grubu (farm) ya da ayrı sunucular sorun çıkarmaz.
* Kopya, lisansın kendi bitiş tarihine kadar geçerlidir; lisans sunucusuna yeniden ulaşılır ulaşılmaz yenilenir.
* Veritabanını yeni bir sunucuya taşırsanız, o sunucuda **bir kez başarılı çevrim içi doğrulama** yapılması gerekir (şifre çözme makineye bağlıdır); ondan sonra kopya yeni sunucuda kullanılır.
* Kopyaya erişilemezse olay **3723** yazılır: veritabanı bağlantısını ve `db_owner` hakkını denetleyin.

## 2. Klasörler ve dosyalar

| Gereksinim | Neden | Belirti | Denetim / verme |
|---|---|---|---|
| Site klasörü: havuz kimliğine **Okuma ve yürütme** | Uygulama dosyalarını yüklemek | HTTP 500.30 | `icacls "C:\Program Files\Easy2Patch\WebPortal\Web"` |
| `Logs`, `App_Data`, `Download` klasörlerinde havuz kimliğine **Değiştirme** | Günlük dosyaları, rapor/Edge profili, indirme önbelleği | Günlük yazılmaz; rapor ve indirme hataları | `icacls <klasör> /grant "IIS AppPool\Easy2Patch:(OI)(CI)M"` |
| Ayarlar'da başka bir **indirme sürücüsü** seçildiyse o klasörde havuz kimliğine **Değiştirme**; yeterli boş alan | Katalog ve özel uygulama dosyalarının indirilmesi | Katalog/özel uygulama indirme hatası (erişim reddedildi; öneri "indirme klasöründe yazma izni verin"); disk doluysa "yer açın" önerisi | `icacls <indirme klasörü>`; boş alan için `Get-PSDrive` |
| `appsettings.json` dosyasında havuz kimliğine **okuma ve yazma**; `appsettings.Production.json` dosyasında **okuma** | Bağlantı dizesi ve ayarların okunması; ilk açılışta bağlantı dizelerinin (Easy2Patch veritabanı ve, ayar dosyasında düz metin olarak verildiyse, katalog kaynağı `CatalogSource:ConnectionString`) ürün anahtarıyla şifrelenip aynı dosyaya geri yazılması. Şifreli değer hizmet hesabına bağlı değildir; uygulama havuzu veya hizmet hesabı değişse de çözülür | Olay **7520** (ayar dosyası okunamıyor), **5524** (yazılamadı); uygulama açılmaz | `icacls ...\appsettings.json`; kurulum bu dosyalarda kalıtımı kapatıp yalnız SYSTEM, Administrators ve hizmet kimliğine erişim verir |
| SCCM **içerik paylaşımı**: havuz kimliğine yazma ve silme (Değiştir), SCCM site sunucusuna okuma | SCCM uygulama içeriğinin kopyalanması; Microsoft Store uygulamalarında artık içerik kaynağı olmayan eski sürüm klasörlerinin silinmesi ([Bakım › Store içerik klasörleri](../ayarlar/genel-ayarlar/bakim.md#store-içerik-klasörleri)) | Yayın hatası (öneri "içerik paylaşımında yazma izni verin") | Paylaşım ve NTFS izinlerini denetleyin; içerik klasörü UNC yolu olmalıdır |
| `App_Data\Reporting\Backups`: havuz kimliğine **Değiştir (Modify)** (klasör oluşturma, yazma, eski kopyayı silme) | Güncellemelerde zamanlanmış raporların eski kapsamla korunması için zamanlama yedeğinin alınması; yedek yapılamazsa zamanlamalara dokunulmaz | Olay **3367** (zamanlanmış rapor korunamadı; öneri "yedek klasörüne yazma iznini denetleyin") | `icacls <site klasörü>\App_Data\Reporting\Backups`; ayrıntı: [Zamanlanmış raporlar](../raporlar/zamanlanmis-raporlar.md#zamanlama-yedekleri). Yedeklerde alıcı e-posta adresleri açık metindir; klasörü yalnız yöneticilere açık tutun |
| Rapor teslim klasörü (zamanlanmış rapor klasör teslimi seçildiyse): teslim hesabına yazma | Zamanlanmış raporları klasöre bırakmak | Zamanlanmış rapor teslim hatası (öneri "teslim klasörüne yazma iznini denetleyin") | Klasör yolunu ve izni denetleyin |

## 3. Sertifikalar

| Gereksinim | Neden | Belirti | Denetim / verme |
|---|---|---|---|
| Site sertifikası `LocalMachine\My` içinde, özel anahtarlı, "Sunucu Kimlik Doğrulaması" (EKU 1.3.6.1.5.5.7.3.1) amaçlı, kullanılan adı (SAN) içeren ve süresi dolmamış | HTTPS bağlaması | Tarayıcı sertifika uyarısı; site başlamaz | `Get-ChildItem Cert:\LocalMachine\My \| Where HasPrivateKey` |
| Havuz kimliği **yerel makine sertifika deposunu okuyabilmeli** (LocalMachine\My, LocalMachine\WSUS) | Sertifika ekranı ve imzalama sertifikalarının listelenmesi | Olay **5920** (sertifika deposu okunamadı); listede "özel anahtar okunamıyor (izin)" ve olay **3921** | Havuz kimliğinin makine deposunu okuyabildiğini denetleyin |
| SCCM betiklerini imzalayan sertifika **Enhanced Key Usage alanında Code Signing** (1.3.6.1.5.5.7.3.3) içermeli; listede yalnız bu sertifikalar görünür. Anahtar **RSA ya da ECDSA** olmalı (CNG ya da eski CSP) | Betiklerin imzalanması | Sertifika listede yok; denetimde "kod imzalama kullanımı yok" ya da "anahtar türü desteklenmiyor" | `Get-ChildItem Cert:\LocalMachine\My -CodeSigningCert` |
| Ayrı imzalama aracı **gerekmez**: imza Easy2Patch içinde (.NET) yapılır, `signtool.exe` kullanılmaz. Eski kurulumdan kalan `signtool.exe` açılışta silinir | — | Silinemezse olay **4422** (yayını etkilemez) | Kurulum betiğini yeniden çalıştırın ya da dosyayı elle silin |
| SCCM betik imzası için **ayrı sertifika seçilmediyse WSUS imza sertifikası** kullanılır: aynı sertifika Easy2Patch sunucusunda **LocalMachine\My ya da LocalMachine\WSUS** deposunda **özel anahtarıyla** bulunmalı ve özel anahtarı havuz kimliğince okunabilmeli (Easy2Patch WSUS sunucusundaysa genellikle karşılanır) | SCCM betiklerinin WSUS sertifikasıyla imzalanması | Olay **3131** nedeni: "WSUS imza sertifikası bu sunucunun sertifika depolarında yok" / "özel anahtarı yok" / "özel anahtarını okuyamıyor" | Sertifika sayfasında **Denetle**; WSUS başka sunucudaysa **SCCM betikleri için ayrı sertifika kullan**'ı açın |
| SCCM betiklerini imzalamak için seçilen **kod imzalama sertifikasının özel anahtarında** havuz kimliğine **okuma** | Betiklerin imzalanması (yönetici olmayan hesap imzalar) | SCCM yayını imza adımında başarısız olur (öneri "özel anahtar için okuma izni verin") | [Bölüm 5: özel anahtar izni](on-kosullar-powershell.md#5-kod-imzalama-sertifikasının-özel-anahtar-izni) |
| Zaman damgası sunucusu (RFC 3161) Easy2Patch'in **vekil sunucu ayarı üzerinden** erişilebilir. SCCM betik imzası sırayla seçili sunucuyu, sonra `timestamp.digicert.com`, `timestamp.sectigo.com`, `timestamp.globalsign.com` adreslerini dener (80/TCP) | İmzalı betiklerin ve WSUS paketlerinin zaman damgası | Betik imzasız gider, olay **3130/3131**: neden "zaman damgası sunucusuna bağlanılamadı", vekil kimliği reddederse "vekil kimlik doğrulaması (HTTP 407)" | `Test-NetConnection timestamp.digicert.com -Port 80`; vekil ayarını ve Sertifika ayarlarındaki sunucuyu kontrol edin |
| WSUS imza sertifikasına istemcilerin güvenmesi | WSUS'a yayınlanan paketlerin ve imzalı SCCM betiklerinin istemcilerde çalışması | İstemcilerde yükleme reddi (öneri "WSUS imza sertifikasını ve istemcilerdeki güven ayarını kontrol edin") | Sertifika istemcilerde her durumda **Güvenilen Yayımcılar** deposunda olmalı; **Güvenilen Kök** deposu yalnız **kendinden imzalı** sertifika için gerekir (CA tarafından verilmiş sertifikada kök CA'nın güvenilir olması yeter; kuruluş CA'sının kökü etki alanında genellikle otomatik dağıtılır) |

## 4. Windows ve IIS

| Gereksinim | Neden | Belirti | Denetim / verme |
|---|---|---|---|
| IIS özellikleri (Web-Server … WebSockets, **Web-AppInit**, Asp-Net45) ve **.NET 10 Hosting Bundle** (IIS'ten sonra) | Uygulamanın IIS'te çalışması, canlı akış, havuzun otomatik ısınması | HTTP 500.19; canlı akış "Bağlantı kurulamadı" | [Bölüm 1](on-kosullar-powershell.md#1-iis-özellikleri) |
| `Easy2Patch` havuzu: **AlwaysRunning**, boşta kalma **0**, aralık tabanlı geri dönüşüm **kapalı** (günde bir kez gece **01:30** belirli saatte olabilir; katalog eşitleme penceresine — varsayılan 03:00, en çok 3 sa — denk gelmemeli); uygulamada **ön yükleme** açık; `web.config` içinde **`applicationInitialization`** (`Web-AppInit` kuruluysa) | Zamanlayıcı web uygulamasının içinde çalışır; havuz kapanırsa zamanlanmış işler durur | Zamanlayıcı "Yanıt vermiyor"; olay **3305** | [Bölüm 2](on-kosullar-powershell.md#2-uygulama-havuzları-ve-ön-yükleme) |
| `ConfigMgr` havuzunda **32 bit uygulamaları etkinleştir = False**, .NET CLR v4.0 | SCCM/WSUS yardımcısının çalışması | SCCM/WSUS işlemleri HTTP 500; "WSUS yardımcı API'ye ulaşılamadı" | [Bölüm 2](on-kosullar-powershell.md#2-uygulama-havuzları-ve-ön-yükleme) |
| **.NET Framework 4.7.2** veya üstü | SCCM/WSUS yardımcısı | Yardımcı açılmaz | Sunucuda yerleşiktir (2019 ve sonrası) |
| Yardımcı adresi `Easy2Patch adresi/ConfigMgr` ve `/WSUS`; sunucunun kendi adını çözümleyip bağlanabilmesi | Ana uygulamanın yardımcıyla konuşması | Olay **3826** (Easy2Patch uygulamasına ulaşılamıyor) | [SCCM/WSUS yardımcısı ve API adresi](../sorun-giderme/sccm-wsus-yardimcisi.md) |
| Event Log kaynağı **`Easy2Patch`** (kendi `Easy2Patch` günlüğünde); kaydı yönetici yapar, havuz kimliği yapamaz | Olayların Windows günlüğüne yazılması | Olaylar `Application` günlüğüne (".NET Runtime" kaynağı) düşer; uyarı olayı **4486** | Yönetici PowerShell'de `[Diagnostics.EventLog]::SourceExists('Easy2Patch')`; kaydı kurulum yapar |
| Eski `Easy2PatchWorker` hizmeti kapalı olmalı | Aynı işlerin iki yerde çalışmaması | Olay 1311/1312; çift çalışma | [Bölüm 6](on-kosullar-powershell.md#6-eski-easy2patchworker-servisini-kapatma) |
| `web.config` yanıtlardan `X-Powered-By` başlığını (her IIS sürümünde, `customHeaders` içinde `remove name="X-Powered-By"`) ve **Windows Server 1709 / 2019 ve sonrasında** `Server` başlığını (`requestFiltering removeServerHeader="true"`) kaldırır | Sunucu yazılımı ve sürümü yanıt başlıklarında görünmez (güvenlik taramalarındaki bilgi sızıntısı bulgusu) | Windows Server 2016'nın IIS'i `removeServerHeader` özniteliğini tanımaz; dosyada olursa her istek HTTP 500.19 verir. Bu yüzden Windows Server 2016'da `Server` başlığı yanıtlarda kalır ve olay **3410** bu başlık için uyarmaz | Kurulum bu ayarları ekler, `removeServerHeader`'ı yalnız IIS bu özniteliği tanıyorsa yazar; sizin `web.config`'te verdiğiniz açık seçim (kendi `X-Powered-By` başlığınız; IIS özniteliği tanıyorsa `removeServerHeader="false"`) korunur. IIS özniteliği tanımıyorsa kurulum değeri ne olursa olsun onu portalın ve `/ConfigMgr` yardımcı uygulamasının `Web.config`'inden kaldırır (önceki paketler yardımcıda her zaman yazıyordu); yardımcının dosyası okunamaz ya da yazılamazsa kurulum uyarı verir |

## 5. Rapor PDF / PNG dışa aktarma (Microsoft Edge)

Ayrıntılı betik: [Bölüm 4](on-kosullar-powershell.md#4-rapor-pdf--png-dışa-aktarma-ön-koşulları).

| Gereksinim | Neden | Belirti | Denetim / verme |
|---|---|---|---|
| Sunucuda **Microsoft Edge** (`msedge.exe`) | Başsız tarayıcı ile PDF/PNG ve belge grafikleri | PDF/PNG üretilmez (öneri "Edge kurun") | `Test-Path "${env:ProgramFiles(x86)}\Microsoft\Edge\Application\msedge.exe"` |
| Uygulama klasöründe `.playwright\node\win32_x64\node.exe` | Edge'i süren sürücü | Dışa aktarma hatası (öneri "paketi yeniden kurun") | Paketi yeniden kopyalayın |
| Havuzda **Kullanıcı profilini yükle (Load User Profile) = True** | Edge profilini havuz kimliği altında açmak | Dışa aktarma hatası (öneri "Kullanıcı Profilini Yükle'yi True yapın") | [Bölüm 4](on-kosullar-powershell.md#4-rapor-pdf--png-dışa-aktarma-ön-koşulları) |
| `App_Data\edge-profile` klasöründe havuz kimliğine **Değiştirme** | Edge profil dosyaları | Dışa aktarma hatası (öneri "edge-profile klasöründe Değiştirme izni verin") | Aynı bölüm |
| `HKLM\SOFTWARE\Policies\Microsoft\Edge` altında `HeadlessModeEnabled` ve `RemoteDebuggingAllowed` **0 olmamalı** | Grup ilkesi 0 ise Edge başsız çalışmayı reddeder | Dışa aktarma hatası (öneri "ilkeleri 1 yapın ya da kaldırın") | Denetim betiği; ilkeyi grup ilkesinden düzeltin |
| Sunucunun kendi rapor sayfalarını açabilmesi (işleme adresi) | Rapor, sunucuda kendi adresinden açılarak çekilir | Dışa aktarma hatası (öneri "işleme adresini denetleyin") | Sunucudan site adresini tarayıcıyla açın |

Edge açılır açılmaz kapanırsa (olay **4481**, ör. çıkış kodu 1002) olayda Edge'in o açılışa ait kendi günlüğünün son satırları ve havuzun kullanıcı profilinin yüklü olup olmadığı yazılır; neden çoğunlukla bu satırlardadır. **Ayarlar › Zamanlanmış raporlar › Tarayıcıyı sına** aynı bilgiyi gösterir.

## 6. SQL Server

| Gereksinim | Neden | Belirti | Denetim / verme |
|---|---|---|---|
| Easy2Patch veritabanında havuz kimliğine **`db_owner`** | Şema yükseltme (migrasyon), ayarlar, kopya lisans | `/api/v2/health/db` HTTP 503; olay **6402**, **6422**; açılışta yükseltme hatası | Aşağıdaki SQL |
| Veritabanı yoksa: geçici **`dbcreator`** ya da DBA'nın önceden oluşturduğu boş veritabanında `db_owner` | İlk açılışta veritabanı oluşturma | İlk açılış hatası | Aşağıdaki SQL |
| Uzak SQL'de, Windows kimliğiyle bağlanılıyorsa **bilgisayar hesabı** (`ETKİALANI\SUNUCU$`) için oturum | ApplicationPoolIdentity ağda bilgisayar hesabıdır | `/api/v2/health/db` 503 | Aşağıdaki SQL |
| Veritabanı uyumluluk düzeyi **≥ 130**, SQL Server 2016 veya üstü önerilir | EF Core sorguları | Yavaşlık, sorgu hataları | `SELECT compatibility_level FROM sys.databases WHERE name='Easy2Patch'` |
| SCCM site veritabanı (`CM_<kod>`) ve **SUSDB** üzerinde **`db_datareader`** | Raporlar, envanter, [Dağıtım durumu](../yazilim-yonetimi/dagitim-durumu.md) sayfası (yalnız SCCM veritabanı), WSUS yayın doğrulaması; rapor sonuçlarının kaynakta değişiklik denetimi de yalnız bu okuma iznini kullanır (salt `SELECT`, kaynakta nesne oluşturulmaz) | Olay **5820** (veri sorgusu başarısız), WSUS tarafında "SUSDB'ye bağlanılamadı" önerisi; denetim reddedilirse ya da süre sınırını aşarsa olay **4475** (uyarı; rapor, kaynak nesne, veritabanı ve süre sınırıyla, denetim başına saatte en çok bir kez) ve ilgili raporlar "Veri zamanı" ile önbellek süresince gösterilir | Aşağıdaki SQL |
| WSUS Easy2Patch ile aynı sunucudaysa havuzun Windows hesabına SUSDB'de **`dbo.tbUpdate (IsLocallyPublished)` üzerinde `UPDATE`** | Yayından sonra güncellemenin yerel yayın durumunu yazma | Olay **5141** | [SCCM ve WSUS veritabanı yetkileri](sccm-wsus-veritabani-yetkileri.md) |
| Raporlama hesabına **SHOWPLAN** (yalnız yürütme planı yakalama açıksa) | Performans günlüğüne yürütme planı yazmak | Olay uyarısı (öneri "SHOWPLAN izni verin ya da yakalamayı kapatın") | `GRANT SHOWPLAN TO [hesap]` |
| Raporlama (SCCM okuma) hesabına sunucu düzeyinde **VIEW SERVER PERFORMANCE STATE** (SQL Server 2022 ve sonrası) ya da **VIEW SERVER STATE** (daha eski sürümler) | SCCM envanter raporunun veri kümesi `sys.dm_os_sys_info` görünümünü okur | Olay **3348** (rapor önbelleği ısıtması kısmen başarısız) saatte bir tekrarlanır | Aşağıdaki SQL |
| SQL Server'a **1433/TCP** (ya da örnek portu) giden erişim | Tüm veritabanı bağlantıları | Bağlantı hataları | `Test-NetConnection SQL01 -Port 1433` |

```sql
-- Easy2Patch veritabani (sunucu: Easy2Patch'in baglandigi SQL)
USE [master];
CREATE LOGIN [IIS APPPOOL\Easy2Patch] FROM WINDOWS;   -- yerel SQL icin. Uzak SQL'de: [ETKIALANI\SUNUCU$]; hizmet hesabi: [ETKIALANI\svc-e2p]; gMSA: [ETKIALANI\gmsa-e2p$]
USE [Easy2Patch];
CREATE USER [IIS APPPOOL\Easy2Patch] FOR LOGIN [IIS APPPOOL\Easy2Patch];
ALTER ROLE db_owner ADD MEMBER [IIS APPPOOL\Easy2Patch];
```

SCCM ve WSUS veritabanları için hazır betik: [SCCM ve WSUS veritabanı yetkileri](sccm-wsus-veritabani-yetkileri.md). WSUS aynı sunucudaysa LocalSystem ya da bilgisayar hesabının SUSDB yetkilerini elle değiştirmeyin.

```sql
-- SCCM raporlarini okuyan hesap (SQL Server 2022 ve sonrasi)
USE [master];
GRANT VIEW SERVER PERFORMANCE STATE TO [ETKIALANI\hesap];

-- SQL Server 2019 ve oncesi
USE [master];
GRANT VIEW SERVER STATE TO [ETKIALANI\hesap];
```

Hesap, Easy2Patch'in SCCM veritabanına bağlandığı hesaptır (Windows kimliğiyle bağlanılıyorsa uzak SQL'de sunucunun bilgisayar hesabı, SQL kimlik doğrulamasıyla bağlanılıyorsa **Ayarlar › Bağlantı Ayarları** sayfasındaki hesap). Bu izin olmadan yalnız ilgili rapor veri kümesi eksik kalır; olay 3348 ilgili raporların ilk açılışta canlı çalıştırıldığını belirtir.

> [!NOTE]
> SCCM ve WSUS veritabanları için bağlantılar **Ayarlar › Bağlantı Ayarları** sayfalarından girilir; SQL kimlik doğrulaması kullanıyorsanız oradaki hesaba okuma hakkı verin. Easy2Patch SCCM veritabanına yazmaz; SUSDB'de yalnız `tbUpdate.IsLocallyPublished` alanını günceller ve bunu havuzun Windows hesabıyla yapar.

## 7. SCCM

| Gereksinim | Neden | Belirti | Denetim / verme |
|---|---|---|---|
| Havuz kimliğinin ConfigMgr'de uygun **güvenlik rolü** (ör. Full Administrator ya da uygulama ve güncelleme yönetimi kapsamı) | Uygulama oluşturma, dağıtım, envanter | SCCM işlemleri reddedilir; olay **5801** (bağlantı testi başarısız) | Configuration Manager konsolu › Yönetim › Güvenlik › Yönetim kullanıcıları |
| SMS Provider sunucusunda **SMS Admins** grubu üyeliği; WMI `root\SMS` uzak etkinleştirme; DCOM uzaktan başlatma/etkinleştirme | SCCM'e WMI üzerinden erişim | Olay 5801 / 3824 (hedef bağlantısı kurulamadı) | SMS Provider sunucusunda `Get-LocalGroupMember "SMS Admins"`; `wmimgmt.msc` güvenlik |
| SMS Provider'a **135/TCP** ve dinamik RPC portları (49152–65535) | WMI / DCOM | Bağlantı zaman aşımı | `Test-NetConnection SMSSERVER -Port 135` |
| Bu sunucuda **Configuration Manager konsolu** kurulu (SCCM kullanılıyorsa) | SCCM yönetim derlemeleri; pakette bulunmaz, kurulu konsoldan okunur | Olay **3823** (SCCM konsolu kurulu değil), **5823** (konsol derlemesi bulunamadı) | Konsolu kurun ya da onarın. Konsol Easy2Patch'ten sonra kurulduysa `sccm-console.ps1` betiğini çalıştırın ([SCCM konsolu](../sorun-giderme/sccm-wsus-yardimcisi.md#sccm-konsolu)) |
| Halkalı dağıtımda "önceki halkaları hariç tut" açıksa (varsayılan) SCCM güvenlik rolünde **Collection: Read, Create, Modify**; konsol klasörü için ayrıca **Modify Folder** ve **Move Object**; koleksiyon kapsamında **All Systems** | Halka yardımcı koleksiyonlarının (`E2P Ring · …`) oluşturulması, eşitlenmesi ve **Device Collections › Easy2Patch Rings** klasöründe tutulması | Create / Modify yoksa olay **4528** ve halka kendi koleksiyonlarına dağıtılır; klasör yetkisi yoksa koleksiyon kökte kalır | [Halkalar arası çakışma](../yazilim-yonetimi/halka-cakismasi.md#sccm-hesabına-gereken-yetkiler) |
| SCCM uygulama dağıtımı ayarlarında: erişilebilir **UNC içerik klasörü**, en az bir **dağıtım noktası**, hedef **koleksiyonlar** | Yayın ve dağıtım | Olay **3204**, **5101/5102**; öneri "UNC yolu belirleyin / dağıtım noktası seçin / hedef koleksiyon belirleyin" | Ayarlar › Dağıtım Ayarları › Uygulama |
| İçerik paylaşımı yazma izni | Bkz. [Klasörler](#2-klasörler-ve-dosyalar) | Yayın hatası | — |
| SCCM istemci ayarlarında **Add/Remove Programs** donanım envanteri sınıfı açık | Cihaz bazlı kurulu yazılım envanteri (3. parti yama uyumu, KEV cihaz sayısı, skor G1/G3) | Panelde "0 devices in inventory", Yama uyumu **Yetersiz veri**; Veri hazırlığı kartında envanter "eksik" | SCCM konsolu › Yönetim › İstemci Ayarları › Donanım Envanteri › Sınıfları ayarla |
| SCCM'de **istemci sağlığı / istemci etkinliği** verisi ve **yazılım güncelleştirme noktası taraması** | Skor SCCM Performans ve Güvenlik başlıkları (`v_CH_ClientSummary`, `v_UpdateScanStatus`) | Performans / Güvenlik **Yetersiz veri**; ölçüt nedeni "no clients" / "report returned no rows" | SCCM konsolu › İzleme › İstemci Durumu; istemcilerde yazılım güncelleştirme taraması. Ayrıntı: [Ortam skoru](../panel/ortam-skoru.md) |
| Kod imzalama sertifikası ve özel anahtar izni | Bkz. [Sertifikalar](#3-sertifikalar) | İmza adımı hatası | — |

## 8. WSUS

| Gereksinim | Neden | Belirti | Denetim / verme |
|---|---|---|---|
| Havuz kimliği WSUS sunucusunda **WSUS Administrators** grubu üyesi. WSUS uzaktaysa bilgisayar hesabı (`ETKİALANI\SUNUCU$`) eklenir; **WSUS Easy2Patch ile aynı sunucudaysa** yardımcı havuz kimliğinin kendisi eklenir (`IIS AppPool\ConfigMgr` ya da havuza atanan hesap) | WSUS API ile içerik yayınlama ve güncelleme yönetimi; aynı sunucuda WSUS API'nin açılışta kurulum anahtarını okuyabilmesi | Olay **5801** (WSUS bağlantı testi), WSUS yayın hatası; aynı sunucuda "WSUS yönetim API'si bu Easy2Patch sunucusunda başlatılamadı" | WSUS sunucusunda `Get-LocalGroupMember "WSUS Administrators"`; aynı sunucuda `net localgroup "WSUS Administrators" "IIS AppPool\ConfigMgr" /add`, ardından ConfigMgr havuzunu geri dönüştürün. Kurulum sihirbazı, WSUS aynı sunucudaysa havuza atanan hesabı bu gruba kendisi ekler ("WSUS Administrators üyeliği" adımı; LocalSystem için gerekmez) |
| Easy2Patch sunucusunda **WSUS yönetim API'si** (WSUS sunucusu değilse `UpdateServices-API` özelliği) | WSUS'a bağlanma | Yardımcı WSUS işlemleri hata verir | `Install-WindowsFeature UpdateServices-API` |
| WSUS portu **8530/TCP** (HTTP) ya da **8531/TCP** (HTTPS) giden erişim | WSUS yönetim bağlantısı | Bağlantı hatası | `Test-NetConnection WSUS01 -Port 8530` |
| SUSDB okuma; WSUS Easy2Patch ile aynı sunucudaysa ayrıca `tbUpdate.IsLocallyPublished` güncelleme | Bkz. [SCCM ve WSUS veritabanı yetkileri](sccm-wsus-veritabani-yetkileri.md) | Yayın doğrulaması hatası; olay **5141** | Aynı sayfadaki betik |
| **Yazılım güncelleştirme noktası** eşitlemesi (gerekirse elle tetiklenir) | Yayınlanan paketlerin SCCM'de görünmesi | Yayın sonrası paket görünmez (öneri "eşitlemeyi elle başlatın") | SCCM konsolu |
| Seçili bir **zaman damgası sunucusu** ve imza sertifikası | WSUS paketlerinin imzalanması | Yayın hatası | Bkz. [Sertifikalar](#3-sertifikalar) |

## 9. Intune, Microsoft Graph ve Defender

| Gereksinim | Neden | Belirti | Denetim / verme |
|---|---|---|---|
| **Entra ID uygulama kaydı** (kiracı kimliği, uygulama kimliği, gizli anahtar) ve **yönetici onayı** verilmiş Graph izinleri | Intune uygulama/güncelleme yayını, cihaz ve ortam skoru verileri | Olay **5804** (Intune belirteci alınamadı), **5822** (bağlantı ayarları eksik), **5821** (Graph verisi okunamadı), **3822** | İzin listesi: [Intune bağlantısı](../ayarlar/baglanti-ayarlari/intune.md#gereken-izinler); eksikler için Bağlantı › Intune sayfasında "Eksik izinleri ver" |
| Uygulama kaydını sihirbazla oluşturan yönetici için **Global Administrator** ya da **Privileged Role Administrator** (PIM'de etkinleştirilmiş) | Uygulama kaydı ve izin onayı | Sihirbaz hata verir (öneri "rolle yeniden deneyin"); koşullu erişim cihaz kodu akışını engelleyebilir | Entra yöneticisi |
| Gizli anahtar yenileme için **Application.ReadWrite.OwnedBy** | Anahtarın otomatik yenilenmesi | Gizli anahtar süresi dolar (öneri "rotasyon izni verin") | [Intune bağlantısı](../ayarlar/baglanti-ayarlari/intune.md) |
| **Defender for Endpoint** için (isteğe bağlı) Machine.Read.All ve Score.Read.All | [Ortam skoru](../panel/ortam-skoru.md): I-C13 Defender katılımı ve sağlığı, I-C14 yüksek riskli cihaz ve Defender referans skorları. | Eksikse ilgili skor ölçütleri hesaptan çıkar; yayın etkilenmez | [Intune bağlantısı](../ayarlar/baglanti-ayarlari/intune.md#gereken-izinler) |
| Giden **443/TCP**: `login.microsoftonline.com`, `graph.microsoft.com`, ortam skorunun Defender ölçütleri kullanılacaksa `api.securitycenter.microsoft.com` | Belirteç alma ve Graph çağrıları; Defender çağrıları yalnız ortam skoru için (yalnız GET) | Yukarıdaki olaylar | `Test-NetConnection graph.microsoft.com -Port 443` |
| Lisans **Enterprise** ya da **Demo** | Intune özellikleri | Intune ekranları görünmez; öneri "lisansın Intune'u kapsadığını kontrol edin" | [Lisansa göre görünen özellikler](../lisans/lisansa-gore-ozellikler.md) |
| [CVE tabanlı otomatik yayın](../ayarlar/dagitim-ayarlari/cve-tabanli-otomatik-yayin.md) için: lisans **Advanced**, **Enterprise** ya da **Demo** (lisans yeteneği `cve.autopublish`), izinler `settings.deployment.cveautopublish.view` / `.write` (Administrator, Application Manager, Update Manager, Intune Manager; her rol yalnız kendi kanal kutusunu değiştirir, SCCM kutusu yalnız Administrator; Read-Only yalnız görür) ve lisansın kapsadığı kullanılabilir envanter (Advanced'te SCCM; Bağımsız WSUS kipinde kural pasif kalır). **Defender for Endpoint lisansı ve Defender izinleri gerekmez** | Kural açığı kendisi tespit etmez; envanterdeki kurulu sürümü katalogdaki CVE bilgisiyle değerlendirir | Sayfa ve görev görünmez / "Bu özellik lisansınızda yok"; envanter yoksa sayfada nedene özgü not (Bağımsız WSUS kipi, SCCM bağlantısı tanımlı değil, envanter henüz alınmadı) ve koşu "Atlandı" (olay 4226 ve uyarı yok); kanalın zamanlanmış yayın planı kapalıysa o kanala yayın yapılmaz, olay **4226** (kanal atlandı) ve `.write` iznine sahip kullanıcılara zil bildirimi; hazır uyarı kuralları (**Advanced**, **Enterprise** / **Demo**) kurulu gelmez, alıcıyı seçip siz eklersiniz | [Lisansa göre görünen özellikler](../lisans/lisansa-gore-ozellikler.md), [CVE tabanlı otomatik yayın](../ayarlar/dagitim-ayarlari/cve-tabanli-otomatik-yayin.md#yetkiler-ve-lisans) |

## 10. Ağ, proxy ve dış adresler

Dış adreslerin tamamı (amaç, port, isteğe bağlı olup olmadığı, engellenirse ne olacağı) tek tabloda: [Erişilmesi gereken adresler](erisilmesi-gereken-adresler.md).

| Yön / adres | Neden | Belirti | Denetim |
|---|---|---|---|
| Giden **443/TCP** `license.arksoft.com.tr` | Lisans | Olay 3722, 3721 | `Test-NetConnection license.arksoft.com.tr -Port 443` |
| Giden katalog kaynağı (katalog kaynağı bağlantı ayarlarında tanımlı sunucu ve port) | Katalog eşitleme | Olay **5001** (katalog indirilemedi), öneri "proxy ayarlarını kontrol edin" | Katalog bağlantısını sınayın |
| Giden **443/TCP** üretici indirme adresleri | Ürün kurulum dosyalarının indirilmesi | Olay **5103** (içerik indirilemedi), özel uygulama adresi doğrulanamaz (6301) | Özel uygulama adresini sunucudan açın |
| Giden **80/TCP** zaman damgası sunucuları (seçili sunucu; yedekler DigiCert, Sectigo, GlobalSign), vekil ayarı üzerinden | Bkz. [Sertifikalar](#3-sertifikalar) | Betik imzasız gider (olay 3130/3131) | `Test-NetConnection timestamp.digicert.com -Port 80` |
| Giden **443/TCP** `login.microsoftonline.com`, `graph.microsoft.com` | Intune, Entra ID oturum açma | Bkz. [Intune](#9-intune-microsoft-graph-ve-defender) | — |
| **Proxy** | İnternete giden bağlantıların istisnasız tamamı (lisans, katalog, indirmeler, Intune/Entra belirteci ve Graph, Azure Blob yükleme, ortam skoru için Defender, zaman damgası, SMTP dahil e-posta, Teams/Telegram) Easy2Patch'in proxy ayarını kullanır; kimlik doğrulama: uygulama havuzu kimliği, kullanıcı adı ve parola (otomatik / Basic / NTLM / Kerberos) | "Sunucunun internet erişimini ve proxy ayarlarını kontrol edin" önerisi; vekil kimliği reddederse neden "vekil kimlik doğrulaması (HTTP 407)" | Ayarlar › Genel Ayarlar › [Proxy](../ayarlar/genel-ayarlar/proxy.md) › **Vekili test et**; vekil yöneticisine verilecek [adres listesi](../ayarlar/genel-ayarlar/proxy.md#vekil-yöneticisine-verilecek-adres-listesi) |
| Giden **443/TCP** `*.blob.core.windows.net` (vekil üzerinden) | Intune içerik yükleme ve dışa aktarma indirmesi | Yayında "Intune file upload failed" (olay **3822**), test tablosunda "Vekil engelledi" | Vekilde `*.blob.core.windows.net` izni |
| **SQL katalog kaynağı** (yalnız katalog kaynağı SQL veritabanına ayarlıysa) | Katalog eşitleme | SQL bağlantısı vekil üzerinden geçemez; yerel ağda olmalı ya da güvenlik duvarında ayrıca izinli olmalı | Varsayılan paket (zip) modu vekili kullanır |
| SCCM/WSUS yardımcısının sunucusunda **WinHTTP vekili** (vekil zorunlu ağlarda) | WSUS yerel yayınında paket zaman damgasını Microsoft WSUS bileşeni alır ve Easy2Patch vekil ayarını değil sunucunun WinHTTP ayarını kullanır | WSUS yayını zaman damgası adımında başarısız | `netsh winhttp show proxy`; ayrıntı: [Proxy › Vekil kullanılamayan bağlantılar](../ayarlar/genel-ayarlar/proxy.md#vekil-kullanılamayan-bağlantılar) |
| Giden **SMTP** (varsayılan 587; 465/25 seçilebilir); proxy açıksa vekil üzerinden `CONNECT` (vekilde SMTP portuna izin gerekir; yoksa Microsoft 365 için Graph ile gönderim) | E-posta bildirimleri ve zamanlanmış rapor e-postaları | Bildirim testi "Test başarısız"; vekil reddederse "Vekil sunucu SMTP bağlantısına izin vermedi" | [Bildirim gönderilemiyor](../sorun-giderme/bildirim-gonderilemiyor.md) |
| Giden **Syslog** (UDP/TCP 514, TLS 6514) | SIEM'e olay gönderimi | "Son test sonucu" kutusunda hata | [SIEM / Syslog](../ayarlar/gunluk-ve-entegrasyonlar/siem-syslog.md) |
| Giden **Teams webhook**, Telegram (`api.telegram.org`) | Bildirim kanalları | Teslim geçmişinde **Başarısız** | [Bildirim kanalları](../ayarlar/uyarilar/bildirim-kanallari.md) |
| Giden **443/TCP** `www.cisa.gov` (isteğe bağlı, vekil üzerinden) | CISA aktif sömürülen açıklar listesi (KEV), günde bir | Olay **4250** (hata serisi başına bir kez), 7 gün sonra **4251**; KEV bilgisi ekranlarda gösterilmez | **Vekili test et** › CISA KEV listesi; `Test-NetConnection www.cisa.gov -Port 443` |
| Gelen **443/TCP** (WebSocket dahil), isteğe bağlı **80/TCP** | Arayüz ve canlı akış | Canlı akış bağlanmaz | Güvenlik duvarı kuralları |
| Etki alanı denetleyicisine LDAP/LDAPS (AD girişi kullanılıyorsa) | Dizin kullanıcıları | Olay **5401** (dizin sorgusu başarısız) | Ayarlar › Genel Ayarlar › [Kimlik](../ayarlar/genel-ayarlar/kimlik.md) |

## 11. Sık görülen olaylar → gereksinim

| Olay | Anlamı | Bu sayfada bakılacak yer |
|---|---|---|
| **3720** | Çevrim dışı lisans kopyası yazılamadı | [Lisans › çevrim dışı kopya](#çevrim-dışı-lisans-kopyası-ve-havuz-kimliği) |
| **3721**, **3722**, **5720** | Lisans sunucusuna ulaşılamıyor / lisans okunamadı | [Lisans](#1-lisans-çevrim-dışı-kopya-ve-lisans-sunucusu), [Ağ ve proxy](#10-ağ-proxy-ve-dış-adresler) |
| **3723** | Kalıcı lisans kopyasına erişilemedi (veritabanı) | [Lisans](#çevrim-dışı-lisans-kopyası-ve-havuz-kimliği), [SQL Server](#6-sql-server) |
| **5920** | Sertifika deposu okunamadı | [Sertifikalar](#3-sertifikalar) |
| **3921** | Sertifikanın özel anahtarı hizmet hesabıyla okunamıyor | [Sertifikalar](#3-sertifikalar) |
| **3131**, **3130** | SCCM betikleri imzasız gidecek / imzasız yayınlandı | [Sertifikalar](#3-sertifikalar) |
| **3367** | Zamanlanmış rapor yedeği yazılamadı | [Klasörler ve dosyalar](#2-klasörler-ve-dosyalar) |
| **7520**, **5524** | `appsettings.json` okunamıyor / yazılamıyor | [Klasörler ve dosyalar](#2-klasörler-ve-dosyalar) |
| **3348** | Rapor önbelleği ısıtması kısmen başarısız (SCCM hesabında sunucu düzeyi görüntüleme izni eksik olabilir) | [SQL Server](#6-sql-server) |
| **6488**, **2490** | Easy2Patch veritabanı kullanılamıyor / yeniden kullanılabilir | [Veritabanı yanıt vermiyor](../sorun-giderme/veritabani-yanit-vermiyor.md) |
| **4486** | Event Log kaynağı kayıtlı değil | [Windows ve IIS](#4-windows-ve-iis) |
| **3305**, **3359** | Havuz ayarları / sürüm uyuşmazlığı | [Windows ve IIS](#4-windows-ve-iis) |
| **6402**, **6422**, **5820** | Veritabanı bağlantısı / sorgu hatası | [SQL Server](#6-sql-server) |
| **3823**, **5823**, **5801** | SCCM konsolu / bağlantısı | [SCCM](#7-sccm) |
| **5804**, **5821**, **5822** | Intune/Graph izinleri | [Intune ve Graph](#9-intune-microsoft-graph-ve-defender) |
| **5001** | Katalog indirilemedi | [Ağ ve proxy](#10-ağ-proxy-ve-dış-adresler) |
| Rapor PDF/PNG hataları | Edge, profil, ilke | [Edge](#5-rapor-pdf--png-dışa-aktarma-microsoft-edge) |

> [!WARNING]
> Bir izin verdikten sonra hâlâ hata alıyorsanız, izni **gerçekten çalışan kimliğe** verip vermediğinizi kontrol edin: IIS Yöneticisi › Uygulama Havuzları › Gelişmiş Ayarlar › Kimlik. Uzak sistemlerde (SQL, SCCM, WSUS, paylaşım) ApplicationPoolIdentity bilgisayar hesabı olarak görünür.

## 12. WSUS SSL

[Ayarlar › Yönetim › WSUS SSL](../ayarlar/yonetim/wsus-ssl.md) sayfasının gereksinimleri. Sayfayı salt okunur görmek `settings.wsusssl.view` (Read-Only, Update Manager, Administrator), değiştirmek ve WSUS / SCCM sunucularında çalıştırmak `settings.wsusssl.manage` (yalnız Administrator) ister.

| Gereksinim | Neden | Belirti | Denetim / verme |
|---|---|---|---|
| İşlemi yapan hesap WSUS sunucusunda **yerel yönetici** (Administrators): WSUS bu sunucudaysa Easy2Patch uygulama havuzunun kimliği; uzaktaysa Easy2Patch'in kendi hesabı ya da sayfada girilen uzak bağlantı hesabı | IIS bağlaması, SSL ayarları, kayıt defteri, `wsusutil`, hizmet yeniden başlatma, PFX içe aktarma, özel anahtar izni | Ön kontrolde "Yönetici yetkisi" kırmızı; neden `not-admin` ya da `access-denied` | WSUS sunucusunda `Get-LocalGroupMember Administrators` |
| **WinRM** (WSUS uzaktaysa): WSUS sunucusunda WinRM hizmeti ve dinleyici | Uzak WSUS'u PowerShell uzak bağlantısıyla yönetmek | Neden `winrm-unreachable` | WSUS sunucusunda `Enable-PSRemoting -Force`; Easy2Patch sunucusundan `Test-WSMan WSUS01.contoso.local` |
| **5985/TCP** (WinRM HTTP) ya da **5986/TCP** (WinRM HTTPS), Easy2Patch sunucusundan WSUS sunucusuna | Uzak bağlantı | Neden `winrm-unreachable` | `Test-NetConnection WSUS01.contoso.local -Port 5985` |
| Uzak bağlantı kimlik doğrulaması: etki alanında **Kerberos** (sunucu **tam adla**, IP ile değil) ya da **HTTPS dinleyici** | Kimlik doğrulama ve şifreli bağlantı | Neden `access-denied` | WSUS sunucusunda `winrm enumerate winrm/config/listener` |
| **TrustedHosts** yalnız çalışma grubu (etki alanı dışı) için | Kerberos olmayan uzak bağlantı | Neden `access-denied` | Easy2Patch sunucusunda `winrm get winrm/config/client` (TrustedHosts satırı) |
| **8531/TCP** (SSL portu) güvenlik duvarında açık: istemcilerden, alt WSUS sunucularından ve Easy2Patch sunucusundan WSUS sunucusuna | WSUS'a HTTPS ile erişim | HTTPS sınaması başarısız (`tls-failed`); istemci taramalarında `0x80072EFD` / `0x80072EE2` | `Test-NetConnection WSUS01.contoso.local -Port 8531` |
| **Sertifika** — sunucu kimlik doğrulaması (`1.3.6.1.5.5.7.3.1`) amacı | Sertifika listesine girmek | Sertifika listede görünmez | WSUS sunucusunda `Cert:\LocalMachine\My` |
| Sertifika — SAN alanında WSUS sunucu adı (istemcilerin kullandığı tam ad) | İstemcilerin ad doğrulaması | "Ad eşleşiyor" kırmızı; istemcilerde `0x800B010F` | Sertifikanın Ayrıntılar sekmesi |
| Sertifika — özel anahtar WSUS sunucusunun `LocalMachine\My` deposunda ve okunabilir | IIS bağlaması | "Özel anahtar" uyarısı / kırmızı | `Get-ChildItem Cert:\LocalMachine\My \| Where HasPrivateKey` |
| Sertifika zinciri **WSUS sunucusunda, Easy2Patch sunucusunda ve istemcilerde güvenilir** | HTTPS el sıkışması | "Zincir" kırmızı; neden `tls-failed`; istemcilerde `0x800B0109` | Easy2Patch sunucusu için sayfadaki **Düzelt**; istemciler için kök CA'yı grup ilkesiyle dağıtın |
| Sertifika — RSA ≥ 2048 bit (ECDSA ≥ 256 bit), imza SHA-256 ve üstü | Güvenli algoritma | "Anahtar uzunluğu" kırmızı; SHA-1 uyarı, MD5 kırmızı | Sertifika ayrıntıları |
| **Düzelt › kök sertifika**: Easy2Patch uygulama havuzunun kimliği Easy2Patch sunucusunda yerel yönetici | Kökü bu sunucunun `LocalMachine\Root` deposuna eklemek | Düzelt başarısız; olay 5593 | Easy2Patch sunucusunda `Get-LocalGroupMember Administrators`; ya da kökü `certlm.msc` ile elle ekleyin |
| **PFX içe aktarma**: dosya en çok 20 KB (`.pfx` / `.p12`), parola | Sertifikayı WSUS sunucusuna dışa aktarılamaz olarak almak | `pfx-invalid`, `pfx-no-key`, `pfx-not-server-auth`; olay 5594 | Dosyayı ve parolayı denetleyin |
| **SCCM**: Easy2Patch sunucusunda **ConfigMgr konsolu** (ConfigurationManager PowerShell modülü, `SMS_ADMIN_UI_PATH` ortam değişkeni) | Güncelleştirme noktası, istemci ayarları, istemci imza güveni, eşitleme durumu | Neden `console-missing` | `$env:SMS_ADMIN_UI_PATH`; konsolu kurun ya da onarın |
| **SCCM**: SMS Provider'da hesap yetkisi — **Full Administrator** ya da rol: Site üzerinde **Modify**, **Software Update Point** site sistemi, **Client Settings** değiştirme, hedef koleksiyonda **Configuration Items** / **Baselines** oluşturma ve dağıtma; eşitleme durumunu okuma | SCCM adımları | SCCM adımı reddedilir; neden `access-denied` | Konsol › Yönetim › Güvenlik › Yönetim kullanıcıları |
| SCCM kimlik bilgileri **Ayarlar › Bağlantı › SCCM** sayfasında tanımlı | SMS Provider'a bağlanma | Neden `sccm-not-configured` | [SCCM bağlantısı](../ayarlar/baglanti-ayarlari/sccm.md) |
| **SCCM veritabanı** okuma (mevcut SCCM veritabanı bağlantısı): `v_UpdateScanStatus`, `v_R_System` görünümlerinde `SELECT` | Doğrula adımında istemci tarama hataları | "İstemci taramaları: SCCM veritabanı okunamadı" (`sccm-db-unavailable`) | [SCCM bağlantısı](../ayarlar/baglanti-ayarlari/sccm.md) › veritabanı; hesap `db_datareader` ya da raporlama rolü |
| Alt WSUS sunucuları (varsa) ve WSUS konsolları SSL'e geçtikten sonra 8531 + SSL ile bağlanmalı | Eşitleme ve yönetim | Alt sunucuda eşitleme hatası | Alt sunucuda `Set-WsusServerSynchronization -UssServerName WSUS01.contoso.local -PortNumber 8531 -UseSsl` |
| Lisans: WSUS adımları her lisansta; SCCM adımları **Advanced**, **Enterprise** ya da **Demo** | SCCM bölümleri | SCCM bölümleri ve Ön kontroldeki SCCM satırları (güncelleştirme noktası, özel istemci ayarları) gizli — lisans düşürüldüyse son denetimdekiler de; sunucu 403 `license_capability` döner | [Lisansa göre görünen özellikler](../lisans/lisansa-gore-ozellikler.md) |
| Easy2Patch veritabanı hesabı `sp_getapplock` / `APPLOCK_TEST` çalıştırabilmeli (`public` rolünde varsayılan olarak vardır) | Aynı anda tek WSUS SSL işlemi (uygulama havuzu geri dönüşünde ve birden çok Easy2Patch sunucusunda da) | İşlem başlatılırken 409 `operation_running` | Ek izin gerekmez; `public` rolünden `EXECUTE` kaldırılmışsa geri verin |
