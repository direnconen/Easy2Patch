# Halkalar arası çakışma ve otomatik hariç tutma

[English](../../docs-en/yazilim-yonetimi/halka-cakismasi.md)

Aynı cihaz birden çok halkanın hedefinde olabilir. Tipik örnek: Canary için küçük bir koleksiyon, Prod için "All Desktop and Server Clients" gibi geniş bir koleksiyon. Canary'deki cihazlar Prod koleksiyonunda da vardır.

Easy2Patch bu durumda iki şey yapar:

* **Ölçüm:** bir koşuda cihaz yalnız **en erken halkasında** sayılır. Canary'de de olan cihaz Pilot ya da Prod'un hedeflenen, başarılı, hatalı sayılarına ve yüzdelerine girmez; geçiş şartı ve devre kesici bu temiz sayılarla karar verir. Bu kural ayardan bağımsız her zaman uygulanır. Özellikten önce açılmış koşularda halkanın çift sayılmış satırları, halka bir sonraki kez ölçüldüğünde silinir (geçmiş halkaların kayıtlı sayıları değişmez).
* **Hedefleme:** **Önceki halkalardaki cihazları sonraki halkalardan otomatik hariç tut** ayarı açıksa (varsayılan) cihaz yalnız en erken halkasında hedeflenir. Ayrıntı kanal başına aşağıdadır.

## Ayar

**Halkalı dağıtım → Eşikler → Halka hedefleme → Önceki halkalardaki cihazları sonraki halkalardan otomatik hariç tut**

* Varsayılan **açık**. Ayar küreseldir (tüm halka setleri ve ürünler); `rollout.manage` izni ile değiştirilir ve denetim kaydına yazılır.
* **Kapatırsanız:** halkalar yeniden kendi hedeflerine (ham koleksiyon / grup) dağıtılır; önceki halkalarda da olan cihazlar sonraki halkanın dağıtımını da alır. Ölçüm yine en erken halkada sayar.
* Değişiklik sonraki halka açılışlarından ve yayın koşularından itibaren uygulanır; açık koşuların mevcut dağıtımları değiştirilmez.

Halka seti **Kontroller** panelindeki çakışma satırı kaç cihazın önceki halkalarda da olduğunu ve ayarın durumuna göre ne olacağını gösterir.

## SCCM: yardımcı koleksiyon

Önceki halkası olan her halka (Pilot, Prod, …) için Easy2Patch SCCM'de kendine ait bir **cihaz koleksiyonu** kullanır. İlk halka (Canary) kendi koleksiyonuna dağıtılmaya devam eder.

| Özellik | Değer |
|---|---|
| Ad | `E2P Ring · {Halka seti} · {Halka}` (ad başka bir koleksiyonda kullanılıyorsa sonuna kısa bir ek gelir) |
| Açıklama (Comment) | `Managed by Easy2Patch (ring targeting) … E2P-RING:{halka kimliği}` |
| Sınırlayan koleksiyon | All Systems (`SMS00001`) |
| Üyelik kuralları | Halkanın her koleksiyonu için **Include Collections**, önceki halkaların her koleksiyonu için **Exclude Collections** |
| Değerlendirme | Periyodik (günde bir); kural değişince Easy2Patch ayrıca **Update Membership** (RequestRefresh) ister |
| Konsol klasörü | **Assets and Compliance › Device Collections › Easy2Patch Rings** |

