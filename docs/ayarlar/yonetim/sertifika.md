# Sertifika

[English](../../../docs-en/ayarlar/yonetim/sertifika.md)

**Ayarlar › Yönetim › Sertifika** sayfası tek ekranda üç şeyi yönetir: WSUS yayınlarını ve SCCM betiklerini imzalayan **kod imzalama sertifikası**, imzaya eklenen **zaman damgası sunucuları** ve gerekirse **SCCM betikleri için ayrı sertifika**. Varsayılan olarak tek sertifika ikisine de yeter: WSUS sunucusundaki imza sertifikası SCCM betiklerini de imzalar. Sunucu tarafında yapılan her adım sayfanın sağ altındaki **İşlem kaydı** bölümüne yazılır.

![Sertifika yönetimi sayfası](../../.gitbook/assets/ayarlar-sertifika.png)

## Sertifika listesi

Sertifika seçilen her listede yalnız **kod imzalama şablonuna uyan** sertifikalar görünür: Easy2Patch sunucusunun **LocalMachine\My** (Kişisel) ve **LocalMachine\WSUS** depolarındaki, **Enhanced Key Usage** alanında **Code Signing** (1.3.6.1.5.5.7.3.3) bulunan sertifikalar. EKU alanı olmayan ya da yalnız başka amaçlı (ör. Sunucu Kimlik Doğrulaması) sertifikalar listelenmez. Güvenilir Yayımcılar (TrustedPublisher) deposundaki sertifikalar yalnız özel anahtarlıysa listeye girer.

Her satırda konu, veren, son kullanma, depo, özel anahtar durumu (**erişilebilir** / **okunamıyor (izin)** / **yok**), varsa AD CS **şablon** adı ve parmak izi yazar. Kullanılamayan sertifika gizlenmez, nedeniyle seçilemez gösterilir: **özel anahtar yok**, **özel anahtar okunamıyor (izin)**, **süresi dolmuş**, **henüz geçerli değil**. Özel anahtarı hizmet hesabıyla açılamayan sertifika için olay **3921** sertifika başına bir kez yazılır.

## WSUS sunucusundaki durum (WSUS ve SCCM için ortak sertifika)

Bu bölüm WSUS sunucusundaki yerel yayın imza sertifikasını gösterir (WSUS sunucusunun adı yanında yazar; **Yenile** ile yeniden okunur):

* **Mevcut imza sertifikası:** **Subject**, **Issuer**, **Parmak izi**, **Geçerlilik başlangıcı**, **Geçerlilik sonu**, **Özel anahtar** (VAR / YOK).
* **Sertifika depoları (WSUS sunucusu):** **WSUS deposu**, **TrustedPublisher** ve **SUSDB referansı** için VAR / YOK. Kök satırı sertifikanın türüne göre değişir:
  * **Kendinden imzalı** sertifikada **Root (Trusted Root CA)**: sertifikanın kendisi Güvenilir Kök deposunda mı.
  * **CA tarafından verilmiş** sertifikada **Kök CA**: sertifikanın kendisi Root'ta aranmaz; zincir WSUS sunucusunda kurulur (makine bağlamı, iptal denetimi yapılmaz) ve kök CA'nın adı ile **güvenilir** / **güvenilmiyor** yazar.
* **Genel sertifikayı dışa aktar (.cer):** WSUS imza sertifikasının yalnız genel kısmını indirir; istemcilere grup ilkesiyle dağıtmak için kullanılır.
* **Mevcut sertifikayı sil (tüm depolar + SUSDB):** WSUS imza sertifikasını tamamen kaldırır: SUSDB referansı temizlenir, WSUS / Root / TrustedPublisher depolarından silinir, WSUS hizmeti ve uygulama havuzu yeniden başlatılır. **Bu sertifikayla imzalanmış yayınlar istemcilerde güvenilmez hâle gelir.**

### WSUS'a yeni sertifika uygulama

**Yeni sertifika** bölümünde kaynağı seçin:

