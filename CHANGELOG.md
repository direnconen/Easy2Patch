# Değişiklik günlüğü / Changelog

En yeni sürüm üstte. / Newest version first.

## 4.2.0.1421 (2027-01-01)

### Türkçe

**İyileştirme**

- MSI ile yükseltmede site önce bakım sayfasına alınıyor ve dosyalar değiştirilmeden önce uygulamanın düzgün kapanması en çok 60 saniye bekleniyor; kurulum bitince uygulama ve zamanlanmış işler kendiliğinden açılıyor.
- Microsoft’un SCCM konsolu ve WSUS dosyaları artık pakette yer almıyor, sunucudaki kurulu sürümden okunuyor; SCCM kullanıyorsanız güncellemeden önce Easy2Patch sunucusunda Configuration Manager konsolunun kurulu olduğunu denetleyin.

**Düzeltme**

- Yükseltme sırasında eski sürüm kapanırken Windows olay günlüğüne yazılan “Microsoft.Playwright bulunamadı” hatası giderildi; kod düzeltmesi bu sürümden sonraki yükseltmelerde geçerlidir.

### English

**Improvements**

- When upgrading with the MSI, the site first shows a maintenance page and setup waits up to 60 seconds for the application to close properly before it replaces the files; once setup finishes, the application and the scheduled jobs start on their own.
- Microsoft’s SCCM console and WSUS files are no longer part of the package and are read from the version installed on the server; if you use SCCM, check before upgrading that the Configuration Manager console is installed on the Easy2Patch server.

**Fixes**

- Fixed the “Microsoft.Playwright could not be found” error written to the Windows event log while the old version was closing during an upgrade; the code fix applies to upgrades from this version onwards.

## 4.2.0.1420 (2027-01-01)

### Türkçe

**Yeni**

- Yeni “Masaüstü kısayolu” seçeneği (Değiştirme / Kaldır / Oluştur): SCCM, Intune ve WSUS dağıtım ayarlarında genel olarak, ürünün özel ayarlarında ürün bazında seçiliyor; “Oluştur” için kısayolu konacak uygulama da belirtilebiliyor.

**İyileştirme**

- Store uygulaması bütün kullanıcılarda zaten hedef sürümde ya da daha yeniyse ve cihaz genelinde eski sürüm kurulu değilse “Yalnız kurulu cihazları güncelle” yayını o cihazda kurulum yapmıyor; yeni katalog eşitlendikten sonra yapılan yayınlarda geçerlidir.
- Yeni kurulumda CVE tabanlı otomatik yayının zamanlaması da kanal yayınları gibi kapalı geliyor; katalog eşitleme açık geliyor, yükseltmede ayarlarınıza dokunulmuyor.
- Store planının kendi zamanlaması var: Store Uygulamaları sayfasındaki plan şeridinden açılıp düzenlenen ya da hemen çalıştırılan plan, her yöntemi kendi kanalına gönderiyor ve SCCM / Intune kanallarının zamanlamasına ya da Otomatik yayın anahtarına bağlı değil; yeni kurulumda kapalı, yükseltmede Store yöntemi olan açık kanalın zamanlamasıyla açık geliyor.

**Düzeltme**

- SCCM’e “Yalnız kurulu cihazları güncelle” kipiyle yeniden yayınlanan Store uygulamasının gereksinimi de yeni sürüme geçiyor; önceki sürüm cihaz geneline kuruluysa cihaz güncellemeyi alıyor; önceden yayınladığınız uygulamaları bir kez yeniden yayınlayın.
- Store Uygulamaları ekranında yayın saatleri yerel saatle gösteriliyor; 06:21’de yapılan yayın artık 03:21 görünmüyor.

### English

**New**

- New “Desktop shortcut” option (Leave as is / Remove / Create): set in general on the SCCM, Intune and WSUS deployment settings and per product in the product’s custom settings; with “Create” the application that gets the shortcut can be named.

**Improvements**

- When every user of a device already has the target version of a Store app or a newer one and no older version is installed device-wide, an “Update installed devices only” publication no longer installs anything on that device; this applies to publications made after the new catalog is synced.
- On a new install, the CVE-based auto-publish schedule is off by default, like the channel publish schedules; catalog sync is on, and an upgrade leaves your settings as they are.
- The Store plan has its own schedule: turned on, edited or run right away from the plan strip on the Store Apps page, it sends each method to its own channel and no longer depends on the SCCM / Intune channel schedules or their Auto publishing switch; it is off on a new install and, on an upgrade, on with the schedule of an enabled channel that has Store methods.

**Fixes**

- When a Store app is republished to SCCM in “Update installed devices only” mode, its requirement moves to the new version too, so devices with the previous version installed device-wide get the update; republish once the apps you published before.
- Publish times on the Store Apps screen are shown in local time, so a publish made at 06:21 no longer shows as 03:21.

## 4.2.0.1419 (2026-12-30)

### Türkçe

**İyileştirme**

- Store uygulamasının plan satırı yöntemi yayınlayan kanalı yazıyor (Intune · Güncelle → Intune Güncellemeleri gibi); Intune Uygulamaları ya da Intune Güncellemeleri sayfasında, öteki Intune kanalında bir Store uygulaması yayınlanırken bilgi satırı çıkıyor ve İlerlemeyi aç o yayının penceresini açıyor.
- Hedeften kaldır penceresi, “Plandan da çıkar” seçiliyken plandan silinecek yöntemleri adıyla yazıyor (Intune Kur + Intune Güncelle gibi); planda ürün kalmadan biten zamanlanmış çalışma da “Gönderilecek yeni şey yok” yerine “Planda ürün yok” diyor.

**Düzeltme**

- Store Uygulamaları ekranı süren yayını gösteriyor: Store yöntemlerini yayınlayan bir kanalda yayın sürerken durum kartının altında o kanalın kilit şeridi (ilerleme, İlerlemeyi aç, Durdur) çıkıyor, sırası gelmemiş uygulamada “Sırada”, yayınlanan uygulamada “Yayınlanıyor” rozeti var; üst çubuk ve kanal sayfaları da yayının başlangıcını ve bitişini gecikmeden gösteriyor.

### English

**Improvements**

- A Store app’s plan row names the channel that publishes the method (such as Intune · Update → Intune Updates), and the Intune Applications and Intune Updates pages show a line while a Store app is being published on the other Intune channel, with Open progress opening that publish’s window.
- The Remove from target window names the plan methods that “Also remove from the plan” deletes (such as Intune Install + Intune Update), and a scheduled run that ends with no product in the plan says “No products in the plan” instead of “Nothing new to send”.

**Fixes**

- The Store Apps screen shows a running publish: while a channel that publishes Store methods is publishing, its lock strip (progress, Open progress, Stop) appears under the status card, an app waiting its turn shows a “Queued” badge and the app being published a “Publishing” badge, and the top bar and the channel pages show the start and the end of a publish without delay.

## 4.2.0.1418 (2026-12-30)

### Türkçe

**Yeni**

- Yayın penceresinde ve kilit şeridinde Durdur düğmesi: yalnız o kanalın yayınını durdurur; o anda gönderilen ürün biter, sırası gelmemiş ürünler durdurulur ve kilit çalışma durunca kalkar (izin: Bakım işlemlerini çalıştırma).
- SCCM ya da Intune konsolundan elle silinen Store uygulaması artık “Hedefte yok” görünüyor (SCCM durum uzlaştırması ve Intune halka dışı dağıtım tespiti, olay 3191); plandaki yöntem sonraki zamanlanmış çalışmada yeniden yayınlanıyor.

**İyileştirme**

- Store uygulamaları listesi geniş ekranda yana kaymadan sayfaya sığıyor; sağdaki Plan ve Hedef sütunları hemen görünüyor, sütun başlıkları iki satır ve SCCM / Intune adı yalnız ilk sayı sütununda; sıralama, süzme ve sayıya tıklayınca bilgisayarlar olduğu gibi, dar pencerede de yatay kaydırma çubuğu pencerenin altında duruyor.
- Store Uygulamaları ekranından yayın kanal kilidini tutuyor: kanalda başka bir yayın sürerken başlamıyor ve “Kanal kilitli” uyarısı veriyor; zamanlanmış çalışma, CVE kuralı ya da başka bir kullanıcı uygulamayı yayınlarken satırda ilerleme penceresini açan “Yayınlanıyor” rozeti görünüyor.
- CVE/KEV kuralının Store yayını yöntemin kanalında bilet ve kanal kilidiyle çalışıyor, Store olayları da yöntemin kanalını (Intune Güncellemeleri gibi) ve yayın biletini taşıyor; yeni olaylar 1190–1193 (Store aşaması, paket hazırlığı) ve 3190 (paket hazırlığı uzun sürdü).
- Bakım: “Geçici klasörü temizle” Store uygulamalarının artık kullanılmayan içerik klasörlerini de siliyor (SCCM içerik paylaşımında yalnız hiçbir uygulamanın içerik kaynağı olmayanları; SCCM okunamazsa paylaşımda hiçbir şey silinmiyor), disk kullanımı paneli Store klasörlerini gösteriyor; saklama temizliği Store yayın kayıtlarını da budayıp takılı kalan “Yayınlanıyor” kayıtlarını kapatıyor.
- Hedefteki nesneler (Bakım) penceresi ve Dağıtım kayıtları Microsoft Store uygulamalarını da listeliyor; bakım penceresinden kaldırma Store kaydına yansıyor ve Dağıtım kayıtlarında Store satırının menüsünden Store çekmecesi, dağıtım durumu, tekrar gönder ve hedeften kaldır açılıyor.
- Ayarları dışa / içe aktarma Store plan yöntemlerini ve Store ürün hattı ayarlarını da taşıyor; bu sunucunun Store kataloğunda olmayan hat atlanıyor ve nedeni önizlemede yazıyor.

**Düzeltme**

- Zamanlanmış plan Microsoft Store uygulamalarını artık kanalın yayın çalışmasının içinde gönderiyor: aynı bilet ve kanal kilidi, ilerleme penceresinde ve kilit şeridinde Store adımları, doğru ürün sayısı. “Planı şimdi çalıştır” da plandaki Store yöntemlerini gönderiyor; durdurma, görev iptali ve süre sınırı Store aşamasını da kapsıyor.
- Intune yayın biletinde hedef sistemin hata metni olmadığında satır artık genel nedeni de yazıyor (ör. işlem zaman aşımına uğradı, ağ hatası, kimlik doğrulama başarısız, erişim reddedildi); önceden bu durumlarda neden boş kalıyordu.

### English

**New**

- Stop button in the publish window and the lock strip: stops the publishing of that channel only; the product being sent finishes, products not yet started are stopped and the lock is released when the run stops (permission: run maintenance operations).
- A Store app deleted by hand in the SCCM or Intune console now shows “Not on target” (SCCM state reconciliation and Intune out-of-ring deployment detection, event 3191); a method in the plan is published again by the next scheduled run.

**Improvements**

- The Store apps list fits the page on a wide screen without scrolling sideways; the Plan and Target columns on the right are visible at once, column headers take two lines and the SCCM / Intune name is shown only in the first count column; sorting, filters and the clickable counts are unchanged, and in a narrow window the horizontal scroll bar stays at the bottom of the window.
- Publishing from the Store Apps screen holds the channel lock: it does not start while another publish runs in the channel and shows a “Channel locked” warning, and while the scheduled run, the CVE rule or another user publishes an app, the row shows a “Publishing” badge that opens the progress window.
- The CVE/KEV rule’s Store publishing runs with a ticket and the channel lock of the method’s channel, and Store events carry the method’s channel (such as Intune Updates) and the publish ticket; new events 1190–1193 (Store stage, package preparation) and 3190 (package preparation took long).
- Maintenance: “Clean temporary folder” also removes the Store apps’ content folders no longer in use (on the SCCM content share only those that are no application’s content source; when SCCM cannot be read nothing is removed from the share), the disk usage panel shows the Store folders; the retention cleanup also prunes Store publish records and closes stuck “Publishing” records.
- The target objects (Maintenance) window and Deployment records list Microsoft Store apps as well; a removal from the maintenance window is reflected in the Store record, and in Deployment records the Store row’s menu opens the Store drawer, the deployment status, resend and remove from target.
- Settings export / import now carries the Store plan methods and Store product line settings; a line that is not in this server’s Store catalog is skipped and the preview gives the reason.

**Fixes**

- The scheduled plan now sends Microsoft Store apps inside the channel’s publish run: the same ticket and channel lock, Store steps in the progress window and the lock strip, the right product count. “Run plan now” also sends the Store methods in the plan; stopping, cancelling the job and the time limit cover the Store stage as well.
- When the Intune publish ticket line has no error text from the target system, it now names the general cause as well (e.g. the operation timed out, a network error, authentication failed, access denied); before, the reason stayed empty in these cases.

## 4.2.0.1417 (2026-12-30)

### Türkçe

**Yeni**

- Yeni rapor “Sessiz Kaldırılamayan Ürünler” (SCCM ve Intune): kaldırması 19301–19304 koduyla biten uygulamalar, koda göre cihaz sayısı ve son yayında cihaza gönderilen katalog anahtarı bilgisi; kaldırma şablonu yazılacak ürünlerin iş listesi; “Katalog Dışı Uygulamalar” raporuna da nedene göre kurulum grafiği eklendi.
- Ürün özel ayarında kaldırma komutu artık şablon olarak yazılabiliyor: değer cihazdaki kaldırma kaydından okunuyor (ör. {UninstallString} /S ya da {Reg:HKLM\…|Değer}); alanın altında komutun cihazda nasıl okunacağı görünüyor; yanlış yazılmış şablon kaydedilmiyor ve nedeni bölümün bulgu listesinde yazıyor; şablon bir cihazda çözülemezse cihazda kaldırma kaydı varsa kurulum aracının kendi kaldırma sırası çalışıyor, yoksa kaldırma 19304 koduyla başarısız oluyor.

**İyileştirme**

- Sessiz kaldırılamayan ürünlerin sebebi artık ekranda: kaldırıcı yanıt bekleyip kapatıldıysa, kaldırma kaydı duruyorsa, süre dolduysa ya da şablon çözülemediyse kurulum aracı ayrı bir kodla (19301–19304) dönüyor; ürün ayrıntısındaki dağıtım durumu sebebi yazıyor, cihaz sayısı o sebebin cihaz listesini açıyor.
- Kaldırıcısı dosyadan tanınamayan ürünlerde kurulum aracı, katalogdaki sessiz kurulum anahtarından kurucu türünü çıkarıp ayrı kaldırıcı dosyasına o türün tek sessiz anahtarını ekliyor (Inno Setup için /VERYSILENT gibi); ürün özel ayarındaki “Katalogdan sessiz kaldırma anahtarı” ile kapatılabiliyor.

**Düzeltme**

- Intune’da takip kaydı silinmiş ama uygulaması Intune’da duran ürünlerin kaydı eşitlemede kendiliğinden geri getiriliyor; böylece aynı uygulamanın ikinci kopyası oluşmuyor.
- Intune yayını başarısız olduğunda bilet satırı artık gerçek sebebi (Intune / Graph hata iletisi) ve neyin yapılmadığını Türkçe, İngilizce ya da Almanca yazıyor; önceden satırda yalnız “—” görünüyordu.
- Intune uygulama listesi okunamadığında (ör. kimlik doğrulama başarısız) “Eşitle” artık başarılı demiyor: bildirim nedeni ve yapılacak işi gösteriyor; takip kayıtları değiştirilmiyor.

### English

**New**

- New report “Products That Could Not Be Uninstalled Silently” (SCCM and Intune): applications whose uninstall ended with code 19301–19304, devices per code and the catalog switch information sent to the device in the last publish; the work list of products that need an uninstall template; the “Applications Not in Catalog” report also gained an installs-by-reason chart.
- The uninstall command in the product setting can now be written as a template: the value is read from the uninstall entry on the device (e.g. {UninstallString} /S or {Reg:HKLM\…|Value}); the line under the field shows how the device reads it; a misspelled template is not saved and the reason is listed in the section's findings; if the template does not resolve on a device, the install tool's own uninstall order runs when the device has an uninstall entry; otherwise the uninstall fails with 19304.

