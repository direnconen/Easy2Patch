# Process çakışması

[English](../../docs-en/yazilim-yonetimi/process-cakismasi.md)

Bir uygulama güncellenirken o uygulamanın process'i kullanıcının bilgisayarında çalışıyorsa kurulum başarısız olabilir ya da yeniden başlatma gerektirebilir. Easy2Patch, yayınladığı paketlere bu durumu kurulumdan hemen önce denetleyen bir adım ekler. Ne yapılacağını siz belirlersiniz.

> [!NOTE]
> Bu kılavuzda ve ürün ekranlarında işletim sistemi process'leri için **process** terimi kullanılır (ör. `chrome`, `notepad++`).

## Davranışlar

| Davranış | İstemcide ne olur? |
|---|---|
| **Devre dışı** | Process kontrolü yapılmaz; kurulum uygulama açık olsa da başlatılır. |
| **Sonlandır** | Kullanıcıya hiçbir şey gösterilmez ve sorulmaz. Çakışan process'e önce kapanması için istek gönderilir; **Process sonlandırma zaman aşımı** içinde kapanmazsa zorla sonlandırılır ve güncelleme sürer. Kapatmayı her kanalda E2PDTTool yapar; erteleme ve kilitli oturumda erteleme uygulanmaz. |
| **Onay iste** | Kullanıcının oturumunda bir pencere açılır. Kullanıcı uygulamayı kapatıp hemen güncelleyebilir (SCCM / Intune'da **Uygulamaları kapat**, WSUS'ta **Şimdi kapat ve güncelle**) ya da izin verildiyse güncellemeyi erteleyebilir (**Ertele**). Kullanıcı süre içinde yanıt vermezse **Süre dolunca** seçeneğindeki işlem uygulanır. Çakışan process bir kullanıcı oturumunda çalışmıyorsa (ör. gece dağıtımında oturum açmış kimse yok ya da process bir hizmet) sorulacak kimse olmadığından process sorulmadan kapatılır ve kurulum yapılır. |

## Son kullanıcı ne görür?

| Davranış · seçim | Kanal | Son kullanıcı ne görür? |
|---|---|---|
| **Devre dışı** | Tümü | Hiçbir şey. Kurulum uygulama açık olsa da başlar. |
| **Sonlandır** | SCCM, Intune, WSUS | **Hiçbir pencere gösterilmez, hiçbir şey sorulmaz.** Uygulama kapatılır, kurulum yapılır. Erteleme, kilitli oturumda erteleme ve mesaj yoktur; SCCM Kurulum davranışına bir şey yazılmadığından Software Center penceresi de çıkmaz. Tek istisna: kurulum sürerken kullanıcı uygulamayı yeniden açmaya çalışırsa **Güncelleme sürüyor** penceresi çıkar ve uygulama açılmaz. |
| **Onay iste · Easy2Patch** | SCCM, Intune | Easy2Patch onay penceresi (mesaj, çalışan process'ler, geri sayım, **Uygulamaları kapat**, erteleme açıksa **Ertele (N)**). Çakışan process bir kullanıcı oturumunda çalışmıyorsa sorulmadan kapatılır; oturum kilitliyse **Oturum kilitliyse kurulumu ertele** ayarına göre. Kurulum sürerken yeniden açma denemesinde **Güncelleme sürüyor** penceresi. |
| **Onay iste · yalnız SCCM** | SCCM | Software Center'ın kendi penceresi (SCCM'in sabit metni). Easy2Patch penceresi çıkmaz, yeniden açma engeli yoktur. |
| **Onay iste · ikisi birden** | SCCM | Önce Software Center penceresi; uygulama hâlâ ya da yeniden çalışıyorsa Easy2Patch onay penceresi. Kurulum sürerken yeniden açma denemesinde **Güncelleme sürüyor** penceresi. |
| **Onay iste** | WSUS | Geri sayımlı Easy2Patch penceresi, tek düğme **Şimdi kapat ve güncelle**, erteleme yok. Çakışan process bir kullanıcı oturumunda çalışmıyorsa sorulmadan kurulur. Kurulum sürerken yeniden açma denemesinde **Güncelleme sürüyor** penceresi. |