| Seçenek | Açıklama |
|---|---|
| **Var olan sertifikayı WSUS'a uygula** | **WSUS'a uygulanacak sertifika** listesinden bir kod imzalama sertifikası seçilir. WSUS sertifikayı Kişisel (LocalMachine\My) depodan özel anahtarıyla alır; özel anahtarı dışa aktarılabilir olmalıdır. Kişisel depoda olmayan ya da zaten WSUS'ta kullanılan sertifika seçilemez. |
| **Self-signed üret (WSUS Publishers Self-signed)** | WSUS sunucusunda yeni bir kendinden imzalı sertifika üretilir; gerekli kayıt defteri anahtarı otomatik ayarlanır. |
| **PFX dosyasından yükle** | **PFX dosyası** ve **Parola** ile bir sertifika yüklenir. |

Güven deposu seçeneği sertifika türüne göre değişir (varsayılan açık):

* Kendinden imzalı sertifika: **Sertifikayı Root ve TrustedPublisher depolarına da kopyala (WSUS sunucusunda)**.
* CA tarafından verilmiş sertifika: **Sertifikayı TrustedPublisher deposuna da kopyala (WSUS sunucusunda)** — yaprak sertifika hiçbir zaman Root'a konmaz; güven kök CA'dan gelir.
* Türü henüz bilinmeyen PFX: **Sertifikayı TrustedPublisher'a, kendinden imzalıysa Root'a da kopyala (WSUS sunucusunda)**.

**Uygula**'ya tıklayıp onayladığınızda WSUS hizmeti ve uygulama havuzu yeniden başlatılır. WSUS'ta bu bölümdeki işlemler dışında hiçbir değişiklik yapılmaz; sayfayı açmak ya da denetim yapmak WSUS'u yalnız okur.

> [!NOTE]
> **İstemci tarafı:** sertifika grup ilkesiyle istemcilerin **Güvenilir Yayımcılar** deposuna her durumda dağıtılmalıdır. **Güvenilir Kök Sertifika Yetkilileri** deposuna dağıtım yalnız **kendinden imzalı** sertifika için gerekir; kuruluş CA'sının (ör. Active Directory Sertifika Hizmetleri) kök sertifikası etki alanındaki istemcilere genellikle otomatik dağıtılır. İstemcilerin üçüncü parti imzalı güncellemeleri kabul etmesi de gerekir: WSUS ortamında Windows Update grup ilkesindeki "Allow signed updates from an intranet Microsoft update service location" ilkesi, SCCM ortamında istemci ayarlarındaki "Enable third party software updates" seçeneği. Aksi hâlde kurulum `0x800B0109` ("İmza sertifikası istemcide güvenilir değil") hatasıyla başarısız olur.

WSUS sertifika işlemleri kullanılamıyorsa (WSUS bağlantısı tanımlı değil ya da WSUS yönetim bileşeni yok) "WSUS sertifika işlemleri bu sunucuda kullanılamıyor" yazar.

## SCCM betikleri için sertifika

SCCM'e gönderilen PowerShell betikleri (algılama betiği, özel uygulamanın Install / Uninstall / Detect betikleri, ön / son betikler) imzalanır.