**Improvements**

- The reason why a product could not be uninstalled silently is now on screen: if the uninstaller waited for input and was closed, the uninstall entry stayed, the time ran out or the template could not be resolved, the install tool returns a separate code (19301–19304); the deployment status in the product details names the reason and the device count opens the devices with that reason.
- For products whose uninstaller is not recognised from its file, the install tool derives the installer type from the catalog's silent install switch and adds that type's single silent switch to a separate uninstaller file (e.g. /VERYSILENT for Inno Setup); it can be turned off with “Silent uninstall switch from the catalog” in the product setting.

**Fixes**

- When the tracking record of a product was lost but its application is still in Intune, the sync now restores the record by itself, so a second copy of the same application is not created.
- When an Intune publish fails, the ticket line now shows the real reason (the Intune / Graph error message) and what was not done, in Turkish, English or German; before, the line only showed “—”.
- When the Intune application list cannot be read (e.g. authentication failed), Sync no longer reports success: the notice shows the reason and what to do; tracking records are not changed.

## 4.2.0.1416 (2026-12-29)

### Türkçe

**İyileştirme**

- Zaman damgası sunucuları artık gerçekten sınanıyor: denetim her sunucudan gerçek bir RFC 3161 zaman damgası istiyor, yanıtın isteğe ait olduğunu ve damga sertifikasının bu sunucuda güvenilir olduğunu doğruluyor; Sertifika sayfasında nokta yeşil (kullanılabilir), turuncu (güvenilmeyen sertifika) ya da kırmızı (erişilemiyor / RFC 3161 değil) ve seçimin altında neden yazıyor, sunucular dörder dörder aynı anda denetlendiği için “Tümünü sına” kısa sürüyor, varsayılan liste yedi güvenilir sunucuya indi (DigiCert, Sectigo, GlobalSign, Microsoft, IdenTrust, Entrust) ve yükseltmede damga vermeyen ya da kapanmış dört adres listeden kaldırılıyor (seçiliyse seçim DigiCert’e geçiyor), güvenilmeyen eski varsayılanlar ise yalnız kurulumla gelen satır değiştirilmeden duruyor ve seçili değilse kaldırılıyor.
- Katalog eşitleme görevi kapalıysa Zamanlama sayfasındaki Katalog eşitleme kartı “Kapalı” ve son katalog güncellemesinin tarihini gösteriyor, görev kapalıyken katalog 7 günden eskiyse günde bir uyarı (3307) yazılıyor; ayarlar aktarımıyla gelen dosya görevi kapatacaksa önizleme bunu uyarıyor ve içe aktarmadan sonra olay 3308 yazılıyor.
- Hakkında sayfasında “Paket kaynağı” satırı kurulu paketin derlendiği dalı ve kısa commit’i gösteriyor (yerel derlemede “local”); aynı değer uygulama açılış olayında (2401) ve zamanlayıcı açılış olayında (1309) da yazıldığı için aynı sürüm numarasını taşıyan iki paket artık ayırt ediliyor.
- Güvenlik: Easy2Patch yanıtları artık sunucu yazılımını ve sürümünü bildiren X-Powered-By başlığını, Windows Server 2019 ve sonrasında Server başlığını da taşımıyor (web.config; kurulum bu ayarı ekliyor, sizin açık seçiminiz korunuyor, Windows Server 2016’nın IIS’i Server başlığını kaldırmayı desteklemiyor; kurulum orada bu ayarı /ConfigMgr yardımcı uygulamasının yapılandırmasından da kaldırıyor, yoksa yardımcı uygulama HTTP 500.19 veriyordu).
- Saat başındaki yük dağıtıldı: panelin yama uyumu satırlarını hesaplayan görev saat başı yerine :20’de çalışıyor (eski kurulumda varsayılan zamanlama bir kez kaydırılıyor, sizin seçtiğiniz zamanlamaya dokunulmuyor) ve rapor önbelleği ısıtma her turun başında kaynak veri sürümünü bir kez denetliyor; saat başındaki “source data version check … timed out” uyarıları bu yüzden kalkıyor.
- SCCM raporları hızlandı: 3. parti sürüm kapsamı raporunun özet, ürün satırları, ısı haritası ve dağılım bölümleri 3–9 kat, envanter bölümü yaklaşık 7 kat, SCCM Envanteri’ndeki software update paketleri listesi yaklaşık 10 kat daha hızlı açılıyor; sonuçlar değişmedi.
- Halka ilerletme görevi yalnız yayılım izlemesi varken artık her 5 dakikada boş bir halka turu bileti açmıyor: son 14 günde dağıtılmış ürünler yine 5 dakikada bir denetleniyor ve son ölçümleri yazılıyor; bilet yalnız bir ürün sınırı aştığında, ölçüm hata verdiğinde ya da halkalı dağıtım, durdurma veya sürdürme işi olduğunda açılıyor.

**Düzeltme**

- Store uygulamaları: x86 paketi olan uygulamalar (Not Defteri, Ekran Alıntısı Aracı, Windows Terminal) katalogda x86 çerçevesi olmadığı için hiç yayınlanamıyordu; artık x64 ve arm64 cihazlar için yayınlanıyor, dışarıda kalan mimari ve nedeni yayın geçmişinde yazıyor.
- Entra ID kullanıcı ya da grup araması Microsoft Graph’ta başarısız olursa artık boş liste dönmüyor; ileti nedeni söylüyor (izin eksik, kimlik doğrulama başarısız ya da Graph hatası) ve olay 5821 yazılıyor.
- Raporu PDF / PNG olarak dışa aktarırken Edge açılır açılmaz kapanırsa (olay 4481) olay artık Edge’in o açılışa ait kendi günlüğünün son satırlarını ve havuzun kullanıcı profilinin yüklü olup olmadığını yazıyor; “Tarayıcıyı sına” aynı bilgiyi gösteriyor.
- Günlük gürültüsü azaldı: olaylardaki rapor adında “{setting:VendorName}” yer tutucusu artık çözülüyor, arka plan görevleri performans günlüğünde kendi beklenen süreleriyle (istek eşiğiyle değil) yavaş sayılıyor, SCCM sütun yedek kipi uyarısı süreç başına bir kez yazılıyor, istemci isteği kesince oturum doğrulayıcı satırı hata değil ayrıntı olarak yazılıyor ve EF Core’un “sıralamasız First” uyarısını veren toplam sorguları düzeltildi.

### English

**Improvements**

- Timestamp servers are now really tested: the check asks every server for a real RFC 3161 timestamp and verifies that the answer belongs to the request and that the timestamp certificate is trusted on this server; on the Certificate page the dot is green (usable), orange (untrusted certificate) or red (unreachable / not RFC 3161) and the reason is shown under the selection, servers are checked four at a time so “Test all” is quick, the default list is now seven trusted servers (DigiCert, Sectigo, GlobalSign, Microsoft, IdenTrust, Entrust) and on upgrade the four addresses that give no timestamp or are closed are removed (a selected one moves to DigiCert) while untrusted old defaults are removed only when the row added by setup is unchanged and not selected.
- When the catalog sync job is turned off, the Catalog sync card on the Scheduling page shows “Off” and the date of the last catalog update, and while the job is off and the catalog is older than 7 days a warning (3307) is written once a day; when an imported settings file would turn the job off, the preview warns about it and event 3308 is written after the import.
- The About page has a “Build source” row with the branch and short commit the installed package was built from (“local” for a local build); the same value is written in the application start event (2401) and the scheduler start event (1309), so two packages carrying the same version number can be told apart.
- Security: Easy2Patch responses no longer carry the X-Powered-By header that reveals the server software, and on Windows Server 2019 and later no Server header either (web.config; setup adds the setting and keeps an explicit choice of yours, the IIS of Windows Server 2016 cannot remove the Server header; there setup also removes the setting from the configuration of the /ConfigMgr helper application, which otherwise answered HTTP 500.19).
- The load at the top of the hour is spread: the job that computes the dashboard patch compliance rows runs at :20 instead of on the hour (on an existing installation the default schedule is moved once, a schedule you chose is not touched) and the report cache warm-up checks the source data versions once at the start of each run, which removes the “source data version check … timed out” warnings at the top of the hour.
- SCCM reports are faster: the summary, product lines, heat map and breakdown sections of the 3rd-party version coverage report open 3–9 times faster, its inventory section about 7 times faster and the software update packages list in SCCM Inventory about 10 times faster; the results are unchanged.
- The ring advance job no longer opens an empty ring turn ticket every 5 minutes when only spread watching is going on: products deployed in the last 14 days are still checked every 5 minutes and their last measurement is written; a ticket opens only when a product exceeds its limit, a measurement fails or there is ring rollout, stop or resume work.

**Fixes**

- Store apps: apps with an x86 package (Notepad, Snipping Tool, Windows Terminal) could not be published at all because the catalog has no x86 framework; they are now published for x64 and arm64 devices, and the publication history names the architecture left out and why.
- When an Entra ID user or group search fails in Microsoft Graph it no longer returns an empty list; the message tells the cause (missing permission, failed authentication or a Graph error) and event 5821 is written.
- When Edge exits right after it started during a PDF / PNG report export (event 4481), the event now carries the last lines of Edge’s own log of that launch and whether the pool’s user profile is loaded; “Test browser” shows the same information.
- Less log noise: the “{setting:VendorName}” placeholder in report names of events is now resolved, background jobs are flagged slow in the performance log by their own expected duration (not by the request threshold), the SCCM column fallback warning is written once per process, the session validator line is written as detail instead of an error when a client cancels a request, and the aggregate queries that raised EF Core’s “First without OrderBy” warning were fixed.

## 4.2.0.1415 (2026-12-28)

### Türkçe

**İyileştirme**

- Intune kısmi eşitleme olayı (3380) artık eksik kalan adımları adıyla ve gerçek nedeniyle yazıyor: kullanıcı ya da grup okuması izin yüzünden eksik kaldıysa beklenen izni (User.Read.All / GroupMember.Read.All) adlandırıyor, yalnız tazelik zamanı yazılamadıysa yanıltıcı “önceki veri korundu” yerine raporların yeni veriyi gösterdiğini söylüyor.
- Güncelleme ya da IIS yeniden başlatması sırasında çalışma zamanı geçen yayın dışı görevler (ör. rapor önbelleği ısıtma) geç de olsa çalıştıysa, en az saatte bir çalışıyorsa ya da katalog eşitlemesiyse artık “Görev çalışması kaçırıldı” uyarısı (3353) yerine işlem gerekmeyen bilgi ayrıntı satırı (1359) yazılıyor; yayın görevinin kaçırılması ve uzun aralıklı bir görevin uzun bir kesintiden sonra hiç çalışmadan atlanması uyarı olarak kalıyor.

**Düzeltme**

- Store uygulamaları: “Hedeften kaldır” ikinci kez istenince artık hata kaydı (5106) yazılmıyor; kaldırması süren ürün pencerede “başka bir işlem sürüyor” gerekçesiyle ayrı listelenir, hepsinin kaldırması zaten sürüyorsa ikinci iş başlamaz ve bildirimden sürmekte olan işin ilerlemesi açılabilir; ürünün hedefte uygulaması kalmadıysa “Kaldırılacak bir şey yok” bilgisi çıkar.
- Yenilikler penceresi kurulu paketi doğru gösteriyor: 4.2.0.1401’den sonraki değişiklikler paket paket ayrıldı (1402–1405 satırları ilk bilinen paket 1406’da), kurulu paket “Yüklü” rozetini alıyor ve paketlenmemiş blok kurulu sürümün başlığıyla gösteriliyor.
- Intune’da zaten silinmiş bir uygulama kaldırılırken (Microsoft Graph 404) artık Intune isteği uyarısı (3822) yazılmıyor; uygulama kaldırılmış sayılıyor.

### English

**Improvements**

- The Intune partial sync event (3380) now names the steps that stayed incomplete and the real cause: when a user or group read was incomplete for lack of a permission it names the expected one (User.Read.All / GroupMember.Read.All), and when only the freshness time could not be written it says the reports show the new data instead of the misleading “the previous data was kept”.
- Non-publish jobs whose run time passed during an update or an IIS restart (for example the report cache warm-up) now write an information detail line that needs no action (1359) instead of the “Job run missed” warning (3353) when they still ran late, run at least hourly or are the catalog sync, while a missed publish job and a longer job skipped without running after a long outage are still warnings.

**Fixes**

- Store apps: asking for “Remove from target” a second time no longer writes a failure record (5106); a product whose removal is running is listed apart in the window as “another job is running on it”, when all of them are already being removed no second job starts and the running job’s progress can be opened from the notification; when the product has no application left on the target an information message “Nothing to remove” is shown.
- The What’s new window shows the installed package correctly: changes after 4.2.0.1401 are split per package (the 1402–1405 lines are in 1406, the first known package), the installed package gets the Installed badge and a block not yet stamped shows the installed version as its title.
- Removing an app that is already deleted in Intune (Microsoft Graph 404) no longer writes an Intune request warning (3822); the app counts as removed.

## 4.2.0.1414 (2026-12-28)

### Türkçe

**Düzeltme**

- Store uygulamaları: aynı veritabanında standart pakete geçilip Store paketine dönülünce açılış artık “There is already an object named ‘t_StoreCatalogApps’” hatasıyla durmuyor; Store paketi, standart pakete geçerken yedeğe taşınan Store şema kayıtlarını açılışta kendisi geri koyuyor ve elle betik çalıştırmak gerekmiyor.

### English

**Fixes**

- Store apps: after a switch to the standard package and back on the same database, startup no longer stops with “There is already an object named ‘t_StoreCatalogApps’”; the Store package puts back the Store schema records moved to a backup for the standard package by itself at startup, so no manual script is needed.

## 4.2.0.1413 (2026-12-27)

### Türkçe

**Yeni**

- Store uygulamaları: uygulama SCCM’de ya da Intune’da zaten varsa yayın bölümü ile Şimdi yayınla ve plan pencereleri, “Varolan dağıtımları koru” / “Varolan atamaları koru” ayarına göre mevcut dağıtım ve atamalara ne olacağını yazıyor; ayar kapalıyken hiç koleksiyon ya da grup seçilmezse hepsinin kaldırılacağı, açıkken seçtiklerinizin eklenmeyeceği sarı uyarıyla gösteriliyor; hedefte henüz olmayan uygulama hedefsiz plana konunca da plandaki sonraki yayınlar için aynı uyarı çıkıyor.
- Acil durdurmadan tek tıkla çıkış: genel ya da ürün acil durdurması artık sürdürme talebi ve onay istemiyor; “Acil durdurmadan çık” penceresi durdurmanın kapattıklarını, bekletilen yeni sürümleri ve kapatılamayan dağıtımları gösterir, “Kapattığım dağıtımları yeniden açayım mı?” diye sorar ve neden ister; “Hayır” denirse dağıtımlar kapalı kalır ve sonra durdurma çubuğundaki “Kapalı bırakılanları şimdi aç” ile açılır.

**İyileştirme**