> [!WARNING]
> **Bu sürümden önce yayınlanmış paketler:** Önceki sürümlerde kullanıcı şu durumlarda yine bir pencere görebiliyordu: **Sonlandır** seçiliyken **Ertelemeye izin ver** açıksa (genel ayarda ya da ürünün kendi ayarında) Easy2Patch onay penceresi açılıyordu; **Sonlandır** ya da **Devre dışı** seçiliyken SCCM kanalında **SCCM (Kurulum davranışı)** işaretliyse (yükseltmede genel davranışı Devre dışı olan kurulumlarda bu kutu kendiliğinden işaretlenmişti) Software Center penceresi çıkabiliyordu. Bu paketler yeniden yayınlanana kadar eski davranışla çalışır. Yeni kuralın istemcide geçerli olması için ürünü yeniden yayınlayın: yeni sürüm, üzerine yazma ya da **Tekrar gönder (üzerine yaz)** paketin ayar dosyasını ve Kurulum davranışını yeniden yazar. Yalnız dağıtım işlemleri (**Dağıt**, halka aşamaları) paketi değiştirmez; yalnız dağıtımın otomatik kapatma seçeneğini yeni kurala göre ayarlar.

Onay penceresinde ürün adı ve sürümü, kullanıcıya gösterilecek mesaj, çalışan process'ler, otomatik işlem için geri sayım ve kalan erteleme hakkı yer alır. Pencerenin nasıl görüneceğini **Ayarlar › Dağıtım Ayarları › Process Çakışması** sayfasındaki **Son kullanıcı diyaloğu önizlemesi** bölümünde görebilirsiniz.

### Kullanıcının gördüğü pencere

Pencere kullanıcının oturumunda, diğer pencerelerin üstünde açılır. Üstte Easy2Patch logosu, "**<Ürün> güncellenecek**" başlığı ve sürüm yer alır. Altında yöneticinin yazdığı mesaj (uzunsa kaydırılır), çalışan process'ler (en çok 8 tane; fazlası "+N" olarak) ve halka biçiminde geri sayım bulunur.

| Kanal | Düğmeler | Not |
|---|---|---|
| **SCCM / Intune** | **Uygulamaları kapat**, **Ertele (N)** | **Ertele** yalnız erteleme izni ve kalan hak varken görünür; parantezdeki sayı kalan erteleme hakkıdır. Bu durumda son tarih tanımlıysa o da gösterilir. |
| **WSUS** | **Şimdi kapat ve güncelle** | Tek düğme, erteleme yok. Süre dolunca uygulamalar otomatik kapatılır ve güncelleme başlar. |

Process listesi boş üründe açık uygulamalar kendiliğinden bulunduysa (aşağıdaki **Liste boşsa** bölümü), ürünün dosyalarını kullanan ama ürünün klasöründen çalışmayan programlar pencerenin altında ayrı, soluk bir bölümde "**Bu programlar da ürünü kullanıyor, kapatılmayacak**" başlığıyla listelenir. Bu programlar hiçbir davranışta kapatılmaz.

Pencere istemcinin Windows arayüz diline göre Türkçe, İngilizce ya da Almanca açılır (başka dillerde İngilizce). Yöneticinin yazdığı mesaj çevrilmez. Pencere Windows'un açık / koyu uygulama temasına uyar.

Güncelleme sürerken kullanıcı uygulamayı yeniden açmaya çalışırsa aynı tasarımda "**Güncelleme sürüyor**" penceresi gösterilir ve uygulama açılmaz. Güncelleme bitince uygulama yeniden açılabilir. Bu engel process'i E2PDTTool yönettiğinde **Sonlandır**'da da **Onay iste**'de de uygulanır; **Devre dışı**'nda, çakışmayı yalnız SCCM yönetirken ve kendiliğinden bulunan process'lerde uygulanmaz.

