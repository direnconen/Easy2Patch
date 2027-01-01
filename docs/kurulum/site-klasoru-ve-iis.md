# Site klasörü, IIS ve Easy2Patch servisi

[English](../../docs-en/kurulum/site-klasoru-ve-iis.md)

## Teslim edilen klasör

Easy2Patch tek bir site klasörü olarak teslim edilir (ör. `Easy2Patch42\`) ve aynı içerik sürüm numaralı bir zip dosyası olarak da gelir (ör. `Easy2Patch42-4.1.6.1307.zip`). Klasörün yapısı:

| Klasör / dosya | İçerik |
|---|---|
| `Easy2Patch42\` (kök) | Web arayüzü ve sunucu uygulaması (IIS sitesinin kökü). Zamanlanmış işleri yürüten **zamanlayıcı** da bu uygulamanın içinde çalışır; ayrı bir servis kurulmaz. Paketteki `Easy2Patch.Worker.exe` yalnızca eski düzen için bırakılmıştır ve gerekmez. |
| `Easy2Patch42\ConfigMgr\` | SCCM/WSUS yardımcısı. IIS'te sitenin altında `/ConfigMgr` ve `/WSUS` uygulamaları olarak çalışır. |
| `Easy2Patch42\Logs\` | Günlük dosyalarının varsayılan klasörü (web uygulaması ve zamanlayıcı ortak kullanır). |
| `Easy2Patch42\Resources\` | İstemcilere yayınla birlikte gönderilen yardımcı araçlar. Bu dosyaların bütünlüğü uygulama tarafından denetlenir; değiştirmeyin. |
| `Easy2Patch42\Easy2Patch.Setup.exe` | [Kurulum sihirbazı](kurulum-sihirbazi.md): IIS, veritabanı, Active Directory, `root` ve yöneticileri ayarlar. Ayarları `Easy2Patch.Setup.json` dosyasındadır. |

Ayar dosyaları (`appsettings.json`, `web.config` ve `ConfigMgr\Web.config`) klasörde **`.sample`** uzantısıyla gelir. Böylece yeni paketi mevcut bir kurulumun üzerine kopyalarken ayarlarınızın üzerine yazılmaz. Kurulum programı ilk kurulumda bu dosyaların adını geri çevirip doldurur.

## IIS yapısı

Kurulum programı ve [kurulum sihirbazı](kurulum-sihirbazi.md) IIS'te şu yapıyı oluşturur:

| Öğe | Ayar |
|---|---|
| Site `Easy2Patch` | HTTPS bağlaması (sunucu sertifikanızla); isteğe bağlı olarak HTTP'den HTTPS'e kalıcı yönlendirme yapan ikinci bir site. |
| Uygulama havuzu `Easy2Patch` | **Yönetilen kod yok** (No Managed Code), **64 bit**, her zaman çalışır (AlwaysRunning), boşta kapanma ve aralık tabanlı geri dönüşüm kapalı, günde bir kez gece (01:30) geri dönüşüm, ön yükleme açık. |
| Uygulamalar `/ConfigMgr` ve `/WSUS` | Aynı `ConfigMgr` klasörünü kullanır; havuz `ConfigMgr`: **.NET CLR v4.0**, **64 bit**. |

> [!CAUTION]
> SCCM/WSUS yardımcısının uygulama havuzunda **"32 bit uygulamaları etkinleştir" (Enable 32-Bit Applications) ayarı False olmalıdır.** Bu ayar True olursa yardımcı açılır ama SCCM ve WSUS işlemlerinin tamamı HTTP 500 hatasıyla sonuçlanır. Ayrıntı: [SCCM/WSUS yardımcısı ve API adresi](../sorun-giderme/sccm-wsus-yardimcisi.md).

## Zamanlayıcı (Easy2Patch servisi)

Zamanlanmış yayınlar, katalog eşitleme, envanter güncellemesi, CVE tabanlı otomatik yayın, denetim kaydı mühürleme ve diğer arka plan işleri **zamanlayıcı** tarafından yürütülür. Easy2Patch 4.1.12 ve sonrasında zamanlayıcı **web uygulamasının içinde** çalışır: IIS sitesi başlayınca zamanlanmış işler de başlar. Ayrı bir Windows servisi kurulmaz ve başlatılması gerekmez.

Zamanlayıcının kesintisiz çalışması için IIS tarafında şunlar gerekir:

| Ayar | Değer |
|---|---|
| Uygulama havuzu başlatma modu | `AlwaysRunning` |
| Boşta kalma zaman aşımı (Idle Time-out) | `0` |
| Düzenli geri dönüşüm | Aralık `0`; günde bir kez gece belirli saatte (`01:30`; katalog eşitleme penceresinin dışında) |
| Uygulamada ön yükleme (`preloadEnabled`) | `true` |
| Windows özelliği | Uygulama başlatma (Application Initialization, `Web-AppInit`) ve WebSockets |
| `web.config` › `applicationInitialization` | `<add initializationPage="/api/v2/health" />` (özellik kuruluysa; kurulum programı yazar) |

Kurulum programı bu ayarları yapar. Elle kurulum yapıyorsanız ya da ayarları denetlemek istiyorsanız kopyala-yapıştır betikler için [Kurulum ön koşulları — PowerShell betikleri](on-kosullar-powershell.md) sayfasına bakın.

> [!WARNING]
> Eski bir kurulumdan kalan **`Easy2PatchWorker`** Windows servisi varsa durdurun ve başlatma türünü **Devre dışı** yapın; zamanlayıcı artık web uygulamasında çalışır. Kurulum programı yükseltmede bunu kendisi yapar. Ayrı servis olarak çalıştırma (`Easy2Patch.Worker.exe`) yalnızca eski düzen için isteğe bağlı olarak durur ve önerilmez.

Zamanlayıcının durumu **Ayarlar › Zamanlama** sayfasındaki **Servis** kartında ve **Hakkında** sayfasındaki **Zamanlayıcı** bileşeninde görünür. Ayrıntı: [Easy2Patch servisinin durumu](../sorun-giderme/servis-durumu.md).

## Soğuk başlangıç ve ısınma

Uygulama yeniden başladığında (havuz geri dönüşümü, sunucu açılışı, yeni sürüm) ilk isteklerin yavaş kalmaması için üç katman birlikte çalışır:

1. **IIS:** havuz `AlwaysRunning`, boşta kapanma yok, günde bir kez gece geri dönüşüm; uygulamada `preloadEnabled`; Windows özelliği `Web-AppInit` ve `web.config` içinde `applicationInitialization` (`/api/v2/health`). IIS uygulamayı kullanıcı gelmeden başlatır.
2. **Uygulama içi ısıtma:** uygulama başlar başlamaz arka planda veri modellerini (SCCM ve WSUS veritabanlarına bağlanmadan), tek bir hafif veritabanı okumasını, JSON ve canlı akış (SignalR) bileşenlerini, rapor tanımlarını ve giriş sayfası seçeneklerini hazırlar. Başlangıcı geciktirmez; her adımın süre sınırı vardır; veri yazmaz.
3. **Veritabanı yavaşsa geri çekilir:** ısıtma okuması 2 saniyeyi aşarsa (veritabanı sunucusu yoğunsa) ısıtma yalnız sağlık isteğiyle sürer ve panel önbellek ısıtması 1 dakika daha bekler; veritabanı ek yük görmez.
4. **Bağlantı ısıtması:** açılıştan birkaç saniye sonra lisansın kapsadığı ve yapılandırılmış her hedefin (SCCM, WSUS, Intune ve bunların veritabanları) bağlantısı kendiliğinden kurulur; SCCM / WSUS'ta önce yardımcı hizmetin (/ConfigMgr) soğuk açılışı beklenir. Başarısız deneme önce kısa aralıklarla, sonra arka planda seyrek aralıklarla yinelenir. Ekranı yoktur; gerekirse `appsettings.Production.json` içindeki `Connections:Warmup` bölümüyle değiştirilir (bölüm yoksa varsayılanlar geçerlidir):

| Ayar | Varsayılan | Sınırlar | Açıklama |
|---|---|---|---|
| `Enabled` | `true` | — | `false` bağlantı ısıtmasını kapatır; bağlantılar ilk ekran isteğinde kurulur. |
| `DelaySeconds` | 3 | 0–600 | Açılıştan sonra ilk denemeye kadar beklenen süre (sn). |
| `AttemptTimeoutSeconds` | 90 | 5–600 | Tek bir denemenin süre sınırı (sn); soğuk açılan yardımcı hizmet için uzundur. |
| `RetryDelaysSeconds` | `15,30,60` | her biri 1–3600, en çok 10 | Başarısız denemeden sonraki bekleme süreleri (sn); deneme sayısı = bekleme sayısı + 1. |
| `BackgroundRetryDelaysSeconds` | `120,300,600` | her biri 30–3600, en çok 10 | Denemeler tükendikten sonra arka planda yeniden sınama aralıkları (sn); sonuncusu başarıya ya da kesin hataya kadar tekrarlanır. |

**Ölçüm:** `Logs\Easy2Patch.General.log` içindeki **2489** olayı (Açılış ısıtması tamamlandı) her adımın süresini yazar (`data-model=…ms, json=…ms`); veritabanı yavaş bulunduysa `sql-backoff` görünür. Yeniden başlamadan sonraki ilk isteklerin süreleri `Logs\Easy2Patch.Performance.log` dosyasındadır.

> [!WARNING]
> `Web-AppInit` özelliği kurulu değilken `web.config` içine `applicationInitialization` yazılırsa IIS tüm siteyi HTTP 500.19 ile durdurur. Önce özelliği kurun ([Kurulum ön koşulları — PowerShell betikleri](on-kosullar-powershell.md#1-iis-özellikleri)).

## Ayar dosyaları

| Dosya | İçerik |
|---|---|
| `appsettings.json` | Easy2Patch veritabanı bağlantı dizesi (şifreli olarak saklanır), oturum belirteci anahtarı, zamanlayıcı bölümü (`Worker`: zamanlayıcının çalışma biçimi; varsayılan olarak web uygulamasının içinde çalışır). |
| `appsettings.Production.json` | Veritabanı yükseltme davranışı (`Database`: otomatik yükseltme, şema onarımı), zamanlayıcı bağlantısı ve uygulamanın dışarıdan görünen adresi. |

### Zaman aşımı ve zamanlayıcı izleyicisi

Aşırı yüklü bir SQL Server'da ağır sorgular zaman aşımına düşüyor ya da zamanlayıcı için yersiz "yanıt vermiyor" uyarısı çıkıyorsa aşağıdaki ayarlarla süreler uzatılabilir. Ekranı yoktur; `appsettings.json` içinde (ya da aynı bölüm adıyla `appsettings.Production.json` içinde) değiştirilir. Anahtar yoksa varsayılan geçerlidir; sınırların dışındaki değer en yakın sınıra çekilir. Değişiklik uygulama yeniden başlayınca geçerli olur.

| Ayar | Varsayılan | Sınırlar | Açıklama |
|---|---|---|---|
| `Database:CommandTimeoutSeconds` | 180 | 30–3600 (sn) | Easy2Patch veritabanına giden komutların zaman aşımı (sn). Bakım ve temizlik gibi ağır sorgular günlüklerde `Execution Timeout Expired` hatasıyla kesiliyorsa yükseltin. Boş, `0` ya da sayı olmayan değer varsayılanı (180) kullanır. Web uygulaması ve zamanlayıcı birlikte okur. |
| `Worker:WatchdogConfirmMinutes` | 5 | 0–60 (dk) | Zamanlayıcı izleyicisinin, geçici olabilecek bir durumda (kalp atışı gecikti, tur takıldı ya da hata verdi, görevin vadesi geçti) "zamanlayıcı yanıt vermiyor" uyarısını (olay **7301**) yazmadan önce beklediği süre (dk). `0` beklemeden bildirir. Zamanlayıcının durdurulması, şema sorunu, güvenli kip ve sürüm uyuşmazlığı her zaman beklemeden bildirilir. |

Bu dosyaları kurulum programı yazar. Bağlantı dizesi hiçbir zaman düz metin olarak tutulmaz; veritabanı sunucusunu değiştirmek için kurulum programının onarım / yükseltme seçeneğini kullanın. Ayar dosyalarına yalnız SYSTEM, Administrators ve Easy2Patch hizmet hesapları erişebilmelidir.

Uygulama her açılışta ayar dosyalarından artık kullanılmayan eski anahtarları temizler. Temizlikten önce dosyanın yanına bir kez `<dosya>.before-cleanup-<tarih>.bak` yedeği alınır; başka hiçbir anahtara dokunulmaz.

## Dosya güncelleme sırası

Zamanlayıcı web uygulamasının içinde çalıştığı için dosyalar uygulama havuzu durdurulduktan sonra değiştirilebilir. Elle güncelleme yapmanız gerekirse bu sırayı izleyin:

1. Eski bir `Easy2PatchWorker` servisi hâlâ varsa durdurun (devre dışı bırakılmış olması gerekir).
2. Site kökü klasörüne `app_offline.htm` dosyası koyun veya uygulama havuzlarını durdurun.
3. Yeni dosyaları kopyalayın (`.sample` dosyalarının adını değiştirmeyin; mevcut ayar dosyalarınız yerinde kalsın).
4. Uygulama havuzlarını başlatın ve `app_offline.htm` dosyasını kaldırın.
5. Sitenin açıldığını ve zamanlayıcının çalıştığını doğrulayın (aşağıdaki sağlık adresleri).

İlk açılışta veritabanı yükseltilebileceği için uygulamanın açılması birkaç dakika sürebilir ([Veritabanı oluşturma ve yükseltme](veritabani.md)).

## Kurulumu doğrulama

Kurulumdan sonra tarayıcıdan şu adresleri açarak bileşenleri kontrol edebilirsiniz (`e2p.sirket.local` yerine kendi adresinizi yazın):

| Adres | Beklenen sonuç |
|---|---|
| `https://e2p.sirket.local/api/v2/health` | Durum `ok` ve kurulu sürüm |
| `https://e2p.sirket.local/api/v2/health/db` | Veritabanına erişilebiliyor (erişilemiyorsa HTTP 503) |
| `https://e2p.sirket.local/api/v2/health/worker` | Zamanlayıcı son 90 saniye içinde sinyal göndermiş (göndermemişse HTTP 503) |
| `https://e2p.sirket.local/ConfigMgr/` ve `/WSUS/` | Yardımcı uygulamalar çalışıyor |

Ardından **Hakkında** sayfasındaki **Bileşenler** listesinin tamamının sorunsuz olduğunu kontrol edin ([Hakkında](../arayuz/hakkinda.md)).