- Acil durdurma artık tüm dağıtımları kapatır: SCCM’de elle oluşturulan ve kaldırma dağıtımları da devre dışı kalır (cihazlara makine ilkesi yenileme isteği gider), Intune ataması silinmez, “hiçbir cihaza uymayan” filtreyle kapatılır, ürünün güncellemelerinin WSUS onayları “Onaylanmadı”ya alınır (SUP kipinde güncelleştirme grubu dağıtımları kapatılır); çıkışta hepsi aynı ayarlarla geri gelir, “Yalnız halkalar” kapsamı WSUS ve güncelleştirme gruplarına dokunmaz ve giriş penceresi kanallarda ne olacağını kısa satırlarla gösterir.
- Halkadan çıkarılan ürünün durdurma kapsamındaki dağıtımları artık silinmez, kapalı kalır; acil durdurma sırasında bekletilen yeni sürümün ilk halkası çıkıştan sonra kendiliğinden, normal kurallarla gönderilir; Intune uygulama kaydı sihirbazı filtre için DeviceManagementConfiguration.ReadWrite.All iznini ekler.
- SCCM’de emekliye ayrılan uygulamanın dağıtımları artık silinmiyor, tüm ayarlarıyla kapalı olarak konsolda kalıyor ve sürüm “Son N sürümü koru” sınırının dışına düşünce kapalı dağıtımlarıyla birlikte siliniyor.
- Katalog eşitlemesi kartı yüzdenin yanında o anki adımı da gösteriyor (ör. “Güncelleme paketi boyutları okunuyor”) ve yüzde indirme ile aktarım boyunca ilerliyor; eskiden dakikalarca %17’de kalıyordu.
- Katalog güncelse eşitleme katalog paketini indirmeden birkaç saniyede bitiyor; paket yalnız günde bir kez denetim için indiriliyor, tam eşitleme ise her zaman indiriyor.
- Hakkında: “Sürüm · Çevrimiçi” satırı katalog sürümünü değil, yayımlanmış en yeni Easy2Patch sürümünü dört haneli gösteriyor (derleme numarası şimdilik 0) ve çevrimiçi sürümler “Şimdi denetle” düğmesine basmadan güncelleniyor.
- Özelleştirme penceresinin Dönüş kodları bölümü değiştirilmemiş üründe gönderilecek listeyi gösteriyor; varsayılan liste “Varsayılan (Easy2Patch)” etiketiyle görünüyor.

**Düzeltme**

- Store uygulamaları: yeni sürüm yayınlanınca uygulamanın mevcut SCCM dağıtımları ve Intune atamaları artık klasik ürünlerdeki gibi “Varolan dağıtımları koru” / “Varolan atamaları koru” ayarına uyuyor; ayar kapalıyken hepsi kaldırılıp uygulama yalnız seçtiğiniz koleksiyon ya da gruplara gidiyor, açıkken mevcutlar kalıyor ve seçtikleriniz eklenmiyor.
- Store uygulamaları: kurulum, hedef sürüm cihaza kurulunca başarılı sayılıyor; oturumu kapalı ya da uygulamanın eski sürümü hâlâ kayıtlı kullanıcısı olan cihazlar SCCM ve Intune’da artık bu kullanıcılar yüzünden “kurulumdan sonra algılanmadı” hatası vermiyor; bu kullanıcılar yeni sürümü sonraki oturum açışında alıyor ve cihaz Güncel sayılıp bilgisayar listesinde not olarak görünüyor.
- Takvimler arayüz dilinde: rapor süzgecindeki ve zamanlanmış rapordaki takvimlerde ay ve gün adları artık seçilen dilde (Türkçe arayüzde “Kasım 2026”, “Pt Sa Ça …”) ve dil değişince takvim de değişiyor.
- Raporlar: süzgeçteki tarih aralığı takviminde ve zamanlanmış raporun “Sabit tarihler” aralığında günlere yeniden tıklanabiliyor; ilk tıklama başlangıcı, ikincisi bitişi seçer, tek gün seçilip takvim kapatılırsa önceki aralık korunur.
- Yayın penceresi: bu sürümü hedefte zaten yayınlı olduğu için atlanan ürün artık “Atlandı: bu sürüm hedefte zaten yayınlı” diyor, indirmesi süren ürün kendi satırında görünüyor ve ürün satırları ile sayaçlar yarım dakika beklemeden birkaç saniyede güncelleniyor.
- SCCM: process çakışmasını yalnız Easy2Patch yönetirken uygulamanın Kurulum davranışı sekmesine artık katalogdaki process adı yazılmıyor (eskiden Software Center da uygulamayı kapatmaya çalışabiliyordu); önceki sürümle yayınlanmış uygulamada liste “Yeniden gönder (üzerine yaz)” ile boşalır.
- Katalog eşitlemesi her zaman yayımlanmış en yeni kataloğu alıyor; yeni katalog yayımlandıktan hemen sonra yapılan eşitleme artık birkaç dakika önce indirilmiş eski kopyayı kurmuyor.
- SCCM’de “Varolan dağıtımları koru” kapalıyken üzerine yazılan uygulamanın mevcut dağıtımları artık gerçekten kaldırılıyor (önceden kaldırma isteği hiçbir dağıtımı silmeden başarılı dönüyordu) ve uygulama listesinde dağıtım seçmeden yapılan dağıtım silme de aynı nedenle düzeldi.
- SCCM ve Intune’da uygulamanın üzerine yazıldığı her yayında (yeni sürüm, Tekrar gönder, özelleştirme ya da imza değişikliği; elle ya da plan) mevcut dağıtımlara yalnız “Varolan dağıtımları koru” karar veriyor: açıkken mevcut dağıtımlar kalıyor ve hedef koleksiyonlar eklenmiyor; kapalıyken hepsi kaldırılıyor, otomatik dağıtım açıksa uygulama yalnız hedef koleksiyonlara yeniden dağıtılıyor, kapalıysa dağıtımsız kalıyor.
- SCCM’de “Eskisini emekliye ayır, yeni SCCM uygulaması oluştur” kipinde “Eski sürümün dağıtımlarını yeni sürüme kopyala” açıkken önceki sürümün dağıtımları yeni sürüme kopyalanıyor ve hedef koleksiyonlar eklenmiyor; kapalıyken yeni sürüm otomatik dağıtım açıksa yalnız hedef koleksiyonlara dağıtılıyor, kapalıysa dağıtımsız kalıyor.
- “Tekrar gönder” onay penceresi her ürün için mevcut dağıtımların korunacağını, kaldırılıp hedeflere yeniden dağıtılacağını ya da kaldırılıp dağıtımsız kalacağını yazıyor.
- SCCM ve Intune’a gönderilen uygulamalarda dönüş kodları özelleştirilmemiş ürüne Easy2Patch varsayılanı yazılıyor: 0, 1707, 3010 ve 1641 yeniden başlatma istemeyen başarı (SCCM’de katalog kodları bunlarla birlikte gidiyor); özelleştirilmiş liste olduğu gibi gönderiliyor, silinen kod silinmiş kalıyor; 1618 ve 1602 her durumda hızlı yeniden deneme.
- WSUS’a gönderilen güncellemelerde DT Tool’un kurulu ürünü bulmak için kullandığı SQL görünen ad ve sürüm eşlemeleri yeniden dolduruluyor.

### English

**New**

- Store apps: when the app is already in SCCM or Intune, the publish section and the Publish now and plan windows say what happens to its existing deployments and assignments under the “Keep existing deployments” / “Keep existing assignments” setting; a yellow warning shows when, with the setting off and no collection or group chosen, they will all be removed, or when, with it on, your choice will not be added; the same warning shows for the plan’s later publications when an app not yet on the target is planned without a collection or group.
- One-click exit from an emergency stop: a general or product emergency stop no longer needs a resume request and approval; the “Exit emergency stop” dialog shows what the stop turned off, the new versions on hold and the deployments that could not be turned off, asks “Should I turn the deployments I turned off back on?” and needs a reason; on “No” the deployments stay off and are turned on later with “Turn kept deployments on now” in the stop bar.

**Improvements**

- An emergency stop now turns off all deployments: manual and uninstall deployments in SCCM are disabled too (devices get a machine policy refresh request), an Intune assignment is not deleted but turned off with a “no device” filter, and the WSUS approvals of the product updates are set to “Not approved” (in SUP mode the software update group deployments are disabled); on exit everything comes back with the same settings, the “Rings only” scope does not touch WSUS or update groups and the entry dialog shows in short lines what happens on each channel.
- The deployments of a product removed from its ring that were turned off by a stop are no longer deleted and stay off; the first ring of a new version held during an emergency stop is sent automatically under the normal rules after the exit; the Intune app registration wizard adds the DeviceManagementConfiguration.ReadWrite.All permission for the filter.
- When an SCCM application is retired, its deployments are no longer deleted but kept disabled with all their settings, and the version is deleted together with them once it falls outside “Keep last N versions”.
- The catalog sync card shows the current step next to the percent (e.g. “Reading the update package sizes”) and the percent moves through the download and import; before, it stayed at 17% for minutes.
- When the catalog is up to date the sync finishes in a few seconds without downloading the catalog package; the package is downloaded only once a day for a check, and a full sync still always downloads it.
- About: “Version · Online” shows the latest published Easy2Patch version with four parts (build number 0 for now) instead of the catalog version, and the online versions are refreshed without pressing “Check now”.
- The customization window’s Return codes section shows the list that will be sent for an unchanged product; the default list carries the “Default (Easy2Patch)” label.

**Fixes**

- Store apps: when a new version is published, the existing SCCM deployments and Intune assignments of the app now follow the “Keep existing deployments” / “Keep existing assignments” setting as for classic products; with the setting off they are all removed and the app goes only to the collections or groups you chose, with it on the existing ones stay and your choice is not added.
- Store apps: an install now counts as successful once the target version is on the device; devices with a signed-out user or a user who still has the old version registered no longer report “not detected after installation” in SCCM and Intune because of those users; they get the new version at their next sign-in, and the device counts as Current with a note in the computer list.
- Calendars in the interface language: the calendars of the report filters and of scheduled reports now show month and weekday names in the chosen language (“Kasım 2026”, “Pt Sa Ça …” in the Turkish interface) and change with the language.
- Reports: days can be clicked again in the date range calendar of the filters and in the “Fixed dates” range of a scheduled report; the first click picks the start, the second the end, and closing the calendar after one day keeps the previous range.
- Publish window: a product skipped because this version is already published on the target now says “Skipped: this version is already published on the target”, the product being downloaded shows on its own row, and the rows and counters update within a few seconds instead of half a minute.
- SCCM: when only Easy2Patch handles process conflicts, the catalog process name is no longer written to the application’s Install Behavior tab (before, Software Center could also try to close the application); for an application published with an earlier version, “Resend (overwrite)” clears the list.
- Catalog sync always takes the latest published catalog; a sync right after a new catalog is published no longer installs the older copy downloaded a few minutes earlier.
- On SCCM, with “Keep existing deployments” off the existing deployments of an overwritten application are now actually removed (the removal request used to report success without deleting any deployment), and deleting deployments from the application list without picking individual deployments is fixed for the same reason.
- On SCCM and Intune, every publish that overwrites the application (new version, Resend, customization or signing change; manual or plan) now leaves the existing deployments to “Keep existing deployments” alone: when on, existing deployments stay and the target collections are not added; when off, all are removed and the application is deployed again only to the target collections with auto-deploy on, or left without a deployment with it off.
- On SCCM in “Retire the old one, create a new SCCM application” mode, with “Copy deployments of the old version to the new version” on the previous version’s deployments are copied and the target collections are not added; with it off the new version is deployed only to the target collections with auto-deploy on, or left without a deployment with it off.
- The “Resend” confirmation now says for each product whether the existing deployments are kept, removed and deployed again to the targets, or removed and left without a deployment.
- Applications sent to SCCM and Intune whose return codes are not customized now get the Easy2Patch default: 0, 1707, 3010 and 1641 as success with no restart (on SCCM the catalog codes go along with them); a customized list is sent as is and a deleted code stays deleted; 1618 and 1602 are always fast retry.
- Updates sent to WSUS again carry the SQL display name and version mappings DT Tool uses to find the installed product.

## 4.2.0.1412 (2026-12-23)

### Türkçe

**Yeni**

- Store Uygulamaları listesi ve ayrıntı paneli her ürün hattının Güncel, Eski, Yok ve Bilinmiyor cihaz sayılarını SCCM donanım envanterinden ve Intune algılanan uygulamalarından ayrı ayrı, veri zamanıyla gösteriyor; sayıya tıklayınca o bilgisayarlar listeleniyor.
- Store uygulamalarının ekrandan başlatılan yayını SCCM ve Intune yayınları gibi izleniyor: toplu “Şimdi yayınla” seçili uygulamaları tek işte sırayla yayınlıyor ve ilerleme penceresini gösteriyor, yayın üst çubukta görünüyor ve bildirimdeki “İlerlemeyi aç” ilerleme penceresini açıyor.
- Store uygulamaları SCCM ve Intune listelerindeki gibi satır menüsünden ve toplu seçimden hedeften kaldırılabiliyor: aynı kaldırma penceresi açılıyor, görev dizisinin kullandığı SCCM uygulaması silinmiyor, istenirse ürün plandan da çıkarılıyor ve kaldırılan yöntem listede yayınlanmamış görünüyor.

**İyileştirme**

- Store Uygulamaları listesinde SCCM ve Intune sütunlarının yerini tek Hedef sütunu aldı: her hedef ve yöntem (Uygulama, Güncelleme) için durum, sürüm, zaman ve plan işareti bir satırda görünüyor, sütun sıralanıp hedef ve duruma göre süzülebiliyor.
- Store Uygulamaları sayfasındaki zamanlanmış yayın şeritleri kaldırıldı; kanal planı SCCM ve Intune sayfalarındaki şeritten yönetiliyor, planlı uygulamanın sonraki çalışması Plan sütununda görünmeye devam ediyor.

**Düzeltme**

- Store uygulamalarının toplu yayını bir uygulamanın hattını ancak sırası gelince ayırıyor: o anda hattında başka bir yayın ya da kaldırma sürüyorsa uygulama nedeniyle atlanıyor ve yayın sıradakiyle sürüyor; “Yayın kilitlerini kaldır” Store yayınını da durduruyor, o anda yayınlanan uygulama bitiyor, kalanlar durduruldu oluyor ve bakım ekranı Store yayını durdurulan kanalları bildiriyor.
- Store listesi, hedeften kaldırma ya da yayın bitince kendiliğinden yenileniyor; hiçbir uygulaması başlamayan toplu yayın uygulamaları nedenleriyle bir kez listeliyor ve denetim kaydına başlatılamadı diye yazılıyor; hedeften kaldırmanın denetim kaydı da istenen sayıyı değil, başlayan ve atlanan ürünleri ayrı yazıyor.
- Store yayını ve hedeften kaldırma, gittiği kanalın listesini görme izni yoksa başlamıyor ve bunu söylüyor; ilerleme penceresi okuyamadığı bir yayını süresiz beklemiyor.
- Intune’dan ya da SCCM’den silinen Store uygulaması SIEM satırında kimliğiyle değil görünen adıyla yazılıyor; hedeften kaldırılan SCCM uygulamasının içerik klasörü hattın sonraki yayınında siliniyor.
- Store ürün ayrıntısının yayın geçmişindeki etiket artık neyi gösterdiğini yazıyor: yalnız “Dokunma” yerine “Uygulama açıkken: Dokunma” görünüyor.
- Store Uygulamaları listesindeki Hat süzgeci ve sütunu artık uygulamanın gerçekten çalıştığı hattı kullanıyor: katalogda hattı yazmayan uygulama en düşük OS sürümü Windows 11 ise yalnız Windows 11’de, değilse “Windows 10 ve 11” olarak iki hatta da listeleniyor.

### English

**New**

- The Store apps list and the detail panel now show the Current, Old, Missing and Unknown device counts of each product line from SCCM hardware inventory and Intune detected apps separately, with the time of the data; clicking a number lists those computers.
- A Store app publication started from the screen is now followed like SCCM and Intune publications: bulk “Publish now” publishes the selected apps one after the other in one job and shows the progress window, the publication appears in the top bar, and “Open progress” in the notification opens the progress window.
- Store apps can now be removed from the target from the row menu and a bulk selection, as on the SCCM and Intune lists: the same remove window opens, an SCCM application used by a task sequence is not deleted, the product can be taken out of the plan too, and the removed method shows as not published in the list.

**Improvements**