* Easy2Patch koleksiyonu **açıklamadaki işaretle** bulur, ada göre değil. Adı elle değiştirirseniz bir sonraki açılışta geri adlandırılır; halka seti ya da halka adı değişirse koleksiyon da yeniden adlandırılır.
* **Klasör:** Yardımcı koleksiyonlar **Easy2Patch Rings** klasöründe tutulur; klasör yoksa ilk taşımada oluşturulur. Yeni oluşturulan koleksiyon hemen bu klasöre konur. Önceki sürümlerin kökte bıraktığı bir yardımcı koleksiyon, halkası bir sonraki kez yardımcı koleksiyonla hedeflendiğinde (halka açılışı ya da açık halkayı hedefleyen yayın koşusu) taşınır; artık hiçbir halkanın kullanmadığı eski koleksiyonlar kökte kalır. Bir yardımcı koleksiyonu kendi klasörünüze taşıdıysanız Easy2Patch onu geri taşımaz. Klasör oluşturulamaz ya da koleksiyon taşınamazsa (yetki) koleksiyon kökte kalır; halka bundan etkilenmez. Sonuç, halkanın açılışındaki hedefleme karar kaydında `ExclusionFolder` (ve hata varsa `ExclusionFolderError`) olarak görünür; eşitleme bir yayın koşusunda yapıldıysa karar kaydına yazılmaz.
* **Halka yeniden eklenince devralma:** Bir halka silinip aynı adla yeniden eklenirse yeni halka, eski halkanın koleksiyonunu ancak o koleksiyon artık hiçbir yerde kullanılmıyorsa devralır; böylece ikinci bir koleksiyon açılmaz. Şartların hepsi gerekir:
  * koleksiyon **bu Easy2Patch kurulumunun** bir halkasına ait (açıklamadaki işaret) ve adı birebir aynı; yöneticinin koleksiyonuna ya da aynı SCCM sitesine bağlı başka bir Easy2Patch kurulumunun koleksiyonuna dokunulmaz;
  * eski halka hiçbir halka setinde yok; açık (sürüyor ya da durdurulmuş) bir koşuda, dağıtımı kanalda duran tamamlanmış bir koşuda ya da dağıtım kaydı kalmış herhangi bir koşuda kullanılmıyor;
  * Easy2Patch hesabının görebildiği hiçbir dağıtım (uygulama, görev dizisi, güncelleme …) bu koleksiyonu hedeflemiyor ve başka bir koleksiyon onu dahil / hariç ya da sınırlayan koleksiyon olarak kullanmıyor;
  * koleksiyon bir halkanın hedefi olarak seçilmemiş; sınırlayan koleksiyonu All Systems.

  Bu şartlardan biri tutmazsa eski koleksiyon kullanımda sayılır ve yeni halka için adının sonuna kısa bir ek alan ayrı bir koleksiyon açılır. Bu doğru davranıştır: eski halkanın ürünlere yaptığı dağıtımlar o koleksiyonda durdukça koleksiyon gerçekten kullanılıyordur. Devralınan koleksiyonun açıklamasına yeni halkanın işareti yazılır, üyelik kuralları yeni halkaya göre eşitlenir ve hedefleme karar kaydına `ExclusionAdoptedFrom` yazılır. Devralma SCCM'de yazılamazsa (yetki) yeni koleksiyon açılır ve karar kaydında `ExclusionAdoptError` görünür.
* Halka her açıldığında ve yayın koşusu açık halkaları hedeflediğinde kurallar halka setine göre **eşitlenir**: eksik kural eklenir, fazlası silinir. Yardımcı koleksiyona elle eklenen doğrudan ya da sorgu kuralları da silinir; bu koleksiyonu elle düzenlemeyin.
* Bir halka setinin yardımcı koleksiyonları tüm ürünler ve koşular arasında yeniden kullanılır (halka başına bir koleksiyon).
* Dağıtım (SMS_ApplicationAssignment) bu koleksiyona yapılır; ölçüm, yeniden deneme bildirimi, askıya alma ve eski sürüm kaldırma aynı dağıtımı kullanır.
* Easy2Patch **kendi işaretini taşımayan hiçbir koleksiyonu** değiştirmez ya da silmez; yöneticinin koleksiyonlarının üyelik kurallarına dokunmaz. Görev dizilerine ve onların dağıtımlarına dokunulmaz. Yeni bir bağlantı yoktur: mevcut SMS Provider bağlantısı (SCCM yardımcı servisi) kullanılır.
* Yardımcı koleksiyonlar **otomatik silinmez**.

### Koleksiyon hazırlanamazsa

Yardımcı koleksiyon oluşturulamaz ya da eşitlenemezse (yetki yok, koleksiyon bulunamadı, SCCM yardımcısına ulaşılamadı) halka **engellenmez**:

* halkanın daha önce kullanılmış bir yardımcı koleksiyonu varsa ona dağıtılır (kuralları eski kalabilir), yoksa bu açılışta halkanın kendi koleksiyonlarına dağıtılır;
* **4528 — Halka hariç tutma koleksiyonu hazırlanamadı** olayı yazılır (olay kaydı, Syslog, Windows olay günlüğü); hedefle karar kaydında `Exclusion = fallback` ve hata görünür; koşu biletine `ring_exclusion_fallback` notu düşer;
* ölçüm cihazı yine en erken halkasında sayar.

Halka bir koşuda kendi koleksiyonlarına dağıtıldıysa o koşu boyunca öyle kalır (aynı halkaya ikinci bir dağıtım açılmaz). Özellikten önce açılmış koşular da bu nedenle kendi koleksiyonlarıyla tamamlanır.

