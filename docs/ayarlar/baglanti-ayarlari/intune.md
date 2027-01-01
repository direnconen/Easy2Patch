# Intune

[English](../../../docs-en/ayarlar/baglanti-ayarlari/intune.md)

**Ayarlar › Bağlantı Ayarları › Intune** sayfası, Easy2Patch'in Microsoft Intune kiracınıza bir Entra ID uygulama kaydıyla bağlanmasını sağlar. Bu sayfa **Enterprise** ve **Demo** lisanslarında görünür.

![Intune bağlantı ayarları](../../.gitbook/assets/ayarlar-intune-baglanti.png)

## Uygulama kaydını otomatik oluşturma

Önerilen yol, uygulama kaydını Easy2Patch'e oluşturtmaktır; Entra yönetim merkezinde elle bir şey yapmanız gerekmez.

1. **Ayarlar › Bağlantı Ayarları › Intune** sayfasında **Microsoft ile otomatik oluştur**'a basın.
2. Açılan pencerede kayıt adını ve gizli anahtarın süresini seçin; isterseniz **Gizli anahtarı kendiliğinden yenile** seçeneğini açın. Eklenecek izinler listede görünür, **Oluştur**'a basın.
3. Ekrandaki oturum açma kodunu kopyalayın, **Microsoft oturum açma sayfasını aç** bağlantısından Microsoft sayfasını açıp kodu girin ve yönetici hesabınızla oturum açın. Pencere oturumu kendiliğinden algılar.
4. Easy2Patch uygulama kaydını oluşturur, izinleri ekler, yönetici onayını verir, gizli anahtarı üretir ve **Tenant ID**, **Client ID** ve **Client secret** alanlarını kendisi doldurup saklar. Hiçbir değeri kopyalamanız gerekmez.

> [!NOTE]
> Oturum açma kodu yalnızca bu işlem için kullanılır; Easy2Patch Microsoft oturumunuzu saklamaz. Kodun süresi dolarsa **Yeni kod al**'a basın.

Kiracıda aynı adlı bir kayıt varsa Easy2Patch sizi uyarır; isterseniz yine de yeni bir kayıt oluşturabilirsiniz.

