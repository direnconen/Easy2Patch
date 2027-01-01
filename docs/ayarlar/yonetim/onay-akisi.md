# Onay akışı

[English](../../../docs-en/ayarlar/yonetim/onay-akisi.md)

Bazı işlemler tek kişinin kararıyla uygulanmaz: halkalı dağıtımda **Onaylı** halkaya geçiş, durdurmanın sürdürülmesi, eşiği aşan bir gönderim ve halka dışı gönderim bir **onay talebi** açar. Talepler **Yazılım Yönetimi › Onay bekleyenler** sayfasında toplanır. Menüdeki rozet, karar verebileceğiniz bekleyen talep sayısını gösterir.

## Onay türleri

| Tür | Ne zaman açılır | Onay şartı |
|---|---|---|
| **Halka geçişi** | Onaylı halkanın geçiş şartları sağlandığında (**Sonraki halkaya geç** ya da otomatik değerlendirme) | Bir onay |
| **Devre kesici sürdürme** | Devre kesici ya da beklenmeyen yayılım durdurmasını kaldırmak için | Bir onay |
| **Acil durdurma sürdürme** | Yalnız önceden açılmış talepler: acil durdurmadan artık onaysız, tek tıkla çıkılır ve açık talep çıkışta geri çekilir | Bir onay (talep eden iki onay isteyebilir) |
| **Eşik aşıldı** | Gerekli amaçlı gönderimde sıfırdan kurulum ya da sunucu eşiği aşıldığında ya da etki hesaplanamadığında ([Etki önizlemesi](../dagitim-ayarlari/halkali-yayin.md#etki-önizlemesi-ve-ikinci-onay-eşiği)) — **yalnız** aşağıdaki **Etki eşiği aşılınca onay iste** ayarı açıkken | Onaylı plan; en çok 24 saat geçerli, bir kez yürütülür |
| **Kural dışı gönderim** | Halka kuralı dışında bir gönderim için | Gerekçe (en az 10 karakter), plan ve en az iki farklı onaylayan; plan yalnız onaylanan sürüm için, onaydan sonra en çok 24 saat geçerli, bir kez yürütülür |
| **Halka dışı dağıtımı kaldırma** | Kanalda Easy2Patch'in oluşturmadığı bir dağıtımın kaldırılması istendiğinde | Bir onay |

Aynı konu için aynı anda tek bekleyen talep olur: aynı halka için ikinci kez **Sonraki halkaya geç** denendiğinde yeni talep açılmaz, mevcut talebe bağlantı verilir.

**Halka geçişi talebinin sahibi Sistem'dir.** Talebi geçiş şartlarını değerlendiren halka motoru açar; **Sonraki halkaya geç** düğmesi yalnız değerlendirmeyi beklemeden yaptırır. Düğmeye basan kişi talep sahibi sayılmaz (ayrıntıda tetikleyen olarak kayıtlıdır): ilerletme turu talebi önce açmış olsa da kullanıcı önce basmış olsa da kural aynıdır. Bu nedenle halka geçişi talebini düğmeye basan kişi de onaylayabilir (onaylayan rol kısıtı geçerlidir) ve bu talep kullanıcı tarafından geri çekilmez.

* **Reddedilen geçiş:** halkanın son geçiş talebi reddedildiyse ilerletme turu yeni talep açmaz. Bu durumda **Sonraki halkaya geç** reddi yeniden onaya taşır ve açılan talebin sahibi **düğmeye basan kişidir**: **Talep sahibi kendi isteğini onaylayabilir** ayarı kapalıyken aynı kişi bu talebi onaylayamaz; başka bir onaylayan gerekir.
* **Onaylanmış geçiş:** talep onaylandı ama ilerletme turu henüz kullanmadıysa **Sonraki halkaya geç** ikinci talep açmaz; onaylanan talep hemen kullanılır ve halka geçer (karar kaydında kural `approved-gate`, uygulayan onaylayan kişi).

### Kural dışı gönderimin sürümü ve süresi

Kural dışı gönderim talebinin planı, talebin açıldığı andaki **ürün sürümünü** (katalog paketi) taşır; onaylayan bu sürümü görür ve onay yalnız bu sürüme verilir.

* Aynı ürün ve hedefler için başka bir sürümle açılan talep, önceki sürümün bekleyen talebine bağlanmaz; yeni sürüm için ayrı talep açılır.
* Onaydan sonra ürünün daha yeni bir sürümü geldiyse, **Yürüt** gönderim yapmaz ve "Talebin onaylandığı sürüm artık ürünün güncel sürümü değil" iletisini gösterir (kod `approval_plan_mismatch`). Onaylanmamış sürüm halka dışı hedefe gitmez. Talep onaylı kalır ama yeni sürümü göndermek için yeni bir kural dışı gönderim talebi açılmalıdır.
* Yürütme ile kanala gönderim arasında yeni sürüm gelirse, gönderim öncesi koruma da farklı paketi göndermez. Ürünün geçmiş satırında "not deployed … approval_plan_mismatch" yazar.
* Onaylı plan, talebin onaylandığı andan itibaren **24 saat** yürütülebilir (etki onayının onaylı planıyla aynı süre). Süre dolduysa **Yürüt** gönderim yapmaz (kod `rollout_out_of_policy_expired`). Dağıtım penceresindeki **Onaylı kural dışı talepler** listesi de süresi dolan talebi göstermez. Göndermek için yeni talep açılır.
* Plan bir kez yürütülür. Sürüm uyuşmazlığı ya da süre dolumu planı tüketmez. Bu durumda karar kaydı (4523) yazılmaz.

## Sayfa

Sayfanın üstünde **Onay ilkesi** kartı vardır: **Talep sahibi kendi isteğini onaylayabilir** ve **Etki eşiği aşılınca onay iste** anahtarları. Aynı kart **Yazılım Yönetimi › Halkalı dağıtım › Eşikler** sekmesinde de bulunur; ikisi aynı ayarı gösterir. Administrator anahtarları değiştirir, diğer roller salt okunur görür.

Kartın altındaki süzgeçler talebi duruma (**Bekleyen**, **Onaylanan**, **Reddedilen**, **Süresi dolan**, **Geri çekilen**) ve türe göre süzer. Soldaki listeden bir talep seçildiğinde sağda ayrıntı görünür:

* talebi açan kişi (ya da sistem), açılış zamanı, son geçerlilik zamanı ve alınan / gereken onay sayısı,
* ürün, sürüm, halka ve kanal,
* varsa **gerekçe** ve **plan**: hedefler, cihaz sayısı ve etki önizlemesi (hedefteki, kurulu, sıfırdan kurulacak, sunucu ve etki alanı denetleyicisi sayıları ile uyarılar),
* o ana kadarki kararlar (kim, ne zaman, açıklama).

Yetkiniz varsa **Onayla** (isteğe bağlı açıklamayla) ve **Reddet** düğmeleri görünür. Reddetmek için **gerekçe zorunludur**. Karar veremiyorsanız nedeni ayrıntıda yazar (kapandı, süresi doldu, kendi isteğiniz, yalnız onaylayan rol karar verebilir, zaten karar verdiniz, yetki yok). Liste, ayrıntı, menü rozeti ve karar aynı kuralı uygular: düğme görünüyorsa sunucu kararı kabul eder; rozet yalnız karar verebileceğiniz talepleri sayar.

Başka bir sayfadan (koşu ayrıntısı, dağıtım defteri, bildirim) gelen bağlantı belirli bir talebi açar. Bu talep seçili süzgeçte yoksa (ör. onaylanmış ya da süresi dolmuş) yine o talep gösterilir ve üstte "Bu istek seçili süzgeçte yok; durumu: …" notu çıkar; talep hiç yoksa "Onay isteği bulunamadı." yazar. Hiçbir durumda listedeki başka bir talep kendiliğinden seçilmez. Karar verdikten sonra ayrıntı karar verilen talepte kalır ve güncel durumunu gösterir; sonraki talebe geçmek için listeden seçin.

### İsteği geri çekme

Talebi açan kişi, talep **beklerken** ayrıntıdaki **İsteği geri çek** düğmesiyle talebi kapatabilir. Onay penceresinde isteğe bağlı bir not yazılır. Talep **Geri çekilen** durumuna geçer; artık kimse karar veremez, bağlı gönderim planı da kapanır ve yürütülmez. Yeniden onay için yeni talep açılır.

* Yalnız **talep sahibi** geri çekebilir; başka bir kullanıcı denerse işlem reddedilir. Sistemin (halka motoru, kesici) açtığı talepler kullanıcı tarafından geri çekilmez.
* Onaylanmış, reddedilmiş, süresi dolmuş ya da zaten geri çekilmiş talep geri çekilemez.
* Geri çekme, aşağıdaki **kendi onayı** ayarından bağımsızdır; ayar kapalıyken de kullanılır.
* Kararlar listesinde talep sahibinin adıyla **Geri çekildi** satırı ve notu görünür. **Kayıtlar**'da "Onay talebi talep sahibince geri çekildi — not: …" olarak yazılır (hedef türü **Onay talebi**).
* Kendi onayı açıkken kendi isteğinizi onaylamış olsanız da (çift onaylı talepte ilk onay sizden) talep beklerken geri çekebilirsiniz.
* Geri çekme olay günlüğüne de yazılır: olay **2536** *Onay talebi geri çekildi* (Bilgi; Syslog / SIEM iletimi açıksa oraya da gider) — tür, ürün / halka, geri çeken ve neden.

### Sistemin geri çektiği talepler

Bekleyen talep, onaylanacak işlem artık geçerli olmadığında sistem tarafından geri çekilir: koşunun yerini yeni sürüm aldığında, ürün halkadan çıkarıldığında, onay ilkesinde etki onayı kapatıldığında, karar kaydı yazılamadığında, hesap dışı cihaz sayısı onaydan sonra arttığında (**excluded-share-changed**; yeni sayı için yeni onay istenir) ya da hesap dışı oran tavanın altına inip halka geçtiğinde (**excluded-share-resolved**). Kararlar listesinde **system** adıyla **Geri çekildi** satırı ve nedeni görünür. Olay **2536** neden metniyle yazılır (ör. "koşunun yerini yeni sürüm aldı; yeni koşu kendi onayını ister") ve **Kayıtlar**'a sistem işi olarak "Onay talebi sistemce geri çekildi" satırı düşer.

## Talep sahibinin kendi onayı

Varsayılan olarak **dört göz kuralı** geçerlidir: talebi açan kişi (ve gönderim planını oluşturan kişi) kendi talebini onaylayamaz ya da reddedemez. Tek yöneticili ortamlarda başka onaylayan olmadığı için bu kural gevşetilebilir (SCCM'deki *Script authors require additional script approver* seçeneğinin karşılığı).

Ayar: **Yazılım Yönetimi › Onay bekleyenler › Onay ilkesi › Talep sahibi kendi isteğini onaylayabilir** (aynı anahtar **Halkalı dağıtım › Eşikler › Onay ilkesi** kartında da; varsayılan **kapalı**).

* **Kapalıyken:** kendi talebinizde Onayla / Reddet düğmeleri görünmez; ayrıntıda "Kendi isteğinize karar veremezsiniz." notu ve ayarın yeri ("Ayar: Onaylar sayfası › Onay ilkesi › …") yazar. Sunucu kendi kararınızı reddederse (403 `approval_self`) ileti de ayarın yerini söyler. Başka bir yetkili karar verir.
* **Açıkken:** talep sahibi ve plan sahibi kendi talebini onaylayabilir ya da reddedebilir. Kendi kararında **not zorunludur** (onayda da). Not yazılmazsa karar kaydedilmez. Kural **tüm onay türlerinde** aynıdır (halka geçişi, eşik aşıldı, halka dışı dağıtımı kaldırma, devre kesici / acil durdurma sürdürme); ayar her kararda yeniden okunur, kapatıldığı anda kendi kararı yine reddedilir.
* Kendi kararı, kararlar listesinde **(kendi onayı)** / **(kendi kararı)** işaretiyle görünür. **Kayıtlar**'da onay "Onay talebi onaylandı · kendi onayı=yes — not: …", ret "Onay talebi reddedildi · kendi kararı=yes — gerekçe: …" olarak yazılır; başkasının kararında değer `no` olur. İşaret, karar verenle talep sahibi / plan sahibi karşılaştırılarak sunucuda belirlenir.
* **Çift onay** isteyen talepte kendi onayı bir onay sayılır; **ikinci onayı yine başka biri verir** (aynı kişi iki kez karar veremez).
* **Onaylayan rol** kısıtı değişmez: talep bir role kısıtlıysa kendi onayı için de o rol (ya da Administrator) gerekir.
* Sistemin açtığı taleplerde davranış değişmez; sistem karar veremez. Sistem talebine bağlı planı bir kullanıcı oluşturduysa (ör. eşiği aşan gönderim) o kullanıcı plan sahibi olarak bu ayara tabidir.
* Ayar açıkken menü rozeti kendi bekleyen taleplerinizi de sayar.
* Ayarın değişmesi **Kayıtlar**'a "Onay ilkesi değişti: talep sahibi kendi isteğini onaylayabilir=True/False, etki eşiği aşılınca onay iste=True/False" olarak, önceki ve sonraki değerle yazılır.
* Ayar okunamazsa dört göz kuralı uygulanır.

## Etki eşiği aşılınca onay

Ayar: **Onay ilkesi › Etki eşiği aşılınca onay iste** (varsayılan **kapalı**). Gönderim öncesi etki eşikleri (sıfırdan kurulum oranı / sayısı, hedefte sunucu) [Eşikler](../dagitim-ayarlari/halkali-yayin.md#etki-önizlemesi-ve-ikinci-onay-eşiği) sekmesinde ve ürün atamasında ayarlanır; bu anahtar eşik aşımının ne yapacağını belirler.

* **Kapalıyken (varsayılan):** eşik aşılsa ya da etki hesaplanamasa da onay talebi açılmaz. Gönderim ve halka geçişi otomatik sürer; ilk halka "Beklemede · Onay bekliyor" durumuna düşmez. Eşik aşımı olay günlüğüne bilgi olarak **2534 Uygunluk eşiği aşıldı, onay istenmedi** (ürün, sürüm, ölçüt, sayılar) olayıyla yazılır; olay Syslog / Windows olay günlüğü yönlendirmesine göre iletilir. Yayınlama penceresindeki etki önizlemesi "Eşik aşılıyor; etki onayı kapalı, gönderim onaysız sürecek." notunu gösterir; eşik alanlarındaki etkin değer **Yalnız uyarı** olur.
* **Açıkken:** bugünkü davranış: eşiği aşan (ya da etkisi hesaplanamayan) Gerekli amaçlı gönderim **Eşik aşıldı** onay talebine düşer, gönderim yapılmaz; ilk halka onay verilene kadar **Beklemede** kalır, sonraki halka onay verilene kadar açılmaz. Olay **4525 Uygunluk eşiği aşıldı** yazılır.
* **Ayar kapatıldığında bekleyen talepler:** ayar kaydedildiği anda bekleyen tüm **Eşik aşıldı** talepleri sistem tarafından **Geri çekilen** durumuna alınır; kararlar listesinde not "Etki onayı onay ilkesinde kapatıldı" görünür ve menü rozetinden düşer. İlk halkası bu talebi bekleyen halkalı ürün, bir sonraki halka ilerletme turunda (en geç birkaç dakika) onaysız gönderilir; halka **Hedeflendi** olur, karar kaydında kural `first-ring-impact-approval-off` görünür. Halkasız ürün ve sonraki halkalar bir sonraki gönderimde (zamanlanmış yayın, **Dağıt**, halka açılışı) onaysız gönderilir. O içerik için önceden **onaylanmış** ve henüz kullanılmamış (24 saat içinde) plan varsa gönderim o planla yapılır.
* **Halka kartındaki Onaylı geçiş kipi** bu ayardan etkilenmez: halkanın geçiş kipi **Onaylı** ise geçiş için **Halka geçişi** talebi yine açılır. Varsayılan geçiş kipi **Otomatik**'tir.
* Kural dışı gönderim (gerekçe + çift onay), halka dışı dağıtımı kaldırma ve durdurma sürdürme onayları bu ayardan etkilenmez.
* Ayar okunamazsa güvenli taraf uygulanır: eşik aşımı onay ister. Bu, veritabanı okunamadığında da ayar satırı bozuk (çözümlenemeyen içerik) olduğunda da geçerlidir.
* Ayar okunamadığında **Onay ilkesi** kartı "Onay ilkesi okunamadı; okunana kadar kendi onayı kapalı, etki onayı açık uygulanır." uyarısını gösterir ve iki anahtarı kilitler (yanlış değer kaydedilmesin diye); **Yenile** ile yeniden okunur. Satır bozuksa olay günlüğünde "ayar satırı okunamadı" olayı yazar; satırı düzeltmek için destekle iletişime geçin.

Ayarı yalnız **Administrator** değiştirir (`settings.general.write` izni); diğer roller anahtarı salt okunur görür. Lisansta en az bir kanal yeteneği gerekir.

## Kurallar

* **Talep sahibi kendi talebini onaylayamaz** (yukarıdaki ayar açık değilse). Çift onay isteyen taleplerde iki farklı kişi karar vermelidir. Aynı kullanıcı adına sahip iki oturum birbirinin talebine karar veremez.
* Karar için `approvals.decide` izni ve talebin kanalının yazma izni gerekir. Talep, halka setinde seçilen **Onaylayan rol**e kısıtlanmışsa yalnız o roldeki kullanıcılar karar verebilir; seçilmemişse kanal yöneticileri verebilir.
* **Acil durdurma:** sürdürme talebi açılmaz; acil durdurmadan onaysız, tek tıkla çıkılır ([Devre kesici ve durdurma › Acil durdurmadan çıkış](../../yazilim-yonetimi/devre-kesici.md#acil-durdurmadan-çıkış)). Çıkış için durdurmanın etkilediği her kanalda yazma izni gerekir: **Yalnız halkalı dağıtımlar** durdurmasında lisanslı halkalı dağıtım kanalları (Uygulamalar (SCCM), Intune Uygulamaları, Intune Güncellemeleri), **Tüm dağıtımlar** durdurmasında lisanslı tüm kanallar, tek ürün durdurmasında durdurulan ürünün seçilen kanalları. Önceden açılmış bir sürdürme talebi çıkışta sistemce geri çekilir (iptal nedeni *acil durdurmadan çıkıldı*); yalnız halkalı durdurma **Tüm dağıtımlar**'a genişletilirse de geri çekilir (iptal nedeni *durdurma “tüm dağıtımlar” kapsamına genişletildi*).
* Onay **tek seferliktir**: kullanıldıktan sonra aynı onayla ikinci işlem yapılmaz.
* Onay işlemi kendisi uygulamaz. Olay **2524** *Onay verildi* iletisinin son kısmı türe göre ne olacağını söyler: halka geçişi sonraki ilerletme turunda geçer; sürdürme sonraki turda ya da **Sürdürmeyi uygula** ile uygulanır; eşik aşan gönderim sonraki yayında ya da **Dağıt** ile yapılır; kural dışı gönderimi ve halka dışı dağıtımın kaldırılmasını talep sahibi başlatır.
* **Halka dışı dağıtımın kaldırılması** onayı kaldırma başarıyla yapıldığında tüketilir. Kanal (SCCM / Intune) hata verirse ya da ulaşılamazsa onay yanmaz: ileti kanal hatasını söyler ve aynı onayla yeniden denenir. Başarılı kaldırmadan sonra aynı onay ikinci kez kullanılamaz ("zaten uygulandı").
* Bekleyen talep **en çok 72 saat** geçerlidir; süresi dolan talep **Süresi dolan** olur. Zaman aşımına uğrayan halka geçişi talebi bir sonraki değerlendirmede yeniden açılır. Reddedilen talep kendiliğinden yeniden açılmaz; yeni talep için **Sonraki halkaya geç** denenir.
* **Reddedilen etki onayı (Eşik aşıldı) kendiliğinden yeniden açılmaz:** aynı içerik (ürün, sürüm, hedefler, amaç) için zamanlanmış yayın, **Dağıt** ya da halka ilerletme turu yeni talep açmaz ve göndermez; yayın geçmişinde satır **onayı reddedilen** gönderim olarak işaretlenir (kod `approval_rejected`; başarısız sayılmaz). Halka **Onay reddedildi** rozetiyle bekler. Yeni talep iki yolla açılır: koşu ayrıntısındaki **Yeniden onay iste** düğmesi (izin: **Halkalı dağıtımı yönet** + ürün kanalının yazma izni, lisans kanalı kapsamalı; reddedilen, süresi dolan ya da geri çekilen etki onayında görünür) ya da yeni sürüm (yeni sürüm yeni koşu açar). **Yeniden onay iste** aynı içerik için yeni bir talep açar: hedefler, ayarlar ve etki önceki planın aynısıdır, talep ve plan sahibi düğmeye basan kişidir (kendi talebine karar veremez); karar kaydında kural `uk1.request-again`, **Kayıtlar**'da "Halkanın etki onayı yeniden istendi" yazılır. Ürün halkadan çıkarılıp aynı sürüm yeniden alınırsa açılan yeni koşu eski reddi taşımaz.
* **Onaylanan etki onayının kullanımı:** etki onayı bekleyen ilk halka, onay verildikten sonraki ilk halka ilerletme turunda (birkaç dakika) onaylanan planla gönderilir; yayın zamanlamasını beklemez. Onaylanan plan 24 saat geçerlidir. Gönderim kanal hatasıyla yapılamazsa halka yeniden **Beklemede** olur ve onay kullanılmış sayılmaz; sonraki tur yeniden dener. Yarım kalan iş yüzünden 6 saatten uzun süre "yürütülüyor" kalan plan **approvals.expire** işiyle ele alınır: gönderim defterinde planın ürününe ve hedeflerine plan alındıktan sonra yapılmış başarılı bir gönderim varsa plan **yürütüldü** kapanır (aynı içerik ikinci kez gönderilmez); yoksa iş gönderimden önce kesilmiştir ve plan bırakılır (onay 24 saat içindeyse yeniden kullanılır, değilse plan kapanır).
* **Halkasız ürünün onaylanan etki onayı:** kanalın zamanlanmış yayın planı koşusunda istenen etki onayı onaylanınca **approvals.expire** işi (15 dakikada bir) ürün için tek ürünlük zamanlanmış yayın başlatır; haftalık yayın zamanlaması beklenmez. Bu yayın zamanlanmış yayının kurallarına uyar:
  * Kanalın yayın planı kapalıysa ya da ürün artık yayın planında değilse başlatılmaz; onay 24 saat boyunca geçerli kalır ve sonraki çalışmalarda yeniden bakılır.
  * Dağıtım zorlanmaz: ürün otomatik dağıtımlıysa yayın adımı onaylanan planla, planın hedeflerine dağıtır; otomatik dağıtım kapalıysa yalnız yayınlar (onay kullanılmaz, talep sahibi 24 saat içinde **Dağıt** ile kullanabilir).
  * Lisans, hedef yapılandırması ve kanal kilidi zamanlanmış yayındaki gibi denetlenir; kanal başka bir yayınla meşgulse sonraki çalışmada yeniden denenir.
  * Her plan için bir kez başlatılır. Başlatılan yayın gönderime ulaşmadan biterse (yayın hatası, bakım işi yüzünden atlandı, yardımcı hizmet yanıt vermedi) bir kez daha başlatılır.
  * Gönderim defterinde ve yayın geçmişinde gönderen **Sistem** (approvals.expire) ve şekli **Zamanlanmış** görünür.
  * **Dağıt** ya da **Şimdi yayınla** ile istenen onay ve CVE otomatik yayınında istenen onay bu yolla başlatılmaz (seçilen tek seferlik hedefler ya da CVE atama grupları zamanlanmış yayında kurulamaz): talep sahibi 24 saat içinde **Dağıt** ile kullanır. Bu sürümden önce onaylanmış planlar da bu yolla başlatılmaz.
* **Koşu kapanınca bağlı talepler:** koşu yeni sürüm tarafından **Yerini aldı** olduğunda ya da ürün halkadan çıkarılınca (durdurulmuş koşu dahil) o koşuya bağlı **bekleyen** talepler — etki onayı, halka geçişi, devre kesici sürdürme — sistem tarafından geri çekilir; Onaylar sayfasında neden "yeni sürüm yerini aldı" ya da "ürün halkadan çıkarıldı" görünür (olay 2536). Ürün halkadan çıkarılınca durdurulmuş koşunun **onaylanmış ama uygulanmamış** sürdürme talebi de geri çekilir.
* Kararlar, onay ve zaman aşımı **Kayıtlar**'a yazılır ve hedef türü **Onay talebi** ile süzülebilir.
* Karar yazılamazsa işlem uygulanmaz.
* Onayla / Reddet / İsteği geri çek başarısız olursa ayrıntıda ve bildirimde ileti, **kod** ve isteğin **kimliği** görünür (ör. "Sunucuda beklenmeyen bir hata oluştu; liste yenilendi. (kod: unhandled_error · kimlik: 3f2a…)"). Kimlik, sunucu günlüğünde aynı isteğin satırını bulur (olay **6401**, "CorrelationId" alanı); destek talebine kod ve kimlikle birlikte yazın. "Talep bu sırada başka biri tarafından karara bağlandı" iletisi yalnız gerçek eşzamanlı kararda çıkar; veritabanı yazımı reddedildiyse **unhandled_error** (veritabanına ulaşılamıyorsa **db_unavailable**) görünür ve talep bekler durumda kalır.

Bildirimler halka setindeki **Bildirim** ayarlarına göre (e-posta, Teams, uygulama içi) gönderilir: **Onay bekliyor** olayı seçiliyse onaylayıcılar haberdar edilir.

## Yetkiler

| İşlem | İzin |
|---|---|
| Onay taleplerini görme | `rollout.view` ya da `approvals.decide` |
| Talebi onaylama / reddetme | `approvals.decide` + kanalın yazma izni |
| Acil durdurmadan çıkış (onaysız) ve kapalı bırakılanları açma | `rollout.advance` + durdurmanın etkilediği her kanalın yazma izni |
| Önceden açılmış acil durdurma sürdürme talebini onaylama / reddetme | `approvals.decide` + durdurmanın etkilediği her kanalın yazma izni |
| Kendi talebini geri çekme | `rollout.view` ya da `approvals.decide` + talep sahibi olmak |
| Onay ilkesini (kendi onayı, etki onayı) görme | `rollout.view`, `approvals.decide` ya da `settings.general.view` |
| Onay ilkesini değiştirme | `settings.general.write` (yalnız Administrator) |
| Sürdürme talebi açma (devre kesici / beklenmeyen yayılım) | `rollout.advance` + kanalın yazma izni |

Administrator ve kanal yöneticileri (Application Manager, Update Manager, Intune Manager) `approvals.decide` iznini taşır; Read-Only karar veremez. Lisans, talebin kanalının lisansıdır.

İlgili sayfalar: [Halkalı dağıtım](../../yazilim-yonetimi/halkalar.md), [Devre kesici ve durdurma](../../yazilim-yonetimi/devre-kesici.md), [Roller](roller.md). Destek için support@easy2patch.com adresine yazabilir, belgelere docs.easy2patch.com adresinden ulaşabilirsiniz.
