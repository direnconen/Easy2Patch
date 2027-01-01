# Uygulama dağıtımı (SCCM)

[English](../../../docs-en/ayarlar/dagitim-ayarlari/uygulama.md)

**Ayarlar › Dağıtım Ayarları › Uygulama** sayfası, yayınlanan uygulamaların SCCM'de nasıl oluşturulacağını, içeriğin nereye dağıtılacağını ve dağıtımın nasıl yapılacağını belirler. Değerler varsayılandır; ürün bazında **Özel ayarlar** ile değiştirilebilir. Bu sayfa **Advanced**, **Enterprise** ve **Demo** lisanslarında görünür.

![Uygulama dağıtımı (SCCM) ayarları](../../.gitbook/assets/ayarlar-uygulama.png)

## Yayınlama (SCCM uygulaması oluşturma)

| Alan | Varsayılan | Açıklama |
|---|---|---|
| **Katalogda yeni sürüm geldiğinde** | Aynı SCCM uygulamasını güncelle | **Aynı SCCM uygulamasını güncelle (üzerine yaz, yeni revizyon)**: aynı uygulama yeni içerikle güncellenir. **Eskisini emekliye ayır, yeni SCCM uygulaması oluştur**: eski uygulama emekliye ayrılır, yeni sürüm ayrı bir uygulama olarak oluşturulur ve eski sürümler **Son N sürümü koru** sayısına göre temizlenir. |
| **Son N sürümü koru** | 5 sürüm (1–10) | Yalnız emekliye ayırma modunda. Etkin sürüm + son N emekli sürüm tutulur; daha eskiler silinir (supersede bağı önce kaldırılır). Supersede bağı yalnız Easy2Patch'in o ürün için oluşturduğu sonraki sürümden kaldırılır. Emekli sürümün dağıtımları kapalıysa (emekliye ayırma dağıtımları kapatır) sürüm kapalı dağıtımlarıyla birlikte silinir. Etkin dağıtımı olan, başka bir uygulamanın bağımlı olduğu ya da bir görev dizisinin kullandığı sürüm silinmez; uyarı yazılır ve ürün satırında görünür. Görev dizilerine dokunulmaz. |
| **Eşzamanlı SCCM işlemi (ürün)** | 1 (1–3) | SCCM aşamasında (uygulama oluşturma / üzerine yazma, içerik dağıtımı, dağıtım) aynı anda işlenen ürün sayısı. **1**: ürünler birer birer işlenir; sıradaki ürünlerin indirme, içerik kopyası ve betik imzası yine arka planda önden hazırlanır. **2 / 3**: o kadar ürün aynı anda gönderilir, her biri SCCM sağlayıcısına (SMS Provider) ayrı bağlantıyla; çok ürünlü yayınlar kısalır ama site sunucusuna ve SCCM veritabanına aynı anda daha çok yük biner. Takip kayıtları yine sırayla yazılır. Önce deneme ortamında 2 ile deneyin. |
| **Önceki sürümü hızlı bul** | Kapalı | SCCM yardımcısının önceki sürümü bulma yolu. Kapalıyken (varsayılan) `SELECT * FROM SMS_ApplicationLatest WHERE CI_UniqueID LIKE …` ile bulunan uygulamanın tamamı okunur. Açıkken küçük eşitlik sorguları kullanılır (`ModelName = …`): supersede bağı yalnız sürüm ve dağıtım türü satırlarından kurulur, üzerine yazmada uygulama LIKE taraması yerine adıyla bulunur. Herhangi bir doğrulama tutmazsa kendiliğinden tam okumaya dönülür; uygulama ve dağıtım sayısı, görev dizisi koruması ve mükerrer koruması değişmez. **Önce test SCCM sitesinde deneyin** (aşağıdaki "Hızlı bulma nasıl denenir"). |
| **Varolan dağıtımları koru** | Kapalı | Uygulamanın üzerine yazıldığı her yayında mevcut dağıtımlara ne olacağı: açıkken mevcut dağıtımlara dokunulmaz ve hedef koleksiyonlara dağıtım eklenmez; kapalıyken mevcut dağıtımların hepsi kaldırılır, otomatik dağıtım açık ve hedef koleksiyon varsa uygulama yalnız onlara yeniden dağıtılır, yoksa dağıtımsız kalır. Ayrıntı: [Üzerine yazma ve emekliye ayırmada dağıtımlar](#üzerine-yazma-ve-emekliye-ayırmada-dağıtımlar). Seçenek yalnız üzerine yazma kipinde geçerlidir; **Emekliye ayır + yeni** kipinde devre dışıdır (değer korunur). O kipte eski sürümün dağıtımlarını **Eski sürümün dağıtımlarını yeni sürüme kopyala** seçeneği taşır. Store uygulamaları her zaman yerinde güncellenir (emekliye ayırma yoktur) ve **Emekliye ayır + yeni** kipinde de bu seçeneğin kayıtlı değerini kullanır ([Store uygulamaları](../../yazilim-yonetimi/store-uygulamalari.md#mevcut-atama-ve-dağıtımlar)). |
| **Eski sürümün dağıtımlarını yeni sürüme kopyala** | Açık | Yalnız **Emekliye ayır + yeni** kipinde görünür ve geçerlidir (üzerine yazma kipinde **Varolan dağıtımları koru** geçerlidir). Ayrıntı aşağıda: [Emekliye ayırırken dağıtımların kopyalanması](#emekliye-ayırırken-dağıtımların-kopyalanması). |
| **Görev dizisinden kuruluma izin ver** | Kapalı | SCCM uygulamasının "Görev dizisinden kuruluma izin ver" özelliği. Açıkken uygulama, görev dizilerindeki "Install Application" adımıyla dağıtım olmadan da kurulabilir. |
| **Masaüstü kısayolu** | Değiştirme | **Değiştirme**: kurucu ne yapıyorsa o olur. **Kaldır**: kurucunun masaüstüne koyduğu kısayollar kurulum, güncelleme ve onarımdan sonra silinir, artıklar kaldırmada temizlenir. **Oluştur**: kurucu koymadıysa ortak masaüstüne kısayol konur, kaldırmada silinir. Ürün bazında **Özel ayarlar** ile değiştirilir. Değişiklik yeni yayınlarda ve yeni sürümlerde geçerlidir; yayınlanmış ürünler için **Tekrar gönder** gerekir. Kurallar: [Masaüstü kısayolu](../../yazilim-yonetimi/ozel-ayarlar.md#masaüstü-kısayolu). |

### Emekliye ayırırken dağıtımların kopyalanması

Emekliye ayır + yeni kipinde önceki sürüm emekliye ayrılınca SCCM dağıtımları silinmez, **kapatılır** (devre dışı): dağıtım tüm ayarlarıyla konsolda kalır, eski sürüm yeni cihazlara kurulmaz; istemcilerin bir sonraki ilke yenilemesinden sonra Software Center'da da görünmez. Eski sürümün dağıtımına bakmak ya da gerekirse SCCM konsolunda elle yeniden etkinleştirmek mümkündür. Sürüm **Son N sürümü koru** sınırının dışına düşünce kapalı dağıtımlarıyla birlikte silinir. Cihazlarda kurulu yazılım kaldırılmaz. **Eski sürümün dağıtımlarını yeni sürüme kopyala** açıkken (varsayılan) sıra şöyledir:

1. Yeni sürüm oluşturulur ve içeriği dağıtılır; hedef koleksiyonlara dağıtım eklenmez (otomatik dağıtım açık olsa da, **Şimdi yayınla ve dağıt** dahil).
2. Emekliye ayrılacak her önceki sürümün tüm dağıtımları okunur (elle eklenen dağıtımlar dahil).
3. Her dağıtım yeni sürümde aynı ayarlarla oluşturulur: hedef koleksiyon, amaç (Kullanılabilir / Zorunlu), eylem (yükle / kaldır), etkin olup olmadığı, başlangıç zamanı, son tarih, bitiş zamanı, UTC / yerel saat, kullanıcı bildirimleri ve Software Center gösterimi, bakım penceresi dışında kurulum ve yeniden başlatma, yeniden başlatmanın bastırılması, Wake on LAN, yazma filtreli cihazlarda kalıcılık, yönetici onayı, kurulum önceliği, dağıtım noktası konumu, uyarı ve durum iletisi seçenekleri, "supersede edilen sürümleri otomatik yükselt". Uygulama kimliği yeni sürümünkidir; önceki sürümün dağıtım türlerine bağlı ilke bağlamaları kopyalanmaz.
4. Ancak bundan sonra önceki sürüm emekliye ayrılır.

Kurallar:

* **Aynı koleksiyon**: birden çok önceki sürümde varsa en yeni sürümün dağıtımı alınır.
* **Önceki sürümün dağıtımı yoksa**: yeni sürüm de dağıtımsız kalır (otomatik dağıtım açık olsa da); dağıtmak için **Kurma dağıtımına geri dön** kullanın.
* **Dağıtım adı**: adda önceki uygulamanın adı geçiyorsa yeni uygulamanın adıyla değiştirilir (ör. `Contoso Agent 1.0_Deployment` → `Contoso Agent 2.0_Deployment`); geçmiyorsa ad aynen kalır.
* **Son tarih**: geçmişte kalan son tarih yeni dağıtımda "şimdi" olur (Easy2Patch'in zorunlu dağıtımıyla aynı); gelecekteki son tarih aynen kalır. Karşılaştırma dağıtımın saat kipine göre yapılır (UTC ya da sunucunun yerel saati). Başlangıç ve bitiş zamanları aynen kopyalanır.
* **Hata**: bir koleksiyonun dağıtımı kopyalanamazsa (yetki, koleksiyon silinmiş vb.) ya da önceki sürümün dağıtımları okunamazsa o önceki sürüm **emekliye ayrılmaz**, etkin kalır; o koleksiyon önceki sürümle dağıtılmaya devam eder. Her koleksiyon için 5221 (okuma hatasında 5222) olayı yazılır ve ürün satırına not düşülür. Kopyalanabilen koleksiyonların dağıtımları yeni sürümde kalır (1220). Etkin kalan önceki sürüm, bir sonraki sürüm yayınlandığında yeniden denenir; beklemeden çözmek için dağıtımı SCCM konsolunda yeni sürüme elle ekleyip önceki sürümü **Bakım** penceresinden emekliye ayırabilirsiniz.
* **Kapalıyken**: önceki sürüm emekliye ayrılır ve dağıtımları kapatılır, dağıtımlar kopyalanmaz; yeni sürüm otomatik dağıtım açık ve hedef koleksiyon varsa yalnız onlara dağıtılır, yoksa dağıtımsız kalır. Dağıtım denenip hiçbir koleksiyona gitmezse önceki sürüm emekliye ayrılmaz (**Kayıtlar**'da 3222).
* **Ürün bazında**: ürün özelleştirmesinin **Dağıtım** bölümünde (ürünün etkin kipi emekliye ayır + yeni iken) **Devral / Açık / Kapalı** seçilebilir.
* Görev dizilerine dokunulmaz.

### Üzerine yazma ve emekliye ayırmada dağıtımlar

Yeni sürüm, **Tekrar gönder** ya da aynı sürümün özelleştirme (hedef koleksiyonlar dahil) veya betik imzası değişikliği uygulamanın üzerine yazar ya da (emekliye ayır + yeni kipinde) yeni uygulama oluşturur. Mevcut dağıtımlara ne olacağını yalnız aşağıdaki iki seçenek belirler; elle, zamanlanmış ya da plan çalışması fark etmez.

| Kip ve seçenek | Hedef koleksiyon var, otomatik dağıtım açık | Hedef koleksiyon yok ya da otomatik dağıtım kapalı |
|---|---|---|
| **Üzerine yaz**, **Varolan dağıtımları koru** kapalı | Mevcut dağıtımların hepsi kaldırılır; uygulama yalnız hedef koleksiyonlara dağıtılır. | Mevcut dağıtımların hepsi kaldırılır; uygulama dağıtımsız kalır. |
| **Üzerine yaz**, **Varolan dağıtımları koru** açık | Mevcut dağıtımlar kalır; hedef koleksiyonlar eklenmez. | Mevcut dağıtımlar kalır. |
| **Emekliye ayır + yeni**, **Eski sürümün dağıtımlarını yeni sürüme kopyala** kapalı | Önceki sürüm emekliye ayrılır; yeni sürüm yalnız hedef koleksiyonlara dağıtılır. | Önceki sürüm emekliye ayrılır; yeni sürüm dağıtımsız kalır. |
| **Emekliye ayır + yeni**, **Eski sürümün dağıtımlarını yeni sürüme kopyala** açık | Önceki sürüm emekliye ayrılır; dağıtımları yeni sürüme kopyalanır, hedef koleksiyonlar eklenmez. | Önceki sürüm emekliye ayrılır; dağıtımları yeni sürüme kopyalanır. |

* **Kaldırma zamanı**: koru kapalıyken mevcut dağıtımlar yeni revizyon oluşur oluşmaz, içerik dağıtımından önce kaldırılır (**Kayıtlar**'da 1203, kaldırılan dağıtım sayısıyla). Kaldırılamazsa hedeflere dağıtım yapılmaz ve 5220 yazılır.
* **Şimdi yayınla ve dağıt** bu gönderim için otomatik dağıtımı açık sayar: koru ya da kopyala kapalıyken uygulama hedef koleksiyonlara dağıtılır. Koru ya da kopyala açıkken bu eylem de dağıtım eklemez; kalem iletisi "… is on. Use Deploy (deploy only) to add the deployment." der. Dağıtım eklemek için **Kurma dağıtımına geri dön** (yalnız dağıtım, yeniden yayınlamaz) kullanın.
* **Şimdi yayınla** (dağıtımsız) koru kapalıyken mevcut dağıtımları yine kaldırır; uygulama dağıtımsız kalır.
* **İmza sertifikası değişirse** algılama betiği eski sertifikayla imzalı uygulamalar sonraki çalışmada yeniden imzalanıp üzerine yazılır ve aynı kural geçerlidir: koru kapalıyken dağıtımları kaldırılır; otomatik dağıtım da kapalıysa uygulamalar dağıtımsız kalır. Sertifikayı değiştirmeden önce bu iki ayarı gözden geçirin.
* Halkalı yayındaki ürünler halka kuralıyla yürür.

## İçerik

| Alan | Varsayılan | Açıklama |
|---|---|---|
| **İçerik kaynak paylaşımı (UNC)** | — | Kurulum dosyalarının kopyalandığı paylaşım (ör. `\\sunucu\paylaşım$`); SCCM dağıtım türünün içerik kaynağı bu klasördür. Easy2Patch hizmet hesabı bu paylaşıma yazabilmeli, SCCM site sunucusu da okuyabilmelidir. Zorunlu. |
| **İçeriğin dağıtılacağı distribution point'ler / DP grupları** | — | Yayın sırasında içeriğin gönderileceği dağıtım noktaları ve dağıtım noktası grupları; istemciler içeriği bu noktalardan indirir. **Seç…** penceresinde liste SCCM'den okunur ("SCCM'den okundu"). **Yayın sırasında içeriği DP'lere dağıt** açıkken en az bir seçim gerekir. |
| **Yayın sırasında içeriği DP'lere dağıt** | Açık | Açıkken içerik yayın sırasında seçili dağıtım noktalarına gönderilir. Kapalıyken içerik dağıtımını SCCM konsolundan elle başlatmanız gerekir. |
| **Yavaş veya ölçülü ağda içerik davranışı (deployment type)** | Hiçbir şey yapma (kurma) | İstemci yavaş veya ölçülü bir ağdayken (ör. VPN) içerik davranışı: **Hiçbir şey yapma (kurma)**, **İçeriği indir ve yerelden kur**, **Akış için içeriği indir**. "Hiçbir şey yapma" seçilirse istemci hızlı ağa dönene kadar kurulum yapılmaz. |

## Dağıtım (deployment)

| Alan | Varsayılan | Açıklama |
|---|---|---|
| **Yayından sonra otomatik dağıtım oluştur** | Kapalı | Açıkken yayınlanan her uygulama için hedef koleksiyonlara bir SCCM dağıtımı oluşturulur. Uygulamanın bir koleksiyonda dağıtımı zaten varsa (devre dışı bırakılmış olsa da) o koleksiyona yeni dağıtım açılmaz; koleksiyon kimliğiyle eşlenir, bu yüzden koleksiyonun SCCM'de yeniden adlandırılması mükerrer dağıtım oluşturmaz. Kapalıyken uygulama yayınlanır, dağıtımı elle yaparsınız (veya **Şimdi yayınla ve dağıt** kullanırsınız). |
| **Dağıtım eylemi** | Kur | **Kur**: uygulama hedef koleksiyonlardaki cihazlara kurulur (önceki sürümlerdeki davranış). **Kaldır (yalnız zorunlu)**: SCCM'de kaldırma dağıtımı oluşturulur; amaç her zaman **Zorunlu** olur (**Dağıtım amacı** kilitlenir, kayıtlı amaç kurma için korunur) ve kaldırma her zaman "E2PDTTool.exe /u" ile gider (kaldırma komutu boşsa DT Tool ürünün kaldırma komutunu kayıt defterinden bulur; yalnız boş bir doğrudan komut `~` olarak ayarlıysa kaldırma dağıtımı göndermeden atlanır, **Kayıtlar**'da 3207; ürün özelleştirmesinde böyle bir ürüne **Kaldır** kaydedilemez). Ürün bazında **Özelleştirme › SCCM › Dağıtım** bölümünden, tek bir gönderim için **Şimdi yayınla** penceresinden değiştirilebilir. Ayrıntı: [Şimdi yayınla › Dağıtım eylemi](../../yazilim-yonetimi/simdi-yayinla.md). |
| **Dağıtım amacı** | Kullanılabilir | **Kullanılabilir (Software Center'da sunulur)**: kullanıcı kurar. **Zorunlu (son tarih: hemen)**: kurulum istemcilerde kendiliğinden başlar; son tarih, dağıtımın başlangıcıyla aynı andır (dağıtım UTC zamanla yazılır, sunucunun saat dilimi son tarihi kaydırmaz). Cihazın SCCM bakım penceresi varsa kurulum ve yeniden başlatma pencere açılınca yapılır; bu gönderimlerde "bakım penceresi dışında kur" kapalıdır ([Bakım penceresi ve kurulum zamanı](../../yazilim-yonetimi/bakim-penceresi-ve-kurulum-zamani.md)). |
| **Otomatik dağıtım hedef koleksiyonları** | — | Otomatik dağıtımın hedeflediği SCCM cihaz koleksiyonları; liste SCCM'den okunur. **Yayından sonra otomatik dağıtım oluştur** açıkken en az bir koleksiyon gerekir. |

### Dağıtım ayarı değişikliği yalnız yeni sürümlere uygulanır

**Yayından sonra otomatik dağıtım oluştur** ayarını açmak ya da kapatmak, hedefte zaten yayınlı olan sürümlerin dağıtımını değiştirmez. Bir sürüm hangi ayarla yayınlandıysa dağıtım durumu öyle kalır:

* Ayar kapalıyken dağıtımsız yayınlanan sürüm, ayar sonradan açılsa da zamanlanmış çalışmada ve **Planı şimdi çalıştır** ile dağıtılmaz. **Kayıtlar**'da 1207 (dağıtım ayarı bu sürüme uygulanmadı) yazılır.
* Ayar açıkken dağıtılmış sürümün dağıtımı, ayar kapatılınca kaldırılmaz.
* Katalogda yeni sürüm geldiğinde yeni sürüm o anki ayara göre yayınlanır: ayar açıksa dağıtılır, kapalıysa dağıtılmaz.
* Aynı sürüm yeniden yayınlanırsa (ürün özelleştirmesi ya da betik imzası değiştiği için) dağıtımlar [dört kurala](#üzerine-yazma-ve-emekliye-ayırmada-dağıtımlar) göre ele alınır; otomatik dağıtım ayarı o koşunun değeriyle okunur.
* Aynı sürümde ürün özelleştirmesiyle hedef koleksiyonlar değiştirilirse özelleştirme değiştiği için sonraki çalışma uygulamanın üzerine yazar ve dört kural geçerlidir: **Varolan dağıtımları koru** kapalıyken mevcut dağıtımların hepsi kaldırılır, otomatik dağıtım açıksa uygulama yalnız yeni listeye dağıtılır; açıkken mevcut dağıtımlar kalır, yeni koleksiyonlar eklenmez. Yeniden yayınlamadan yeni koleksiyonlara dağıtım eklemek için **Kurma dağıtımına geri dön** kullanın: yeni koleksiyonlara dağıtım eklenir, listeden çıkarılan koleksiyondaki dağıtım silinmez (bilet kalemi korunan koleksiyonları adlarıyla belirtir; kaldırmak için **Dağıtımı sil**). Aynı eylemli dağıtımı olan koleksiyonda pencerede seçilen amaç / son tarih yerinde güncellenir.
* Bir sürümün ilk yayınında dağıtım istendiyse (ayar açıktı ya da **Şimdi yayınla ve dağıt** kullanıldı) ve dağıtım başarısız olduysa ya da hedef koleksiyonların bir kısmına gitmediyse, sonraki her zamanlanmış çalışma dağıtımı bir kez yeniden dener; eksik koleksiyonlar tamamlanınca deneme durur. Bu bir ayar değişikliği sayılmaz: ayar sonradan kapatılmış olsa da ilk yayının isteği tamamlanır (**Kayıtlar**'da 1208, nedeninde ayarın durumu yazar). Dağıtımsız yayınlanmış sürüm yeniden denenmez.
* 1207 olayı ve "dağıtım değiştirilmedi" notu yalnız dağıtımı olmayan bir sürüm için ve sürüm başına bir kez yazılır.

Zaten yayınlı bir sürümü dağıtmak için ürünü **Şimdi yayınla ve dağıt** ile gönderin. Bu açık eylem, **Tekrar gönder (üzerine yaz)** ve halkalı yayındaki ürünler bu kuraldan etkilenmez; uygulamanın üzerine yazılırsa [dört kural](#üzerine-yazma-ve-emekliye-ayırmada-dağıtımlar) geçerlidir.

### Liste seçici

Dağıtım noktası ve koleksiyon alanlarındaki **Seç…** düğmesi aranabilir bir pencere açar: **Ara…**, **Tür** (Dağıtım noktası, DP grubu, Koleksiyon), **Seçili / Seçili değil** süzgeci, **Listeyi yenile**, **Uygula**, **Temizle**. Liste SCCM'den alınamazsa "Liste sunucudan alınamadı; mevcut seçim korunur." yazar.

## Öneriler

* Yeni bir kurulumda önce **Kullanılabilir** amaçla küçük bir test koleksiyonuna dağıtım yapın; sonuçları **Dağıtım durumu** bölümünden izledikten sonra koleksiyonları genişletin.
* **Zorunlu** amaç, kurulumun kullanıcının çalışmasını kesebileceği anlamına gelir; Process çakışması ayarını buna göre seçin ([Process Çakışması](process-cakismasi.md)).
* Emekliye ayırma modunda biriken eski uygulamaları **Bakım** penceresinden izleyebilirsiniz ([Hedefteki nesneler](../../yazilim-yonetimi/hedefteki-nesneler.md)).

### SCCM "create" adımının ölçümü (Performance.log)

Her ürünün SCCM oluşturma adımı `Logs\Easy2Patch.Performance.log` içinde üç alt satıra ayrılır (ürün adı ve kullanıcı yazılmaz; `corr` biletle eşlenir):

| Satır | Ayrıntı alanları |
|---|---|
| `step application create.helper` | `mode` (new / update / overwrite), `supersede` (0/1), `endpoint`, `status` ve SCCM yardımcısının süreleri (ms): `connect`, `scope`, `build`, `content` (içerik özeti), `read.query` + `read.get` (önceki sürümü tam okuma) ya da `supersede.query` + `supersede.rows` (hızlı bulma), `serialize`, `put`; `supersede.light=1` hızlı bulmanın kullanıldığını, `supersede.fallback=1` eski yola dönüldüğünü gösterir |
| `step application create.tracking` | `mode` (resume dahil), `pkgRetries` (içerik paketi bulunamayıp beklenen sayı; her biri 2 sn / 5 sn), `status` |
| `step application create.folder` | `mode`, `outcome` (moved / already / skipped / failed), `new` (1: yeni uygulama, klasör sorguları atlandı), `folder.queries` (SCCM'e giden klasör sorgusu sayısı) |

`ms` değeri satırın kendi süresidir. Yardımcıdaki bir alt adımın payı için ayrıntıdaki ada bakın: örneğin `put=41000` uygulama yazımının 41 sn sürdüğünü gösterir. Eski bir yardımcı süre göndermez; satır yalnız temel alanlarla yazılır. Zamanlanmış yayınların dış çağrı sayacı (`ext=…`) da artık dolar.

### Hızlı bulma nasıl denenir

1. Test SCCM sitesinde **Ayarlar › Dağıtım Ayarları › Uygulama › Önceki sürümü hızlı bul** anahtarını açın ve kaydedin. (Bu anahtar ayar kayıtlarında `LightPreviousVersionRead` olarak tutulur; eski kayıtlarda yoktur ve kapalı sayılır.)
2. **Emekliye ayır + yeni** kipinde ve **Yeni sürüm öncekinin yerini alsın** açıkken, daha önce Easy2Patch'in yayınladığı bir ürünün yeni sürümünü yayınlayın.
3. `Easy2Patch.Performance.log` içindeki `create.helper` satırında `supersede.light=1` görünmeli, `supersede.fallback` görünmemeli; `supersede.rows` önceki uygulamanın dağıtım türü sayısına eşit olmalı.
4. SCCM konsolunda yeni uygulamanın **Dağıtım Türleri › Supersedence** sekmesine bakın: her dağıtım türü, önceki uygulamanın aynı sıradaki dağıtım türünün sürümünü (**Replace**, "Uninstall" işaretsiz) göstermeli. Aynı ürünü anahtar kapalıyken yayınlayıp iki sonucu karşılaştırın.
5. Çok dağıtım türlü bir ürünle ve **Eskisini üzerine yaz** kipinde bir güncellemeyle de tekrarlayın (`read.query` süresi düşmeli, uygulama aynı kalmalı).
6. Beklenmeyen bir fark görürseniz anahtarı kapatın; eski yol aynen çalışır.