**Alternatif: elle oluşturma.** Dilerseniz Entra yönetim merkezinde kaydı kendiniz oluşturabilirsiniz: kayda aşağıdaki izinleri **Uygulama izinleri** türünde ekleyip **yönetici onayı** verin, bir **gizli anahtar** (client secret) oluşturun ve değerini aşağıdaki alanlara girin. Elle girilen anahtarın bitiş tarihi, uygulama kendi kaydını okuyabiliyorsa Easy2Patch tarafından okunur ([Gizli anahtarın bitiş tarihi](#gizli-anahtarın-bitiş-tarihi)).

## Gereken Entra rolü (Global Administrator veya Privileged Role Administrator)

Microsoft oturumunu açan hesapta **Global Administrator** ya da **Privileged Role Administrator** rolü bulunmalıdır; çünkü izinler ve yönetici onayı bu rollerle verilebilir. Hesapta rol yoksa pencere "Gerekli rol yok" der ve bu rollerden birine sahip bir hesapla yeni kod almanızı ister. Oturum açılan hesap Intune ayarındaki kiracıdan farklı bir kiracıya aitse, kiracıyı değiştirmek istediğinizi onay kutusuyla belirtmeniz gerekir.

## Microsoft oturum ekranında "Microsoft Azure CLI" görünmesi

Oturum açarken Microsoft'un ekranında uygulama adı olarak **Microsoft Azure CLI** görünür. Bu beklenen davranıştır: oturum, Microsoft'un genel bir uygulaması üzerinden yalnızca bu kurulum işlemi için açılır. İşlem bittikten sonra Easy2Patch bu oturumu kullanmaz ve saklamaz; sonraki işlemlerde yalnızca kendi uygulama kaydını kullanır.

## Eksik izinleri verme

Sayfadaki **İzin durumu** tablosunda eksik izin varsa **Eksik izinleri ver**'e basın. Sihirbaz mevcut uygulama kaydına yalnız eksik izinleri ekler ve yönetici onayını verir; var olan izinler ve kayıt adı değişmez. Aynı rol ve oturum açma adımları geçerlidir. İşlem bir adımda durursa yapılanlar korunur; yeniden denediğinizde eksikler tamamlanır. Otomatik yenilemeyi açmak için de bu sihirbaz kullanılır: yenileme izni verilmemişse otomatik yenileme açılamaz ve sihirbaz bu izinle birlikte çalıştırılır.

## Fazla izinler neden silinmez

Uygulama kaydında Easy2Patch'in kullanmadığı ya da gerekenden geniş izinler varsa sihirbaz bunları **Fazla izinler** başlığında gösterir, ancak **hiçbir izni silmez**. Bu izinler başka bir amaçla eklenmiş olabilir ve kendiliğinden kaldırılmaları düzeninizi bozabilir. Dilerseniz fazla izinleri Entra yönetim merkezinde **Uygulama kayıtları › bu uygulama › API izinleri** bölümünden kendiniz kaldırabilirsiniz.

## Gereken izinler

Tümü **Uygulama izni**dir ve yalnızca okuma yapar; yayın, durdurma filtresi ve anahtar yenileme izinleri bunun dışındadır. Hangi ölçütlerin hangi izne bağlı olduğu için [Ortam skoru › Intune izinleri](../../panel/ortam-skoru.md#intune-izinleri) bölümüne bakın.

**Microsoft Graph**

| İzin | Ne için gerekir |
|---|---|
| DeviceManagementManagedDevices.Read.All | Intune'a kayıtlı cihazların durumunu, uyumluluğunu ve işletim sistemi bilgisini okur. |
| DeviceManagementConfiguration.Read.All | Cihaz yapılandırma, uyumluluk ve güncelleme profillerini okur. |
| DeviceManagementServiceConfig.Read.All | Otomatik kayıt ve cihaz kayıt ayarlarını okur. |
| DeviceManagementApps.Read.All | Intune uygulamalarını ve atamalarını okur. |
| DeviceManagementApps.ReadWrite.All | Hazırlanan uygulamaları Intune'a yayınlamak için gerekir. |
| DeviceManagementRBAC.Read.All | Intune rol ve yetki atamalarını okur. |
| Policy.Read.All | Koşullu erişim ve kimlik doğrulama ilkelerini okur. |
| RoleManagement.Read.Directory | Yönetici rollerinin kimlere atandığını okur. |
| AuditLog.Read.All | Çok adımlı doğrulama kayıt durumunu okur; oturum açma kayıtlarını okuma yetkisi de verir (hassas). |
| Device.Read.All | Entra ID'deki cihaz kayıtlarını okur. |
| BitlockerKey.ReadBasic.All | BitLocker anahtarının var olup olmadığını okur; anahtar değerini okumaz. |
| LicenseAssignment.Read.All | Kiracı lisanslarını okur; hangi ölçütlerin uygulanacağını belirler. |
| SecurityEvents.Read.All | Güvenlik uyarılarının özetini ve Microsoft Secure Score puanını okur (isteğe bağlı; yalnız Microsoft Secure Score raporu ve ortam skoru kullanır). |
| GroupMember.Read.All | Dağıtım atamalarında kullanılacak grupların üyelerini okur. Halkalı dağıtımda halka gruplarının üyelerini okuyarak halka başına cihaz sayısını ve ölçümün paydasını belirler; izin yoksa halka önizlemesinde cihaz sayıları gösterilmez ([Halkalı dağıtım](../../yazilim-yonetimi/halkalar.md)). |
| DeviceManagementConfiguration.ReadWrite.All | İsteğe bağlı, sihirbazda varsayılan seçili. Acil durdurma ve devre kesici Intune atamasını silmez; Easy2Patch'in oluşturduğu “hiçbir cihaza uymayan” atama filtresiyle kapatır ve çıkışta eski filtreyi geri yazar. İzin yoksa atama kaldırılır, kopyası saklanır ve çıkışta geri eklenir; olay 6527 yazılır ([Devre kesici ve durdurma › Acil durdurmada Intune filtresi](../../yazilim-yonetimi/devre-kesici.md#acil-durdurmada-intune-filtresi)). |
| Organization.Read.All | Kiracının adını ve temel bilgilerini okur. |
| Application.ReadWrite.OwnedBy | Uygulamanın yalnız kendi kaydındaki gizli anahtarı yenilemesini sağlar (otomatik yenileme). |
| User.Read.All | Entra ID kaydıyla paylaşılan uygulamada kullanıcı girişi için kullanıcıları okur. |

**WindowsDefenderATP (Defender)** — isteğe bağlı; [ortam skoru](../../panel/ortam-skoru.md) için

| İzin | Ne için gerekir |
|---|---|
| Machine.Read.All | Defender'daki cihazların durumunu okur (ortam skoru: Defender katılımı ve sağlığı, yüksek riskli cihaz). |
| Score.Read.All | Defender güvenlik skorunu okur (ortam skoru: Defender referans skorları). |

Bu izinler otomatik yayını etkilemez. Eksikse yalnız ilgili skor ölçütleri hesaptan çıkar; Defender okuması için lisansta Defender yeteneği (Enterprise / Demo) gerekir.

## Gizli anahtar süresi ve otomatik yenileme

Gizli anahtarların süresi dolar ve süresi dolan anahtarla Intune bağlantısı çalışmaz. Sihirbazda anahtar süresini seçersiniz (en çok 12 ay); kiracınızın ilkesi seçtiğiniz süreye izin vermezse daha kısa bir süre seçmeniz istenir.

**Gizli anahtarı kendiliğinden yenile** açıkken Easy2Patch anahtarı süresi dolmadan önce (bitişten kaç gün önce yenileneceğini siz belirlersiniz) iki aşamada yeniler:

1. **Yeni anahtar eklenir**, sınanır ve Intune bağlantı ayarına yazılır. Eski anahtar bu sırada geçerli kalır, bağlantınız kesilmez.
2. **Eski anahtar silinir.** Bu, yenilemeden **en erken 25 saat sonra** yapılır; böylece yeni anahtara henüz geçmemiş bir bileşen varsa kesinti yaşanmaz. Silme gerçekleşene kadar sayfada "Eski anahtar kısa süre içinde Entra'dan silinecek" notu görünür.

Bu işi **Intune gizli anahtar bakımı** adlı görev yürütür ve **6 saatte bir** çalışır; **Kayıtlar › Görevler** sayfasında izlenebilir. **Şimdi yenile** düğmesi yenilemeyi hemen başlatır. Önceki yenilemenin eski anahtarı henüz silinmemişse yeni bir yenileme başlamaz; bekleme süresi dolunca yeniden deneyin. Bir adım başarısız olursa eski anahtar korunur ve bağlantınız etkilenmez; nedeni sayfada ve olaylarda yazar. Otomatik yenileme kapalıysa anahtarın bitişine 30 / 14 / 7 / 1 gün kala uyarı olayı oluşur.

## Gizli anahtarın bitiş tarihi

**Client secret** satırı anahtarın değerini değil **son tarihini** gösterir: "Tanımlı · son tarih: 29 Kas 2026 (45 gün kaldı)". 30 gün ve altında satır turuncu, süresi dolmuşsa kırmızı olur. Sihirbazla oluşturulan ya da yenilenen anahtarın tarihi zaten bilinir. Elle girdiğiniz anahtar için Easy2Patch tarihi Entra'dan kendisi okur:

1. Uygulama kendi kimliğiyle Microsoft Graph'tan kendi kaydının gizli anahtar listesini okur (`GET /applications(appId='…')`, yalnızca `passwordCredentials`).
2. Listedeki her anahtarın Microsoft'un tuttuğu **ilk 3 karakteri** (hint) vardır. Easy2Patch saklı anahtarın ilk 3 karakterini **yalnızca sunucuda** bu listeyle karşılaştırır ve eşleşen anahtarın bitiş tarihini alır. Anahtarın kendisi ve bu 3 karakter ekrana, olaylara, denetime ya da günlüğe yazılmaz; arayüze yalnızca bitiş tarihi gelir.
3. Birden çok anahtarın ilk 3 karakteri aynıysa en erken bitiş gösterilir ve tarih "yaklaşık" diye işaretlenir. Kayıtta tek anahtar varsa o anahtar sayılır. Hiçbiri eşleşmiyorsa tarih belirlenemez ve nedeni satırın altında yazar.

**Ne zaman okunur?** Tarih bilinmiyorsa sayfa açıldığında (günde en çok bir kez), **Sına** başarılı olduğunda, anahtarı kaydettikten sonra, satırdaki **Yeniden oku** düğmesine basınca (en sık 30 saniyede bir) ve **Intune gizli anahtar bakımı** görevi çalışırken (günde en çok bir kez). Sayfa her açılışta Microsoft'a gitmez; son bilinen değer hemen gösterilir. Okuma, uygulamanın Intune bağlantısıyla aynı internet çıkışını (Proxy sayfasındaki ayarlar) kullanır.

**Gereken izin.** Okuma için uygulama kaydının **kendi kaydını okuyabilmesi** gerekir; iki yoldan biri yeter:

| İzin | Açıklama |
|---|---|
| **Application.Read.All** (Microsoft Graph, uygulama izni) | Salt okunur, en az yetkili seçenek. Sihirbazın izin listesinde **yoktur** ve kendiliğinden eklenmez; gerekiyorsa Entra yönetim merkezinde uygulama kaydına siz ekleyip yönetici onayı verin. |
| **Application.ReadWrite.OwnedBy** (zaten izin listesinde) | Uygulama kendi kaydının **sahibiyse** kendi kaydını okuyabilir. Sihirbazda **Gizli anahtarı kendiliğinden yenile** ile verilen izin budur; ek bir işlem gerekmez. |

İzin yoksa tarih gösterilmez; satırın altında "Son tarih okunamıyor: uygulama kaydının Application.Read.All izni olmalı …" yazar. Bu, bağlantının çalışmasını etkilemez. Diğer nedenler: saklı anahtarla Microsoft'a oturum açılamıyor (anahtarı denetleyip **Sına**'yı çalıştırın), uygulama kaydı Entra'da bulunamıyor, Microsoft Graph yanıt vermedi (yeniden denenir).

**Uyarılar.** Tarih bilindiğinde, otomatik yenileme kapalıyken bitişe 30 / 14 / 7 / 1 gün kala ve süre dolunca mevcut uyarı olayları (3885 ve 7835) yazılır; ayrı bir olay eklenmemiştir.

## Gizli anahtar neden görüntülenemez / dışa aktarılmaz

Gizli anahtarın değeri Microsoft tarafından yalnızca oluşturulduğu anda bir kez verilir ve Easy2Patch tarafından şifreli saklanır. Güvenlik gereği değer ekranda **hiçbir zaman gösterilmez**; sayfada yalnızca "Tanımlı" durumu ve bitiş tarihi görünür. Ayarlar dışa aktarılırken de gizli bilgiler yalnızca parola korumalı ve şifreli dosyaya eklenebilir. Değeri unuttuysanız ya da yeni bir anahtar isterseniz **Değiştir** ile yeni anahtar girin ya da sihirbazla yeni bir anahtar oluşturun.

## Koşullu erişim cihaz kodunu engelliyorsa ne yapılır

Kuruluşunuzun koşullu erişim ilkesi cihaz koduyla oturum açmayı engelliyorsa pencere "Kuruluşunuz bu tür oturum açmayı engelliyor" der. İki seçeneğiniz vardır:

* Entra yöneticinizden **Microsoft Azure CLI** uygulaması için cihaz kodu girişine **geçici bir istisna** tanımlamasını isteyin; kurulum bittikten sonra istisna kaldırılabilir. Sihirbaz yalnızca kurulum ve izin verme sırasında oturum gerektirir.
* Ya da kaydı yukarıdaki **elle oluşturma** yoluyla Entra yönetim merkezinde oluşturup izinleri orada verin.

## Alanlar

| Alan | Açıklama |
|---|---|
| **Tenant ID** | Intune'u yöneten Entra ID kiracınızın kimliği (Directory (tenant) ID). Zorunlu. |
| **Client ID** | Intune yönetim izinleri verilmiş uygulama kaydının kimliği (Application (client) ID). Zorunlu. |
| **Client secret** | Uygulama kaydında oluşturulan gizli anahtarın değeri. Şifreli saklanır, hiçbir zaman gösterilmez; yalnız durumu ve bitiş tarihi görünür. Otomatik oluşturduysanız kendiliğinden doldurulur. Zorunlu. |
| **Bağımsız Intune** | SCCM ve WSUS olmadan Intune'u tek başına kullanıyorsanız açın; menü buna göre düzenlenir. Kaydedince oturum bilgileri yenilenir. |

**Sına** düğmesi kiracıda oturum açmayı dener, **Kaydet** değerleri saklar.

> [!NOTE]
> **Ayarlar › Genel Ayarlar › Kimlik** sayfasında Entra ID kaydını eklerken **Bu bilgileri Intune bağlantısına da uygula** kutusunu işaretlerseniz bu sayfanın değerleri otomatik doldurulur ([Kimlik](../genel-ayarlar/kimlik.md)). Tersi de mümkündür: Intune bağlantısı tanımlıysa Entra ID kaydı penceresindeki **Intune bağlantısından al** düğmesi Tenant ID, Client ID ve (sunucuda kalan) gizli anahtarı buradan alır.

## İzin durumu

Sayfanın altındaki **İzin durumu** tablosu, ortam skorunun Intune, Entra ID ve Defender ölçütleri için uygulama kaydına verilmesi gereken salt okunur izinleri listeler: her iznin **zorunlu** mu **isteğe bağlı** mı olduğu, verilip verilmediği (**Verildi** / **Eksik** / **Bilinmiyor**), kaç ölçütü açtığı (sayının üzerine gelince ölçüt adları görünür) ve hassas olup olmadığı. **AuditLog.Read.All** hassas olarak işaretlenir: oturum açma kayıtlarını okuma yetkisi de verir.

* Tablonun altındaki **Kiracı lisansları** satırı Entra ID P1/P2, Intune ve Defender lisanslarının kiracıda olup olmadığını gösterir.
* Bağlantı kaydedilmemişse tablo yerine "Intune bağlantısını kaydedince izinler denetlenir" bilgisi görünür; oturum açılamazsa nedeni yazılır ve izinler **Bilinmiyor** olur.
* Sonuç 10 dakika saklanır; izin verdikten sonra **Yeniden denetle**'ye basın. Kaydet de denetimi yeniler.
* İzinlerin listesi, hangi ölçütleri açtıkları ve nasıl verileceği: [Ortam skoru › Intune izinleri](../../panel/ortam-skoru.md#intune-izinleri).

## Rapor verisi eşitleme

Intune raporları (Raporlar › Intune) Microsoft'tan anlık okunmaz. **Intune rapor verisi eşitleme** işi Intune verisini (cihazlar, politikalar, uygulamalar, güvenlik, güncelleme, kayıt, roller, denetim günlüğü) belirli aralıklarla okuyup Easy2Patch veritabanındaki ayrı bir şemaya (`intune`) yazar; raporlar bu kopyadan çalışır. Okuma yalnız **salt okunur** izinlerle yapılır ve Intune'da hiçbir şey değişmez. Özellik **Enterprise ya da Demo** lisansı ister; Intune bağlantısı kayıtlı değilse ya da rapor eşitlemesi kapalıysa iş atlanır ve nedeni **Ayarlar › Zamanlama** listesinde yazar.

**Ne zaman çalışır**

| Durum | Davranış |
|---|---|
| Aralık | Varsayılan **60 dakika**. **0** yazılırsa iş kendiliğinden çalışmaz, yalnız elle başlatılır. |
| Uygulama açılışı | Son eşitlemenin üzerinden aralık geçmişse, açılıştan sonra ağır işlerin bekleme süresi (yaklaşık 2,5 dakika) bitince çalışır. Kapatılırsa süre açılıştan sayılır. |
| Hata sonrası | Aralığın tamamı beklenmez: **en çok 15 dakika** sonra yeniden denenir. Hata sürerken raporlar önceki snapshot'ı göstermeye devam eder. |
| Aynı anda | Her zaman **tek** çalışma vardır. Biri sürerken ikincisi başlamaz, "Şimdi eşitle" **zaten sürüyor** der. |
| Yayın sürerken | Ağır iş olduğu için bir yayın sürerken bekletilir; en çok iki ağır iş birlikte çalışır. |
| Elle | **Kayıtlar › Görevler** sekmesinden işi çalıştırabilirsiniz. Elle başlatma (Şimdi eşitle) denetim kaydına kullanıcı adıyla yazılır; zorunlu cihaz izni eksikse hemen adıyla bildirilir ve eşitleme başlamaz. |

**Rapor verisi bölümü.** Bu sayfadaki **Rapor verisi** bölümünden eşitleme açılır ve ayarlanır; ayarlar Intune bağlantı ayarının içinde saklanır, kendi **Kaydet** düğmesiyle (bağlantı alanlarıyla aynı kayıt) kaydedilir ve Intune bağlantısını (Tenant ID, Client ID, gizli anahtar) kaydetmek bunları **sıfırlamaz**. **Rapor verisi eşitleme varsayılan olarak AÇIKTIR** (lisans ve Intune bağlantısı yine gerekir): saklı bir değeri olmayan kurulumlar bağlantı hazır olur olmaz eşitlemeye başlar. Bölümdeki **Rapor verisi eşitlemesi** anahtarını kapatıp kaydederseniz kapalı kalır; iş çalışmaz, Intune raporları listelenmez ve **Şimdi eşitle** "eşitleme kapalı" yanıtı verir. Önceki sürümlerde ayar dosyasına kendiliğinden yazılmış eski "Enabled" anahtarı bilerek okunmaz; yalnız bilinçli kaydedilen değer (açık ya da kapalı) geçerlidir. Rapor kataloğundaki "Intune rapor verisi eşitlemesi kapalı" notundaki bağlantı doğrudan bu bölüme gelir.

**Bölümde neler var**

* **Ayarlar:** aşağıdaki tablodaki alanlar; her birinin yanındaki **?** sınırı, varsayılanı ve etkisini açıklar. Sınır dışı değer kaydedilmez.
* **Son eşitleme:** son anlık görüntünün zamanı, durumu (**Başarılı**, **Kısmi**, **Başarısız**), okunan cihaz sayısı, süresi ve sonraki eşitleme zamanı; son hata varsa metni. Sayfa son bilinen değerleri hemen gösterir, arka planda tazeler; eşitleme sürerken birkaç saniyede bir kendini günceller.
* **Şimdi eşitle:** eşitlemeyi hemen başlatır (Ayarlar › Zamanlama yazma izni ister). Kaydedilmemiş değişiklik varken düğme bekler, çünkü eşitleme kayıtlı ayarla çalışır. Reddedilirse nedeni yazılır: zaten sürüyor, Intune bağlantısı eksik, eşitleme kapalı ya da zorunlu cihaz izni eksik (izin adıyla).
* **Eşitleme geçmişi:** son çalışmalar (başlangıç, başlatan, durum, süre, cihaz, istek); bir satıra tıklayınca **Adım adım sonuç** o çalışmanın adımlarını gösterir. İzin eksikliğinden atlanan adımda **İzin yok: <izin adı>** yazar ve eksik izinler listenin üstünde özetlenir; ayarla kapatılmış adımda **Ayarla kapalı** yazar.
* **İzin durumu › Rapor verisi izinleri:** Intune raporlarının okuduğu Microsoft Graph kaynakları tek satır okunarak yoklanır: **Okunabiliyor**, **İzin eksik** (eksik izin adıyla), **Kiracıda yok** (ör. Autopilot lisansı yok; hata değildir). Her satırda kaynağın beslediği raporlar yazar.

| Ayar | Varsayılan | Anlamı |
|---|---|---|
| Eşitleme açık | **Açık** | Kapalıyken iş çalışmaz (elle başlatma dahil) ve raporlar son snapshot'ı gösterir. |
| Aralık (dakika) | 60 | 0 – 1440. 0 yalnız elle eşitleme demektir. |
| Açılışta eşitle | Açık | Uygulama başlarken süresi geçmişse eşitler. |
| Platform kapsamı | Windows | Windows 10, 11 ve Server; Tümü seçilirse diğer platformlar da okunur. |
| Cihaz ayrıntıları | Açık | Cihaz başına donanım, Defender ve keşfedilen yazılım okunur. Kapalıyken kiracı geneli yazılım listesi kullanılır. |
| Uygulama kurulum durumu | Açık | Atanmış her uygulamanın cihaz bazında kurulum durumu okunur. |
| Denetim olayları | Açık | Intune yönetici işlemleri okunur. |
| Denetim günlüğü süresi (gün) | 30 | 1 – 365. |
| Cihaz geçmişi saklama (gün) | 180 | 30 – 730. Eğilim grafikleri bu süreyi kapsar. |
| İstek zaman aşımı (saniye) | 100 | 15 – 600. Tek bir Graph isteğinin süresi. |


**Gereken izinler (rapor verisi)**

Her izin için Easy2Patch tek satırlık bir yoklama isteği (`$top=1&$select=id`) gönderir ve sonucu **İzin durumu** denetiminin **rapor verisi probları** olarak döndürür. Bir izin eksikse ilgili adım atlanır, snapshot **kısmi** tamamlanır ve yalnız o izne bağlı raporlar eksik veri gösterir; diğer raporlar çalışır.

| Yoklama | İzin | Eksikse etkilenen raporlar |
|---|---|---|
| Yönetilen cihazlar | DeviceManagementManagedDevices.Read.All | Tümü (zorunlu; eksikse eşitleme başlamaz) |
| Uyumluluk politikaları | DeviceManagementConfiguration.Read.All | Uyumluluk, yapılandırma, güvenlik, güncelleme |
| Uygulamalar | DeviceManagementApps.Read.All | Uygulama, 3rd-party |
| Autopilot | DeviceManagementServiceConfig.Read.All | Kayıt, varlık, eski cihazlar |
| Roller | DeviceManagementRBAC.Read.All | Envanter › RBAC sekmesi |
| Entra cihazları | Device.Read.All | Eski cihazlar, kayıt kapsaması |
| Kullanıcılar | User.Read.All | Kullanıcılar ve cihazlar, haftalık aksiyon (departman) |
| Gruplar | GroupMember.Read.All ya da Group.Read.All | Atamalar |
| Microsoft Secure Score | SecurityEvents.Read.All (isteğe bağlı) | Yalnız **Microsoft Secure Score** raporu; eksikse raporun **Veri durumu** bölümü "İzin eksik" ve izin adını gösterir |

**Endpoint Analytics** raporu (açılış süresi, mavi ekran, uygulama kararlılığı) ek izin istemez: yönetilen cihaz izniyle (DeviceManagementManagedDevices.Read.All) okunur. Endpoint Analytics kiracıda etkin değilse ya da yeterli veri yoksa rapor puanları boş gösterir.

İzinler **Uygulama izni** olarak verilir ve yönetici onayı ister; nasıl verileceği için yukarıdaki [Eksik izinleri verme](#eksik-izinleri-verme) bölümüne bakın. Yoklama sonucu ve snapshot adım sonuçları (adım, süre, okunan satır, eksik izin adı) **Kayıtlar** altında olay olarak da görünür.

**Kullanıcı kayıtları yalnız kimlikle dönerse:** Cihazların birincil kullanıcıları okunur ama UPN, ad ve hesap durumu boş gelirse **Birincil kullanıcılar** adımı **Kısmi** olur. Easy2Patch nedeni erişim belirtecindeki uygulama izinlerine bakarak belirler:

* Belirteçte kullanıcı okuma izni yoksa (User.Read.All, User.ReadWrite.All, Directory.Read.All ya da Directory.ReadWrite.All) adım ve 3380 olayı eksik izin olarak **User.Read.All** yazar. Bu izni uygulama kaydına **Uygulama izni** olarak ekleyip yönetici onayı verin. Easy2Patch erişim belirtecini süresi dolana kadar (Entra varsayılanı 60–90 dakika) yeniden kullanır; alanlar belirteç yenilendikten sonraki eşitlemede dolar.
* İzin belirteçte varsa neden belirlenemez; adım iletisi Graph yanıtının denetlenmesini önerir. 3380 olayı bu durumda "bazı adımlar eksik veri döndürdü" der.
* Graph kullanıcı ya da grup okumasını kapsam listesi vermeden reddederse (403 "Insufficient privileges"), adım **Atlandı** olur ve eksik izin olarak beklenen izni yazar: kullanıcılar için **User.Read.All**, gruplar için **GroupMember.Read.All**. Belirteçte bu okumayı karşılayan bir izin zaten varsa (ör. **Directory.Read.All**) izin adı yazılmaz; ret başka bir nedenden gelir (ör. koşullu erişim ilkesi) ve adımın iletisi Graph'ın yanıtını gösterir. Atlanan adımın tabloları boş yazılır (önceki veri yalnız **Başarısız** adımda korunur); 3380 olayı bu durumda "bazı adımlar Graph tarafından reddedildi ya da atlandı" der.

3380 olayı tamamlanamayan adımları teknik adlarıyla yazar (ör. `users`). Aynı adım **Rapor verisi › Adım adım sonuç** listesinde çevrilmiş adıyla görünür (ör. **Birincil kullanıcılar**); adımın ayrıntılı iletisi de oradadır. `snapshot-info` bu listede yer almaz: eşitleme verisi yazıldı ama snapshot zamanı ve tazelik bilgisi veritabanına yazılamadı demektir. Raporlar yeni veriyi gösterir, yalnız "son eşitleme" zamanı eski kalır; Easy2Patch veritabanı bağlantısını denetleyin, sonraki eşitleme yeniden dener.

**Eşitleme olayları**

İletiler üç dilde ve SIEM'de tek başına anlaşılır yazılır: olay, nesne, sonuç, yapılacak iş.

| Olay | Kimlik | Ne zaman |
|---|---|---|
| Intune rapor verisi eşitlendi | 1380 | Tüm adımlar tamamlandı; raporlar yeni snapshot'ı gösterir |
| Intune rapor verisi kısmen eşitlendi | 3380 | İzin eksik ya da bazı adımlar tamamlanamadı; tamamlanamayan adımların adı, eksik izin adı, etkilenen rapor ve yapılacak iş iletide yazar |
| Microsoft Graph Intune isteklerini sınırladı | 3381 | On ve daha çok istek Microsoft tarafından geciktirildi; eşitleme aralığını uzatmayı düşünün |
| Intune rapor verisi eşitlenemedi | 5380 | Okuma başarısız; veri değişmedi, raporlar önceki snapshot'ı (zamanı iletide) gösteriyor |
| Intune rapor verisi ilk kez eşitlenemedi | 5381 | İlk okuma başarısız; henüz snapshot olmadığından Intune raporları boş kalır |
| Pano Intune envanteri snapshot'tan yenilendi | 1382 | Ana sayfanın Intune envanteri snapshot'tan yeniden yazıldı (ayrıntı satırı) |
| Pano Intune envanteri kaynağı değişti | 1383 | Ana sayfanın Intune envanteri snapshot'a ya da eski doğrudan okumaya geçti; yeni kaynak ve neden iletide yazar (yalnız değişimde bir kez) |
| Pano Intune yazılım envanteri korundu | 3382 | Cihazlarda bulunan yazılımlar adımı tamamlanamadı (çoğunlukla izin eksik); ana sayfanın yazılım envanteri silinmedi, önceki içerik gösteriliyor |

Başarısızlık iletisi nedeni (örneğin gizli anahtarın reddedilmesi, uygulama kimliğinin bulunamaması, izin eksikliği, zaman aşımı, ağ ya da vekil, veritabanı) ve ne yapılacağını söyler.

### Intune sayıları raporlara bağlanır

Ana sayfadaki, yazılım listelerindeki ve ayrıntı çekmecesindeki Intune sayıları, o sayının satırlarını listeleyen Intune raporuna bağlantıdır:

| Sayı | Açılan rapor |
|---|---|
| 3. parti güncellik kartı (Intune kaynağı): güncel / eski sürüm / bilinmiyor kurulum | **Intune – 3rd-Party Ürün – Cihazlar** (eski sürüm = Required + Failed + Pending Install) |
| 3. parti güncellik kartı cihaz çipi, Envanter kartı (yalnız Intune envanteri) | **Intune – Cihazlar** |
| Yazılım listesi ve çekmece, Intune dağıtım durumu (kurulu, gerekli, hatalı, sürüyor, uygulanamaz, hata kodu) | **Intune – Uygulama – Cihazlar** (kurulum durumu ve hata koduyla) |

Bağlantı için rapor görüntüleme izni ve Intune lisansı gerekir. **Rapor verisi (snapshot) yoksa** — bağlantı ayarları eksik, rapor verisi eşitlemesi kapatılmış ya da ilk eşitleme yapılmadı — bağlantı yerine sayı düz yazı kalır ve yanındaki küçük **i** simgesi nedenini söyler; simge (ayar sayfasını görme izniniz varsa) **Rapor verisi** bölümüne götürür. Böylece boş ya da yanıltıcı bir liste açılmaz.

Bağlanmayan Intune sayıları: ürün satırlarındaki "N cihaz" ve yazılım listesindeki envanter toplamı (rapor yazılım kimliğiyle süzülemez), Açık kapatma kartı ve KEV kutusu (SCCM ve Intune birlikte sayılır; Düzeltme kartı ürün hattının CVE eşlemesine, KEV kutusunun kurulu sürüm satırı da iki kaynağın kurulumlarına dayanır; Intune'a özel karşılığı **Intune – 3rd-Party Güvenlik Açıkları** raporudur) ve Intune grup üye sayısı.

### Ana sayfadaki Intune envanteri nereden gelir

Ana sayfadaki (pano) Intune sayıları — Intune yönetilen cihazlar, lisans kullanımındaki Intune cihazları, 3rd-party ürünlerin Intune'daki kurulu cihaz sayısı ve güncellik kartları — iki kaynaktan birinden dolar:

| Durum | Kaynak |
|---|---|
| Rapor verisi eşitlemesi **açık** ve son snapshot **taze** | **Intune rapor verisi (snapshot).** Her başarılı eşitlemeden sonra pano envanteri snapshot'tan yeniden yazılır: cihaz başına bir satır ve her cihazdaki her yazılım için bir satır (gerçek Intune cihaz kimliğiyle). Ana sayfadaki sayı ile Intune raporundaki satır sayısı aynı kaynaktan gelir. Envanter toplama görevi bu durumda Intune'u Microsoft Graph'tan ayrıca okumaz. |
| Rapor verisi eşitlemesi **kapalı**, henüz snapshot yok ya da snapshot **eski** | **Eski doğrudan okuma.** Envanter toplama görevi Intune cihazlarını ve yazılımlarını önceki sürümlerdeki gibi Microsoft Graph'tan okur; davranış değişmez. |

**Taze** sayılma süresi: eşitleme aralığının 3 katı, en az 24 saat (aralık 60 dakikaysa 24 saat, 12 saatse 36 saat); yalnız elle eşitlemede 7 gün. Eşitleme durursa pano kendiliğinden eski doğrudan okumaya döner ve veri donmaz. Kaynak her değiştiğinde bir kez **Pano Intune envanteri kaynağı değişti** (1383) olayı yazılır.

Farklar ve sınırlar:

- Snapshot kaynağında yazılım envanteri **tüm Intune cihazlarını** kapsar (raporlarla aynı); eski doğrudan okuma yalnız uyumlu cihazların yazılımlarını okuyordu. Bu yüzden geçişten sonra kurulu cihaz sayıları artabilir.
- Cihaz ve yazılım satırları yalnız **Windows** cihazlarından alınır (eski okumayla aynı).
- **Cihaz donanım ayrıntıları** ayarı kapalıysa yazılımlar kiracı geneli listeden cihazsız toplu satırlar olarak gelir (eski okumayla aynı biçim); bu durumda ürün başına cihaz listesi raporu boş kalır.
- **Cihazlarda bulunan yazılımlar** adımı izin eksikliği ya da hata yüzünden tamamlanamazsa yazılım envanteri **silinmez**, önceki içerik gösterilmeye devam eder ve **Pano Intune yazılım envanteri korundu** (3382) olayı nedenini ve eksik izni yazar. Cihaz satırları yine yenilenir.
- SCCM ve WSUS satırlarına dokunulmaz; aynı cihaz SCCM'de ve Intune'da varsa cihaz adıyla (alan adı kısmı atılarak) bir kez sayılır.

## Uygulama kaydı ve gizli anahtar olayları

Uygulama kaydı sihirbazı ve gizli anahtar rotasyonu her adımını **olay** olarak yazar; olaylar Kayıtlar ekranına, günlük dosyasına, Windows Olay Günlüğü'ne ve SIEM'e ([Olay kataloğu](../../kayitlar/olay-katalogu.md#bağlantı)) gider. Hiçbir olayda gizli anahtarın değeri ya da bir belirteç bulunmaz; yalnızca anahtar kimliği, tarihler, uygulama / kiracı kimliği, izin adları ve sayılar yazılır.

| Olay | Kimlik | Ne zaman |
|---|---|---|
| Intune uygulama kaydı oluşturuldu | 1885 | Sihirbaz yeni kaydı tamamladı |
| Uygulama kaydına izinler eklendi | 1886 | "Güncelle" eksik izinleri verdi |
| Gizli anahtar rotasyonu tamamlandı | 1889 | Yeni anahtar eklendi, sınandı ve ayara yazıldı |
| Eski gizli anahtar silindi | 1892 | Rotasyondan sonra eski anahtar Entra'dan kaldırıldı |
| Intune gizli anahtarı bitmek üzere | 3885 | Otomatik rotasyon kapalıyken 30 / 14 / 7 / 1 gün kala |
| Eski gizli anahtar silinemedi | 3886 | Yeni anahtar kullanımda; eskisi kendi bitişine kadar geçerli, sonraki çalıştırmada yeniden denenir |
| Intune zorunlu izin eksik | 3887 | Uygulama kaydında gereken izinlerden bazıları verilmemiş |
| Uygulama kaydı oluşturulamadı / güncellenemedi · İzin verilemedi | 5885 · 5886 | Sihirbaz bir adımda durdu · yönetici onayı verilemedi |
| Gizli anahtar rotasyonu başarısız (eski anahtar korundu) | 5887 | Eski anahtar kullanılmaya devam eder; nedeni olayda yazar |
| Intune gizli anahtarının süresi doldu | 7835 | Intune bağlantısı çalışmaz; yeni anahtar oluşturun |

Bu olaylar için hazır uyarı kuralları vardır ([Uyarı kuralları](../uyarilar/uyari-kurallari.md)): **Intune gizli anahtarı bitmek üzere**, **Intune gizli anahtar rotasyonu başarısız**, **Intune gizli anahtarının süresi doldu**, **Intune zorunlu izin eksik** ve **Eski Intune gizli anahtarı silinemedi**. Kurallar yalnızca Intune içeren lisanslarda görünür; kanalı (e-posta, Teams, bildirim zili) ve alıcıyı kural kurarken seçersiniz.

## Sık görülen sorunlar

| Belirti | Olası neden |
|---|---|
| Yenileme "eski anahtar henüz silinmedi" diyor | Önceki yenilemenin bekleme süresi (en erken 25 saat) dolmadı; sonra yeniden deneyin. |
| Yenileme "Microsoft'a bağlanılamadı" diyor | Uygulama kaydı ya da gizli anahtar geçersiz veya izin eksik; **Eksik izinleri ver** sihirbazını çalıştırın. |
| Yenileme "yeni anahtar doğrulanamadı" diyor | Yeni anahtar sınanamadı; eski anahtar silinmedi, bağlantınız etkilenmedi. Biraz bekleyip yeniden deneyin. |
| Gizli anahtarın yanında "Son tarih okunamıyor …" yazıyor | Uygulama kaydı kendi kaydını okuyamıyor (**Application.Read.All** ya da sahip olarak **Application.ReadWrite.OwnedBy** gerekir) ya da saklı anahtarla oturum açılamıyor; ayrıntı için [Gizli anahtarın bitiş tarihi](#gizli-anahtarın-bitiş-tarihi). |
| Sınama başarısız, "Intune oturumu açılamadı" olayı | Tenant ID / Client ID yanlış, gizli anahtarın değeri yerine kimliği girilmiş ya da anahtarın süresi dolmuş. |
| Grup listesi boş veya "Liste sunucudan alınamadı" | Uygulama kaydına grup okuma izni verilmemiş ya da yönetici onayı eksik. |
| Yayın Intune'a yüklenirken başarısız | Uygulama yönetimi izni eksik; ayrıntı **Kayıtlar › Yayın** sekmesindedir. |
| Kurumunuz internete proxy ile çıkıyor | `graph.microsoft.com` ve `login.microsoftonline.com` adreslerine erişim için **Proxy** sayfasını doldurun ([Proxy](../genel-ayarlar/proxy.md)). |

"Intune oturumu açılamadı" hazır uyarı kuralıyla bu durumdan otomatik haberdar olabilirsiniz ([Uyarı kuralları](../uyarilar/uyari-kurallari.md)).