- In the Store apps list one Target column replaces the SCCM and Intune columns: status, version, time and the in-plan mark show on one line for each target and method (Application, Update), and the column can be sorted and filtered by target and status.
- The scheduled publish strips were removed from the Store apps page; the channel plan is managed from the strip on the SCCM and Intune pages, and the next run of an app in plan still shows in the Plan column.

**Fixes**

- A bulk Store publication now takes the line of an app only when its turn comes: when another publication or removal runs on that line then, the app is skipped with its reason and the publication goes on with the next one; “Unlock publish jobs” stops Store publications too, the app being published finishes, the rest are marked stopped and the maintenance page names the channels whose Store publication was stopped.
- The Store list now refreshes by itself when a removal from the target or a publication ends; a bulk publication that starts none of its apps lists each app once with its reason and is written to the audit log as not started; the audit line of a removal from the target also writes the started and the skipped apps separately instead of the requested count.
- A Store publication or removal from the target no longer starts without permission to view the list of the channel it goes to and says so; the progress window no longer waits forever on a publication it cannot read.
- A Store app deleted from Intune or SCCM is written to the SIEM line with its display name instead of its id; the content folder of an SCCM application removed from the target is deleted at the next publication of its line.
- The label in the publication history of the Store product detail now says what it shows: “When the app is open: Don’t touch” instead of just “Don’t touch”.
- The Line filter and column of the Store apps list now use the line an app really runs on: an app without a line in the catalog is listed only under Windows 11 when its minimum OS is Windows 11, otherwise under both lines as “Windows 10 and 11”.

## 4.2.0.1411 (2026-12-22)

### Türkçe

**İyileştirme**

- Beklenmeyen yayılım izlemesi artık yalnız halkaya alınmış ürünlerde çalışır: halkasız bir ürünün gönderimi 14 gün izlenmez, bu yüzden ürün 5 dakikalık halka turuna girmez ve Easy2Patch bu dağıtımı kendiliğinden askıya almaz; güncellemeden sonraki ilk halka turu açık halkasız izlemeleri kapatır; halkadan çıkarılan ürünün izlemesi de kapanır.
- Store uygulamaları sayfası SCCM listesiyle aynı bileşenlere geçti: durum kartında hedef bağlantıları, her hedef kanal için zamanlanmış yayın şeridi, Planda / Elle / Yayınlandı / Başarısız kutuları, SCCM ve Intune yayın durumu sütunları, satır menüsünden ve toplu seçimden plana ekleme, plandan çıkarma ve şimdi yayınlama.

**Düzeltme**

- Sistemin 5 dakikada bir çalışan halka turu artık üst çubukta çalışan yayın olarak görünmüyor ve bitince “İzlediğiniz iş tamamlandı · N ürün atlandı” bildirimi göstermiyor; tur bitince halka ve ürün verileri yine sessizce yenilenir; kullanıcıların ve zamanlanmış yayınların koşuları eskisi gibi görünür ve bildirilir.

### English

**Improvements**

- Unexpected spread watch now runs only for products assigned to a ring: a ringless product’s deployment is no longer watched for 14 days, so the product no longer enters the 5-minute ring turn and Easy2Patch does not suspend that deployment by itself; the first ring turn after the update closes the open ringless watches; the watch of a product removed from its ring closes too.
- The Store apps page now uses the same components as the SCCM list: target connections on the status card, a scheduled publish strip for each target channel, In plan / Manual / Published / Failed boxes, SCCM and Intune publish status columns, and add to plan, remove from plan and publish now from the row menu and from a bulk selection.

**Fixes**

- The system’s ring turn that runs every 5 minutes no longer shows in the top bar as a running publish and no longer ends with an “A run you followed has finished · N skipped” notification; when it ends, the ring and product data still refresh quietly; runs of users and scheduled publishes show and are announced as before.

## 4.2.0.1410 (2026-12-22)

### Türkçe

**Yeni**

- Özel uygulama sihirbazında URL’den indir kaynağına İndir ve bilgileri oku düğmesi eklendi: sunucu dosyayı uygulamanın proxy ayarıyla indirir, ilerlemeyi gösterir (İptal ile durdurulur), dosya yükleme ve ağ yolunda olduğu gibi ad, sürüm, üretici, ürün kodu ve simgeyi okuyup alanları doldurur, SHA-256 girildiyse dosyayı onunla karşılaştırır; kayıtta aynı dosya yeniden indirilmez ve kaynak URL olarak kalır, adres ya da SHA-256 değişirse veya sihirbaz kaydedilmeden kapanırsa indirilen dosya silinir.
- Intune Uygulamaları ve Intune Güncellemeleri artık Intune’da bu ürüne ait olabilecek takipsiz bir uygulama varken kopya oluşturmuyor: ürün Eşleşme bekliyor durumuna geçer (hata sayılmaz), yayın biletinde “Atlandı” görünür ve Eşleşme adayları penceresinden verilen karardan sonra yayın devam eder; durum süzgecinde ve panoda da Eşleşme bekliyor görünür.
- Intune Uygulamaları ve Intune Güncellemeleri için Easy2Patch 3 Intune takip dosyasını içe aktar düğmesi (Bakım ve Eşleşme adayları pencerelerinde): intuneTrackingFile.json önce önizlenir, onaylayınca Easy2Patch 3’ün Intune’da açtığı uygulamalar ürünlere bağlanır; atamalara dokunulmaz.

**İyileştirme**

- Store uygulamaları SCCM’e ve Intune’a artık kısa adla gidiyor: “Paint 11.2410.24.0 (Windows 11) (MSIXBUNDLE)” yerine “Paint (Win11)” görünür; daha önce uzun adla yayınlanmış uygulamalar bir sonraki yayında bu adı alır.

### English

**New**

- The custom application wizard now has a Download and read details button for the Download from URL source: the server downloads the file through the application’s proxy setting, shows the progress (stop it with Cancel), reads the name, version, vendor, product code and icon and fills the fields as with a file upload or a network path, and compares the file with the SHA-256 if one is entered; saving reuses the same file without downloading it again and the source stays a URL, and the downloaded file is deleted if the address or SHA-256 changes or the wizard is closed without saving.
- Intune Applications and Intune Updates no longer create a duplicate when Intune has an untracked application that may belong to the product: the product moves to Awaiting match (not counted as a failure), the publish ticket shows “Skipped”, and publishing continues after you decide in the Matching candidates window; Awaiting match also appears in the status filter and on the dashboard.
- Intune Applications and Intune Updates have an Import Easy2Patch 3 Intune tracking file button (in the Maintenance and Matching candidates windows): intuneTrackingFile.json is previewed first, and once you confirm, the apps Easy2Patch 3 created in Intune are linked to their products; assignments are not touched.

**Improvements**

- Store apps are now sent to SCCM and Intune with a short name: “Paint (Win11)” instead of “Paint 11.2410.24.0 (Windows 11) (MSIXBUNDLE)”; apps published earlier with the long name get it with their next publication.

## 4.2.0.1409 (2026-12-21)

### Türkçe

**Yeni**

- Intune Uygulamaları ve Intune Güncellemeleri sayfalarında da SCCM’deki gibi Eşitle düğmesi ve Eşleşme adayları penceresi var; Intune’da henüz bağlanmamış uygulamalar ürünlere bağlanabilir ve atamalar korunur.
- Store uygulamalarının logosu listede ve ürün ayrıntısında görünüyor; logo Intune’a ve SCCM’e gönderilen uygulamaya da ekleniyor.
- Store uygulamalarının günlükleri artık ayrı Easy2Patch.Store.log dosyasında (servis için Easy2Patch.Worker.Store.log); Store yayını SCCM’e ya da Intune’a gitse de satırları bu dosyada kalıyor ve Günlük ayarlarında bu dosya için ayrı seviye ve dil seçilebiliyor.

**İyileştirme**

- Intune paketleri Azure depolamaya artık dört parça birden yükleniyor; büyük paketlerin (örneğin 900 MB’lık Store uygulaması) yüklenmesi belirgin şekilde kısalıyor.
- Store Uygulamaları ekranı SCCM ve Intune uygulama listeleriyle aynı düzende: durum kartı, tıklanınca listeyi süzen özet kutuları, arama ve süzgeçlerle aynı kartta sıralanabilir ve sayfalı tablo, aynı biçimde ürün ayrıntısı paneli.

**Düzeltme**

- Store uygulamasının SCCM’e gönderimi artık “Global condition could not be written” hatasıyla durmuyor; gereksinim kuralının genel koşulu SCCM’in kabul ettiği biçimde yazılıyor (aynı düzeltme ürünlerin SCCM Güncelleme seçeneği için de geçerli).
- Özel uygulama silme artık sunucu hatası (500) vermiyor; uygulama ve bağlı kayıtları silinemezse işlem başarılı sayılmıyor.
- Dağıtım penceresinde ürünlerin kendi eylemi okunamadığında gönderim artık açık bir “Kur” eylemi taşımıyor; her ürün kendi eylemiyle (örneğin Kaldır) gönderiliyor.

### English

**New**

- The Intune Applications and Intune Updates pages now have the Sync button and the Matching candidates window like SCCM; Intune apps that are not linked yet can be linked to products, and their assignments are kept.
- The Store apps’ logo shows in the list and in the product detail; it is also added to the application sent to Intune and SCCM.
- Store app logs now have their own Easy2Patch.Store.log file (Easy2Patch.Worker.Store.log for the service); the lines stay in this file even when a Store publication goes to SCCM or Intune, and the Log settings let you choose a separate level and language for it.

**Improvements**

- Intune packages are now uploaded to Azure storage four blocks at a time; uploading large packages (for example a 900 MB Store app) takes noticeably less time.
- The Store apps screen now has the same layout as the SCCM and Intune application lists: a status card, summary boxes that filter the list when clicked, a sortable and paged table in one card with the search and filters, and the same product detail panel.

**Fixes**

- Sending a Store app to SCCM no longer stops with “Global condition could not be written”; the global condition of the requirement rule is now written in the format SCCM accepts (the same fix applies to the products’ SCCM Update option).
- Deleting a custom application no longer returns a server error (500); if the application and its linked records cannot be deleted, the operation is not reported as successful.
- When the products’ own action cannot be read in the deploy dialog, the send no longer carries an explicit “Install” action; every product is sent with its own action (for example Uninstall).

## 4.2.0.1408 (2026-12-21)

### Türkçe

**Yeni**

- Store Uygulamaları: ürün ayrıntısındaki “Uygulama açıkken” ayarı, güncelleme sırasında kullanıcının açık uygulamasına dokunulmayacağını, uygulama kapanınca güncelleneceğini, uygulamanın kapatılacağını ya da kullanıcıya sorulacağını seçtiriyor; seçim bir sonraki yayında geçerli oluyor ve yayın geçmişinde görünüyor.
- CVE ve KEV tabanlı otomatik yayın artık Store (MSIX) uygulamalarını da kapsıyor: bu uygulamalar CVE ayrıntısında, önizlemede ve koşu raporunda “Store” işaretiyle görünüyor, cihaz sayısı “—” yazıyor ve WSUS’ta Store yöntemi olmadığı raporda belirtiliyor; kural yalnız uygulamanın kullandığı Store yöntemlerine dokunuyor, Kullanılabilir hedefi Zorunlu’ya yükseltmiyor ve Store yayınının son tarihi olmadığından seçilen son tarihi uygulamıyor.
- Store Uygulamaları: ürün ayrıntısındaki “Plana ekle” ile SCCM ve Intune’da Kur ya da Güncelle yöntemi plana alınıyor, plan tablosu dört yöntemin durumunu gösteriyor ve Store kataloğu artık katalog eşitlemesiyle birlikte indiriliyor.

**Düzeltme**

- Beklenmeyen yayılım koruması: halkasız Intune gönderiminin izlemesi artık yalnız gönderildiği grupların üyelerini sayıyor; uygulamaya portaldan eklenen başka atamalar yanlış askıya almaya yol açmıyor, sonradan büyüyen grup görülüyor ve her gönderim kendi izlemesini alıyor; Intune halka ataması Graph’ta geç görünse de halkanın izlemesi başlıyor.
- Etki önizlemesi: SCCM kullanıcı koleksiyonları artık 0 cihaz sayılmıyor; cihazlar kullanıcıların birincil cihazlarından sayılıyor, sayılamayan koleksiyonda etki “hesaplanamadı” olup onaya düşüyor.
- Store Uygulamaları: klasik kataloğu imzalayan sertifika Windows’un güvendiği bir köke bağlı olmadığında Store kataloğu hiç kabul edilmiyordu; artık o sertifikanın kendisi kaydediliyor, aynı sertifikayla imzalanmış Store kataloğu kabul ediliyor ve başarısız denemenin nedeni durum kartının altında “Son denemenin ayrıntısı” satırında görünüyor.

### English

**New**

- Store apps: the “When the app is open” setting in the product detail lets you choose whether an app a user has open is left alone, updated when it closes, closed, or the user is asked while it updates; the choice takes effect with the next publication and shows in the publication history.
- CVE and KEV based automatic publishing now covers Store (MSIX) apps too: they appear with a “Store” marker in the CVE detail, the preview and the run report, their device count shows “—”, and the report says that WSUS has no Store method; the rule only touches the Store methods the app already uses, never raises an Available target to Required, and does not apply a chosen deadline because a Store publication has none.
- Store apps: “Add to plan” in the product detail puts the Install or Update method on SCCM and Intune in the plan, a plan table shows the state of the four methods, and the Store catalog is now downloaded with the catalog sync.

**Fixes**

- Unexpected-spread protection: the watch of a ringless Intune send now counts only the members of the groups it was sent to; other assignments added to the app in the portal no longer cause a false suspension, a group that grows later is seen and every send gets its own watch; a ring’s watch starts even when its Intune assignment shows up late in Graph.
- Impact preview: SCCM user collections are no longer counted as 0 devices; devices are counted from the users’ primary devices, and a collection that cannot be counted makes the impact “could not be calculated” and goes to approval.
- Store apps: the Store catalog was never accepted when the certificate that signs the classic catalog does not chain to a root Windows trusts; that certificate itself is now recorded, a Store catalog signed with the same certificate is accepted, and the reason of a failed attempt appears under the status card as “Details of the last attempt”.

## 4.2.0.1407 (2026-12-18)

### Türkçe

**Yeni**

- Haftalık Özet: kartlar artık süzgeç; karta basınca güncelleme listesi ona göre süzülür, birkaç kart birlikte seçilebilir ve iki yeni kart eklendi (“Planda veya yayında”, “Kurulu, planda değil”).

### English

**New**

- Weekly Summary: the cards are now filters; pressing a card filters the update list, several cards can be selected together, and two cards were added (“Planned or published”, “Installed, not planned”).

## 4.2.0.1406 (2026-12-18)

### Türkçe

**Yeni**

