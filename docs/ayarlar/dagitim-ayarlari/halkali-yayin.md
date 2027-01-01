# Halkalı yayın

[English](../../../docs-en/ayarlar/dagitim-ayarlari/halkali-yayin.md)

Halkalı yayının ayarları üç yerden gelir: kanalın **genel dağıtım ayarları** (Uygulama ve Intune sayfaları), **halka seti** ve halkaları (**Yazılım Yönetimi › Halkalı dağıtım › Halka setleri**) ve ürüne özel ayarlar (**Ürün atamaları**). Bu sayfa değerlerin hangi sırayla çözüldüğünü, pencerelerin nasıl çalıştığını ve halka başına dağıtım ayarlarını anlatır. Kavramlar için [Halkalı dağıtım](../../yazilim-yonetimi/halkalar.md) sayfasına bakın.

## Ayarların çözümleme sırası

Bir halkanın etkin değeri şu sırayla belirlenir; üstteki, alttakini geçersiz kılar:

1. **Bu ürün** — ürüne özel ayar (yalnız sıkılaştırır).
2. **Halka** — halka setindeki halkanın değeri.
3. **Kanal genel ayarı** — [Uygulama](uygulama.md) ya da [Intune](intune.md) sayfasındaki varsayılan.
4. **Sabit varsayılan.**

Ekranda her etkin değerin yanında kaynağı **Genel** (2, 3 ve 4) ya da **Bu ürün** (1) olarak yazar.

Eşik ve bekleme değerlerinde ürüne özel ayar yalnız **sıkılaştırır**: bekleme uzayabilir, başarı ve kapsam eşiği yükselebilir, veri yaşı ve kesici eşikleri düşebilir. Gevşeten ya da geçersiz değer uygulanmaz. Hedef ürün bazında değişmez; farklı hedef için farklı halka seti gerekir.

## Halka başına dağıtım ayarları

Her halkanın **Dağıtım ayarları** bölümü, boş bırakıldığında kanalın genel ayarını kullanır.

### Uygulamalar (SCCM)

| Ayar | Açıklama |
|---|---|
| **Amaç** | Kullanılabilir ya da Gerekli. |
| **Halka açıldıktan sonra kullanılabilir olma** | Dağıtımın kullanılabilir olacağı an: halka açılışından sonra kaç dakika. |
| **Son tarih (halka açılışından sonra)** | Gerekli dağıtımda son tarih ofseti; kurulum penceresine yerleştirilir. |
| **Saat esası** | UTC ya da cihazın yerel saati. |
| **Kullanıcı bildirimi** | Software Center ve yeniden başlatma bildirimi düzeyi. |
| **Bakım penceresi dışında kur** | SCCM bakım penceresi dışında kuruluma izin verir. |
| **Bakım penceresi dışında yeniden başlat** | Yeniden başlatmanın bakım penceresi dışında yapılmasına izin verir. |

Bu alanlar halkanın **her** gönderiminde uygulanır: yayınla gelen ilk halka gönderimi, onay ya da ilke değişikliğinden sonra ilerletme turunun gönderdiği ilk halka ve sonraki halkaların açılışı aynı ayarla gider. **Yalnız güncelle** teslim biçiminde halka Güncelleme uygulamasıyla ilerler. Halka gönderiminin beklenen etkisi beklenmeyen yayılım izlemesine yazılır ([Devre kesici ve durdurma](../../yazilim-yonetimi/devre-kesici.md)): ilk halka ve ilerletme turunun açtığı **sonraki halkalar da** bu izlemeye girer — SCCM'de de Intune'da da. Beklenen etkinin çok üstüne çıkan bir halka gönderimi beklenmeyen yayılım durdurmasını tetikleyebilir. İlk halkayı ilerletme turu gönderdiyse aynı anda çalışan yayın onu ikinci kez göndermez; yayın geçmişinde ürün **zaten dağıtılmış** görünür. Gönderim beklerken ürünün halka koşusu kapandıysa (ürün halkadan çıkarıldı ya da yeni sürüm yerini aldı) yayın hiçbir şey göndermez; yayın geçmişinde ürün **atlandı** (koşu kapandı, gönderilmedi) görünür — SCCM'de de Intune'da da.

