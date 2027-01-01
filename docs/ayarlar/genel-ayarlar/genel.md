# Genel

[English](../../../docs-en/ayarlar/genel-ayarlar/genel.md)

**Ayarlar › Genel Ayarlar › Genel** sayfası indirme ve zaman aşımı ayarlarını, sunucunun disk kullanımını ve ayar dışa / içe aktarma düğmelerini içerir. Giriş deneme sayısı, kilitlenme süresi ve oturum süreleri **Giriş** sayfasındadır ([Giriş (Captcha / 2FA)](giris-ve-2fa.md)).

Bu sayfayı Root görmez ([Root hesabı](../../arayuz/roller-ve-gorunurluk.md#root-hesabı)).

![Genel ayarlar ve disk kullanımı](../../.gitbook/assets/ayarlar-genel.png)

## Ayarlar

| Alan | Varsayılan | Sınırlar | Açıklama |
|---|---|---|---|
| **İndirme yolu** | Sunucudaki ilk yerel disk | Yerel sabit diskin kökü (ör. `D:\`) | Kurulum dosyalarının indirildiği ve paketlerin hazırlandığı sürücü. Klasörler bu sürücüdeki **Download** klasörü altında oluşur (ör. `E:\Download`; alanın altında tam yol yazar). Ayrıntı: [İndirme klasörleri](#indirme-klasörleri). Sürücüde yeterli boş alan olmalıdır. |
| **İndirme yeniden deneme** | 2 kez | 1–5 | Bir kurulum dosyası hiç ilerleme olmadan art arda bu sayıda başarısız olursa indirme durur ve o ürünün yayını hata ile biter. İlerleme sağlayan denemeler sayılmaz; kopan indirme kaldığı yerden sürer. |
| **Dosya indirme süre sınırı (dk)** | 120 dk | 1–360 | Tek bir kurulum dosyasının indirilmesi için tanınan toplam süre; kaldığı yerden devam eden denemeler dahildir. Süre dolunca inen kısım saklanır ve sonraki yayında kaldığı yerden sürer. Yavaş bağlantılarda ve büyük paketlerde artırın. |
| **İndirme duraksama süresi (sn)** | 120 sn | 30–900 | Kaynaktan hiç veri gelmeden beklenecek en uzun süre. Süre dolunca bağlantı yenilenir ve indirme kaldığı yerden sürer. |
| **Zamanlanmış işlem zaman aşımı (saat)** | 6 saat | 4–12 | Bir yayın çalışmasının (zamanlanmış ya da elle) tamamına tanınan en uzun süre. Süre aşılırsa çalışma durdurulur; böylece askıda kalan bir yayın sonraki planları engellemez. |
| **Tam yayın denetimi aralığı (saat)** | 6 saat | 0–168 | Zamanlanmış yayın çalışmaları, önceki çalışma temiz bittikten sonra hiçbir şey değişmediyse (katalog, plan, izleme, ürün özelleştirmeleri, ayarlar) atlanır. Değişiklik olmasa da bu sıklıkta en az bir tam çalışma yapılır; SCCM, WSUS ya da Intune üzerinde doğrudan yapılan değişiklikler de böylece fark edilir. **0 = hiçbir şey atlanmaz**, her zamanlanmış çalışma tam çalışır. Ayrıntı: [Değişmemiş çalışmaların atlanması](#değişmemiş-çalışmaların-atlanması). |
| **Rapor başlıklarındaki şirket adı** | Boş (Easy2Patch yazılır) | en çok 100 karakter | Raporların başlığında ve açıklamalarında görünen şirket adı (ör. "Contoso 3rd-Party Update Analysis"); rapor ekranı, dışa aktarma, zamanlanmış e-posta ve arama sonuçları aynı adı gösterir. Boş bırakılırsa **Easy2Patch** yazılır. WSUS / SCCM güncellemelerini yayıncıya göre süzen **Company** değerinden (varsayılan ARKSOFT) **ayrıdır** ve onu değiştirmez; yapılandırma dışa aktarmasına bu sayfanın diğer alanlarıyla birlikte girer. |
| **İşlem başına zaman aşımı (sn)** | 900 sn | 60–3600 | Tek bir ürünün paketlenmesi ve yayınlanması için tanınan en uzun süre. Dosya indirme ve Intune'a yükleme süresi bu süreye sayılmaz. Süre aşılırsa o ürünün işlemi durdurulur ve hata olarak kaydedilir. |
| **Disk alanı düşük sınırı (GB)** | 10 GB | 1–1000 | Sürücüde boş alan bu değerin altına düşünce **3602 Disk alanı düşük** olayı yazılır. **Disk dolu sınırından büyük** olmalıdır. Ayrıntı: [Disk alanı uyarıları](#disk-alanı-uyarıları). |
| **Disk dolu sınırı (GB)** | 2 GB | 1–500 | Sürücüde boş alan bu değerin altına düşünce **7602 Disk dolu** (kritik) olayı yazılır; indirme ve yayın başarısız olabilir. **Disk alanı düşük sınırından küçük** olmalıdır; aksi halde kayıt reddedilir. |
| **Geçici klasör üst sınırı (GB)** | 50 GB | 1–2000 | İndirilen kurulum dosyalarının klasörü (`Download\Temporary`) bu boyutu aşınca **3603 Geçici klasör büyük** olayı yazılır. |
| **Yalnızca güvenilir SSL siteleri** | Açık | — | Açıkken dosyalar yalnızca sertifikası geçerli ve güvenilir olan `https://` adreslerinden indirilir. Kapatmak güvenliği azaltır; kapatmanız gerekiyorsa sorunlu üretici adresini inceleyin. |

> [!NOTE]
> İndirme sürücüsünü değiştirdiğinizde Easy2Patch kaydetmeden önce sürücüyü denetler: değer bir sürücünün kökü olmalı (ör. `D:\`; `D:\Klasör` gibi bir alt klasör kabul edilmez), sürücü sunucuda bulunmalı ve hazır olmalı, **yerel sabit disk** olmalı (ağ, çıkarılabilir ya da CD sürücüsü olamaz) ve uygulama havuzu `<sürücü>\Download` klasörünü oluşturup içine yazabilmelidir. Denetim geçmezse ayar kaydedilmez ve nedeni alanın altında yazar. Yazma izni yoksa Easy2Patch web uygulamasının hizmet hesabına (uygulama havuzu kimliği) `<sürücü>\Download` klasöründe **Değiştirme** izni verin.

## Büyük dosyalar ve kesintili bağlantılar

* Bağlantı koparsa indirme baştan değil kaldığı yerden sürer. İnen kısım yayın klasöründe saklanır; sonraki denemede, sonraki yayın çalışmasında ve sunucu yeniden başladıktan sonra kullanılır. Dosya bitince katalog özetiyle (SHA-1 / SHA-256) doğrulanır; tutmazsa dosya silinir ve sonraki denemede baştan indirilir.
* Kaynaktan **İndirme duraksama süresi** kadar hiç veri gelmezse bağlantı yenilenir.
* Dosya indirme ve Intune'a yükleme süresi **İşlem başına zaman aşımı**'na sayılmaz; tavan **Zamanlanmış işlem zaman aşımı**'dır.
* Yarım kalan indirmeler 7 gün saklanır; ürünün sürümü katalogdan düşünce klasörüyle birlikte silinir.
* Vekil sunucu / güvenlik duvarı kısmi indirme isteklerine (HTTP `Range` başlığı, `206 Partial Content` yanıtı) izin vermelidir. İzin vermezse dosya her denemede baştan iner ve olay günlüğünde "Kaynak kaldığı yerden devamı desteklemiyor" uyarısı görünür.
* Yükseltmede **Dosya indirme süre sınırı** en az **İşlem başına zaman aşımı** kadar olacak şekilde bir kez yukarı ayarlanır (hiç kısaltılmaz).

## İndirme klasörleri

İndirme sürücüsü olarak `E:` seçildiğinde dosyalar şöyle yerleşir:

| Klasör | İçindekiler | Temizlik |
|---|---|---|
| `E:\Download\Temporary\<paket kimliği>\` | Ürünlerin indirilen kurulum dosyaları ve SCCM / WSUS / Intune için hazırlanan paket içeriği. Önbellektir; aynı sürüm yeniden yayınlanırken yeniden indirilmez. | Katalogda artık bulunmayan sürümlerin klasörleri her başarılı katalog eşitlemesinden sonra kendiliğinden silinir ([Bakım](bakim.md)). |
| `E:\Download\Temporary\IntuneWin\` | Intune paketi (`.intunewin`) hazırlanırken kullanılan iş klasörü. | Paket Intune'a yüklendikten sonra (başarılı ya da başarısız) silinir. |
| `E:\Download\<yükleme kimliği>\` | Özel uygulama için yüklediğiniz kurulum dosyaları. Tek kopya olabilir; **dosya yedeğinize dahil edin**. | Yarım kalmış ve 24 saatten eski yüklemeler kendiliğinden silinir; tamamlanmış yüklemelere dokunulmaz. |
| `E:\Download\Extract\`, `E:\Download\Deployment\Publish\` | Katalog içe aktarılırken açılan dosyalar. | Katalog işi bitince silinir. |

Seçilen sürücüyü kullanmayanlar: günlükler (`<site>\Logs`, [Günlükler](../../sorun-giderme/gunluk-dosyalari.md)), rapor dışa aktarma ve tanılama paketleri (uygulama havuzunun geçici klasörü, kısa süreli) ve SCCM içerik paylaşımı ([Uygulama dağıtımı (SCCM)](../dagitim-ayarlari/uygulama.md)).

## Değişmemiş çalışmaların atlanması

Her kanalın zamanlanmış planı sık aralıklarla (ör. saatlik) çalışabilir. Her çalışmanın başında Easy2Patch kanalın girdilerinin kısa bir özetini çıkarır: katalog sürümü, plandaki ürünler, ürün özelleştirmeleri, ilgili ayarlar ve hedefteki izleme kayıtları. Aşağıdakilerin **hepsi** doğruysa çalışma hiç başlamaz; bilet açılmaz, kanal kilitlenmez, hedefe dokunulmaz ve **Kayıtlar › Görevler** sekmesinde görev **atlandı: değişiklik yok** olarak görünür:

* çalışma zamanlanmış plandan başlamıştır (**elle** başlatılan yayınlar ve **Planı şimdi çalıştır** her zaman tam çalışır),
* önceki tam çalışma temiz bitmiştir (hata, zaman aşımı, atlanan ya da bekleyen ürün, WSUS'ta bekleyen eşitleme yoktur),
* girdiler ve izleme kayıtları önceki çalışmanın sonundaki haliyle aynıdır,
* **Tam yayın denetimi aralığı** dolmamıştır.

Hedef sistemde (SCCM, WSUS ya da Intune) elle yapılan değişiklikler Easy2Patch veritabanına yansımadığı için özet değişmez. Bu yüzden aralık dolduğunda, hiçbir şey değişmemiş olsa bile tam bir çalışma yapılır; hedefte elle silinen nesneler bu çalışmada fark edilir ve yeniden yayınlanır. Aralığı kısaltmak elle yapılan değişiklikleri daha çabuk yakalar, uzatmak sunucuyu daha az yorar. **0** girerseniz atlama tamamen kapanır.

> [!NOTE]
> Katalog, plan, ürün özelleştirmesi ya da ayar değiştiğinde bir sonraki zamanlanmış çalışma aralığın dolmasını beklemeden tam çalışır.

## Disk kullanımı

Sayfanın sağındaki **Disk kullanımı** paneli sunucunun disk durumunu canlı gösterir:

* **İndirme sürücüsü:** Kullanım yüzdesi, kullanılan / boş / toplam alan. Doluluk %75'i geçerse sarı, %90'ı geçerse kırmızı gösterilir ve "Boş alan azalıyor; geçici dosyaları temizlemeyi düşünün" uyarısı çıkar.
* **Sürücüler:** Sunucudaki tüm sürücülerin boş alanı ve doluluk oranı.
* **Easy2Patch klasörleri:** Klasör başına kapladığı alan: **Yüklenen dosyalar (özel uygulamalar)**, **Açılan paketler**, **Dağıtım içeriği**, **Yayın paketleri**, **İndirilen kurulum dosyaları (önbellek)**, **Günlükler**; Microsoft Store uygulamaları kullanılıyorsa **Store uygulama içeriği (önbellek)**, geçici klasör tanımlı değilken ya da ona ulaşılamazken kullanılan Windows geçici klasöründe Store içeriği varsa **Store uygulama içeriği (Windows geçici klasörü)** ve **Store içerik paylaşımı (SCCM kaynağı)** (paylaşım tanımlı değilse ya da ona ulaşılamıyorsa bu satır görünmez). Her dosya bir kez sayılır: bir klasörün listede ayrıca görünen alt klasörleri onun toplamına girmez.
* Sunucu adı, işletim sistemi ve çalışma süresi.

**Geçici dosyaları temizle** düğmesi **Bakım** sayfasını açar ve doğrudan **Geçici klasörü temizle** satırına götürür; satırda verinin klasörü, boyutu ve tahmini kazanç yazar ([Bakım](bakim.md#hangi-veri-ne-kadar-yer-tutuyor)). Disk bilgisi alınamazsa "Disk bilgisi alınamadı" yazar.

### Disk alanı uyarıları

Easy2Patch indirme sürücüsünü ve sunucunun geçici klasörünün bulunduğu sürücüyü (farklıysa) 15 dakikada bir denetler:

| Olay | Ne zaman |
|---|---|
| **3602 Disk alanı düşük** | Boş alan **Disk alanı düşük sınırının** altında (varsayılan 10 GB). |
| **7602 Disk dolu** | Boş alan **Disk dolu sınırının** altında (varsayılan 2 GB); indirme ve yayın başarısız olabilir. |
| **3603 Geçici klasör büyük** | İndirilen kurulum dosyaları (`Download\Temporary`) **Geçici klasör üst sınırını** geçti (varsayılan 50 GB; en çok 6 saatte bir ölçülür). |

Üç sınırı yukarıdaki **Ayarlar** tablosundan değiştirebilirsiniz; olayı üreten denetim, olay günlüğü, SIEM, e-posta ve Teams aynı sınırı kullanır. Dolu sınırı her zaman düşük sınırından küçük olmalıdır (sunucu çelişkili değeri kaydetmez). Yeni değer bir sonraki denetimde, en geç 15 dakika içinde uygulanır. Ayar boş ya da eski bir kayıtta yoksa varsayılan değerler (10 / 2 / 50 GB) kullanılır; ayar yapılandırma dışa aktarmasına girer.

Olay durum değişince yazılır; durum sürerse en çok günde bir tekrarlanır. Olayda sürücü ve rolü (indirme sürücüsü ya da geçici klasör sürücüsü) yazar; geçici klasör indirme sürücüsündeyse sürücü bir kez izlenir. Olaylar olay günlüğüne ve SIEM'e gider; "Disk alanı düşük" ve "Disk dolu" hazır uyarı kurallarıyla (ayrıca **Geçici klasör büyük**, **Geçici klasör temizlenemedi** ve **Otomatik temizlik yapıldı**) e-posta, Teams ya da uygulama içi bildirim alabilirsiniz ([Uyarı kuralları](../uyarilar/uyari-kurallari.md)).

## Giriş bilgi ekranı

Disk panelinin altındaki **Giriş bilgi ekranı** kartı, girişte açılan **Dikkat gerektiren durumlar** penceresinin sizin için durumunu gösterir. "30 gün gösterme" ile susturduysanız bitiş tarihi ve **Yeniden göster** düğmesi görünür; düğme susturmayı kaldırır ve pencere bir sonraki girişinizde (koşul varsa) yeniden açılır. Susturulmamışsa kart **Açık** yazar. Kart yalnız pencereyi alan rollere (Administrator, Application Manager, Update Manager, Intune Manager) görünür. Ayrıntı: [Giriş bilgi ekranı](../../arayuz/giris-bilgi-ekrani.md).

## Ayarları dışa / içe aktarma

Sayfanın altındaki **Ayarları dışa aktar** ve **Ayarları içe aktar** düğmeleri ayarlarınızı bir dosyaya yazar ya da başka bir sunucudan alınmış (veya Easy2Patch 3) dosyayı önizleyip uygular. Düğmeler yalnız **Administrator** rolüne görünür. Ayrıntı: [Ayarları dışa / içe aktarma](../ayarlari-disa-ice-aktarma.md).