- Yazılım Yönetimi › Store Uygulamaları: Microsoft Store (MSIX/AppX) uygulamaları (Hesap Makinesi, Paint, Not Defteri, Ekran Alıntısı Aracı vb.) ayrı Store kataloğundan Windows 10 / Windows 11 hattına göre listeleniyor; sürüm, çerçeveler ve Microsoft’un bildirdiği CVE’ler (düzeltildiği sürüm, KEV) görünüyor; uygulama Intune’a Win32 uygulaması ya da SCCM’e uygulama olarak yayınlanabiliyor (“Yalnız kurulu cihazları güncelle” ya da “Kur ve güncel tut”, isteğe bağlı grup ataması / koleksiyon dağıtımı); cihaz Store’a bağlanmadan, Store kapalı ve vekil arkasındaki ortamlarda da güncelleniyor; liste ve SCCM’e yayın Advanced, Enterprise ve Demo lisansında; Intune’a yayın Enterprise ve Demo’da.
- Ürün detayında ve Özel ayarlar penceresinin Bağlantılar kartında paketin katalogdaki özetleri görünüyor: SHA-1 (onaltılık ve Base64), SHA-256 ve boyut, kopyalama düğmeleriyle; yeni “İndirme adresinden canlı denetle” düğmesi dosyayı üreticinin adresinden vekil üzerinden okuyup (diske yazmadan) katalogla karşılaştırıyor: Tutuyor / Tutmuyor / İndirilemedi / Katalogda özet yok; ilerleme, iptal ve “Destek için kopyala” da var.
- CVE tabanlı otomatik yayında artık her kanal için CVE ve KEV’e ayrı dağıtım hedefi seçilebiliyor (SCCM’de koleksiyon, WSUS’ta bilgisayar grubu, Intune’da Entra ID grubu; SCCM ve Intune’da amaç ve son tarih de seçilir, WSUS’ta son tarih onay son tarihidir); bir ürün hem CVE hem KEV ayarına uyuyorsa her hedef kendi ayarıyla gider, iki ayarda da olan hedefte amaç ile son tarihte sıkı olan kazanır, önizleme her aday için hangi ayarın uygulanacağını gösterir, eski Intune atama bloğu kalktı ve kayıtlı değerleri yeni Intune bölümlerine aktarılır; halkayla yönetilen ürünler halka akışında kalır, açık KEV ya da CVSS 9 ve üzeri varsa çalıştırma raporu uyarır ve “Bu sürümü halkadan çıkar ve acil dağıt” düğmesi iki onaylı kural dışı talebi açar.
- Panodaki 3. parti yama uyumu kartında SCCM için “Katalog dışı” sayısına tıklayınca, bu kurulumları uygulama bazında (yayıncı, neden, cihaz sayısı, kurulu sürümler) listeleyen yeni “Katalog Dışı Uygulamalar” raporu açılır ve liste Excel’e tam olarak aktarılabilir.
- Entra ID kaydı penceresine “Intune bağlantısından al” eklendi: Intune bağlantısı tanımlıysa Tenant ID ve Client ID oradan doldurulur, gizli anahtar sunucuda kalır ve tarayıcıya hiç gelmez.
- Disk alanı düşük / dolu sınırları (varsayılan 10 / 2 GB) ve geçici klasör üst sınırı (50 GB) artık Ayarlar › Genel’den değiştirilebilir ve bunlar için hazır e-posta / Teams uyarı kuralları eklenebilir.
- Dağıtım kayıtlarında her satır artık ürünün eski sürümü kurulu cihaz sayısını gösterir; sayıya tıklayınca cihaz listesi açılır, sütun sıralanabilir ve CSV dışa aktarmaya girer.
- Easy2Patch 3 uygulaması eşleşmeyi beklerken ürün başarısız sayılmaz: ürün satırında sarı “Eşleşme bekliyor” rozeti görünür, tıklayınca Eşleşme adayları penceresi açılır ve liste buna göre süzülür.

**İyileştirme**

- Process Çakışması ayarı kaydedilince, yeni ayarın mevcut uygulamalara ancak “Yeniden gönder” ile ulaşacağını söyleyen bilgi gösteriliyor.
- Hedefte ters eylemli dağıtım varken gönderilen kaldırma (ya da kurma) artık atlanmıyor: seçilen eylem uygulanıyor; koleksiyondaki kurma dağıtımı kaldırılıp yerine kaldırma dağıtımı açılıyor (Intune’da atama değiştiriliyor), ürün satırı “Kaldırma dağıtıldı” oluyor; pencere değiştirilecek hedefleri adlarıyla yazıyor, soru sorulmuyor; zamanlanmış yayın ve halkalar da aynı kuralla çalışıyor; değişen hedefler Kayıtlar’da 1203 ile yazılıyor, ters dağıtım kaldırılamazsa o hedef başarısız oluyor.
- Yayın kayıtlarında WSUS'un ön koşul reddi (eksik mimari algılayıcısı ya da yayımlanmamış bağımlı paket) artık nedeni ve yapılacak işle gösteriliyor; denetim kaydı da nedeni yazıyor ve yayın, eksik ön koşulu WSUS'a göndermeden önce fark ediyor.
- Panodaki skor kartlarında “Yetersiz veri” yazan çubuk ya da rozetin üzerine gelince hangi ölçütlerin neden okunamadığı gösteriliyor, kırpılan “Yetersiz veri” yazısı da tam görünüyor; Skor sayfasının Genel sekmesine de skorun ihtiyaç duyduğu işleri, envanterleri ve okumaları ve hangisinin eksik olduğunu listeleyen “Veri hazırlığı” kartı eklendi.
- Üçüncü parti yama uyumu kartı envanter boşken artık nedenini söylüyor (iş kapalı, hiç çalışmadı, başarısız oldu, çalışıyor ya da çalıştı ama satır yazmadı) ve işler ekranına bağlantı veriyor.
- Intune raporundaki “Easy2Patch kapsamında olmayan ürünler” tablosu artık ilk 30 ürünle sınırlı değildir; tüm ürünler cihaz sayısına göre listelenir.
- Process listesi boş olan ürünlerde kurulum, onarım ve kaldırma öncesinde ürünün kendi klasöründen çalışan açık programlar fark edilir ve process çakışması ayarındaki davranış uygulanır; ürünü kullanan başka programlar (örneğin eklentisini yüklemiş Explorer) kullanıcı penceresinde “kapatılmayacak” diye ayrıca gösterilir ve hiçbir zaman kapatılmaz.
- Özel uygulama sihirbazında EXE kaldırma komutunda sessiz çalıştırma anahtarı yoksa alanın altında uyarı ve kaldırıcı türüne göre önerilen anahtarlar gösterilir.
- Kayıtlar › Yayın ayrıntısı artık takipsiz kalan SCCM uygulaması sayısını, zaman aşımına uğrayan işlemleri ve koşunun “Yayın kilitlerini kaldır” ile durdurulduğunu gösterir; takip kaydı hataları (olay 5121) için ayrı bağlantı ve SCCM için destek kontrol listesi bağlantısı var.
- Yayın kaydı ayrıntısındaki “Ne oldu?” cümlesi ilk başarısız ürünün adını ve nedenini yazar; ilgili kayıtlarda yayın hatalarına doğrudan bağlantı var ve “SCCM paketi bulunamadı” iletisi artık kimlik numarası yerine ürün adı ve sürümüyle anlaşılır yazılır.
- Bakım sayfasındaki dosya temizleme kartları silinecek boyutu sunucudan kesin değer olarak gösterir ve işlem bitince sunucunun ölçtüğü gerçek boşalan alanı yazar; değer hesaplanamazsa yaklaşık değer gösterilir.
- Ürün menüsündeki “Hedefteki nesne” grubu ve ürün panelindeki dağıtım kaldırma düğmesi, hedefte nesne yokken gizlenmek yerine pasif görünür ve nedenini yazar.
- Process çakışması ayar ekranındaki önizleme kanal başına gerçek düğme adlarını (“Uygulamaları kapat”, “Ertele”) gösterir.
- Bekleme nedeni artık halka şeridinde, ürün satırının Halka hücresinde ve ürün panelinde de görünür; yeni sürüm henüz yayınlanmadıysa ipucu bunu söyler.
- Kurulu, Gerekli ve Eski sürüm yüklü sütunları cihaz kapsamı hiç hesaplanmamışsa ilk açılışta kendiliğinden hesaplanır; sayılar sağa hizalıdır, sıfır değeri sade ve bağlantısız görünür.
- SCCM uygulama yayını için SCCM veritabanı bağlantısı artık ön koşuldur: Ayarlar › Bağlantı Ayarları › Veritabanı sayfasında tanımlı değilse yayın tek ve açık bir hatayla başlamaz (bu bağlantısı olmayan mevcut kurulumlarda yükseltmeden sonra tanımlayın; Güncellemeler (WSUS), Intune ve Yalnız dağıt etkilenmez).
- “Hedeften kaldır” seçilen ürün açık bir halka koşusundaysa onay penceresi bunu söyler; onaylanırsa koşu “İptal edildi” olarak kapanır, ürünün halka ataması korunur.
- Bakım sayfasında dosya temizleyen işlemler hangi veriyi, hangi klasörde, ne kadar yer kapladığını ve tahmini kazancı gösterir; Disk kullanımındaki “Geçici dosyaları temizle” doğrudan ilgili işleme götürür.
- Kayıtlar ekranında “Aktör” yerine “Kullanıcı”, “İstemci” yerine “Tarayıcı” (arka plan işlerinde “Sistem bileşeni”) yazar.
- Özel uygulama silinirken açık bir halka koşusu varsa onay penceresi bunu söyler; onaylanırsa koşu iptal edilir ve uygulamanın halka ataması kapatılır.
- Yayın, dağıtım ve kaldırma kayıtları artık ürün adını, sürümünü, kanalı, hedefi ve sonucu (yayınlandı, zaten yayınlıydı, başarısız) yazar; kayıt ayrıntısında ürün ürün sonuç listesi vardır.
- SIEM / Syslog satırları kısa ve tek başına anlaşılır tutulur; ham hata metni yerine neden yazılır ve satır alıcının sınırını aşmaz.

**Düzeltme**

- Intune yayını: Intune yeni içerik sürümünü yürürlüğe almazsa yayın artık başarılı değil, nedeniyle birlikte başarısız görünüyor.
- Yeniden dağıt penceresi her açılışta ürünün güncel varsayılan eylemiyle açılıyor; önceki dağıtımda seçilen “Kaldır” artık sonraki açılışta kalmıyor; “Eylemi ürüne kaydet” kutusu varsayılan olarak işaretsiz.
- Lisans kaydında lisans sunucusunun hatası artık “başarılı” görünmüyor: sunucuya ulaşılamazsa ya da istek reddedilirse nedeni yazılıyor; “Zaten kayıtlıyım” işaretliyken kayıtlı müşteri sonraki adıma geçiyor, işaretsizken nasıl devam edileceği söyleniyor; pencere dört adımı (kayıt, e-posta onayı, deneme ya da anahtar isteği, anahtar girişi) gösteriyor ve lisans anahtarının elle gönderildiğini anlatıyor.
- İki adımlı doğrulama: kurulum kodu (QR) üretilemezse giriş ekranı bunu söylüyor ve olay 5404 yazılıyor; yerel parola değişince kullanıcının “30 gün bu cihaza güven” kayıtları iptal ediliyor; kurtarma koduyla girişte güven kutusu gösterilmiyor; güven çerezi HTTPS bağlantıda ya da ters vekil HTTPS bildirdiğinde (X-Forwarded-Proto) güvenli olarak yazılıyor, http ile girişte de güven çalışıyor.
- Bildirim paneli dar ekranda taşmıyor: uzun başlık ve metin kısaltılıyor, tamamı ipucunda; alan listesi olan bildirimler etiketli küçük alanlar olarak görünüyor; KEV bildirimi panelde, e-postada ve Teams’te okunur bir cümleyle geliyor.
- Bakım › “Geçici klasörü temizle” tek işlem oldu ve arka planda çalışıyor: ilerleme çubuğu ve sonuç (silinen ve atlanan öğe, boşalan alan) gösteriliyor; katalogdaki ürün klasörlerine, son 24 saatteki dosyalara ve süren yayına dokunmuyor, katalog eşitlemesi ya da otomatik temizlik sürerken başlamıyor; kullanımdaki dosyalar atlanıp sayılıyor; ikinci “Geçici klasörü sil” işlemi kaldırıldı.
- SCCM veritabanının uyumluluk seviyesi 130’un altındayken sanal durum raporları (Ürün – Makineler, Bilgisayar – 3rd-Party Ürünler, Gönderilmesi Gereken 3rd-Party Güncellemeler, 3rd-Party Sanal Uyumluluk) “Incorrect syntax near $.AppToSearch” hatası veriyordu; raporlar artık her uyumluluk seviyesinde açılıyor, sonuçlar değişmedi.
- Process çakışmasında Sonlandır artık her kanalda E2PDTTool ile hiçbir şey göstermeden ve sormadan kapatıp kuruyor (SCCM Kurulum davranışına yazılmıyor, erteleme ve kilitli oturum seçenekleri gizli), “Kim yönetsin?” seçimi yalnız Onay iste’de görünüyor ve en az biri seçili olmalı (Intune’da Easy2Patch hep seçili), Devre dışı’nda ise iki tarafta da denetim yok.
- Panodaki KEV kutusu, sayı cihaz değil kurulum toplamı olduğunda “cihazda kurulu” yerine “kurulum” diyor; böylece aynı cihaz birden çok ürün için sayılsa da rakam yanıltmıyor.
- Yazılım listelerindeki “Gerekli” sayısı artık yalnız SCCM’in kurulumu sürüyor ya da hata verdi dediği bilgisayarları sayıyor: dağıtım durumunu henüz bildirmemiş (SCCM’de “Bilinmiyor”) bilgisayarlar hücrenin ipucunda ayrı satırda yazar. 60 gündür etkinlik göstermeyen SCCM istemcileri de, WSUS ve Intune’da olduğu gibi, sayılara girmez; Intune’un “yayınlanmadı” notu da artık yalnız Gerekli ipucunda görünür.
- İki adımlı doğrulamadaki “Bu cihaza 30 gün güven” kutusu artık çalışıyor: kodu girerken işaretlenirse aynı tarayıcıdan 30 gün boyunca yalnız parola istenir; yönetici 2FA’yı sıfırlayınca ya da oturumları sonlandırınca güven de kalkar.
- İki adımlı doğrulama açıkken kimlik doğrulayıcısını henüz tanımlamamış etki alanı kullanıcıları ve root, QR kodu yerine tanımlamadıkları bir uygulamanın kodunu soran ekranda kalıyordu; artık ilk girişte ve yeniden denemede QR kodu gösterilir.
- Entra ID kaydı düzenlenirken Tenant ID ya da Client ID değiştirilip gizli anahtar boş bırakılırsa kayıtlı anahtar artık sessizce yeni kimliklere bağlanmaz; yeni gizli anahtar istenir.
- SCCM ve Intune’da EXE uygulamaların kaldırılması artık sonuna kadar beklenir ve uygulamanın gerçekten kaldırıldığı denetlenir: kendini geçici klasöre kopyalayan kaldırıcılarda (örneğin Wireshark, Notepad++) görülen sahte “başarılı” ve Software Center 0x87D00325 hatası giderildi; sessiz kaldırma komutu olmayan ürünlerde kaldırıcı türü (NSIS, Inno Setup, WiX, MSI) tanınıp sessiz anahtar eklenir; yanıt bekleyen kaldırıcı 60 dakika asılı kalmak yerine yaklaşık 5 dakikada kapatılır ve anlamlı hata döner.
- IIS’te WebDAV özelliği kurulu sunucularda (örneğin SCCM dağıtım noktası olan sunucularda) ayarları kaydetme ve silme işlemleri “405 Method Not Allowed” ile başarısız oluyordu; WebDAV artık yalnız Easy2Patch uygulaması için devre dışı, sunucudaki diğer siteler etkilenmez.
- SCCM betikleri yeniden imzalanamadığında (ör. vekil sunucu zaman damgası adresini engellediğinde) ürün artık yeniden yayınlanmaz, SCCM’de yeni revizyon ya da yeni uygulama oluşmaz; uygulama Easy2Patch takibinde kalır, “imza atılamadı” uyarısı yazılır ve imza sonraki koşularda yeniden denenir.
- Takip kaydı kaybolan yeni sürüm SCCM uygulaması artık eşitlemede tanınıp sahiplenilir ve önceki sürüm normal şekilde emekliye ayrılır; SCCM’de kalıcı yetim uygulama birikmez.
- SCCM veritabanında henüz görünmeyen yeni uygulamanın takip kaydı eşitlemede hemen silinmez; ancak 3 eşitleme üst üste ve en az 60 dakika görünmezse kaldırılır, SCCM veritabanı ile SMS Provider farklı siteyi gösteriyorsa da uyarı yazılır.
- “Yayın kilitlerini kaldır” artık süren yayını gerçekten durdurur ve zaman aşımına uğrayan ürünün hedefteki işlemi bitmeden kanal kilidi açılmaz; böylece aynı uygulama iki kez oluşturulmaz, kilidi korunan kanal Bakım sayfasında ayrıca yazılır.
- Aynı uygulama aynı anda iki kez dağıtıldığında SCCM koleksiyonunda artık tek dağıtım açılır ve sonra gelen gönderim “zaten dağıtılmış” olarak görünür.
- SCCM uygulama oluşturma ya da üzerine yazma reddedildiğinde ürün artık başarısız görünür ve SCCM’in verdiği neden ürün satırında yazar; başarısız ürün dağıtıma geçmez ve “Yayınla ve dağıt” yayını ikinci kez denemez.
- Halkalı dağıtım ve Onaylar ekranlarındaki saatler artık yerel saatle gösterilir; 3 saatlik geri kayma giderildi.
- Özel uygulama silmede bir hedef uygulamayı silip diğeri başarısız olduğunda kayıt korunur ama hedeften gerçekten silinen sürümün onaylanan halka koşusu iptal edilir, hangi sürümün silindiği okunamazsa koşuya dokunulmaz ve uyarı kaydı yazılır.
- Hedeften kaldır ile Intune’dan kısmen kaldırılan üründe halka koşusu yalnız gerçekten silinen sürüm için kapanır; özel uygulama silme kayıtları uygulamanın adını ve “uygulama silindiği için halka ataması kapatıldı” nedenini yazar, silme penceresi açık koşu uyarısıyla birlikte diğer hataları da gösterir.
- Halka turu satırı ve Halkalı dağıtım başlığı artık koşunun kendi sürümünü yazar; kataloğun son sürümü yeni sürüm halkadaymış gibi görünmez.
- SCCM uygulama kopyası koruması: SCCM yavaşken ya da yanıt yarıda kesildiğinde aynı sürüm için ikinci bir Application oluşturulmaz ve oluşturulup takibe yazılamayan uygulama sonraki koşuda bulunup kullanılır, içerik dağıtımı ve dağıtım o koşuda tamamlanır.
- CVE tabanlı otomatik yayın Güncellemeler ve Uygulamalar kanallarını sırayla çalıştırır; iki kanal birlikte açıkken Uygulamalar kanalının hata verip atlanması giderildi.
- SCCM durum denetimi, Easy2Patch’in “Hedeften kaldır” ile kaldırdığı uygulamaları artık “toplu kayıp” saymaz; bu ürünler kilitte kalmadan “Yayınlanmadı” olur.