## Süreç çakışmasını kim yönetsin? (Easy2Patch / SCCM)

Seçim yalnız **Onay iste** davranışında anlamlıdır. **Sonlandır**'da kutular gizlenir ve kapatmayı her zaman E2PDTTool yapar (SCCM Kurulum davranışına bir şey yazılmaz); **Devre dışı**'nda iki tarafta da denetim yoktur.

**Onay iste**'de SCCM ile dağıtılan uygulamalarda kullanıcıya iki yöntemle sorulabilir. Hangisinin (ya da ikisinin birden) kullanılacağını **Süreç çakışmasını kim yönetsin?** onay kutularıyla seçersiniz: **Easy2Patch (E2PDTTool)** (varsayılan) ve **SCCM (Kurulum davranışı)**. En az biri seçili olmalıdır.

### İki yöntemin karşılaştırması

| | Easy2Patch (E2PDTTool) | SCCM (Kurulum davranışı) |
|---|---|---|
| **Nerede çalışır?** | Kurulum betiğinde, kurulumdan hemen önce (E2PDTTool). | SCCM istemcisinde, kurulum başlamadan önce (dağıtım türünün **Kurulum davranışı** sekmesindeki liste). |
| **Kullanıcı ne görür?** | Easy2Patch penceresi: mesaj, çalışan process'ler, geri sayım, **Ertele** ve **Uygulamaları kapat**. | Software Center penceresi: "Save your work… The following applications will be closed if they are running: …" (otomatik kapatma açıkken) ya da uygulamaları kapatma isteği. |
| **Davranış** | Sonlandır / Onay iste / Devre dışı; zaman aşımları Process çakışması ayarından. | SCCM'in kendi davranışı; dağıtımda **Çalışan programları otomatik kapat** seçeneği. |
| **Erteleme** | Var (sayı ve süre ayarlanır). | Yok. |
| **Mesaj** | Özelleştirilebilir, yer tutuculu. | SCCM'in sabit metni. |
| **Kilitli oturum** | **Oturum kilitliyse kurulumu ertele** ile ertelenebilir. | SCCM istemcisinin davranışı. |
| **Kanallar** | SCCM, Intune ve WSUS (WSUS için ayrı bir ayar ve erteleme olmadan; aşağıda). | Yalnız SCCM. |

### Davranış ve seçime göre ne olur? (SCCM kanalı)

| Davranış · seçim | Dağıtım türünün Kurulum davranışı | Dağıtım: çalışan programları otomatik kapat | Kurulum betiği (E2PDTTool) |
|---|---|---|---|
| **Sonlandır** (seçim yok sayılır) | Boş yazılır. | Kapalı. | Sormadan kapatır ve kurar. |
| **Devre dışı** (seçim yok sayılır) | Boş yazılır. | Kapalı. | Çakışma denetimi yok. |
| **Onay iste · yalnız Easy2Patch** (varsayılan) | Boş yazılır. | — | E2PUI penceresiyle sorar (erteleme açıksa ertelenebilir). |
| **Onay iste · yalnız SCCM** | Process listesi yazılır. | Ayara göre (varsayılan açık). | Process'e dokunmaz; kapatmayı SCCM yapar. |
| **Onay iste · ikisi birden** | Process listesi yazılır. | Ayara göre (varsayılan açık). | Yedek: önce SCCM uygulamaları kapatır; process hâlâ ya da yeniden çalışıyorsa E2PDTTool sorar. Process çalışmıyorsa ikinci pencere çıkmaz. |

Önceki sürümlerde iki kutu birden boş bırakılabiliyordu; bu sürümde böyle kayıtlar **Easy2Patch** seçili olarak taşınır. Davranış ürün düzeyinde özelleştirilmişse (ürünün Process çakışması ayarı) tablo ürünün davranışıyla uygulanır.