İçerik dağıtımı değişmez: içerik, halkalar açılmadan önce tüm dağıtım noktalarına gönderilir.

#### Halkalı üründe kaldırma ve onarım

Halkalı üründe **Kaldır** ve **Onar** dağıtımı da yalnız **açık halkaların** koleksiyonlarına gider; ürünün kendi hedef listesi ya da genel dağıtım ayarındaki koleksiyonlar (ör. All Workstations) kullanılmaz. Bu kural teslim biçimine bağlı değildir:

* **Uygulama ve güncelle** (InstallOrUpdate): kaldırma / onarım, sürümün koşusunun açık halkalarına gider.
* **Yalnız güncelle** (UpdateOnly): kurulum halkada "(Update)" uygulamasıyla gider. Kaldırma / onarım ise ürünün asıl uygulamasıyla yapılır, çünkü "(Update)" uygulamasının "güncelleme gerekli" gereksinimi güncel cihazda kaldırmayı / onarımı engeller. Hedef, Güncelleme koşusunun açık halkalarıdır. Kaldırma / onarım yeni koşu açmaz. Koşu yoksa hiçbir koleksiyona gönderilmez, **4526 Halkalı ürün dağıtılmadı** (neden: koşu yok) olayı yazılır ve dağıtım penceresinde ürün satırı **başarısız** görünür: "Gönderilmedi — açık halka yok". Önce halkayı başlatın (**Halkayı şimdi başlat** ya da kurma **Dağıt**) ya da halka dışı hedef için kural dışı gönderim isteyin.
* Kaldırma / onarım hiçbir teslim biçiminde koşu açmaz; ürün halkadan çıkarılıp yeniden alındığında iptal edilen sürümde de. Bu durumda da ürün satırı "Gönderilmedi — açık halka yok" ile başarısız görünür. Zamanlanmış kendini onarma (kurma) koşusu olmayan sürümde atlandı kalır.
* "Başarısız · açık halka yok" yalnız kullanıcının açık isteğinde görünür: dağıtım penceresinde seçilen Kaldır / Onar ya da elle başlatılan **Dağıt** / **Şimdi yayınla**. Eylem ürün özelleştirmesinden ya da genel dağıtım ayarından "Kaldır" geliyorsa zamanlanmış yayında açık halka yokken ürün satırı **atlandı** kalır (her zamanlanmış yayında başarısız satır ve giriş ekranında "yayın başarısız" bildirimi oluşmaz).
* Intune'da da aynı kural geçerlidir: halkalı üründe kaldırma ataması koşu açmaz, yalnız açık halka koşusunun açık halkalarının gruplarına atanır; açık halka yoksa hiçbir gruba atanmaz (4526) ve satır yukarıdaki gibi görünür. Intune'da hiç yayınlanmamış sürüm kaldırma için yayınlanmaz.
* Acil durdurma, koşu durdurma ve halka durdurma bayrakları kaldırma ve onarımda da denetlenir. Bayrak etkinse gönderim yapılmaz (4526, neden: durdurma).
* Halkalı üründe **Şimdi yayınla ve dağıt**, **Kaldırma dağıtımı gönder** ve **Kurma dağıtımına geri dön** pencerelerinde hedef seçici kapalıdır; hedefler güncel koşunun **açık halkalarının** koleksiyon / gruplarıdır (koşu yoksa ilk halka) ve pencere bunu belirtir. API ile halka dışı bir hedef ya da henüz açılmamış bir halkanın hedefi verilirse o ürün gönderilmez: bilet kalemi **Atlandı** olur (neden: halka dışı tek seferlik hedef / hedef açılmamış halkada), kalan ürünler gönderilir ve **Kayıtlar**'da 4526 *Halkalı ürün dağıtılmadı* nedeniyle yazılır. İstek yalnız hiçbir ürün kalmazsa ya da halka verisi okunamazsa reddedilir.
* Halka bu ürünü izlemese de (ör. halka seti tamamlanınca asıl uygulamanın doğrulanmış sürümle genel hedeflere gitmesi) acil durdurma etkinken halkalı ürüne gönderim yapılmaz.
* Halka dışı bir koleksiyona kaldırma / onarım için kural dışı gönderim (gerekçe + iki onay) kullanılır ([Onay akışı](../yonetim/onay-akisi.md#kural-dışı-gönderimin-sürümü-ve-süresi)).

### Intune

| Ayar | Açıklama |
|---|---|
| **Amaç** | Kullanılabilir ya da Gerekli. |
| **Halka açıldıktan sonra kullanılabilir olma** ve **Son tarih** | Kurulum zamanı ayarı (başlangıç ve son tarih). |
| **Saat esası** | UTC ya da cihazın yerel saati. |
| **Kullanıcı bildirimi** | Son kullanıcı bildirimleri. |
| **Yeniden başlatma bekleme süresi**, **geri sayım**, **erteleme süresi** | Yeniden başlatma davranışı (dakika). |
| **Teslim iyileştirme önceliği** | Arka planda ya da ön planda indirme. |

Intune halkalarında hedefler Entra ID grupları (dahil ve hariç) ve atama filtreleridir (dahil et / hariç tut). Birden çok halka açıkken atamalar birleştirilerek yazılır; diğer atamalara dokunulmaz.

Bir halkanın hariç grubu aynı uygulamada dahil atamalı bir grupsa (çoğunlukla önceki halkanın grubu), o grubun dışlaması yazılmaz ve önceki atama korunur. Intune bir grubu hariç tutunca o grubun aynı uygulamadaki dahil atamasını da iptal eder. Bu durumda **4529 Halka hariç grubu uygulanmadı** olayı yazılır. Halka seti kaydında önceki halkanın dahil grubu sonraki halkada hariç grup olarak seçilemez. Ayrıntı: [Halkalar arası çakışma](../../yazilim-yonetimi/halka-cakismasi.md#intune-hariç-gruplar).

## Pencereler

Pencereler adlandırılmış ve yeniden kullanılabilir zaman aralıklarıdır. SCCM bakım penceresinden farkları ve neden ayrı oldukları: [Bakım penceresi ve kurulum zamanı](../../yazilim-yonetimi/bakim-penceresi-ve-kurulum-zamani.md). **Pencereler** düğmesi (Halka setleri sekmesi) pencereleri listeler, düzenler ve siler; aynı liste üç yerde seçilir:

| Kullanım | Anlamı |
|---|---|
| **Halka açma penceresi** (halka seti) | Easy2Patch'in sonraki halkayı açabileceği (dağıtımı oluşturabileceği) saatler. |
| **Kurulum penceresi** (halka) | Halkanın son tarihinin yerleştirildiği saatler. |
| **Ürüne özel kurulum penceresi** | Bir ürün için halkanın kurulum penceresinin yerine geçer. |

* Her gün için birden çok saat aralığı, 15 dakika çözünürlük, gece yarısını aşan aralık ve tüm gün tanımlanabilir.
* **Hariç tarihler** (tatil, kapanış) o günü kapatır.
* **Saat esası:** sunucu saati, UTC ya da cihaz yerel saati. Cihaz yerel saati seçilse bile pencere sunucu saatiyle değerlendirilir; pencere düzenleyicisi bunu belirtir.
* **Önizleme:** haftalık ızgara, haftalık açık saat toplamı, şu anki durum ve sonraki açılış.
* Bir pencereyi değiştirmek, onu kullanan her halka setini, halkayı ve ürünü etkiler; düzenleyici etkilenenlerin sayısını gösterir.
* **Her zaman** sistem penceresidir; değiştirilemez ve silinemez. Kullanımdaki pencere silinemez.
* Gün sırası arayüzde pazartesiden başlar.

### Son tarih ve kurulum penceresi

Halka açıldığında son tarih "açılış + ofset" olarak hesaplanır ve kurulum penceresinin ilk açılışına ertelenir; son tarih hiçbir zaman öne alınmaz. Pencere hiç açılmıyorsa son tarih ertelenmeden "açılış + ofset" olarak kalır.

### SCCM bakım penceresi

Easy2Patch SCCM bakım pencerelerine **yazmaz**; yalnız okur ve halka önizlemesinde not düşer:

* koleksiyonda bakım penceresi yok (kurulum kısıtlanmaz),
* yalnız yazılım güncellemesi ya da görev dizisi bakım pencereleri var,
* **en az bekleme** süresi hiçbir bakım penceresini kapsamıyor,
* kurulum penceresi bakım pencereleriyle hiç örtüşmüyor ya da bazı açılışları bakım penceresi dışında kalıyor,
* **Bakım penceresi dışında kur** açık olduğundan bakım penceresi kuruluma engel olmuyor.

Notlar yalnız halkanın hedef koleksiyonunda tanımlı pencerelere bakar. Cihazın başka koleksiyonlardan aldığı pencereler ve uygulamanın en uzun çalışma süresinin pencereye sığıp sığmadığı notlarda hesaba katılmaz; ayrıntı ve sorun giderme: [Bakım penceresi ve kurulum zamanı](../../yazilim-yonetimi/bakim-penceresi-ve-kurulum-zamani.md).

Intune'da uygulama bakım penceresi yoktur; kurulum penceresi son tarihi yerleştirir.

## Etki önizlemesi ve ikinci onay eşiği

Gerekli amaçlı bir gönderimden önce Easy2Patch hedefin etkisini hesaplar: hedefteki cihaz sayısı, üründe zaten kurulu olanlar, **sıfırdan kurulacak** cihazlar, sunucu ve etki alanı denetleyicisi sayısı, işletim sistemi dağılımı ve verinin okunma zamanı. **Onay ilkesi › Etki eşiği aşılınca onay iste** ayarı açıksa, şu durumlardan biri varsa gönderim **ikinci bir onay** ister:

| Ölçüt | Varsayılan eşik |
|---|---|
| Sıfırdan kurulum oranı | Hedefin %20'sinden fazla |
| Sıfırdan kurulum sayısı | 50 cihazdan fazla |
| Hedefte sunucu | Varsa her zaman |

* **SCCM kullanıcı koleksiyonu:** hedef bir kullanıcı koleksiyonuysa cihazlar, kullanıcıların SCCM'deki etkin birincil cihazlarından sayılır. Birincil cihazı bilinmeyen kullanıcı, işletim sistemi bilinmeyen ve sıfırdan kurulacak bir cihaz olarak sayılır. Üyesi bir kullanıcı grubu olan ya da kullanıcı bilgisi okunamayan koleksiyonda etki **hesaplanamadı** olur. Bu durumda gönderim, etki onayı açıksa onaya düşer. Yalnız cihaz koleksiyonlarına giden gönderim kullanıcı bilgisinden etkilenmez.
* Eşik yalnız **Gerekli** amaçta uygulanır. **Kullanılabilir** amaçta önizleme gösterilir ama onaya düşmez; çünkü kullanıcı Software Center'dan kendisi ister ve kurar.
* Eşikler yalnız sıkılaştırılabilir (oran en çok %20, sayı en çok 50); genel eşik varsayılandan, ürüne özel eşik genel eşikten gevşek olamaz. Sunucu onayı kapatılamaz.
* Onaylanan plan en çok 24 saat geçerlidir ve bir kez yürütülür.
* Ayar açıkken veri okunamazsa gönderim yapılmaz (ikinci onay istenir).
* **Etki eşiği aşılınca onay iste** varsayılan olarak **kapalıdır**: eşik aşımı ve hesaplanamayan etki onay istemez, gönderim ve halka geçişi otomatik sürer; aşım olay günlüğüne bilgi olarak (2534) yazılır, eşik alanlarında etkin değer **Yalnız uyarı** görünür. Ayrıntı ve ayar kapatıldığında bekleyen taleplerin ne olduğu: [Onay akışı](../yonetim/onay-akisi.md#etki-eşiği-aşılınca-onay). Halka kartındaki **Onaylı** geçiş kipi bu ayardan etkilenmez.
* İkinci onayı varsayılan olarak gönderimi yapan kişi veremez. Tek yöneticili ortamda **Onay bekleyenler › Onay ilkesi** (ya da **Eşikler › Onay ilkesi**) kartındaki **Talep sahibi kendi isteğini onaylayabilir** ayarı açılabilir (yalnız Administrator; kendi kararında not zorunlu): [Onay akışı](../yonetim/onay-akisi.md#talep-sahibinin-kendi-onayı).

## Hesap dışı cihazlar

Kapalı olan ya da hiç açılmayacak cihazlar halkanın başarı ve raporlama oranlarını aşağı çeker; halka bu yüzden geçemeyebilir. Halka bu cihazları iki yolla **hesap dışı** bırakabilir. Hesap dışı cihazın kurulumu sürer ve cihaz koleksiyonda ya da grupta kalır; yalnız bu halkanın geçiş ve devre kesici hesabına girmez. Cihaz sonradan sonuç bildirirse kendiliğinden yeniden hesaba girer.

### Otomatik kural

Halka kartındaki **Görülmeyen cihazı hesaba katma** ayarı (halka setinde, halka başına) açıkken, halka açıldığı anda **X günden uzun süredir** görülmeyen cihaz o halkanın hesabına girmez.

| Ayar | Değer |
|---|---|
| **Görülmeyen gün sayısı** | 1 – 90 gün |
| Varsayılan | Yeni setlerde açık, 7 gün. Mevcut setlerde kapalıdır; yönetici açar. |
| Kapalı | Hiçbir cihaz otomatik olarak hesap dışı bırakılmaz. |

* **Dayanak anı halkanın açıldığı andır.** Cihazın son görülmesi, halkanın açılışından X günden daha önceyse (ya da cihaz hiç görülmediyse) cihaz hesap dışıdır; tam X gün önce görülen cihaz hesapta kalır. Halka açıldıktan **sonra** kaybolan cihaz bu kuralla çıkmaz: sayılmaya ve **Geri dönmeyen** ölçütüne girmeye devam eder. Böylece yamadan sonra kapanan cihazlar kendiliğinden gizlenmez.
* Son görülme zamanı SCCM'de istemcinin son etkin zamanından, Intune'da cihazın son eşitleme zamanından gelir.
* Her ölçümde yeniden değerlendirilir; cihazın son görülmesi dayanağın içine girerse cihaz hesaba döner.
* Ayar yalnız ayardan sonra açılan koşulara uygulanır. Açık koşu, açıldığı andaki halka seti kopyasıyla sürer ([Halkalı dağıtım](../../yazilim-yonetimi/halkalar.md)); açık koşuda takılan cihazlar el ile çıkarılır.

### El ile çıkarma ve geri alma

**Yazılım Yönetimi › Halkalı dağıtım › Koşular** sekmesinde halkanın **Cihazlar** panelinde bir ya da birden çok cihaz seçilir (tek seferde en çok 500). **Hesaptan çıkar** gerekçe ister (3 – 500 karakter); gerekçe kayda ve denetim günlüğüne yazılır. **Hesaba geri al** seçili hesap dışı cihazları yeniden hesaba katar.

| Cihaz durumu | Hesaptan çıkarılabilir mi? |
|---|---|
| Çevrimdışı, Doğrulanamadı, Geri dönmeyen, Sürüyor | Evet |
| Başarılı, Uygulanamaz | Hayır; zaten sonucu belli |
| **Hatalı** | **Hayır.** Hatalı kurulum yamanın gerçek bir sorun sinyalidir; çözümü yeniden denemektir, cihazı hesaptan çıkarmak değil. |

* **Geri dönmeyen** cihaz çıkarılabilir; ancak devre kesicinin açtığı durdurma yine **Sürdürme talebi** onayı ister.
* El ile çıkarma yalnız **bu koşu ve bu halka** için geçerlidir; halkanın sonraki koşularına taşınmaz. Hiç açılmayacak cihaz için kalıcı çözüm cihazı koleksiyondan ya da gruptan çıkarmaktır.
* İşlem halka **Hedeflendi**, **Ölçülüyor**, **Beklemede** ya da **Durduruldu** iken ve koşu etkin ya da durdurulmuşken yapılır. Geçmiş ya da kapanmış koşuda yapılamaz.
* El ile çıkarılan cihaz **kesin bir sonuç** (başarılı, hatalı, uygulanamaz) bildirirse kendiliğinden hesaba döner; **Sürüyor** durumu geri döndürmez.
* El ile işlem otomatik işaretin üstüne yazar. Otomatik hesap dışı bir cihaz el ile **Hesaba geri al**ınırsa otomatik kural o cihaza bu koşuda bir daha uygulanmaz.
* Her el ile işlem denetim kaydına (kim, kaç cihaz, gerekçe) yazılır.
* İşlem sonucunda atlanan cihazlar nedeniyle bildirilir: durumu uygun değil, halkada değil, zaten o durumda.

Cihaz listesinde **Hesap** sütunu cihazın otomatik ya da el ile hesap dışı olduğunu gösterir; üzerine gelince kişi, zaman, gerekçe ve son görülme görünür. **Son görülme** sütunu cihazın son görülme zamanını, **Hesap dışı** çipi hesap dışı cihazları süzer. CSV dışa aktarımı **Hesap**, **Çıkaran**, **Gerekçe** ve **Son görülme** sütunlarını içerir.

### Halka ekranına etkisi

* Durum sayıları (**Hedeflenen**, **Başarılı**, **Çevrimdışı** vb.) bütün cihazları, gerçek durumlarıyla gösterir.
* **Hesap dışı** kutucuğu hesap dışı cihaz sayısını (otomatik ve el ile ayrı) gösterir; sayıya tıklayınca liste süzülür.
* Başarı, raporlama kapsamı, hata oranı ve geri dönmeyen oranı ile devre kesici yalnız **hesaptaki** cihazlardan hesaplanır. Hesap dışı cihaz hedeflenen, uygulanabilir hedef, raporlayan, başarılı ve kesici paydalarının hepsinden çıkar.
* **En az rapor veren cihaz** eşiği hesaptaki uygulanabilir cihaz sayısıyla sınırlı kalır; küçük bir halkada tek cihaz çıkarmak halkayı kilitlemez. Halkada hesap dışı cihaz varken hesaptaki uygulanabilir cihaz kalmazsa halka **uygulanabilir cihaz yok** diye geçmez; **En az rapor veren cihaz** ölçütü tutmaz.
* Devre kesici satırlarında oranlar ve sonuçlar sunucunun hesapladığı değerlerdir; ekranda bütün cihaz sayılarından yeniden hesaplanmaz.

### %30 tavanı ve onay

Hesap dışı cihaz oranı, halkanın tüm hedefinin **%30**'unu aşarsa halka diğer şartlar sağlansa bile kendiliğinden geçmez; mevcut **Onay bekleyenler** akışına düşer ve bir onaylayan karar verir. Oran = hesap dışı cihaz / (hesaptaki cihaz + hesap dışı cihaz). Geçiş şartları tablosunda **Hesap dışı cihaz oranı** satırı, ilerleme kipi **Otomatik** olan halkada tavan aşılınca **Onay gerekir** gösterir; **Onaylı** ve **Elle** kipte satır yalnız bilgi amaçlı **Aşıldı** gösterir. Onay talebinin özetinde oran ve hesap dışı cihaz sayısı yer alır. Onay, verildiği andaki hesap dışı cihaz sayısını kapsar.

Talep **reddedilir**, **süresi dolar** ya da **geri çekilirse** halka beklemede kalır ve **Sonraki halkaya geç** yerine **Yeniden onay iste** düğmesi görünür (ilerleme kipi Otomatik olsa da; `rollout.advance` ve kanalın yazma izni gerekir). Düğme aynı oran için yeni bir onay talebi açar. İlerleme kipi **Otomatik** olan halka, onay gelmeden **en çok bekleme** süresini doldurursa da **Beklemede** kalır ve talep ret / süre dolumu / geri çekme ile kapanınca aynı düğme görünür. Reddedildikten sonra oran tavanın altına inmişse düğme **Sonraki halkaya geç** olur ve halka hemen geçer. Onay, verildiği andaki hesap dışı cihaz sayısını kapsar: sayı onaydan sonra artarsa onay geçersiz sayılır ve yeni onay istenir; oran tavanın altına inerse bekleyen talep kendiliğinden geri çekilir.

### Raporlara ve uyuma etkisi

Hesap dışı bırakma yalnız halkanın geçiş ve kesici hesabını değiştirir. Uyum, CVE ve diğer raporlar bütün cihazları saymaya devam eder; cihazın dağıtım hedefi değişmez.

### Başarı eşiği

| | Değer |
|---|---|
| Önerilen ve varsayılan başarı oranı | Tüm halkalarda **%90** |
| Sert taban | **%80**; altındaki değer kaydedilmez |
| %80 – %90 arası | Kaydedilir; halka kartında ve **Kontroller** panelinde uyarı çıkar |

Mevcut setlerdeki değerler kendiliğinden değişmez; yönetici düzenler. Raporlama kapsamı tabanı %80 olarak kalır. Ayrıntı: [Halkalı dağıtım › Geçiş şartları ve varsayılanlar](../../yazilim-yonetimi/halkalar.md#geçiş-şartları-ve-varsayılanlar).

### Gerekli izin

Hesaptan çıkarma ve geri alma, elle geçiş gibi geçiş kararını etkilediği için **`rollout.advance`** ve kanalın yazma izni ister; lisans kanalı kapsamalıdır. İzni olmayan kullanıcıda seçim kutuları görünmez, sunucu ayrıca denetler.

## İzinler

| İşlem | İzin |
|---|---|
| Halka setlerini, pencereleri ve atamaları görme | `rollout.view` |
| Halka seti, pencere ve ürün ataması değiştirme | `rollout.manage` + kanalın yazma izni |
| Elle geçiş, acil durdurma ve acil durdurmadan çıkış, sürdürme talebi | `rollout.advance` + kanalın yazma izni |
| Cihazı halkanın hesabından çıkarma / geri alma | `rollout.advance` + kanalın yazma izni |
| Onay taleplerine karar verme | `approvals.decide` |

Lisans kanal başınadır: Uygulamalar (SCCM) için Advanced, Enterprise ya da Demo; Intune için Enterprise ya da Demo. Pencereler kanaldan bağımsızdır ve herhangi bir halka kanalının lisansıyla kullanılır.

## Gereksinimler

* **Intune:** Entra uygulama kaydında `GroupMember.Read.All` uygulama izni ve yönetici onayı ([Intune bağlantısı](../baglanti-ayarlari/intune.md)).
* **SCCM:** SCCM bağlantısı tanımlı olmalı; bakım penceresi bilgisi SCCM veritabanından okunur.
* **Yalnız güncelle teslim biçimi:** katalog şablonu 4.1.0 ve üzeri ([Halkalı dağıtım › Teslim biçimi](../../yazilim-yonetimi/halkalar.md#teslim-biçimi-sccm)).

Destek için support@easy2patch.com adresine yazabilir, belgelere docs.easy2patch.com adresinden ulaşabilirsiniz.