### English

**New**

- Software Management › Store apps: Microsoft Store (MSIX/AppX) apps (Calculator, Paint, Notepad, Snipping Tool and more) are listed from a separate Store catalog per Windows 10 / Windows 11 line, with version, frameworks and the CVEs Microsoft reports (fixed build, KEV); an app can be published to Intune as a Win32 app or to SCCM as an application (“Update installed devices only” or “Install and keep current”, optional group assignment / collection deployment); devices are updated without contacting the Store, also where the Store is turned off or behind a proxy; the list and publishing to SCCM are in the Advanced, Enterprise and Demo licenses; publishing to Intune in Enterprise and Demo.
- The product detail and the Links card of the customization window show the package’s catalog digests: SHA-1 (hex and Base64), SHA-256 and size, with copy buttons; a new “Check live at the download address” button reads the file from the vendor’s address through the proxy (never written to disk) and compares it with the catalog: Matches / Does not match / Could not download / No digest in the catalog; with progress, cancel and “Copy for support”.
- CVE-based automatic publishing now lets you choose separate deployment targets for CVE and for KEV on each channel (a collection on SCCM, a computer group on WSUS, an Entra ID group on Intune; purpose and deadline are chosen on SCCM and Intune, on WSUS the deadline is the approval deadline); when a product matches both the CVE and the KEV setting each target keeps its own setting and a target in both gets the stricter purpose and deadline, the preview shows which setting applies to each candidate, the old Intune assignment block is gone and its saved values carry over to the new Intune sections; ring-managed products stay in the ring flow, and with an open KEV or CVSS 9 and above the run report warns and a “Take this version out of the ring and deploy urgently” button opens the two-approver out-of-policy request.
- Clicking the SCCM “Not in catalog” number on the dashboard’s third-party patch compliance card now opens the new “Applications Not in Catalog” report, which lists those installs per application (publisher, reason, device count, installed versions) and exports the full list to Excel.
- The Entra ID registration dialog now has “Use Intune connection details”: when an Intune connection is configured, the Tenant ID and Client ID are filled from it, and the secret stays on the server and never reaches the browser.
- The disk low / full limits (default 10 / 2 GB) and the temporary folder maximum (50 GB) can now be changed under Settings › General, and ready-made email / Teams alert rules can be added for them.
- Each row in Deployment records now shows how many devices still have an older version of the product; clicking the number opens the device list, and the column can be sorted and is included in the CSV export.
- While an Easy2Patch 3 application waits for a match the product is not counted as failed: a yellow “Awaiting match” badge appears on the product row, clicking it opens the adoption candidates window, and the list can be filtered by it.

**Improvements**

- Saving the Process Conflict setting now says that existing applications receive the new setting only after “Resend”.
- A send whose action is the opposite of the deployment already on the target is no longer skipped: the chosen action is applied; the install deployment on the collection is removed and an uninstall deployment opened instead (on Intune the assignment is replaced), and the product row shows “Uninstall deployed”; the window names the targets that will change instead of asking, scheduled publishing and rings follow the same rule, changed targets are logged as 1203 and a target whose opposite deployment cannot be removed fails.
- In the publish records, a WSUS prerequisite refusal (a missing architecture detectoid or an unpublished dependent package) is now shown with its reason and what to do; the audit record also states the reason, and the publish notices the missing prerequisite before sending it to WSUS.
- On the dashboard score cards, hovering a bar or badge that says “Insufficient data” now shows which measures could not be read and why, and the clipped “Insufficient data” text is shown in full; the Overview tab of the Score page also has a new “Data readiness” card listing the jobs, inventories and readings the score needs and which of them is missing.
- When the inventory is empty, the third-party patch compliance card now says why (job switched off, never ran, failed, running, or ran but wrote no rows) and links to the jobs screen.
- The “Products not covered by Easy2Patch” table of the Intune report is no longer limited to the first 30 products; all products are listed by device count.
- For products with an empty process list, running programs started from the product’s own folder are now detected before install, repair and uninstall, and the process conflict behaviour is applied; other programs using the product (such as Explorer with its add-in loaded) are listed separately in the user window as “will not be closed” and are never closed.
- In the custom application wizard, an EXE uninstall command without a silent switch now shows a warning under the field with the switches to use for each uninstaller type.
- The Logs › Publish details now show the number of untracked SCCM applications, timed-out operations and whether the run was stopped with “Remove publish locks”; there is a separate link to tracking record errors (event 5121) and, for SCCM, to the support checklist.
- The “What happened?” sentence in the publish record details now names the first failed product and its reason, and related records link straight to the publish errors, while the “SCCM package not found” message now reads clearly with the product name and version instead of an ID.
- The file cleanup cards on the Maintenance page now show the exact size to be deleted from the server and, after the run, the actual space freed as measured by the server; if the value cannot be computed, an approximate value is shown.
- The “Object on target” group in the product menu and the remove-deployment button in the product panel now stay visible but disabled with the reason when there is no object on the target, instead of disappearing.
- The preview on the process conflict settings screen shows the real button names (“Close applications”, “Postpone”) per channel.
- The reason for the wait now also shows on the ring strip, in the Ring cell of the product row and in the product panel, and if the new version has not been published yet, the hint says so.
- The Installed, Required and Older version installed columns are calculated on their own at first start when no device coverage was ever computed; numbers are right-aligned, and a zero shows plain and without a link.
- The SCCM database connection is now a prerequisite for SCCM application publishing: if it is not defined on the Settings › Connection Settings › Database page, publishing does not start and shows one clear error (on existing installations without this connection define it after the upgrade; Updates (WSUS), Intune and Deploy only are not affected).
- If a product chosen for “Remove from target” is in an open ring run, the confirmation says so; when confirmed the run closes as “Cancelled” and the product’s ring assignment is kept.
- On the Maintenance page the actions that clean files show which data, in which folder, how much space it takes and the estimated gain; “Clean temporary files” under Disk usage takes you straight to the matching action.
- The Logs screen now says “User” instead of “Actor” and “Browser” instead of “Client” (“System component” for background jobs).
- If a custom application being deleted is in an open ring run, the confirmation says so; when confirmed the run is cancelled and the application’s ring assignment is closed.
- Publish, deploy and removal records now show the product name, version, channel, target and result (published, already published, failed), and the record details list the result product by product.
- SIEM / Syslog lines are kept short and self-explanatory; a reason is written instead of the raw error text and the line never exceeds the receiver’s limit.

**Fixes**

- Intune publishing: when Intune does not put the new content version into effect, the publication is now shown as failed with its reason instead of successful.
- The redeploy window opens with the product’s current default action every time; an “Uninstall” chosen in an earlier deployment no longer carries over; “Save the action to the product” is unchecked by default.
- License registration no longer shows a license server error as success: when the server cannot be reached or rejects the request the reason is shown; with “Already registered” checked a registered customer moves to the next step; unchecked, the window says how to continue; the window shows the four steps (registration, e-mail confirmation, trial or key request, key entry) and explains that the license key is sent manually.
- Two-step verification: when the setup code (QR) cannot be created the sign-in screen says so and event 5404 is written; changing a local password revokes the user’s “Trust this device for 30 days” records; the trust box is hidden when signing in with a recovery code; the trust cookie is written as secure on HTTPS or when the reverse proxy reports HTTPS (X-Forwarded-Proto), and trust also works when signing in over http.
- The notification panel no longer overflows on narrow screens: long titles and texts are shortened with the full text in the tooltip; notifications holding a field list show labelled fields; the KEV notification reads as a sentence in the panel, e-mail and Teams.
- Maintenance › “Clean temporary folder” is now a single action that runs in the background, with a progress bar and a result (deleted and skipped items, space freed); it leaves product folders in the catalog, files from the last 24 hours and a running publish untouched, and does not start while a catalog sync or the automatic cleanup is running; files in use are skipped and counted; the second “Delete temporary folder” action was removed.
- With the SCCM database below compatibility level 130 the virtual state reports (Product – Machines, Computer – 3rd-Party Products, 3rd-Party Updates To Send, 3rd-Party Virtual Compliance) failed with “Incorrect syntax near $.AppToSearch”; they now open at every compatibility level, with the same results.
- In process conflict handling, Kill now closes and installs through E2PDTTool on every channel without showing or asking anything (nothing is written to the SCCM Install Behavior and the postpone and locked-session options are hidden), the “Who handles process conflicts?” choice appears only with Confirm and needs at least one option (on Intune, Easy2Patch is always selected), and Disabled does no check on either side.
- The KEV tile on the dashboard now says “installations” instead of “installed on … devices” when its number is a total of installs rather than distinct devices, so the figure no longer misleads when one device is counted for several products.
- The “Required” number of the software lists now counts only the computers SCCM reports as installing or failed: computers that have not reported a deployment status yet (“Unknown” in SCCM) are written on a separate line of the cell tooltip; SCCM clients with no activity for 60 days are left out of the numbers, as WSUS and Intune computers already were; Intune’s “not published” note now appears only in the Required tooltip.
- The “Trust this device for 30 days” box of two-step verification now works: when it is ticked while entering the code, the same browser asks only for the password for 30 days; resetting the user’s 2FA or ending their sessions also removes the trust.
- With two-step verification on, domain users and root who had not set up an authenticator yet were stuck on a screen asking for a code from an app they never registered; the QR code is now shown on the first sign-in and on every retry.
- When editing the Entra ID registration, changing the Tenant ID or Client ID while leaving the secret empty no longer silently binds the stored secret to the new IDs; a new secret is required.
- Uninstalling EXE applications in SCCM and Intune now waits until the uninstaller has really finished and checks that the application is gone: the false “success” and Software Center error 0x87D00325 seen with uninstallers that copy themselves to a temporary folder (such as Wireshark, Notepad++) are fixed, and when a product has no silent uninstall command, the uninstaller type (NSIS, Inno Setup, WiX, MSI) is recognised and the silent switch is added; an uninstaller waiting for input is closed after about 5 minutes with a meaningful error instead of hanging for 60 minutes.
- On servers with the IIS WebDAV feature installed (e.g. servers hosting an SCCM distribution point), saving and deleting settings failed with “405 Method Not Allowed”; WebDAV is now disabled for the Easy2Patch application only, other sites on the server are not affected.
- When SCCM scripts cannot be re-signed (e.g. a proxy blocks the timestamp server), the product is no longer republished and no new revision or application is created in SCCM; the application stays tracked by Easy2Patch, a “could not be signed” warning is written and signing is retried on later runs.
- A new-version SCCM application whose tracking record was lost is now recognised and adopted during sync, and the previous version is retired as usual; orphaned applications no longer pile up in SCCM.
- The tracking record of a new application not yet visible in the SCCM database is no longer deleted right away during sync; it is removed only after it is missing in 3 consecutive syncs and for at least 60 minutes, and a warning is written when the SCCM database and the SMS Provider point to different sites.
- “Remove publish locks” now really stops the running publish, and the channel lock is not released until a timed-out product’s work on the target has finished, so the same application is not created twice; a channel whose lock was kept is listed separately on the Maintenance page.
- When the same application is deployed twice at the same time, only one deployment is now created on the SCCM collection and the later send shows as “already deployed”.
- When SCCM rejects creating or overwriting an application, the product now shows as failed with the reason SCCM gave on its row; a failed product is no longer deployed and “Publish and deploy” no longer runs the publish a second time.
- Times on the Ring rollout and Approvals screens are now shown in local time; the 3-hour offset is fixed.
- When deleting a custom application, if one target deletes the application and another fails, the record is kept but the confirmed ring run of the version really deleted from the target is cancelled, and if the deleted version cannot be read the run is left alone and a warning is logged.
- When Remove from target removes a product from Intune only in part, the ring run is closed only for the version really deleted; custom application delete records show the application’s name and the reason “the application was deleted, so its ring assignment was closed”, and the delete window shows other errors together with the open-run warning.
- The ring turn line and the Ring deployment heading now show the run’s own version; the latest catalog version no longer looks as if the new version were already in the ring.
- SCCM application duplicate protection: when SCCM is slow or a response is cut off a second Application is not created for the same version, and an application that was created but could not be recorded is found and used in the next run with its content distribution and deployment completed in that run.
- CVE-based automatic publishing runs the Updates and Applications channels one after the other; the Applications channel no longer fails and gets skipped when both channels are on.
- The SCCM state check no longer treats applications removed by Easy2Patch with “Remove from target” as a mass loss; these products become “Not published” without being held.

## 4.2.0.1401 (2026-12-05)

### Türkçe

**Yeni**

- Process çakışması onay penceresi yeni tasarımla geldi: ürün ve sürüm adı, açık uygulama çipleri, geri sayım, “Uygulamaları kapat” ve “Ertele” düğmeleri gösterilir ve pencere Windows’un dil ve tema ayarına uyar.
- Yazılım listelerinde Kurulu (son sürüm), Gerekli ve Eski sürüm yüklü sütunları var: SCCM, WSUS ve Intune birlikte ve aynı bilgisayar bir kez sayılır, sayıya tıklayınca ürünün hangi cihazlarda olduğu listelenir ve CVE ile KEV otomatik yayınındaki “etkilenen cihaz” sayısı da aynı esasa göre hesaplanır.

**İyileştirme**