SCCM'e yazılan process listesi: katalogdaki dağıtım türü process'i ve ürünün process listesi (ürünün **Özel ayar** listesi, yoksa katalog listesi); adlar `.exe` uzantısıyla yazılır. **Tekrar gönder** ile yeniden oluşturulan dağıtımlarda otomatik kapatma seçeneği ürünün davranışına ve seçime göre ayarlanır (**Sonlandır** ve **Devre dışı**'nda kapalı); **Varolan dağıtımları koru** açıkken korunan dağıtımlar ve önceki sürümden kopyalanan dağıtımlar kendi ayarını korur.

**Intune** kanallarında yerel bir karşılık yoktur: yalnız **Easy2Patch (E2PDTTool)** vardır ve **Onay iste**'de her zaman seçilidir. **WSUS** kanalında çakışmayı her zaman E2PDTTool yönetir (satır yalnız bilgi verir, kutusu yoktur); araç her WSUS paketine girer, davranışı kapalı ya da açık yapan ayrı WSUS ayarıdır.

### Seçim nerede yapılır?

1. **Genel ayar:** **Ayarlar › Dağıtım Ayarları › Process Çakışması** sayfasının üstünde, kanal başına (SCCM: iki kutu + otomatik kapatma; Intune: Easy2Patch kutusu).
2. **Ürün ayarı:** **Ürün özelleştirme › Process çakışması** bölümünde, kanal sekmesi başına. Her kutu etkin değerini kaynak rozetiyle (**Genel ayar** / **Özelleştirildi**) gösterir; **Devralınana dön** genel ayara döndürür. Easy2Patch o kanalda yönetmiyorsa E2PDTTool alanları o sekmede gösterilmez. SCCM kanalında çakışmayı yalnız SCCM yönetiyorsa **SCCM Kurulum davranışı process adları** alanı görünür kalır: genel ayarla katalog adlarını salt okunur (**Katalog** rozetiyle) gösterir; ürünün kendi ayarında adlar düzenlenebilir. Değişiklik pencerenin tek **Kaydet** düğmesiyle kaydedilir.

Seçim yayın sırasında uygulanır ve gönderimin kural kaydına **Süreç çakışmasını yöneten** (Easy2Patch / SCCM / Easy2Patch + SCCM / Kapalı) olarak kaynağıyla yazılır ([Hangi kurallarla gönderildi?](gonderim-kurallari.md)).

> [!WARNING]
> **Yükseltme notu:** Önceki sürümlerde katalogdaki process adı her SCCM yayınında dağıtım türünün Kurulum davranışına yazılıyor ve aynı anda E2PDTTool denetimi de çalışıyordu (kullanıcı hem Software Center'ın "Save your work…" penceresini hem Easy2Patch penceresini görebiliyordu). Bu sürümle varsayılan **yalnız Easy2Patch**'tir: bir ürünün sonraki yayınında (yeni sürüm, üzerine yazma ya da **Tekrar gönder**) Kurulum davranışı listesi boş yazılır. Eski bileşik davranışı isterseniz **SCCM (Kurulum davranışı)** kutusunu da işaretleyin (ikisi birden). Önceden yayınlanmış uygulamalar sonraki yayına kadar değişmez; görev dizilerine (task sequence) dokunulmaz.

## Kilitli oturum

Yalnız **Onay iste**'de geçerlidir (**Sonlandır** kilitli oturumda da sormadan kapatır). Çakışan process'in çalıştığı oturum kilitliyse kullanıcı uyarıyı göremez. **Oturum kilitliyse kurulumu ertele** açıkken bu durumda process'e dokunulmaz, kurulum yapılmaz ve sonraki denemeye bırakılır; çakışma yoksa kurulum normal yapılır. Kapalıyken seçili davranış kilitli oturumda da uygulanır.

## Ayarın seviyeleri

Process çakışması iki seviyede ayarlanır:

1. **Genel ayar:** **Ayarlar › Dağıtım Ayarları › Process Çakışması** sayfası. Özel ayarı olmayan tüm ürünlere uygulanır ([Process çakışması ayarları](../ayarlar/dagitim-ayarlari/process-cakismasi.md)).
2. **Ürün ayarı:** Ürünün **Özel ayarlar › Process çakışması** sekmesi. **Genel ayarı kullan**, **Özel ayar** veya **Kapalı** seçilebilir. Özel ayar seçildiğinde genel ayardaki değişiklikler o ürüne uygulanmaz ([Özel ayarlar](ozel-ayarlar.md)).

Ürün ayarı, ürünün **SCCM ve Intune kanallarındaki** yayınlarda geçerlidir. Güncellemeler (WSUS) kanalının ürün düzeyinde ayrı bir ayarı vardır: aşağıdaki **WSUS kanalı** bölümü.

## WSUS kanalı

**Ürün özelleştirme › WSUS sekmesi › Process çakışması (WSUS)** bölümünde üç seçenek vardır: **Genel ayarı kullan** (Process Çakışması sayfasındaki WSUS ayarı geçerli), **Özel ayar** (**Devre dışı**, **Sonlandır** ya da **Onay iste**; geri sayım ve kapatma sonrası bekleme 10–300 sn, boş bırakılırsa genel değer) ve **Kapalı** (bu üründe denetim yok). Bu sekmede SCCM / Intune'daki process çakışması bölümü gösterilmez.

WSUS'ta **erteleme ve "oturum kilitliyse ertele" yoktur**: WSUS'ta güncellemeyi Windows Update Agent tek seferde kurar, ertelenmiş kurulum istemcide yarım işlem olarak görünür; bu nedenle çözüm yalnız kapat-ve-kur biçimindedir (ayrıntı: [Process çakışması ayarları](../ayarlar/dagitim-ayarlari/process-cakismasi.md)). Varsayılan **Devre dışı**'dır. "Sonraki sürümlerde de uygula" kuralı bu bölüm için de geçerlidir.

İstemcide acil kapatma: `HKLM\SOFTWARE\Policies\Easy2Patch\DtTool\Bypass` anahtarı açıksa E2PDTTool denetim yapmadan satıcı kurulumunu çalıştırır (E2PDTTool'un yeni sürümüyle birlikte gelir).

## Store uygulamaları

Store (MSIX) uygulamalarında davranışı **Devre dışı / Sonlandır / Onay iste** seçimi değil, ürünün **Uygulama açıkken** alanı belirler ([Store Uygulamaları](store-uygulamalari.md#uygulama-açıkken)). Bu sayfadaki ayarlardan yalnız **Kullanıcıya sor** seçeneği yararlanır: onay süresi, erteleme hakkı, erteleme sayısı ve süresi, son ertelemeden sonraki işlem ve **Oturum kilitliyse kurulumu ertele** ayarı **Ayarlar › Dağıtım Ayarları › Process çakışması** sayfasındaki genel değerlerden alınır. Son kullanıcı, SCCM ve Intune kanallarındaki **Onay iste · Easy2Patch** ile aynı onay penceresini görür.

* Kapatılacak process'in adı Store kataloğunda yoktur; paketin uygulama bildiriminden okunur. Ad okunamazsa **Kullanıcıya sor** yerine **Kapanınca güncelle** uygulanır.
* Sorulduktan sonra kullanıcı güncellemeyi ertelerse kurulum 1602 koduyla biter; açık uygulama kapatılamazsa ya da paket kullanımdaysa 1618 koduyla biter. İkisi de daha sonra yeniden denenir.
* Aktif sömürülen (KEV) açıklar için kapatma zorlanmaz; bu, klasik ürünlerdeki davranışla aynıdır.

## Hangi process'lere bakılır?

Her katalog ürünü için kontrol edilecek process adları katalogda tanımlıdır. Ürün ayarında **Özel ayar** seçerek listeyi değiştirebilirsiniz: adları uzantısız ve virgülle ayırarak yazın (ör. `chrome, notepad++`); `.exe` uzantısı yazsanız da kaydederken kaldırılır.

### Liste boşsa: açık uygulamaların kendiliğinden bulunması

Katalogda ya da ürünün özel ayarında process adı yoksa ve davranış **Sonlandır** ya da **Onay iste** ise, dağıtım aracı kurulumdan, onarımdan ya da kaldırmadan önce ürünün açık programlarını kendisi bulur. Liste doluysa yalnız listedeki adlara bakılır; **Devre dışı**, **Hiçbiri**, "süreç çakışmasını yalnız SCCM yönetsin" seçimi ve acil kapatma anahtarı (GPO) açıkken kendiliğinden bulma yapılmaz.

1. Ürünün klasörü istemcideki kaldırma kaydından alınır: kurulum klasörü, yoksa simgesinin klasörü, yoksa kaldırıcının klasörü. Ürün henüz kurulu değilse (ilk kurulum) bulma yapılmaz.
2. Klasör paylaşılan bir klasörse bulma yapılmaz, yalnız günlüğe yazılır: sürücü kökü, Windows klasörü ve altı, Program Files kökleri, Common Files, ProgramData kökü, kullanıcı klasörleri, ağ yolları ya da başka bir ürünün kurulum klasörüyle aynı veya onu içeren klasör.
3. Windows'un "kullanımdaki dosyalar" yöntemiyle (Restart Manager) ürün klasöründeki dosyaları kullanan programlar bulunur ve iki listeye ayrılır:

| Liste | Kim girer | Ne olur |
|---|---|---|
| **Kapatılacaklar** | Programı ürünün kendi klasöründe olan, kullanıcı oturumunda çalışan process'ler | Ayardaki davranış uygulanır (onay penceresi, erteleme, sonlandırma, WSUS geri sayımı). Kapatma process adıyla değil, o process'in kendisiyle yapılır: başka klasördeki aynı adlı program kapatılmaz. Kurulum boyunca "açılmasın" engeli bu programlara uygulanmaz. |
| **Yalnız bilgi** | Başka klasörden çalışıp ürünün dosyalarını kullanan programlar (ör. ürünün eklentisini yüklemiş Explorer ya da Outlook), Windows hizmetleri ve sistem process'leri | Pencerede bilgi olarak gösterilir, **hiçbir davranışta kapatılmaz**. Kapatılacak program yoksa pencere açılmaz, yalnız günlüğe yazılır. |

Erteleme ya da geri sayımdan sonra klasör yeniden taranır; bu sürede kapatılıp yeniden açılan program da bulunur. Bulunanların listesi ve her kararın nedeni istemcideki dağıtım aracı günlüğüne yazılır ([Günlük dosyalarının yeri](../sorun-giderme/gunluk-dosyalari.md)).

## Ayar ne zaman geçerli olur?

Process çakışması ayarı yayın sırasında pakete eklenir. Bir ayarı değiştirdiğinizde, daha önce yayınlanmış paketlerin davranışı değişmez; değişikliğin hedefteki SCCM/Intune uygulamalarına yansıması için ürün satırında **Yeniden gönder** kullanın. Genel ayarı kaydettiğinizde bu bilgi bir bildirim olarak gösterilir.

## Pencere neden çıkmadı?

* **Çakışan uygulama açık değilse pencere çıkmaz.** Pencere yalnız çakışan process çalışırken açılır; kapalıysa kurulum sessiz yapılır (örneğin 7-Zip kapalıyken).
* **SCCM'de eski Kurulum davranışı listesi kalmışsa** Software Center uygulamayı önce kendisi kapatır ve Easy2Patch penceresi çıkmaz. Çözüm: ürün satırında **Yeniden gönder (üzerine yaz)**; liste boşaltılır ve paketin ayar dosyası güncel ayarlarla yeniden yazılır. 2026-12-24 düzeltmesinden önceki sürümler, process çakışmasını yalnız Easy2Patch yönetirken de katalogdaki process adını bu listeye yazıyordu; bu yüzden o sürümlerle yayınlanmış uygulamalarda da liste dolu olabilir.