| Alan / düğme | Açıklama |
|---|---|
| **SCCM betikleri için ayrı sertifika kullan** | Varsayılan **kapalı**: SCCM betikleri **WSUS imza sertifikasıyla** imzalanır ve sayfada "WSUS imza sertifikası kullanılıyor (…)" yazar. Bunun için WSUS imza sertifikası Easy2Patch sunucusunda aynı parmak iziyle **LocalMachine\My** ya da **LocalMachine\WSUS** deposunda, **özel anahtarı hizmet hesabınca okunabilir** ve **Code Signing** kullanımlı olmalıdır (Easy2Patch WSUS sunucusunda çalışıyorsa genellikle öyledir). Açıkken SCCM'e özel aşağıdaki alan görünür. Önceki sürümlerde WSUS sertifikasından farklı bir sertifika seçilmişse yükseltmeden sonra bu anahtar açık gelir. |
| **İmza sertifikası** | Yalnız anahtar açıkken: SCCM betiklerini imzalayan ayrı sertifika ([Sertifika listesi](#sertifika-listesi)). İlk seçenek **WSUS imza sertifikasını kullan**'dır; seçim yapılmazsa yine WSUS sertifikası kullanılır. Seçimi **Kaydet** ile saklayın. |
| **Yalnız benim sunucularım** | Zaman damgasının hangi sunuculardan istenebileceği ([Zaman damgası sırası](#zaman-damgası-sırası)). Varsayılan **kapalı**: seçili sunucu ve listedeki erişilebilir sunuculardan sonra DigiCert, Sectigo ve GlobalSign genel sunucuları da denenir. **Açık**: yalnız seçili sunucu ve listedeki erişilebilir sunucular kullanılır; genel sunuculara hiç istek gitmez (internete çıkışı olmayan / kapalı ağ). Seçimi **Kaydet** ile saklayın. |
| **Kendinden imzalı sertifika oluştur** | Easy2Patch sunucusunun Kişisel deposunda sunucu adıyla, **Code Signing** amaçlı (RSA 3072) ve bir yıl geçerli bir sertifika üretir; Easy2Patch hizmet hesabına özel anahtar için okuma izni verilir ve sertifika SCCM için seçilir. WSUS değişmez. |
| **Sertifika içe aktar (.pfx)** | Özel anahtarlı ve **Code Signing** kullanımlı bir sertifika dosyasını (.pfx veya .p12) parolasıyla Easy2Patch sunucusunun Kişisel deposuna aktarır, hizmet hesabına özel anahtar için okuma izni verir ve sertifikayı SCCM için seçer. PFX parolası yalnız dosyayı açmak için kullanılır, saklanmaz. WSUS değişmez. |
| **Sertifikayı dışa aktar (.pfx)** | Seçili sertifikayı belirlediğiniz parolayla korunan bir PFX dosyası olarak indirir; yedekleme veya başka sunucuya taşıma için. |

Seçili ayrı sertifika için ayrıntılar gösterilir: **Sertifika adı**, **Son kullanma** (kalan gün; 30 günden azsa sarı, süresi dolmuşsa **Süresi doldu**), **Geçerlilik başlangıcı**, **Veren**, **Özel anahtar**, **Şablon** (varsa), **Parmak izi** ve **Depolar** (My, WSUS ve TrustedPublisher).

### SCCM betik imzası denetimi

**Denetle** düğmesi, SCCM betiklerinin şu anki seçimle imzalanıp imzalanamayacağını sunucuda denetler (ayrı sertifika yoksa WSUS imza sertifikası denetlenir): özel anahtar, özel anahtarın hizmet hesabıyla okunabilmesi, zaman damgası sunucusu, gerçek bir deneme imzası (imza sonrası doğrulamasıyla) ve sertifikanın kökü (kendinden imzalıda sertifikanın kendisi Root'ta mı; CA tarafından verilmişte kök CA ve güvenilir olup olmadığı). Sonucun altında istemci notu yazar: kendinden imzalı sertifika için TrustedPublisher + Root, CA sertifikası için TrustedPublisher.

WSUS sertifikası kullanılamıyorsa neden açıkça yazar: WSUS imza sertifikası okunamadı (WSUS bağlantısı), bu sunucunun depolarında yok (WSUS başka sunucuda), özel anahtarı yok, özel anahtarı okunamıyor (izin) ya da kod imzalama kullanımı yok. Bu durumda **SCCM betikleri için ayrı sertifika kullan**'ı açıp bir sertifika seçin, içe aktarın ya da oluşturun.

İmza olmazsa yayın durmaz: betikler imzasız gider, yayın başında bir uyarı (olay **3131**) yazılır. Yayın sırasında imzalanamayan uygulama için olay **3130** yazılır ve uygulama sonraki yayınlarda yeniden imzalanmaya çalışılır: ortam kaynaklı nedenlerde (sertifika, özel anahtar izni, anahtar türü, zaman damgası, vekil kimlik doğrulaması) imzalayıcı yeniden kullanılabilir olunca hemen, diğer nedenlerde günde en çok bir kez. İmza sertifikası değişince (ör. WSUS sertifikasına geçince) imzasız ya da başka sertifikayla imzalı uygulamalar sonraki yayında yeniden imzalanır.

**Yeniden imza yeni uygulama açmaz.** Zaten yayınlı bir uygulamanın betikleri yalnız imza için yeniden imzalanacaksa Easy2Patch önce imzayı ayrıca dener; içerik indirilmez, SCCM'e gidilmez.

* İmza atılamazsa (ör. zaman damgası sunucusuna ulaşılamadı) uygulamaya dokunulmaz: yeni revizyon ya da yeni uygulama oluşturulmaz, uygulama Easy2Patch takibinde kalır ve yayın kaydında ürün **zaten yayınlı** görünür.
* Olay **3185** (SCCM betikleri yeniden imzalanamadı) yazılır; neden ve yapılacak iş (zaman damgası adresine Easy2Patch'in vekil sunucusu üzerinden erişim) olaydadır.
* İmza sonraki koşularda kendiliğinden yeniden denenir. İmza atılınca aynı uygulama bir kez güncellenir (betik güncellemesi; dağıtımlar korunur). Halkalı ürünlerde de yeni uygulama açılmaz.

### İmza nasıl yapılır

SCCM betikleri (algılama betikleri, özel uygulama betikleri, ön / son betikler) Easy2Patch'in içinde imzalanır; ayrı bir imzalama aracı (signtool.exe) gerekmez ve kullanılmaz. İmza Windows PowerShell'in ve signtool'un ürettiği Authenticode imzasıyla aynı biçimdedir (SHA-256, `# SIG # Begin signature block`). Betik dosyaları UTF-8 BOM ile yazılır; imza bu biçime göre hesaplanır.

- **Sertifika:** Code Signing kullanımlı, özel anahtarlı, anahtarı **RSA ya da ECDSA** olan sertifika. CNG ve eski CSP anahtarları desteklenir. Özel anahtar dışa aktarılmaz.
- **Zaman damgası:** RFC 3161 ile, Easy2Patch'in **vekil sunucu ayarı** üzerinden alınır; deneme sırası [Zaman damgası sırası](#zaman-damgası-sırası) bölümündedir. Zaman damgası alınamazsa betik imzasız gider (zaman damgasız imza yapılmaz).
- **Doğrulama:** Her imza, yayına gitmeden önce Windows'un doğrulamasından (WinVerifyTrust) ve özet denetiminden geçer. Doğrulanmayan imza imzalı sayılmaz; betik imzasız gider ve olay yazılır. Kökün bu sunucuda güvenilir olmaması imzayı geçersiz kılmaz: istemciler sertifikayı kendi güven depolarıyla değerlendirir.

### Olay → neden

İmza olayları (**3130** ürün, **3131** yayın başı) nedeni şu kodlarla yazar:

| Neden | Anlamı | Yapılacak |
|---|---|---|
| `sccm-sign-no-certificate` / `certificate-not-found` | Sertifika seçili değil ya da LocalMachine\My / WSUS / TrustedPublisher'da yok | Sertifika seçin ya da içe aktarın |
| `sccm-sign-no-private-key` / `private-key-not-readable` | Özel anahtar yok ya da hizmet hesabı okuyamıyor | Özel anahtar için okuma izni verin |
| `sccm-sign-unsupported-key` | Anahtar RSA / ECDSA değil ya da sağlayıcısı SHA-256 imzalayamıyor | RSA ya da ECDSA anahtarlı sertifika seçin |
| `sccm-sign-not-code-signing` / `certificate-expired` | Code Signing kullanımı yok ya da süresi dolmuş | Uygun sertifika seçin |
| `sccm-sign-timestamp-failed` | Zaman damgası sunucularına bağlanılamadı | Sunucunun internet erişimini ve vekil ayarını kontrol edin |
| `sccm-sign-timestamp-proxy-auth` | Vekil sunucu kimlik doğrulaması istedi (HTTP 407) | Vekil ayarlarındaki kimlik bilgilerini kontrol edin |
| `sccm-sign-timestamp-http` / `timestamp-rejected` / `timestamp-timeout` | Sunucu hata döndü, damga vermedi ya da süresinde yanıt vermedi | Başka zaman damgası sunucusu seçin; vekil ayarını kontrol edin |
| `sccm-sign-verification-failed` | İmza üretildi ama doğrulanamadı | Destek ile iletişime geçin |
| `sccm-sign-internal` | Beklenmeyen iç hata | Ayrıntı Exceptions günlüğünde |

Eski kurulumlardan kalan `signtool.exe` uygulama açılışında silinir; silinemezse olay **4422** yazılır (kurulum betiği de siler).

> [!WARNING]
> İmza sertifikasının süresi dolarsa yeni yayın yapılamaz. "Sertifika süresi yaklaşıyor" ve "İmzalama sertifikası süresi doldu" hazır uyarı kurallarını etkinleştirin ([Uyarı kuralları](../uyarilar/uyari-kurallari.md)).

## Zaman damgası sunucuları

İmzaya güvenilir bir zaman damgası eklenir; böylece sertifikanın süresi dolsa da daha önce yapılan imzalar geçerli kalır. Aynı sunucular denetim kayıtlarının mühürlenmesinde de kullanılır ([Bütünlük doğrulama](../../kayitlar/butunluk-dogrulama.md)).

| Öğe | Açıklama |
|---|---|
| **Kullanılan sunucu** | İmzada kullanılan zaman damgası sunucusu. Yanındaki nokta son denetimin sonucunu gösterir: **yeşil** sunucu geçerli bir RFC 3161 zaman damgası verdi ve damganın sertifikası bu sunucuda güvenilir; **turuncu** damga geldi ama sertifikasına güvenilmiyor (kök sertifika güvenilir değil, zincir tamamlanamadı, sertifika zaman damgası için yetkili değil ya da süresi dolmuş); **kırmızı** sunucuya erişilemiyor (zaman aşımı, HTTP hatası, vekil kimlik doğrulaması, bağlantı) ya da adres RFC 3161 zaman damgası ucu değil (ör. web sayfası döndürüyor); **gri** henüz sınanmadı. Seçimin altında nedeni yazar (ör. "HTTP 404 döndü", "Kök sertifika bu sunucuda güvenilir değil: …"); listede gecikme (ms) yazar. Seçili sunucuya erişilemezse imza listedeki erişilebilir sunuculara, sonra (**Yalnız benim sunucularım** kapalıysa) genel sunuculara geçer ([Zaman damgası sırası](#zaman-damgası-sırası)); istekler vekil ayarı üzerinden gider. |
| **Erişilebilirliği sına** / **Düzenle** / **Sil** | Seçili sunucu için işlemler. |
| **Tümünü sına** | Tüm sunucuların erişilebilirliğini denetler ("N / M erişilebilir"). |
| **Sunucu ekle** | Yeni bir zaman damgası sunucusu adresi (`http://` veya `https://` ile başlar). |

Sunucuların erişilebilirliği **Zaman damgası sunucu kontrolü** görevi tarafından 6 saatte bir otomatik denetlenir. Easy2Patch sunucusunun bu adreslere Easy2Patch'in vekil sunucu ayarı üzerinden (vekil yoksa doğrudan) erişebilmesi gerekir.

Denetim her sunucudan gerçek bir zaman damgası ister: yanıtın RFC 3161 biçiminde olması, bu isteğe ait olması (isteğin özetini taşır; yanıtta tek seferlik sayı (nonce) varsa isteğinkiyle aynıdır) ve damganın sertifika zincirinin bu sunucuda güvenilir bir köke ve zaman damgası yetkisine ulaşması gerekir. Yalnız bu üçünü geçen sunucu **erişilebilir** sayılır ve imzada kullanılır. Kendi kuruluşunuzun zaman damgası sunucusu, kökü bu sunucuda güvenilirse kullanılır. Sunucular aynı anda en çok dört tane denetlenir; bir sunucunun 15 saniyelik zaman aşımı denetimi uzatmaz. Kullanılamayan sunucu varsa uyarı olayı **3960** yazılır: kaç sunucunun kullanılamadığı ve her birinin nedeni (erişilemiyor, zaman aşımı, RFC 3161 değil, güvenilmeyen sertifika) olaydadır.

**Varsayılan liste:** yeni kurulumda ve **Varsayılanlara dön** ile liste şu yedi sunucudan oluşur: `timestamp.digicert.com`, `timestamp.sectigo.com`, `timestamp.globalsign.com/tsa/r6advanced1`, `timestamp.acs.microsoft.com`, `timestamp.identrust.com`, `rfc3161timestamp.globalsign.com/advanced`, `timestamp.entrust.net/TSS/RFC3161sha2TS`. Bu sürüme yükseltmede RFC 3161 zaman damgası vermeyen ya da kapanmış dört adres (`freetsa.org`, `timestamp.globalsign.com/scripts/timstamp.dll`, `timestamp.globalsign.com/?signature=sha2`, `tsp.iaik.tugraz.at`) kimin eklediğine bakılmadan listeden kaldırılır; seçili sunucu bunlardan biriyse seçim DigiCert'e taşınır. Satır, adres kurulumdaki yazımıyla birebir aynıysa kaldırılır: yalnız harf büyüklüğü farklı yazılmış bir satır (ör. `HTTPS://FREETSA.ORG`) listede kalır ve denetimde kırmızı görünür, seçili ise seçim yine DigiCert'e taşınır. Sertifikasına Windows'ta güvenilmeyen eski varsayılan adresler (`ca.signfiles.com`, `tsa.mesign.com`, `zeitstempel.dfn.de`, `timestamp.apple.com/ts01`, `time.certum.pl`) yalnız kurulumla gelen satır değiştirilmeden duruyorsa ve seçili değilse kaldırılır: seçili olan satır ve seçiminiz korunur, aynı adres başka bir satır olarak (elle ya da eski **Varsayılanlara dön** ile) eklenmişse o satır da kalır; denetimde sunucu yanıt veriyorsa turuncu, vermiyorsa kırmızı görünür. Bunların dışında kendi eklediğiniz adreslere dokunulmaz.

### Zaman damgası sırası

Bir betik imzası için zaman damgası şu sırayla istenir; ilk damga veren sunucu kullanılır:

1. **Kullanılan sunucu** (seçili sunucu).
2. Listedeki diğer sunuculardan son erişilebilirlik denetiminde **erişilebilir** görünenler, listedeki sırayla. Hiç sınanmamış ya da erişilemeyen sunucu denenmez; listeyi güncel tutmak için **Tümünü sına**'yı kullanın.
3. **Yalnız benim sunucularım** kapalıysa (varsayılan) yerleşik genel sunucular: DigiCert, Sectigo, GlobalSign. Açıksa bu adım atlanır ve bu sunuculara hiç istek gitmez.

Bir imza için en çok 4 adres denenir; her adres bağlantı hatası, zaman aşımı ya da 5xx yanıtında bir kez daha denenir (istek başına en çok 15 saniye). Başarısız olan adres 60 saniye boyunca sona alınır; o sürede listedeki bütün adresler başarısız olmuşsa sonraki betikler istek göndermeden hemen imzasız geçer (kapalı ağda betik başına dakikalarca beklenmez). Kapanmış eski adresler (WoSign, StartSSL, Starfield, nCipher DSE200, GlobalTrustFinder) hiç denenmez; bu sürüme yükseltmede eski kurulumdan kalan bu satırlar listeden kaldırılır (seçili sunucu bunlardan biriyse seçim DigiCert'e taşınır).

Denetim kayıtlarının mühürlenmesi yalnız **Kullanılan sunucu**yu kullanır; mühür için zaman damgası alınamazsa ayrıntı olayı **2109** ve uyarı **4102** yazılır, mühür sonra yeniden denenir. Betik imzasının zaman damgası denemeleri 2109 yazmaz.