- Raporlarda, kayıtlarda, iletilerde, ayrıntı çekmecelerinde ve bildirimlerde geçen hata kodları bağlantıdır ve tıklayınca hata kodu arama penceresi o kodla açılır.
- Yeni kurulum varsayılanları: CVE ve KEV tabanlı otomatik yayın ile SCCM / WSUS / Intune kanal planları kapalı gelir, katalog eşitlemesi açık ve her gün 03:00’tedir, güvenlik bültenleri boşsa ilk açılışta hemen eşitlenir ve mevcut kurulumların ayarlarına dokunulmaz.

**Düzeltme**

- Toplu yayın ve dağıtım ilerleme penceresinde süren satırdaki yazılar ve ilerleme çubuğu alttaki satırın üstüne binmiyor.

### English

**New**

- The process conflict approval window has a new design: it shows the product and version name, running-app chips, a countdown, and “Close apps” and “Postpone” buttons, and it follows the Windows language and theme.
- The software lists have Installed (latest), Required and Older version installed columns: SCCM, WSUS and Intune together with the same computer counted once, clicking a number lists the devices that have the product, and the “affected devices” count of CVE and KEV auto publish uses the same basis.

**Improvements**

- Error codes in reports, logs, messages, detail drawers and notifications are links, and clicking one opens the error code lookup window with that code.
- New-install defaults: CVE and KEV based auto publish and the SCCM / WSUS / Intune channel plans start turned off, catalog sync is on and runs daily at 03:00, the security bulletins are synced right at first start if empty, and settings of existing installations are not touched.

**Fixes**

- In the bulk publish and deployment progress window the text and progress bar of the running row no longer overlap the row below.

## 4.2.0.1400 (2026-12-04)

### Türkçe

**Yeni**

- Easy2Patch 3’ün SCCM’e gönderdiği uygulamalar tanınır: aynı ad ve sürümde ikinci bir Application oluşturulmaz ve ürün “eşleşme bekliyor” diye atlanır, Eşleşme adayları penceresinden uygulamayı sahiplenir, kopyayı emekliye ayırır ya da dokunmazsınız (hiçbir şey kendiliğinden silinmez) ve Easy2Patch 3’ün eşleme dosyası önizlemeyle içe aktarılabilir.

**İyileştirme**

- Zamanlamada Geçen çeyrek dönemi eklendi, büyük envanter ve altyapı raporları özet rapora ve bağlantılı ayrıntı raporlarına ayrıldı, “Kayıt ve Autopilot” raporunun adı Intune Kayıt Özeti oldu ve mevcut zamanlamalar çalışmayı sürdürür.
- Kanalın kendi saati katalog eşitlemesinden hemen önceyse plan formunda, kanal şeridinde ve Ayarlar › Zamanlama’da uyarı çıkar; “Katalog eşitlemesinden sonra çalıştır” ile düzeltilir.
- Halka turu satırı: bir halka bekliyorsa nedeni yazar (örneğin başarı oranı eşiğin altında, yeterli cihaz yok, onay bekleniyor); son halkada “işlem gerekir” yerine “koşunun tamamlanması için” denir.
- Active Directory girişinde iç içe (nested) güvenlik grubu üyelikleri de rol eşlemesinde sayılır.

**Düzeltme**

- Rapor metinlerinde büyük harf ve terim düzeltmeleri yapıldı; SCCM ayrıntı rapor başlıklarındaki yanlış “(WSUS)” eki kalktı.
- Halkasız SCCM gönderiminde yayılım izlemesi artık ölçülür; “kanaldan henüz veri gelmedi” 14 gün boyunca görünmez.

### English

**New**

- Applications that Easy2Patch 3 sent to SCCM are recognized: a second Application with the same name and version is not created and the product is skipped as “waiting for a match”, in the adoption candidates window you adopt the application, retire the duplicate or leave it alone (nothing is deleted on its own), and the Easy2Patch 3 mapping file can be imported with a preview first.

**Improvements**

- A Last quarter period was added to scheduling, large inventory and infrastructure reports were split into a summary report and linked detail reports, the “Enrollment and Autopilot” report is now called Intune Enrollment Summary, and existing schedules keep running.
- When a channel’s own time falls just before the catalog sync, a warning shows in the plan form, on the channel strip and in Settings › Schedule; fix it with “Run after catalog sync”.
- Ring turn line: when a ring waits it says why (for example success rate under the threshold, not enough devices, waiting for approval); on the last ring it says “to complete the run” instead of “action needed”.
- On Active Directory sign-in, nested security group memberships also count for role mapping.

**Fixes**

- Capitalization and terminology fixes were made in report texts, and the wrong “(WSUS)” suffix is gone from SCCM detail report titles.
- Spread watch of a ringless SCCM send is now measured; “no data from the channel yet” no longer stays for 14 days.

## 4.2.0.1399 (2026-12-04)

### Türkçe

**Yeni**

- Bilgisayar Güncelleme Özeti raporu (SCCM ve WSUS): her bilgisayar için dönemde kurulan ve başarısız olan güncellemeler ile şu an gerekli ve yeniden başlatma bekleyenler tek satırda görünür, satır açılınca güncellemeler listelenir, Excel’de bilgisayar × güncelleme satırlarıyla süzülür ve zamanlanmış e-postanın gövdesinde en sorunlu ilk 20 bilgisayar yer alır.
- Hata kodu arama (Ctrl+L): SCCM, Windows Update, WSUS, BITS, Intune, MSI ve sistem hata kodlarının anlamı ve çözüm yönü çevrimdışı aranır ve ortamınızda kaç cihazın bu kodu aldığı da gösterilir.

**İyileştirme**

- WSUS, Easy2Patch ile aynı sunucudaysa kurulum yardımcı havuz kimliğini yerel WSUS Administrators grubuna kendisi ekler.
- Zamanlanmış raporlar rapor düzeltmelerinden sonra da kapsamını korur, zamanlama düzenleyicisi korunan değerleri saklar.
- Raporlar sadeleşti: grafiklerde İlk N seçici (10 / 20 / 50 / Tümü) ve her grafik kendi değerine göre sıralı, başlıklardaki “(tıkla…)” ekleri yerine her gösterge, grafik ve sütunda ? ipucu, collection süzüldüğünde dağılım yalnız seçilenleri gösterir ve raporlar önce özeti sonra ayrıntıyı sunar.
- Rapor filtrelerinde eşleşme seçici her zaman görünür (İçerir, İle başlar, İle biter, Eşittir); tüm tablo sütun süzgeçlerinde bunlara İçermez de eklendi.
- Rapor dışa aktarımı: SQL metni yalnız JSON ve XML çıktısında kalır, HTML çıktıda başlık sabit ve sütunlar sayı, tarih ve metne uygun sıralanır (zamanlanmış e-posta eklerinde yalnız sabit başlık vardır) ve uygulamadaki tablolarda da başlık sayfayla birlikte sabit kalır.

**Düzeltme**

- Role doğrudan eklenen Active Directory kullanıcısı girişte artık “rol yok” yanıtı almaz.
- WSUS bağlantı hatasında gerçek neden artık gösterilir ve yayın boş bir hata yerine açık bir iletiyle durur.
- Büyük kurulum dosyaları: kopan indirme baştan başlamak yerine kaldığı yerden devam eder; yarım dosya bilgisi artık korunur.

### English

**New**

- Computer Update Summary report (SCCM and WSUS): for each computer the updates installed and failed in the period, plus those needed now and waiting for a restart, show in one row, the row opens to the updates, Excel filters by computer × update rows, and the body of a scheduled e-mail lists the 20 computers with the most problems.
- Error code lookup (Ctrl+L): the meaning and fix direction of SCCM, Windows Update, WSUS, BITS, Intune, MSI and system error codes are searched offline, and it also shows how many devices in your environment got that code.

**Improvements**

- When WSUS is on the same server as Easy2Patch, setup adds the helper pool identity to the local WSUS Administrators group by itself.
- Scheduled reports keep their scope after report fixes, and the schedule editor keeps protected values.
- Reports are simpler: a first-N selector on charts (10 / 20 / 50 / All) with each chart sorted by its own value, a ? hint on every indicator, chart and column instead of “(click…)” suffixes in titles, the breakdown showing only the selected collections when you filter by collection, and the summary shown before the detail.
- The match selector is always visible in report filters (Contains, Starts with, Ends with, Equals); every table column filter also gets Does not contain.
- Report export: SQL text stays only in JSON and XML output, in HTML output the header is fixed and columns sort correctly as numbers, dates and text (scheduled e-mail attachments have the fixed header only), and table headers in the app also stay fixed while the page scrolls.

**Fixes**

- An Active Directory user added directly to a role no longer gets a “no role” answer at sign-in.
- On a WSUS connection error the real cause is now shown and publishing stops with a clear message instead of an empty error.
- Large installer files: an interrupted download resumes where it stopped instead of starting over; the partial-file state is now kept.

## 4.2.0.1398 (2026-12-01)

### Türkçe

**Düzeltme**

- WSUS yayınında büyük yardımcı yanıtları artık HTTP 500 hatasına yol açmaz.
- Denetim kayıtlarında parametre ile önce / sonra alanları artık boş görünmez.
- Veritabanı var ama hesabın erişimi yoksa yanıltıcı “veritabanı oluşturulamadı” hatası yerine erişim hatası gösterilir.

### English

**Fixes**

- Large helper responses in a WSUS publish no longer cause an HTTP 500 error.
- In audit records the parameters and the before / after fields no longer show empty.
- When the database exists but the account has no access, an access error is shown instead of the misleading “could not create the database” error.

## 4.2.0.1393 (2026-11-25)

### Türkçe

**İyileştirme**

- CVE tabanlı otomatik yayın ve KEV artık Advanced lisansın parçasıdır (SCCM envanteriyle; WSUS ve SCCM kanalları); Güncelleme ve Uygulama yöneticisi rolleri yalnız kendi kanal kutusunu görür ve düzenler.

### English

**Improvements**

- CVE-based automatic publishing and KEV are now part of the Advanced license (using the SCCM inventory; WSUS and SCCM channels); the Update and Application manager roles see and edit only their own channel box.

## 4.2.0.1392 (2026-11-23)

### Türkçe

**İyileştirme**

- Halka yardımcı koleksiyonları: yeniden eklenen halkada güvenli devralma ve SCCM konsolunda “Easy2Patch Rings” klasörü.

**Düzeltme**

- WSUS yayınında Process çakışması araçları her güncellemenin içine girer; ayar yalnız davranışı belirler.
- WSUS güncelleme listesi okunurken onlarca ürünün aynı anda düşmesi giderildi: liste yalnız Easy2Patch kategorisi kapsamında okunur ve hata olursa anlaşılır bir ileti verilir.

### English

**Improvements**

- Ring helper collections: safe adoption when a ring is added again, and an “Easy2Patch Rings” folder in the SCCM console.

**Fixes**

- In a WSUS publish the process conflict tools are included in every update; the setting only decides the behavior.
- Dozens of products failing at once while reading the WSUS update list is fixed: the list is read only within the Easy2Patch category and a readable message is given on error.

## 4.2.0.1390 (2026-11-18)

### Türkçe

**İyileştirme**

- İndirme sürücüsü ve geçici dosyalar düzenlendi: geçici dosyalar her durumda silinir, katalog eşitlemesinden sonra geçici klasör temizlenir, disk alanı uyarıları gerçekten üretilir ve indirme yolu kaydedilirken denetlenir.
- Panelde “Güncellenmesi gereken yazılımlar” satırı “Kurulu: … → Katalogdaki sürüm: x.y.z” biçiminde açık etiketlenir.
- Halka turu bileti anlaşılır oldu: tek cümlelik özet, “Otomatik halka turu (5 dakikada bir)” başlatanı ve her satır için açıklama.

**Düzeltme**

- Toplu dağıtım işlemleri düzeltildi: toplu kaldırma ve kurma doğru çalışır, uymayan ürün gönderilmez ve nedeni pencerede listelenir, kaldırma, kurma ve tekrar gönder pencerelerinde koleksiyon veya grup seçilebilir.
- CVE ve KEV tabanlı otomatik yayında eski sürümü kurulu cihazı olmayan ürün artık aday olmaz; önizleme ve koşu raporunda “cihaz yok” nedeni görünür.
- Rapor filtrelerinde, sayı alanlarında, halka seti doğrulamasında, sistem penceresi ve iş adlarında ve bilinmeyen kanal adresinde çeşitli küçük hatalar giderildi.

### English

**Improvements**

- Download drive and temporary files were tidied up: temporary files are always deleted, the temporary folder is cleaned after a catalog sync, disk space warnings are really raised, and the download path is checked when saved.
- On the dashboard each “Software to update” row is labeled clearly as “Installed: … → Catalog version: x.y.z”.
- The ring turn ticket is now easy to read: a one-sentence summary, the “Automatic ring turn (every 5 minutes)” starter and an explanation for every row.

**Fixes**

- Bulk deployment actions were fixed: bulk uninstall and install work correctly, a product that does not qualify is not sent and the window lists the reason, and a collection or group can be chosen in the uninstall, install and resend windows.
- In CVE and KEV based auto publish a product with no device that has an older version installed is no longer a candidate; the preview and the run report show a “no devices” reason.
- Several small errors were fixed in report filters, number fields, ring set validation, system window and job names, and unknown channel addresses.

## 4.2.0.1386 (2026-11-13)

### Türkçe

**Yeni**

- Genel ve ürün bazlı acil durdurma: “Acil durdur” halkasız dağıtımlar dahil tüm dağıtımları ya da tek bir ürünü durdurur; ürün menüsünde, uygulama genelindeki durum şeridinde ve ürün rozetinde görünür, sürdürme onay ister.

**İyileştirme**

- CVE tabanlı otomatik yayın kuralı ekranında onaylı kural “Onaylandı · ilk gerçek koşu: saat” olarak görünür, “Şimdi çalıştır” düğmesi eklendi, atlanan koşuların nedeni Zamanlama kartında yazar.

**Düzeltme**

- E-posta ve Teams bildirimlerindeki “aç” bağlantıları sunucu adı yerine sitenin IIS bağlama adıyla gider.
- Yükseltmeden sonra açılışta HTTP 500.37 hatası giderildi; veritabanı yükseltmesi artık her denemede yeni bir yedek almaz ve bu sırada “güncelleniyor” sayfası gösterilir.
- Sağ tuş ve ⋯ menüleri ekrandan taşmaz: menü ekrana göre konumlanır, sığmazsa kendi içinde kayar.
- Özel uygulamanın Ürün özelleştirme penceresi uygulamanın kendi değerleriyle açılır; sahte “kaydedilmemiş değişiklik” uyarısı ve geniş pencerede taşma kalktı, yalnız uygulamanın kullandığı kanalların sekmeleri görünür.

### English

**New**

- General and per-product emergency stop: “Emergency stop” halts every deployment, ringless ones included, or a single product; it shows in the product menu, in the app-wide status strip and as a product badge, and resuming needs approval.

**Improvements**

- On the CVE-based auto publish rule screen an approved rule shows as “Approved · first live run: time”, a “Run now” button was added, and the reason for skipped runs is shown on the Schedule card.

**Fixes**

- The “open” links in e-mail and Teams notifications now use the site’s IIS binding name instead of the server name.
- The HTTP 500.37 error at start-up after an upgrade is fixed; the database upgrade no longer takes a new backup on every attempt, and an “updating” page is shown meanwhile.
- The right-click and ⋯ menus no longer run off the screen: the menu is placed to fit the screen and scrolls inside itself when it does not fit.
- The Product customization window of a custom application opens with the application’s own values; the false “unsaved changes” warning and the overflow in a wide window are gone, and only the tabs of the channels the application uses are shown.

## 4.2.0.1379 (2026-11-11)

### Türkçe

**İyileştirme**

- İndirme “Hash mismatch” hatasında hangi özetin (SHA-1 ya da SHA-256) tutmadığı, beklenen ve inen değerler ile boyut iletide yazılır.
- Katalog ilk açılışta boşsa kendiliğinden eşitlenir ve Zamanlama kartında eşitleme ilerleme çubuğu görünür.
- Giriş ekranında 3D logo açılışı ve sayfa yüklemede tek gösterge olarak Easy2Patch işareti eklendi, eski yuvarlak gösterge kalktı.