### SCCM hesabına gereken yetkiler

Easy2Patch'in SCCM bağlantısında kullandığı hesabın (SCCM yardımcı servisi) güvenlik rolünde şunlar olmalıdır:

| Nesne | Yetki |
|---|---|
| **Collection** | **Read**, **Create**, **Modify** (Modify: üyelik kuralı ekleme / silme, ad değiştirme ve Update Membership) |
| **Collection** (dağıtım için, mevcut) | **Deploy Applications** |
| **Collection** (konsol klasörü) | **Modify Folder** (Easy2Patch Rings klasörünü oluşturmak), **Move Object** (koleksiyonu klasöre taşımak). Yoksa koleksiyon kökte kalır, halka engellenmez. |

* Yönetici kullanıcının **Collections** kapsamında **All Systems** bulunmalı (ya da "All instances of the objects that are related to the assigned security roles"); hesap halka koleksiyonlarını ve sınırlayan koleksiyonu görebilmelidir.
* **Delete** yetkisi gerekmez: Easy2Patch koleksiyon silmez.
* Yetki eksikse 4528 olayı yazılır ve halka kendi koleksiyonlarına dağıtılır.

### Elle temizlik

Bir halkayı sildiyseniz ya da özelliği kalıcı olarak kapattıysanız, artık kullanılmayan yardımcı koleksiyonları SCCM konsolundan silebilirsiniz:

1. **Assets and Compliance → Device Collections › Easy2Patch Rings** klasöründe (eski kurulumlarda kökte de olabilir) adı `E2P Ring · ` ile başlayan koleksiyonları bulun (ya da açıklamada `E2P-RING:` arayın).
2. Koleksiyonda dağıtım kalmadığını denetleyin (**Deployments** sekmesi). Açık bir koşunun dağıtımı varsa silmeyin.
3. Koleksiyonu silin. Özellik açıkken aynı halka yeniden açılırsa Easy2Patch koleksiyonu yeniden oluşturur.

## Intune: hariç gruplar

Intune'da bir uygulamanın tüm atamaları birlikte değerlendirilir: bir grubu hariç tutmak, o grubun aynı uygulamadaki (aynı amaçlı) dahil atamasını da iptal eder. Bu yüzden Easy2Patch önceki halkanın grubunu **yalnız şu durumda** hariç tutar:

* önceki halkanın grubu bu sürümün Intune uygulamasında artık dahil atamalı değilse (ör. önceki halka daha yeni bir sürüme geçti, bu sürüm yalnız sonraki halkalarda);
* grup türü uyuyorsa: halkanın dahil grupları cihaz grubuysa yalnız cihaz grupları, kullanıcı grubuysa yalnız kullanıcı grupları hariç tutulur (Microsoft yönergesi: kullanıcı ve cihaz grupları dahil / hariç arasında karıştırılmaz). Grup türü, Easy2Patch'in halka üyeliğini okurken gördüğü üyelerden çıkarılır; bilinmiyorsa grup hariç tutulur. Türü uymayan grup hariç tutulmaz ve koşu biletine `ring_exclusion_type_mismatch` notu düşer.

Aynı uygulama sürümünde önceki halkanın ataması duruyorsa hariç tutma yazılmaz; cihaz uygulamayı en erken halkasındaki atamayla zaten bir kez alır ve ölçümde orada sayılır.

* **Tüm cihazlar / Tüm kullanıcılar** sanal hedefleri hariç tutulamaz (zaten yalnız son halkada kullanılabilirler).
* Yöneticinin halkaya eklediği hariç gruplar olduğu gibi kalır; otomatik hariç gruplar onlara eklenir. Tek istisna: yöneticinin hariç grubu bu uygulamada dahil atamalıysa (ör. Pilot halkasında Canary grubu hariç seçilmiş, Canary ataması duruyor) o dışlama yazılmaz ve mevcut atama korunur. Olay **4529 Halka hariç grubu uygulanmadı** yazılır. Halka seti kaydında önceki halkanın dahil grubu sonraki halkada hariç grup olarak seçilemez (kayıt hatası). Önceki halkanın cihazları zaten en erken halkalarında sayılır.
* Yeni bir Graph izni gerekmez (mevcut atama yazma izni).

## WSUS

WSUS halkalarında (2. dalga) hedefleme değişmez; ölçüm yine cihazı en erken halkasında sayar.

Destek için support@easy2patch.com adresine yazabilir, belgelere docs.easy2patch.com adresinden ulaşabilirsiniz.