**Düzeltme**

- Zamanlanmış plana ürün ekleyip Planı kaydet dediğinizde çıkan “İşlem tamamlanamadı” hatası giderildi.
- Dağıtım kayıtlarında yeniden yayınlanan ürün artık “Expired” görünmez, SCCM’de bulunmayan ürün “Published” kalmaz.
- Intune atama grubu seçicisinde Üye sütunu boştu ve büyük kiracıda Entra ID grup listesi yüklenmiyordu; ikisi de düzeltildi.

### English

**Improvements**

- On a download “Hash mismatch” error the message names which digest (SHA-1 or SHA-256) did not match, with the expected and downloaded values and the size.
- If the catalog is empty at first start it syncs on its own, and the Schedule card shows a sync progress bar.
- A 3D logo intro was added to the sign-in screen and the Easy2Patch mark is now the single loading indicator, replacing the old round one.

**Fixes**

- The “The operation could not be completed” error when adding products to a scheduled plan and saving it is fixed.
- In the Deployment records a republished product no longer shows as “Expired”, and a product missing from SCCM no longer stays “Published”.
- The Members column in the Intune assignment group picker was empty and the Entra ID group list did not load in a large tenant; both are fixed.

## 4.2.0.1377 (2026-11-10)

### Türkçe

**Yeni**

- Halka hesabından cihaz çıkarma: bir halkada belirlediğiniz gün sayısından uzun süredir görülmeyen cihaz o halkanın başarı hesabına katılmaz; cihazlar gerekçe yazılarak el ile de hesap dışı bırakılır ve geri alınır.

**İyileştirme**

- Halka başarı eşiği daha esnek: varsayılan %90, sert taban %80; küçük ortamlar için cihaz sayısı eşiği en az 1 cihaza inebilir.
- Zamanlanmış plan: Planı düzenle penceresi ve Zamanlama kanal kartı aynı bileşeni kullanır, “Katalog eşitlemesinden sonra” kipinde de sonraki çalışma saati görünür; halka ekranlarında adı bilinmeyen ürün katalogdan adlandırılır.
- Ürün satırında “Failed” tıklanabilir: ilgili yayın kaydına gider ve nedeni gösterir.

**Düzeltme**

- Yükseltmede MSI’nin “Error 2613” ile düşmesi giderildi ve yükseltmede ayar dosyası silinmez.
- Merkezi dağıtım ayarı değişince zaten yayınlanmış sürümün dağıtımı artık değişmez.

### English

**New**

- Excluding devices from a ring’s count: a device not seen for longer than the number of days you set is left out of that ring’s success count, and devices can also be excluded and restored by hand with a reason.

**Improvements**

- The ring success threshold is more flexible: the default is 90 percent with a hard floor of 80 percent, and for small environments the device-count threshold can go down to 1 device.
- Scheduled plan: the Edit plan window and the Schedule channel card use the same component, the next run time also shows in the “After catalog sync” mode, and on ring screens a product with an unknown name is named from the catalog.
- On the product row “Failed” is clickable: it opens the related publish record and shows the reason.

**Fixes**

- The MSI upgrade failing with “Error 2613” is fixed, and the settings file is no longer deleted on upgrade.
- When the central deployment setting changes, the deployment of an already published version no longer changes.

## 4.2.0.1371 (2026-11-08)

### Türkçe

**Yeni**

- Dağıtım durumu sayfası: Dağıtım kayıtlarında bir yazılıma tıklayınca koleksiyondaki cihazların kurulum ve hata durumu, olası nedenler ve canlı yenileme görünür.

**İyileştirme**

- Koşular ekranında varsayılan “Açık koşular” süzgeci, “Geçmiş” görünümü ve sayaçlar var; kapanmış koşu kapanış satırıyla görünür, yeni koşu sayfayı yenilemeden gelir, ürün halkaya alınınca bildirim verilir.
- Devre kesici ölçütleri (hata oranı, hatalı cihaz sayısı, geri dönmeyen cihaz) her halkada tek tek açılıp kapanır; hata oranı sabit oran ya da cihaz sayısına göre otomatik tolerans olarak seçilir.
- Ham “Unexpected Application Error” ekranı yerine Yenile ve Panele dön düğmeli kendi hata ekranımız gösterilir; sürüm geçişinde açık sekme kendiliğinden yenilenir.

**Düzeltme**

- Halkalı dağıtımın derin incelemesinde bulunan hatalar giderildi: koşu sürerken halka seti değişince yanlış dağıtım, acil durdurmanın yarışta yutulması, kural dışı gönderimin onaysız sürümü dağıtması ve Kaldır / Onar işleminin halkayı atlaması.
- Halkadan çıkarma artık gerçekten çıkarır: açık koşu “İptal edildi — halkadan çıkarıldı” ile kapanır, bekleyen onaylar geri çekilir ve SCCM’de askıdaki dağıtımlar silinir.
- Özel uygulamanın SCCM dağıtım türü artık etkin gider, sihirbazdaki dört SCCM ayarı katalog varsayılanıyla gelir ve yayın tarihi doğru yazılır.

### English

**New**

- Deployment status page: clicking a software in the Deployment records shows the install and error state of the devices in the collection, likely causes and live refresh.

**Improvements**

- The Runs screen has an “Open runs” filter by default, a “History” view and counters; a closed run shows with a closing line, a new run appears without refreshing the page, and a notice is given when a product is put in a ring.
- Circuit breaker criteria (error rate, failed device count, devices not coming back) can be turned on or off one by one on every ring; the error rate is set as a fixed rate or an automatic tolerance based on the device count.
- Our own error screen with Refresh and Back to dashboard buttons is shown instead of the raw “Unexpected Application Error” screen; an open tab refreshes itself when the version changes.

**Fixes**

- Errors found in the deep review of ring deployment are fixed: a wrong deployment when the ring set changes during a run, an emergency stop swallowed in a race, an out-of-policy send deploying an unapproved version, and Uninstall / Repair skipping the ring.
- Removing a product from a ring now really does it: the open run closes as “Cancelled — removed from the ring”, pending approvals are withdrawn, and suspended SCCM deployments are deleted.
- The SCCM deployment type of a custom application is now sent enabled, the four SCCM settings in the wizard start from the catalog defaults, and the release date is written correctly.

## 4.2.0.1367 (2026-11-05)

### Türkçe

**İyileştirme**

- Onaylar: tek yöneticili ortamlar için “talep sahibi kendi isteğini onaylayabilir” ayarı (gerekçe zorunlu, denetime işlenir) ve bekleyen isteği geri çekme eklendi.
- WSUS sunucu adı ve SIEM adresi kaydedilmeden önce doğrulanır (geçerli IPv4, IPv6 ya da ana bilgisayar adı).
- Katalog eşitlemesi uygulama geri dönüşümünde kesilirse yeniden çalışır; yeni kurulumda günlük geri dönüşüm 01:30’a alındı ve IIS denetim betiği eklendi.

**Düzeltme**

- Onaylar sayfasında Onayla, Reddet ve Geri çek başarısız olduğunda neden ve başvuru kimliği gösterilir.
- Halka ve etki önizlemesinde her koleksiyonun 1 cihaz sayılması düzeltildi, gerçek cihaz sayıları görünür.
- Rapor sonuç önbelleğinin çalışmaması ve Intune cihaz puanlamasındaki boş alanlar düzeltildi.
- Bildirim alıcısı güncellenirken oluşan 400 hatası giderildi; hata iletilerinde artık SQL metni ve yığın izi görünmez, kısa açıklama ve kod gösterilir.
- WSUS ürün ayrıntısında bilgi ve destek bağlantıları artık gelir.

### English

**Improvements**

- Approvals: a “requester can approve their own request” setting for single-administrator environments (a reason is required and it is recorded in the audit), and withdrawing a pending request, were added.
- The WSUS server name and the SIEM address are validated before saving (a valid IPv4, IPv6 or host name).
- A catalog sync cut off by an application recycle runs again; on new installs the daily recycle moved to 01:30, and an IIS check script was added.

**Fixes**

- When Approve, Reject or Withdraw fails on the Approvals page, the reason and a reference ID are shown.
- Every collection being counted as 1 device in the ring and impact previews is fixed; the real device counts are shown.
- The report result cache not working, and empty fields in the Intune device scoring, are fixed.
- The 400 error when updating a notification recipient is fixed; error messages no longer show SQL text or a stack trace, only a short description and a code.
- The information and support links now appear in the WSUS product details.

## 4.2.0.1362 (2026-11-05)

### Türkçe

**Yeni**

- Halkalı dağıtım canlı deneyimi: “Halkayı şimdi başlat” düğmesi, koşu ekranında halka içi cihaz paneli (arama, durum çipleri, 30 saniyede bir yenileme), “Koşu yok · yeni sürüm gelince başlar” durumu ve ilerleme animasyonları.
- Halka çakışması: bir cihaz iki halkanın koleksiyonundaysa yalnız ilk halkada sayılır ve çakışma uyarısı gösterilir; Yazılım sayfasında Halka sütunu atamadan hemen sonra dolar.
- Giriş bilgi penceresi: katalog eşitlemesi gecikmişse, son yayında hata olduysa ya da yeni sürümlerde kritik (CVSS 9 ve üzeri) güvenlik açığı varsa oturum açınca uyarı verir.

**İyileştirme**

- Halka sihirbazı: yazılan değer (örneğin “48 h”) kabul edilir, hatalı alanlar özetlenir ve tıklayınca ilgili halkaya gider; kurulum penceresi ızgarasında fareyle sürükleyerek seçilir; halka seti bir kanaldan diğerine klonlanır.
- Onay bekleyen gönderimler yayın ilerlemesinde, kayıtlarda ve ürün listesinde sarı “Onay bekliyor” olarak görünür ve başarısız sayılmaz.
- Panelde aynı işletim sistemi tek satırda toplanır, ipucunda kaynak dökümü (örneğin SCCM 16 · Intune 2) görünür; Intune’da “rapor veriyor” son 7 gün içinde eşitleme demektir.

**Düzeltme**

- Halkayı şimdi başlat güncelleme seçenekli ürünlerde kurma dağıtımını doğru öğeye gönderir.

### English

**New**

- Live ring deployment experience: a “Start ring now” button, an in-ring device panel on the run screen (search, status chips, refresh every 30 seconds), a “No run · starts when a new version arrives” state and progress animations.
- Ring overlap: a device that is in the collections of two rings is counted only in the first ring and an overlap warning is shown; on the Software page the Ring column fills right after the assignment.
- Sign-in notice window: at sign-in it warns when the catalog sync is late, the last publish had a failure, or the new versions have a critical (CVSS 9 and above) vulnerability.

**Improvements**

- Ring wizard: a typed value (for example “48 h”) is accepted, fields with errors are summarized and clicking one jumps to that ring; the install window grid can be painted by dragging with the mouse; a ring set can be cloned from one channel to another.
- Sends waiting for approval show as a yellow “Waiting for approval” in the publish progress, in the records and in the product list, and are not counted as failed.
- On the dashboard the same operating system is gathered in one row with the source breakdown in the hint (for example SCCM 16 · Intune 2); on Intune “reporting” means synced within the last 7 days.

**Fixes**

- Start ring now sends the install deployment to the right item on products with the Update option.

## 4.2.0.1358 (2026-11-03)

### Türkçe

**Yeni**

- Halkalı dağıtım (Yazılım → Halkalı dağıtım): yeni bir sürüm önce yalnız küçük bir gruba (Canary), sonuç iyiyse sırayla Pilot ve Prod gruplarına gider; halka setleri Canary / Pilot / Prod şablonundan kurulur, her halkada bekleme süresi, başarı eşiği (% ya da cihaz sayısı), en az cihaz ve veri tazeliği ölçütü belirlenir, geçiş otomatik, onaylı ya da elle olur.
- Devre kesici ve acil durdurma: bir halkada hata eşiği aşılırsa dağıtım kendiliğinden askıya alınır, tek tuşla tüm halkalı dağıtımlar da durdurulabilir ve sürdürme onay ister.
- SCCM’de “Uygulama” ve “Güncelleme” iki seçenek: Güncelleme yalnız eski sürümü kurulu cihazı günceller ve ürünü olmayan cihaza kurmaz, halka bu seçenekle gider, Software Center’da Uygulamalar sekmesinde ve yalnız eski sürümlü cihazda görünür.
- Onay bekleyenler sayfası ve menü rozeti: halka geçişi, kural dışı ve eşik aşan gönderim ile sürdürme kararları buradan onaylanır; talep sahibi kendi isteğini onaylayamaz ve çift onay desteklenir.
- Dağıtım defteri (Halkalı dağıtım → Dağıtım defteri): her gönderim, atama ve onay için kim, hangi yolla, neyi, hangi biçimde gönderdi ve sonuç yazılır, CSV olarak dışa aktarılır ve Easy2Patch dışında SCCM konsolundan ya da Intune’dan eklenen dağıtımlar yakalanıp işaretlenir.
- Gönderim öncesi etki önizlemesi ve ikinci onay: Dağıt / Şimdi yayınla penceresi gönderimden önce hedef, kurulu ve sıfırdan kurulacak cihaz sayısını gösterir, sıfırdan kurulum eşiği aşarsa ya da hedefte sunucu varsa Gerekli dağıtım ikinci onaya düşer.
- Kurulum penceresi: kurulumun hangi gün ve saatlerde yapılacağı adlandırılmış pencerelerle (gün başına birden çok aralık, gece yarısını aşan aralık, hariç tarihler, haftalık önizleme) belirlenir ve SCCM bakım pencereleri okunup çakışma uyarısı verilir.

**İyileştirme**

- Yazılım sayfasına halka şeridi, ürün satırına halka hücresi ve ⋯ menüsüne halka eylemleri eklendi; ürün çekmecesinde Halkalar bölümü ve koşuların cihaz listesine inen sayılar var.
- Intune’da aynı ürünün iki sürümü bir arada durabilir: yeni sürüm ayrı bir uygulama olur ve yalnız ilk halkanın grubuna atanır, eski sürüm diğer gruplarda kalır.

### English

**New**

- Ring deployment (Software → Ring deployment): a new version goes first to a small group (Canary) and, on a good result, to Pilot and then Prod in turn; ring sets are created from the Canary / Pilot / Prod template, each ring sets a soak time, a success threshold (percent or device count), a minimum device count and a data-freshness rule, and the step is automatic, approved or manual.
- Circuit breaker and emergency stop: when a ring passes the error threshold the deployment is suspended on its own, a single button can also stop every ring deployment, and resuming needs approval.
- Two options on SCCM, “Application” and “Update”: Update only updates a device that already has an older version and does not install on a device without the product, a ring goes with this option, and it appears on the Applications tab in Software Center and only on a device with an older version.
- Pending approvals page and a menu badge: ring steps, out-of-policy sends, sends over the threshold and resume decisions are approved here; a requester cannot approve their own request and two-person approval is supported.
- Delivery ledger (Ring deployment → Delivery ledger): for every send, assignment and approval it records who, by which path, what, in which form and the result, it exports to CSV, and a deployment added outside Easy2Patch from the SCCM console or Intune is detected and flagged.
- An impact preview before sending, with a second approval: the Deploy / Publish now window shows the number of targeted, installed and from-scratch devices before sending, and when the from-scratch count passes the threshold or there is a server in the target a Required deployment drops to a second approval.
- Install window: named windows (several ranges per day, a range past midnight, excluded dates, a weekly preview) set the days and hours an install runs, and SCCM maintenance windows are read and a conflict is warned.

**Improvements**

- A ring strip on the software page, a ring cell on the product row and ring actions in the ⋯ menu; the product drawer has a Rings section and the run counts drill down to the device list.
- Two versions of the same product can coexist on Intune: the new version becomes a separate app assigned only to the first ring’s group, while the old version stays on the other groups.
