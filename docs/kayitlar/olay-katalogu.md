# Olay kataloğu

[English](../../docs-en/kayitlar/olay-katalogu.md)

Easy2Patch'te kayda değer her durum, kimliği sabit bir **olay** olarak yazılır. Aynı olay kimliği arayüzdeki kayıtlarda, günlük dosyalarında (`[E1234]` biçiminde), Windows Olay Günlüğü'nde ve SIEM iletilerinde kullanılır. Bu sayede bir olayı her kanalda aynı numarayla arayabilir, SIEM ve uyarı kurallarınızı numaraya göre kurabilirsiniz. Olay kimlikleri bir kez verilir ve sürümler arasında değişmez.

## Kimlik aralıkları

Olay kimliğinin ilk hanesi seviyeyi belirtir:

| Seviye | Kimlik aralığı |
|---|---|
| **Bilgi** (Information) | 1001–3000 |
| **Uyarı** (Warning) | 3001–5000 |
| **Hata** (Error) | 5001–7000 |
| **Kritik** (Critical) | 7001–9000 |

Her seviyenin içinde kategoriler kendi bloğunu kullanır:

| Kategori | Bilgi | Uyarı | Hata | Kritik |
|---|---|---|---|---|
| Katalog | 1001–1098 | 3001–3098 | 5001–5098 | 7001–7098 |
| Yayın | 1101–1198 | 3101–3198 | 5101–5198 | 7101–7198 |
| Dağıtım | 1201–1298 | 3201–3298 | 5201–5298 | 7201–7298 |
| Zamanlama ve görevler | 1301–1398 | 3301–3398 | 5301–5398 | 7301–7398 |
| Kimlik ve oturum | 1401–1498 | 3401–3498 | 5401–5498 | 7401–7498 |
| Ayarlar | 1501–1598 | 3501–3598 | 5501–5598 | 7501–7598 |
| Bakım | 1601–1698 | 3601–3698 | 5601–5698 | 7601–7698 |
| Lisans | 1701–1798 | 3701–3798 | 5701–5798 | 7701–7798 |
| Bağlantı | 1801–1898 | 3801–3898 | 5801–5898 | 7801–7898 |
| Sertifika | 1901–1998 | 3901–3998 | 5901–5998 | 7901–7998 |
| Bildirim | 2001–2098 | 4001–4098 | 6001–6098 | 8001–8098 |
| Denetim bütünlüğü | 2101–2198 | 4101–4198 | 6101–6198 | 8101–8198 |
| CVE (eski adıyla Defender / CVE) | 2201–2298 | 4201–4298 | 6201–6298 | 8201–8298 |
| Özel uygulama | 2301–2398 | 4301–4398 | 6301–6398 | 8301–8398 |
| Sistem | 2401–2498 | 4401–4498 | 6401–6498 | 8401–8498 |
| Halkalı dağıtım | 2501–2598 | 4501–4598 | 6501–6598 | 8501–8598 |

Her bloğun **xx99** ile biten kimliği (ör. 1199, 3199, 5199) o kategorinin **genel tanılama** olayıdır: henüz kendine özgü bir olaya bağlanmamış ayrıntılı tanılama satırları bu kimlikle yazılır.

Bağlantı kategorisinde Intune uygulama kaydı ve gizli anahtar rotasyonu olayları ayrı bir aralıktadır: Bilgi 1885–1897, Uyarı 3885–3897, Hata 5885–5897, Kritik 7835–7844. Bu olaylarda gizli anahtarın değeri ya da bir belirteç hiçbir zaman yer almaz; yalnızca anahtar kimliği, tarihler, uygulama / kiracı kimliği, izin adları ve sayılar yazılır.

## Olayların gönderimi

Hangi olayın Windows Olay Günlüğü'ne, SIEM'e ve uyarı kurallarına gönderileceği **Ayarlar › Günlük ve Entegrasyonlar › Olay kataloğu** sayfasında olay başına ayarlanır ([Olay kataloğu ayarları](../ayarlar/gunluk-ve-entegrasyonlar/olay-katalogu-ayarlari.md)). Aynı sayfada her olayın taşıdığı alanları, Event Log ve CEF biçimindeki örneğini görebilir, test olayı gönderebilirsiniz.

> [!NOTE]
> Aşağıdaki liste kurulu sürümün olay kataloğundan alınmıştır. Kurulumunuzdaki güncel liste her zaman **Olay kataloğu** ayar sayfasında görülebilir.

## Olaylar

### Katalog

| Kimlik | Seviye | Olay | Açıklama |
|---|---|---|---|
| 1001 | Bilgi | Katalog eşitleme başladı | Katalog eşitlemesi (tam veya delta) başlatıldı. |
| 1002 | Bilgi | Katalog eşitleme tamamlandı | Katalog başarıyla indirildi ve veritabanına aktarıldı. |
| 1003 | Bilgi | Yeni katalog sürümü bulundu | Çevrim içi katalog sürümü yerel sürümden daha yeni. |
| 1004 | Bilgi | Katalog güncel | Katalog sürümü çevrim içi sürümle aynı; aktarım yapılmadı. |
| 1005 | Bilgi | Katalog eşitlemesi yayının bitmesini bekliyor | Bir kanalda yayın sürdüğü için katalog eşitlemesi bekletildi; yayın bitince başlar. |
| 1020 | Bilgi | Katalog paketi alındı | Katalog paketi katalog hizmetinden indirildi. |
| 1021 | Bilgi | Katalog paketi açıldı | İndirilen katalog paketi (zip ve cab) açıldı. |
| 1022 | Bilgi | Katalog aktarım adımı tamamlandı | Katalog verisinin veritabanına aktarımında bir adım tamamlandı. |
| 1023 | Bilgi | Store uygulamaları kataloğu eşitlendi | Katalog eşitlemesinin Store adımı yeni Store uygulamaları kataloğunu indirdi, denetledi ve kabul etti. |
| 1024 | Bilgi | Store uygulamaları kataloğu güncel | Katalog eşitlemesinin Store adımı yayınlanan Store kataloğunun kabul edilenle aynı olduğunu gördü; indirme yapılmadı. |
| 1060 | Bilgi | Katalog kaynağı okundu | Eşitleme için canlı katalog kaynağından ürün, uygulama, SDP, eski sürüm, sertifika ve Defender verisi okundu (ayrıntı satırı). |
| 1061 | Bilgi | İsteğe bağlı katalog adımı atlandı | Katalog eşitlemesinin ya da katalog durumunun isteğe bağlı bir adımı hata verdiği için atlandı; işlem bu adım olmadan sürdü (ayrıntı satırı). |
| 1062 | Bilgi | İlk katalog eşitlemesi istendi | Katalog hiç yok (ilk kurulum); ilk eşitleme elle eşitlemeyle aynı yoldan istendi. Katalog hâlâ boşsa artan aralıkla yeniden istenir. |
| 1080 | Bilgi | Ürün listesi hazırlandı | Kanalın ürün listesi önbellek için yeniden hesaplandı (aşama süreleriyle). |
| 1081 | Bilgi | Kanal durumu yenilenemedi | Kanalın bağlantı durumu ya da SCCM site kodu arka planda yenilenemedi. |
| 1082 | Bilgi | Ürün simgesi gösterilemiyor | Ürünün kayıtlı simgesinin biçimi tanınmadı ya da önizlemesi üretilemedi; simge gösterilmez. |
| 1083 | Bilgi | Ürün ayrıntısı eksik okundu | Ürün ayrıntısındaki bir bilgi (açıklama ya da güncelleme bilgisi) okunamadı; ayrıntı bu bilgi olmadan gösteriliyor. |
| 1084 | Bilgi | Yayın planındaki yinelenen kayıtlar temizlendi | Kanalın yayın planı yazılırken aynı ürünün fazladan kayıtları, silinmiş işaretli kayıtlar ya da ürünü olmayan kayıtlar kaldırıldı; plandaki ürünler değişmedi, işlem gerekmez. |
| 3001 | Uyarı | Katalog eski | Yerel katalog sürümü çevrim içi sürümün gerisinde. |
| 3002 | Uyarı | Katalog eşitleme atlandı | Başka bir eşitleme sürdüğü için istek atlandı. |
| 3003 | Uyarı | Katalog eşitlemesi yayın sürerken başlatıldı | Katalog eşitlemesi yayının bitmesini en uzun süre bekledi; katalog geride kalmasın diye yayın sürerken başlatıldı. |
| 3020 | Uyarı | Arka plan hizmeti çalışmıyor | Easy2Patch Worker hizmeti çalışmadığı için katalog eşitlemesi web isteği içinde çalıştırıldı. |
| 3021 | Uyarı | Lisans geçerli değil; katalog eşitlenmedi | Lisansın süresi dolduğu, lisans devre dışı olduğu ya da lisans bulunmadığı için katalog eşitlemesi çalıştırılmadı; önceki katalog kullanılmaya devam eder. |
| 3023 | Uyarı | Store uygulamaları kataloğu eşitlenemedi | Katalog eşitlemesinin Store adımı yeni Store uygulamaları kataloğunu alamadı ya da kabul etmedi; önceki Store kataloğu kullanılmaya devam eder. |
| 3060 | Uyarı | Katalog eşitlemesinde veri okunamadı | Katalog eşitlemesi isteğe bağlı bir veriyi (eski sürümler önbelleği, CVE istihbaratı) okuyamadı ve bu veri olmadan sürdü. |
| 3061 | Uyarı | Katalog eşitlemesinde veri yazılamadı | Katalog eşitlemesi bir yan kaydı (eski sürümler önbelleği, CVE istihbaratı önbelleği, eşitleme durumu) yazamadı; eşitlemenin sonucu bundan etkilenmez. |
| 3062 | Uyarı | Eski sürümler canlı okunamadı | Ürün ayrıntısı için eski sürümler katalog kaynağından canlı okunamadı; kaynak bir süre denenmez. |
| 3063 | Uyarı | Katalog eşitleme planında uyarı var | Katalog eşitleme planı uyarılarla oluşturuldu (ör. lisans türü belirlenemedi, Defender verisi eksik, geçersiz sertifika atlandı). |
| 3064 | Uyarı | İlk katalog eşitleme denetimi başarısız | Katalog var mı ve ilk eşitleme gerekli mi denetimi hata verdi (ör. veritabanına erişilemedi); denetim bir dakika sonra yeniden denenir. |
| 3080 | Uyarı | Ürün listesi verisi eksik | Ürün listesinin bir bölümü (kategoriler, CVE özeti, cihaz sayıları …) okunamadı; liste bu bilgi olmadan gösteriliyor. |
| 3081 | Uyarı | Ürün listesi ısıtma görevi durdu | Ürün listelerini arka planda önceden hesaplayan görev beklenmeyen bir hatayla durdu; listeler ilk istekte hesaplanır. |
| 3082 | Uyarı | SCCM dağıtım hedefleri okunamadı | SCCM koleksiyonları, dağıtım noktası grupları ya da dağıtım noktaları SCCM veritabanından okunamadı; seçim listesinde gösterilmiyor. |
| 3083 | Uyarı | Ürün geçmişi eksik okundu | Ürün geçmişinin bir bölümü (yayın geçmişi, hedefteki sürümler, eski sürümler) okunamadı; geçmiş bu bilgi olmadan gösteriliyor. |
| 3084 | Uyarı | Ürün listesi yenilenemedi: veritabanına ulaşılamıyor | Easy2Patch veritabanına bağlanılamadığı için ürün listeleri yenilenemedi; son başarılı liste gösterilmeye devam ediyor. Uyarı en çok birkaç dakikada bir yazılır. |
| 3085 | Uyarı | Ürün listesi halka bilgisi okunamadı | Ürün listesi sayfasının güncel halka ataması okunamadı; liste önbellekteki halka bilgisiyle gösterildi (halka sütunu birkaç dakika eski olabilir). |
| 3086 | Uyarı | Dağıtım durumu okunamadı | Ürünün dağıtım durumu sayfası cihaz durumlarını SCCM'den ya da Intune anlık görüntüsünden okuyamadı; sayfa son başarılı görünümü (bayat işaretli) ya da 'okunamadı' gösteriyor. |
| 5001 | Hata | Katalog indirilemedi | Katalog indirme veya doğrulama başarısız. |
| 5002 | Hata | Katalog aktarımı başarısız | Katalog verisi veritabanına yazılamadı. |
| 5003 | Hata | Katalog imzası geçersiz | İndirilen katalogun sağlama toplamı/imzası doğrulanamadı. |
| 5020 | Hata | Katalog paketi açılamadı | İndirilen katalog paketi açılamadı veya açılan dosyalar katalog klasörüne kopyalanamadı. |
| 5060 | Hata | Katalog eşitlemesi başarısız | Katalog eşitlemesi (paket kipinde ya da kaynak seçilmeden önce) beklenmeyen bir hatayla durdu; önceki katalog kullanılmaya devam eder. |
| 7001 | Kritik | Katalog bütünlüğü bozuk | Yerel katalog tabloları tutarsız; tam eşitleme gerekir. |

### Yayın

| Kimlik | Seviye | Olay | Açıklama |
|---|---|---|---|
| 1101 | Bilgi | Yayın başladı | Bir kanal için yayın işlemi başlatıldı. |
| 1102 | Bilgi | Ürün yayınlandı | Tek bir ürün hedef sisteme başarıyla yayınlandı. |
| 1103 | Bilgi | Yayın tamamlandı | Kanal yayını bitti; özet sayılar. |
| 1104 | Bilgi | Ürün atlandı | Ürün zaten güncel veya kapsam dışı olduğu için atlandı. |
| 1105 | Bilgi | Kanal kilidi alındı | Yayın için kanal kilidi alındı. |
| 1106 | Bilgi | Kanal kilidi bırakıldı | Yayın bitti; kanal kilidi serbest bırakıldı. |
| 1107 | Bilgi | Ürün süresi dolduruldu | Ürün hedef sistemde süresi dolmuş (expired/declined) olarak işaretlendi. |
| 1108 | Bilgi | Ürün hedeften kaldırıldı | Ürün ve bağlı nesneleri hedef sistemden kaldırıldı. |
| 1109 | Bilgi | Ürün plana eklendi | Ürün zamanlanmış yayın planına eklendi. |
| 1110 | Bilgi | Ürün plandan çıkarıldı | Ürün zamanlanmış yayın planından çıkarıldı. |
| 1111 | Bilgi | Eski sürümler kapatıldı (WSUS) | WSUS'ta canlı kalan eski sürümler yerine geçirildi veya süresi dolmuş yapıldı. |
| 1112 | Bilgi | Eski sürüm kapatma başladı (WSUS) | WSUS'ta canlı kalan eski sürümleri yerine geçirme veya süresi dolmuş yapma işi başlatıldı. |
| 1113 | Bilgi | Ürün yayını başladı | Tek bir ürünün yayını başladı (ayrıntı satırı). |
| 1114 | Bilgi | Ürün katalogda bulundu | Ürünün katalog kaydı ve paket bilgisi bulundu (ayrıntı satırı). |
| 1115 | Bilgi | Kanal ürün listesi okundu | Kanalın katalog ürün listesi okundu (ayrıntı satırı). |
| 1116 | Bilgi | Takip kayıtları eşitlendi | Yerel takip kayıtları hedef sistemle eşitlendi (ayrıntı satırı). |
| 1117 | Bilgi | İndirilmiş içerik yeniden kullanıldı | Ürün içeriği önceden indirildiği için yeniden indirilmedi (ayrıntı satırı). |
| 1118 | Bilgi | İçerik indirildi | Ürün içeriği indirildi ve doğrulandı (ayrıntı satırı). |
| 1119 | Bilgi | Yayın katalog eşitlemesini bekledi | Katalog eşitlemesi katalog verisini yazarken yayın bekletildi; eşitleme bitince başladı. |
| 1120 | Bilgi | Önceki SCCM uygulaması emekliye ayrıldı | Yeni sürüm yayınlandıktan sonra ürünün önceki SCCM uygulaması emekliye ayrıldı. |
| 1121 | Bilgi | İçerik paylaşım klasörüne kopyalandı | Ürün içeriği SCCM içerik paylaşım klasörüne kopyalandı (ayrıntı satırı). |
| 1122 | Bilgi | SCCM uygulaması konsol klasörüne yerleştirildi | Yayınlanan SCCM uygulaması konsolda Applications altındaki klasöre yerleştirildi (ayrıntı satırı). |
| 1123 | Bilgi | Yeni SCCM uygulaması önceki sürümün yerine geçiyor | Yeni uygulama, önceki sürümün dağıtım türlerini supersede edecek şekilde oluşturuldu; önceki sürüm istemcilerden kaldırılmaz, yükseltilir. |
| 1124 | Bilgi | SCCM uygulama bilgisi güncellendi | Paket aynı kaldı ancak uygulama bilgisi (ad, açıklama, simge, sürüm, dil kayıtları) değişti; yalnız SCCM uygulamasının bilgisi güncellendi, içerik ve dağıtımlar değişmedi. |
| 1125 | Bilgi | Güncelleme seçeneğinin genel koşulu yazıldı | Güncelleme seçeneğinin SCCM genel koşulu (NeedUpdate gereksinimi) oluşturuldu ya da yeni betikle güncellendi (ayrıntı satırı). |
| 1126 | Bilgi | SCCM eşleşme adayı sahiplenildi | Easy2Patch izli, damgasız SCCM uygulaması onayla ürünün takip kaydına alındı; damga sonraki yayında uygulama açıklamasına yazılır. |
| 1127 | Bilgi | SCCM kopya uygulaması emekliye ayrıldı | Takip kaydı olmayan, dağıtımı olmayan kopya SCCM uygulaması onayla emekliye ayrıldı. |
| 1128 | Bilgi | SCCM eşleşme adayına dokunulmayacak | Easy2Patch izli SCCM uygulaması için "dokunma" kararı kaydedildi; yayın kapısı ve eşleşme adayları bu uygulamayı artık atlar. |
| 1129 | Bilgi | Easy2Patch 3 eşleme dosyası içe aktarıldı | Easy2Patch 3'ün ürün ↔ SCCM uygulaması eşlemesi içe aktarıldı: SCCM'de ve katalogda doğrulanan satırlar takip kaydına alındı; takipli ürünlerin üzerine yazılmadı. Damga sonraki yayında yazılır. |
| 1140 | Bilgi | Güncelleme paketi WSUS'a gönderiliyor | Ürünün yazılım güncelleme paketi imzalanıp yayınlanmak üzere WSUS'a gönderiliyor (ayrıntı satırı). |
| 1141 | Bilgi | SUSDB güncellendi | Yayından sonra WSUS veritabanındaki (SUSDB) yerel yayın durumu güncellendi. |
| 1142 | Bilgi | Eşitleme öncesi bekleniyor | Yazılım güncelleştirme eşitlemesi tetiklenmeden önce bekleniyor (ayrıntı satırı). |
| 1143 | Bilgi | Eşitleme tetiklendi | Yayından sonra yazılım güncelleştirme eşitlemesi başlatıldı. |
| 1144 | Bilgi | Yerine geçilmiş güncellemeler kaldırıldı | WSUS'taki yerine geçilmiş Easy2Patch güncellemeleri silindi. |
| 1145 | Bilgi | WSUS temizliği tamamlandı | WSUS sunucu temizliği çalıştı. |
| 1146 | Bilgi | Güncellemeler WSUS'tan silindi | Seçilen ürünlerin güncellemeleri WSUS'tan silindi. |
| 1147 | Bilgi | WSUS özelleştirmesi uygulandı | Ürün özelleştirmesi (algılama kuralları, ön koşullar, dönüş kodları, kurulum parametreleri) yayınlanan güncelleme paketine işlendi (ayrıntı satırı). |
| 1148 | Bilgi | Özelleştirme değişti, yeni kimlikle yayınlanıyor | Güncel sürüm WSUS'ta yayınlı ve ürün özelleştirmesi son yayından beri değişti; paket yeni kimlikle yeniden gönderiliyor ve önceki kopyanın yerine geçiyor. |
| 1149 | Bilgi | Zaman aşımı sonrası WSUS doğrulaması | Ürün başına zaman aşımına uğrayan WSUS yayınının sonucu aynı çalışmanın sonunda WSUS'tan salt okunarak doğrulandı. |
| 1160 | Bilgi | Intune paketi oluşturuldu | Ürünün kurulum dosyasından .intunewin paketi oluşturuldu (ayrıntı satırı). |
| 1161 | Bilgi | Intune adımı tamamlandı | Intune uygulamasını oluşturma / içerik yükleme adımlarından biri tamamlandı (ayrıntı satırı). |
| 1162 | Bilgi | Paket Azure Storage'a yüklendi | Intune paketi Azure Storage'a yüklendi (ayrıntı satırı). |
| 1163 | Bilgi | Yeni Intune içerik sürümü açıldı | Intune'daki mevcut içerik okunamadı; yeni içerik sürümü açıldı ve paket karşılaştırılmadan yüklendi (ayrıntı satırı). |
| 1164 | Bilgi | Intune içeriği değişmemiş | Intune'daki içerik yeni paketle aynı; içerik yeniden yüklenmedi (ayrıntı satırı). |
| 1165 | Bilgi | Seçilen ürünler Intune'da yayınlanmamış | Kaldırma için seçilen bazı ürünlerin Intune uygulaması yok; bu ürünler atlandı. |
| 1166 | Bilgi | Intune takip temizliği atlandı | Intune hiç Win32 uygulaması döndürmedi; takip kayıtları silinmedi (ayrıntı satırı). |
| 1167 | Bilgi | Yeni Intune sürümü öncekinin yerine geçiyor | Halkalı ürünün yeni sürümü ayrı bir Intune uygulaması olarak yayınlandı; önceki sürüm Intune'da kalıyor ve yeni sürüm onu kaldırmadan yükseltiyor. |
| 1168 | Bilgi | Eski Intune sürümü temizlendi | Halkalı ürünün saklama sınırı dışında kalan ve hiçbir halkada kullanılmayan eski Intune sürümü silindi. |
| 1169 | Bilgi | Intune eşleşme adayı sahiplenildi | Takip kaydı olmayan, Easy2Patch izli Intune uygulaması onayla ürünün takip kaydına alındı; Easy2Patch damgası uygulamanın notlarına yazıldı, atamalar değişmedi. |
| 1170 | Bilgi | Intune eşleşme adayı için "Benim değil" kararı | Easy2Patch izli Intune uygulaması için "Benim değil" kararı kaydedildi; uygulama bu ürünün eşleşme adaylarında artık gösterilmez. |
| 1171 | Bilgi | Easy2Patch 3 Intune takip dosyası içe aktarıldı | Easy2Patch 3'ün ürün ↔ Intune uygulaması takip dosyası içe aktarıldı: Intune'da ve katalogda doğrulanan satırlar takip kaydına alındı ve Easy2Patch damgası yazıldı; takipli ürünlerin üzerine yazılmadı, atamalar değişmedi. |
| 1180 | Bilgi | SCCM'deki mevcut uygulama yeniden kullanıldı | SCCM'de ürünün aynı Easy2Patch damgası ve sürümüyle takip kaydı olmayan bir uygulaması vardı (önceki bir yayın uygulamayı oluşturup takip kaydını yazamamıştı); kopya oluşmasın diye yeni uygulama oluşturulmadı, mevcut uygulama takibe alındı. |
| 1190 | Bilgi | Store uygulamaları planı başladı | Store uygulamaları planının bu kanaldaki yöntemleri kanalın bileti ve kanal kilidi altında sırayla gönderilmeye başlandı. |
| 1191 | Bilgi | Store uygulamaları planı bitti | Store uygulamaları planının bu kanaldaki yöntemleri bitti; yöntemlerin sonuç sayıları. |
| 1192 | Bilgi | Store paketi hazırlanıyor | Microsoft Store uygulamasının paketleri (uygulama ve bağımlılıkları) indiriliyor ya da önbellekten alınıyor, kurulum paketi hazırlanıyor. |
| 1193 | Bilgi | Store paketi hazırlandı | Microsoft Store uygulamasının kurulum paketi hazırlandı: dosya sayısı, boyut, indirilen ve önbellekten gelen kısım, süre. |
| 3101 | Uyarı | Yayın atlandı: kanal kilitli | Kanal kilitli olduğu için yayın başlatılmadı. |
| 3102 | Uyarı | Ürün yayınında yeniden deneme | Ürün ilk denemede yayınlanamadı; yeniden deneniyor. |
| 3103 | Uyarı | Kısmi yayın | Yayın tamamlandı ancak bazı ürünler başarısız. |
| 3104 | Uyarı | Kilit zorla kaldırıldı | Takılı kalan kanal kilidi elle serbest bırakıldı. |
| 3105 | Uyarı | İçerik indirmede yeniden deneme | İçerik indirmesi ilk denemede başarısız; yeniden deneniyor. |
| 3106 | Uyarı | Yayın zaman aşımına yaklaştı | Yayın süresi tanımlı zaman aşımının %80'ini aştı. |
| 3107 | Uyarı | Eski sürüm kapatma kısmi (WSUS) | Eski sürümlerin bir kısmı yerine geçirilemedi veya süresi dolmuş yapılamadı. |
| 3108 | Uyarı | Çalışma iptal edildi | Yayın veya dağıtım çalışması iptal edildi; kalan ürünler işlenmedi. |
| 3109 | Uyarı | Çalışma başlamadı: ön koşul sağlanmadı | Bir ön koşul sağlanmadığı için yayın veya dağıtım çalışması başlatılmadı; kullanıcı eylemi gerekir. |
| 3110 | Uyarı | Takip eşitlemesi eksik kaldı | Takip kayıtları hedef sistemle tam eşitlenemedi; yayın mevcut kayıtlarla sürdü. |
| 3111 | Uyarı | Yayın geçmişi kaydı yazılamadı | Ürünün yayın geçmişi kaydı yazılamadı; yayın sonucu etkilenmedi. |
| 3112 | Uyarı | Ürün dağıtım ayarları okunamadı | Ürün düzeyindeki dağıtım ayarları okunamadı; genel ayarlar kullanıldı. |
| 3113 | Uyarı | İçerik özeti tutmadı | İndirilen dosya katalog özetiyle (SHA-1 ya da SHA-256) eşleşmedi; yeniden indiriliyor. |
| 3114 | Uyarı | Eşlemesi olmayan katalog ürünleri | Bazı katalog ürünlerinin kanal eşlemesi yok; listede gösterilmiyor. |
| 3115 | Uyarı | Yayın katalog eşitlemesi sürerken başladı | Yayın katalog eşitlemesinin bitmesini en uzun süre bekledi ve eşitleme sürerken başladı. |
| 3116 | Uyarı | Ürün başka bir işlem sürdüğü için yayına alınmadı | Ürün için süresini doldurma, kaldırma ya da sahiplenme işlemi sürdüğünden yayın bu ürünü almadı; işlem bitince yeniden yayınlanabilir. |
| 3117 | Uyarı | İçerik SHA-256 özeti katalogla tutmadı | Yayınlanan dosyanın SHA-256 özeti, paket bilgisindeki (SDP AdditionalDigest) değerle uyuşmuyor; istemciler indirmede 0x80246002 (WU_E_DM_INCORRECTFILEHASH) alabilir. |
| 3118 | Uyarı | İçerik özeti doğrulanamadı | Yayınlanan dosyanın özeti tam doğrulanamadı (paket bilgisinde SHA-256 yok, özet hesaplanamadı, önbellek dosyası eski ya da dosya yok); içerik yine de yayınlanmış olabilir. |
| 3119 | Uyarı | Kaynak kaldığı yerden devamı desteklemiyor | İndirme kaynağı kısmi indirme isteğini yok sayıp tam dosya gönderdi; bağlantı koparsa indirme baştan başlar. Büyük dosyalarda ve kesintili hatlarda vekil sunucunun kısmi indirmeye izin verdiği denetlenmelidir. |
| 3120 | Uyarı | Takipte olmayan SCCM uygulaması sahiplenildi | Easy2Patch damgasını taşıyan ama takip kaydı olmayan SCCM uygulaması takibe alındı; yinelenen uygulama oluşturulmadı. |
| 3121 | Uyarı | Dağıtım türü içerik yolu geçersiz | Bir dağıtım türünün içerik klasörü UNC yolu değil; kalan dağıtım türleri düzenlenmedi. |
| 3122 | Uyarı | SCCM takip eşitlemesi durduruldu | Takip kayıtlarının olağan dışı bir kısmı silinecekti; eşitleme iptal edildi, hiçbir kayıt silinmedi. Kullanıcı eylemi gerekir. |
| 3123 | Uyarı | SCCM uygulaması konsol klasörüne yerleştirilemedi | Yayınlanan SCCM uygulaması konsol klasörüne yerleştirilemedi (klasör oluşturma veya taşıma yetkisi); yayın etkilenmedi. |
| 3124 | Uyarı | Takipsiz SCCM uygulaması aranamıyor | SCCM veritabanı bağlantısı tanımlı olmadığı için takip kaydı olmayan ürünlerde SCCM'deki mevcut uygulama aranamıyor; kayıp bir takip kaydı yinelenen uygulamaya yol açabilir. |
| 3125 | Uyarı | Yayınlanan SCCM uygulaması başlıkla eşleştirildi | SCCM yardımcısı oluşturulan uygulamanın kimliğini döndürmedi; uygulama başlığıyla (başka ürünlerin takip ettiği uygulamalar hariç) eşleştirildi. |
| 3126 | Uyarı | SCCM takip kurtarma özeti | Eşitlemede takip kaydı olmayan Easy2Patch uygulamaları değerlendirildi: sahiplenilenler, kopyalar, ürünü katalogda olmayanlar, okunamayanlar ve eşleşme kararı bekleyen damgasız uygulamalar. |
| 3127 | Uyarı | SCCM uygulaması kullanımda olduğu için silinmedi | Uygulamanın dağıtımı, onun yerine geçen ya da ona bağımlı bir uygulaması, onu kullanan bir görev dizisi var ya da kullanımı okunamadı; uygulama silinmedi. |
| 3128 | Uyarı | Emekliye ayrılan uygulamayı görev dizileri kullanıyor | Emekliye ayrılan SCCM uygulaması görev dizilerinde kullanılıyor; görev dizileri önceki sürümü kurmaya devam eder. Görev dizileri değiştirilmez. Kullanıcı eylemi gerekir. |
| 3129 | Uyarı | Supersedence kurulamadı | Yeni SCCM uygulaması önceki sürümün yerine geçecek şekilde ayarlanamadı; uygulama supersedence olmadan oluşturuldu. |
| 3130 | Uyarı | SCCM betiği imzasız yayınlandı | Seçili kod imzalama sertifikasıyla betik imzalanamadı; ürün imzasız betikle yayınlandı ve sonraki yayında yeniden imzalanacak. Kullanıcı eylemi gerekir. |
| 3131 | Uyarı | SCCM betikleri imzasız gidecek | Kod imzalama sertifikası seçili değil ya da betik imzası için kullanılamıyor; bu yayında SCCM betikleri imzasız gider. |
| 3132 | Uyarı | SCCM uygulama bilgisi güncellenemedi | Paket aynı kaldı ancak uygulama bilgisi değişti; SCCM uygulamasının bilgisi güncellenemedi. Sonraki yayında yeniden denenir. |
| 3133 | Uyarı | SCCM uygulaması bulunamadı | Easy2Patch'in yayınladığı uygulama SCCM'de artık yok (Easy2Patch dışında silinmiş olabilir); satır durumu Not published yapıldı. |
| 3134 | Uyarı | SCCM uygulaması ikonsuz kaydedildi | Ürün ikonu SCCM'nin kabul ettiği bir görsele dönüştürülemedi; uygulama oluşturulurken ya da güncellenirken ikonsuz kaydedildi, yayın sürdü. Kullanıcı eylemi gerekir. |
| 3135 | Uyarı | SCCM'de çok sayıda ürün bulunamadı | İzlenen ürünlerin olağan dışı bir kısmı SCCM'de aynı anda bulunamadı ve Easy2Patch tarafından kaldırılmamıştı; bu ürünler sonraki denetim doğrulayana kadar son bilinen durumda tutuldu. Easy2Patch'in kendi kaldırdığı ürünler bu sayıma girmez. |
| 3136 | Uyarı | SCCM durum uzlaştırması SCCM'yi okuyamadı | SCCM veritabanından uygulama ve dağıtımlar okunamadı; son bilinen durumlar korunuyor. |
| 3137 | Uyarı | Genel koşul Easy2Patch kaydına yazılamadı | Güncelleme seçeneğinin genel koşulu SCCM'de yazıldı ancak Easy2Patch kaydına yazılamadı; yayın tamamlandı, kayıt sonraki yayında yeniden yazılır. |
| 3138 | Uyarı | Genel koşul silinmedi | Eski sürüm silinirken Güncelleme seçeneğinin SCCM genel koşulu silinemedi (başka bir uygulama başvuruyor olabilir); genel koşul SCCM'de bırakıldı. |
| 3139 | Uyarı | Dağıtımdaki SCCM uygulaması bulunamadı | Easy2Patch'in dağıttığı (ya da halkalı dağıtımda kullanılan) sürümün SCCM uygulaması artık yok (Easy2Patch dışında silinmiş olabilir); takip kaydı kaldırıldı, ürün satırında uyarı gösterilir. Kullanıcı eylemi gerekir. |
| 3140 | Uyarı | Otomatik eşitleme kapalı | Yayından sonra eşitleme tetiklenmedi; güncellemeler sonraki zamanlanmış eşitlemede görünür. |
| 3141 | Uyarı | Güncellemelerin bir kısmı WSUS'tan silinemedi | Seçilen ürünlerin güncellemelerinden bazıları WSUS'tan silinemedi. |
| 3142 | Uyarı | Yerine geçilmiş güncellemelerin bir kısmı kaldırılamadı | Yerine geçilmiş Easy2Patch güncellemelerinden bazıları WSUS'tan silinemedi. |
| 3143 | Uyarı | SUSDB güncellemesi eksik kaldı | Bazı ürünlerin paket bilgisi okunamadığı için SUSDB yayın durumları eksik güncellendi. |
| 3144 | Uyarı | Özelleştirme bu sürümde uygulanamadı | Ürün özelleştirmesinin bir bölümü yayınlanan sürüme uygulanamadı; paket o bölüm için katalog değeriyle yayınlandı. |
| 3160 | Uyarı | Intune uygulaması Intune'da değiştirilmiş | Yayınlanan Intune uygulaması yayından sonra Intune'da değiştirilmiş; ürün yeniden yayınlanıyor ve bu değişikliklerin üzerine yazılıyor. |
| 3161 | Uyarı | Intune içerik yüklemesi yeniden deneniyor | Paketin bir parçası Azure Storage'a yüklenemedi; yeniden deneniyor. |
| 3163 | Uyarı | Takip edilen Intune uygulaması bulunamadı | Takip kaydındaki Intune uygulaması Intune'da artık yok; ürün yeniden yayınlanıyor. |
| 3165 | Uyarı | Kurulum kimliği okunamadı | Easy2Patch kurulum kimliği okunamadığı için Intune sahiplik damgası yazılmadı ya da takipte olmayan uygulamalar sahiplenilmedi. |
| 3167 | Uyarı | Intune takip kurtarma özeti | Takip kaydı olmayan, bu kuruluma ait damgalı Intune uygulamaları sahiplenildi ya da incelemeye bırakıldı; silinmiş takip kayıtları, uygulaması Intune'da duruyorsa geri getirildi. |
| 3168 | Uyarı | Kurulu cihaz sayıları alınamadı | Intune'dan algılanan uygulamalar okunamadı; ürün listesinde kurulu cihaz sayıları 0 gösteriliyor. |
| 3169 | Uyarı | Eski Intune sürümü silinemedi | Halkalı ürünün saklama sınırı dışında kalan eski Intune sürümü silinemedi; uygulama Intune'da kaldı ve sonraki yayında yeniden denenir. |
| 3170 | Uyarı | Intune uygulaması eşleşme bekliyor | Intune'da ürünün Easy2Patch izli ama damgasız ve takip kaydı olmayan uygulaması var; kopya oluşmasın diye yeni Intune uygulaması oluşturulmadı. Karar Eşleşme adaylarında verilir. |
| 3171 | Uyarı | Intune eşleşme bekliyor durumu kaldırılamadı | Intune sahiplenmesi (Eşleşme adayları kararı ya da Easy2Patch 3 takip dosyası içe aktarımı) kaydedildi ancak ürün satırındaki Eşleşme bekliyor durumu kaldırılamadı; durum bir sonraki yayında kalkar. |
| 3180 | Uyarı | SCCM uygulaması eşleşme bekliyor | SCCM'de ürünün Easy2Patch izli ama damgasız ve takip kaydı olmayan uygulaması var; kopya oluşmasın diye yeni uygulama oluşturulmadı. Karar Eşleşme adaylarında verilir. |
| 3181 | Uyarı | SCCM'de aynı sürümün kopyaları var | SCCM'de ürünün aynı Easy2Patch damgası ve sürümüyle takip kaydı olmayan birden fazla uygulaması vardı; en son değiştirilen takibe alındı, diğerleri aynı sürümün kopyasıdır. Kullanıcı eylemi gerekir. |
| 3182 | Uyarı | SCCM'de mevcut uygulama aranamadı | Yeni SCCM uygulaması oluşturulmadan önce aynı damga ve sürümle var olan uygulama aranamadı (SMS Provider / WMI hatası); yayın durdurulmadı ve yeni uygulama oluşturuldu. |
| 3183 | Uyarı | Eşleşme bekliyor durumu kaldırılamadı | Sahiplenme (Eşleşme adayları kararı ya da Easy2Patch 3 eşleme içe aktarımı) kaydedildi ancak ürün satırındaki Eşleşme bekliyor durumu kaldırılamadı; durum bir sonraki yayında kalkar. |
| 3184 | Uyarı | Yeniden kullanılan uygulamada yerine geçme kuralı yok | Yeni uygulama oluşturulmadı, SCCM'deki mevcut uygulama yeniden kullanıldı; bu uygulamada önceki sürümün yerine geçme (supersedence) kuralı bulunamadı ya da okunamadı. Yayın sürdü. Kullanıcı eylemi gerekir. |
| 3185 | Uyarı | SCCM betikleri yeniden imzalanamadı | Takipteki SCCM uygulamasının betikleri yeniden imzalanamadı (ör. zaman damgası sunucusuna ulaşılamadı); yalnız imza için yapılacak üzerine yazma yapılmadı, yeni revizyon ya da yeni uygulama oluşturulmadı. Uygulama takipte kalır; imza sonraki koşularda yeniden denenir. Kullanıcı eylemi gerekir. |
| 3190 | Uyarı | Store paketi hazırlığı uzun sürdü | Microsoft Store uygulamasının paketlerinin indirilmesi ve kurulum paketinin hazırlanması eşik süreyi aştı; yayın sürer. Süre sık uzuyorsa vekil sunucu ve ağ hızı denetlenmelidir. |
| 3191 | Uyarı | Store uygulaması hedefte bulunamadı | Easy2Patch'in yayınladığı Microsoft Store uygulaması SCCM ya da Intune'da artık yok (Easy2Patch dışında silinmiş olabilir); yöntem Hedefte yok olarak işaretlendi. Plandaki yöntem sonraki zamanlanmış koşuda yeniden yayınlanır. |
| 5101 | Hata | Ürün yayınlanamadı | Ürün hedef sisteme yayınlanamadı. |
| 5102 | Hata | Yayın başarısız | Kanal yayını hata ile sonlandı. |
| 5103 | Hata | İçerik indirilemedi | Ürün içeriği indirilemedi veya sağlama toplamı tutmadı. |
| 5104 | Hata | İmzalama başarısız | Paket imzalanamadı. |
| 5105 | Hata | Ürün süresi doldurulamadı | Ürün expire/decline işlemi hata verdi. |
| 5106 | Hata | Ürün kaldırılamadı | Ürün hedef sistemden kaldırılamadı. |
| 5107 | Hata | Eski sürümler kapatılamadı (WSUS) | WSUS'ta eski sürümleri yerine geçirme veya süresi dolmuş yapma işlemi başarısız. |
| 5108 | Hata | Yayın hazırlığı başarısız | Yayın, hiçbir ürün işlenmeden bir hazırlık adımında durdu. |
| 5109 | Hata | Ürün yayını zaman aşımına uğradı | Ürünün yayını ürün başına zaman aşımını aştı. |
| 5110 | Hata | Ürün listesi yüklenemedi | Kanalın ürün listesi yüklenemedi. |
| 5120 | Hata | Önceki SCCM uygulaması emekliye ayrılamadı | Ürünün önceki SCCM uygulaması emekliye ayrılamadı; yeni sürüm yayınlanmadı. |
| 5121 | Hata | Yayınlanan uygulama SCCM'de bulunamadı | Ürün SCCM'e yayınlandı ancak yeni uygulama bulunamadı veya takip kaydına yazılamadı. |
| 5122 | Hata | İçerik paylaşım klasörüne kopyalanamadı | Ürün içeriği veya dağıtım aracı dosyaları SCCM içerik paylaşım klasörüne kopyalanamadı. |
| 5123 | Hata | Mevcut SCCM uygulamaları okunamadı | Takip kaydı olmayan ürün için SCCM'deki mevcut uygulamalar okunamadı; yeni uygulama oluşturmak kopya yaratabileceği için ürün atlandı. |
| 5124 | Hata | Damgalı SCCM uygulaması takibe alınamadı | SCCM'de ürünün damgasını taşıyan uygulama var ancak takibe alınamadı; yeni uygulama oluşturulmadı. |
| 5125 | Hata | Yayından sonra önceki SCCM uygulaması emekliye ayrılamadı | Yeni sürüm yayınlandı ancak önceki SCCM uygulaması emekliye ayrılamadı; iki sürüm de etkin kalabilir. |
| 5126 | Hata | SCCM teslim biçimleri okunamadı | Ürünlerin teslim biçimi (Uygulama / Güncelleme) okunamadı; Güncelleme'ye ayrılmış ürün kurulu olmayan cihazlara Uygulama olarak gitmesin diye yayın koşusu durduruldu. |
| 5127 | Hata | Güncelleme seçeneğinin gereksinimi oluşturulamadı | Güncelleme uygulamasının NeedUpdate gereksinim betiği katalog betiğinden üretilemedi; Güncelleme uygulaması yayınlanmadı, Uygulama seçeneği etkilenmedi. |
| 5141 | Hata | SUSDB güncellenemedi | Yayından sonra WSUS veritabanındaki (SUSDB) yerel yayın durumu güncellenemedi. |
| 5142 | Hata | Eşitleme tetiklenemedi | Yayından sonra yazılım güncelleştirme eşitlemesi başlatılamadı. |
| 5143 | Hata | Yerine geçilmiş güncellemeler kaldırılamadı | Yerine geçilmiş Easy2Patch güncellemelerinin temizliği başarısız oldu. |
| 5144 | Hata | WSUS temizliği başarısız | WSUS sunucu temizliği çalıştırılamadı veya hata verdi. |
| 5145 | Hata | Güncelleme listesi WSUS'tan okunamadı | WSUS sunucusundaki güncelleme listesi okunamadı. |
| 5146 | Hata | Güncelleme paketi ayrıntısı alınamadı | Ürünün yazılım güncelleme paketi (SDP) ayrıntıları okunamadı. |
| 5147 | Hata | Güncellemeler WSUS'tan silinemedi | Seçilen ürünlerin güncellemeleri WSUS'tan silinemedi. |
| 5148 | Hata | WSUS'a ulaşılamadı, yayın durduruldu | Art arda birkaç üründe WSUS hizmetine ulaşılamadı (bağlantı hatası ya da zaman aşımı); kalan ürünler gönderilmeden yayın durduruldu. |
| 5149 | Hata | WSUS yayını reddetti | WSUS yayın hizmeti (SDK) paketi yayınlamayı reddetti; neden (içerik özeti, imza, içerik dosyası ya da SDK iç hatası), SDK istisna türü ve HResult kaydedildi. |
| 5160 | Hata | Intune uygulamasının durumu okunamadı; ürün atlandı | Takip edilen Intune uygulaması okunamadı; kopya oluşmaması için ürün bu turda atlandı. |
| 5161 | Hata | Intune takip kaydı yazılamadı | Ürün Intune'a yayınlandı ancak takip kaydı veritabanına yazılamadı. |
| 5162 | Hata | Intune uygulaması güncellenemedi | Intune'daki uygulama yeni sürüme güncellenemedi; uygulama ve atamaları yerinde duruyor. Güncelleme yarıda kaldıysa uygulama yeni sürüm numarasını eski içerikle gösterebilir; yeniden yayın bunu tamamlar. |
| 5163 | Hata | Intune paketi oluşturulamadı | .intunewin paketi ya da paket içeriği (kurulum dosyası, dağıtım aracı) hazırlanamadı. |
| 5164 | Hata | Intune uygulaması oluşturulamadı | Intune'da uygulama oluşturulamadı ya da paket yüklenip onaylanamadı. |
| 5165 | Hata | Intune uygulama verisi okunamadı | Intune uygulama listesi ya da uygulama ayrıntısı Microsoft Graph'tan okunamadı. |
| 5166 | Hata | Intune uygulaması sahiplenilemedi | Takip kaydı olmayan damgalı Intune uygulaması için takip kaydı yazılamadı. |
| 5167 | Hata | Intune ürün yayını zaman aşımına uğradı; koşu durduruldu | Ürünün yayını ürün başına zaman aşımını aştı; Intune koşusu güvenlik için durduruldu ve kalan ürünler işlenmedi. |
| 5168 | Hata | Önceki Intune uygulaması kaldırılamadı; ürün yayınlanmadı | Kaldırıp yeniden yayınlama kipinde önceki Intune uygulaması silinemedi; aynı adlı ikinci bir uygulama oluşmaması için ürün bu turda yayınlanmadı. |
| 5169 | Hata | Intune'daki mevcut uygulama doğrulanamadı; ürün atlandı | Takip kaydı olmayan ürün için Intune'da bu ürüne ait bir uygulama olup olmadığı bu koşuda doğrulanamadı; kopya oluşmaması için yeni uygulama oluşturulmadı. |
| 5170 | Hata | Yeni Intune sürümü geri alındı; önceki sürüm korundu | Halkalı ürünün yeni sürüm uygulaması oluşturulduktan sonraki bir adım başarısız oldu; yeni uygulama silindi, önceki sürüm ve atamaları değişmedi. |
| 5171 | Hata | Yeni Intune sürümü geri alınamadı; kopya önlendi | Halkalı ürünün yeni sürüm uygulamasında bir adım başarısız oldu ve uygulama silinemedi; önceki sürüm korundu, bu uygulama silinene kadar ürün için yeni uygulama oluşturulmaz. |
| 5172 | Hata | Geri alınamayan Intune sürümü hâlâ silinemiyor; ürün atlandı | Önceki koşuda geri alınamayan yeni sürüm uygulaması bu koşuda da silinemedi; kopya oluşmaması için ürün yayınlanmadı. |
| 7101 | Kritik | Yayın tutarsızlığı | Hedef sistemdeki nesneler yerel kayıtlarla eşleşmiyor. |
| 7102 | Kritik | Çift yayın tespit edildi | Aynı kanal için eş zamanlı iki yayın saptandı. |

### Dağıtım

| Kimlik | Seviye | Olay | Açıklama |
|---|---|---|---|
| 1201 | Bilgi | Dağıtım oluşturuldu | Hedef koleksiyon/gruba dağıtım oluşturuldu. |
| 1202 | Bilgi | İçerik dağıtıldı | İçerik dağıtım noktalarına gönderildi. |
| 1203 | Bilgi | Dağıtım kaldırıldı | Dağıtım hedef sistemden kaldırıldı. |
| 1204 | Bilgi | Eski sürüm temizlendi | Son N sürüm kuralı gereği eski sürüm dağıtımlarıyla silindi. |
| 1205 | Bilgi | Mevcut dağıtımlar korundu | Ürün güncellendi; ayar gereği mevcut dağıtımlar / atamalar değiştirilmedi. |
| 1206 | Bilgi | Ürün zaten dağıtılmış | Ürün hedefe zaten dağıtılmış; işlem yapılmadı. |
| 1207 | Bilgi | Dağıtım ayarı bu sürüme uygulanmadı | Ürünün bu sürümü daha önce yayınlandı; dağıtım ayarındaki değişiklik yalnız yeni sürümlere uygulanır, mevcut dağıtım durumu değiştirilmedi. |
| 1208 | Bilgi | Başarısız dağıtım yeniden deneniyor | Sürümün ilk yayınında istenen dağıtım (atama) başarısız olmuştu; zamanlanmış koşu yeniden deniyor. Sonuç ayrı dağıtım olayıyla yazılır. |
| 1220 | Bilgi | Önceki sürümün dağıtımları yeni sürüme kopyalandı | Emekliye ayır + yeni kipinde önceki sürümün dağıtımları, önceki sürüm emekliye ayrılmadan önce yeni SCCM uygulamasında aynı ayarlarla oluşturuldu; yeni sürümün zaten dağıtıldığı koleksiyonlar atlandı. |
| 1260 | Bilgi | Intune atama hedefleri belirlendi | Ürünün atanacağı Entra ID grupları, amaç ve son kullanıcı bildirimi belirlendi (ayrıntı satırı). |
| 3201 | Uyarı | Dağıtım hedefi bulunamadı | Ayarlardaki koleksiyon/grup hedef sistemde yok; dağıtım atlandı. |
| 3202 | Uyarı | Dağıtım noktası bulunamadı | Ayarlardaki dağıtım noktası SCCM'de yok. |
| 3203 | Uyarı | Process çakışması: ertelendi | Kullanıcı kurulumu erteledi. |
| 3204 | Uyarı | Dağıtım atlandı: hedef yok | Hedef koleksiyon / grup belirlenmediği için ürün dağıtılmadan yayınlandı; kullanıcı eylemi gerekir. |
| 3205 | Uyarı | Dağıtım atlandı: ürün yayınlanmamış | Ürün hedef sistemde yayınlanmadığı için dağıtılmadı; kullanıcı eylemi gerekir. |
| 3206 | Uyarı | Dağıtım atlandı: hedefte ters dağıtım var | Hedef koleksiyon / grupta istenen eylemin tersi bir dağıtım (atama) olduğu ve kaldırılması onaylanmadığı için dağıtım gönderilmedi; mevcut dağıtım değiştirilmedi; kullanıcı eylemi gerekir. |
| 3207 | Uyarı | Kaldırma atlandı: boş doğrudan komut (~) | Ürünün kaldırma komutu boş bir doğrudan komut (~) olarak ayarlı olduğu için kaldırma dağıtımı gönderilmedi; kullanıcı eylemi gerekir. |
| 3208 | Uyarı | Aynı sürümün yeniden yayınında dağıtım durumu korundu | Aynı sürüm yeniden yayınlanırken önceki uygulamanın dağıtım durumu okunamadı ya da yeni uygulama dağıtılamayacaktı; dağıtım değiştirilmedi, önceki uygulama korunuyor. |
| 3220 | Uyarı | Hedef koleksiyonlar SCCM'de bulunamadı | Ayarlardaki bazı hedef koleksiyonlar SCCM'de yok; bu koşuda atlanıyor. Kullanıcı eylemi gerekir. |
| 3221 | Uyarı | Easy2Patch dışında dağıtım bulundu | SCCM'de uygulamanın Easy2Patch kaydında olmayan bir dağıtımı var; satır durumu Deployed yapıldı. |
| 3222 | Uyarı | Önceki sürüm korundu: yeni sürüm dağıtılamadı | Yeni sürüm hiçbir koleksiyona dağıtılamadığı için önceki SCCM sürümü emekliye ayrılmadı ve eski sürüm temizliği yapılmadı; önceki sürüm ve dağıtımları etkin kalıyor. Kullanıcı eylemi gerekir. |
| 3223 | Uyarı | Dağıtım içerik bekliyor | Uygulamanın içeriği henüz dağıtım noktalarına gönderilmediği için (yayın sonrası adımlar yarım) dağıtım yapılmadı; içerik dağıtımı ürünün bir sonraki yayın koşusunda tamamlanır. Kullanıcı eylemi gerekir. |
| 3224 | Uyarı | Dağıtım sırası beklemesi aşıldı | Ürünün dağıtım aşaması aynı ürünün süren başka bir gönderimini bekleme süresi boyunca bekledi ve sırasız sürdü; aynı koleksiyonda ikinci dağıtımı SCCM yardımcısının kilidi ve yazmadan önceki denetimi yine engeller. |
| 3260 | Uyarı | Intune hedef grupları bulunamadı | Intune atama ayarlarındaki bazı gruplar Entra ID'de bulunamadı; bu gruplara atama yapılmıyor. |
| 5201 | Hata | Dağıtım oluşturulamadı | Hedefe dağıtım oluşturma hatası. |
| 5202 | Hata | İçerik dağıtılamadı | Dağıtım noktalarına içerik gönderilemedi. |
| 5203 | Hata | Dağıtım kaldırılamadı | Dağıtım hedef sistemden kaldırılamadı. |
| 5204 | Hata | Ürün dağıtımı zaman aşımına uğradı | Ürünün dağıtımı ürün başına zaman aşımını aştı. |
| 5205 | Hata | Ürün dağıtılamadı | Ürün hedefe dağıtılamadı. |
| 5206 | Hata | Dağıtım koşusu başarısız | Dağıtım koşusu beklenmeyen bir hatayla durdu. |
| 5220 | Hata | Üzerine yazmada mevcut dağıtımlar kaldırılamadı | Uygulamanın üzerine yazılırken mevcut SCCM dağıtımları kaldırılamadı; önceki dağıtımlar etkin kalabilir. |
| 5221 | Hata | Dağıtım yeni sürüme kopyalanamadı | Önceki sürümün bir koleksiyondaki dağıtımı yeni SCCM uygulamasında oluşturulamadı; o koleksiyon dağıtımsız kalmasın diye önceki sürüm emekliye ayrılmadı. |
| 5222 | Hata | Önceki sürümün dağıtımları okunamadı | Emekliye ayır + yeni kipinde önceki sürümün dağıtımları yeni sürüme kopyalanmak üzere okunamadı; dağıtımlar kaybolmasın diye önceki sürüm emekliye ayrılmadı. |
| 5260 | Hata | Intune ürün dağıtımı zaman aşımına uğradı; koşu durduruldu | Ürünün dağıtımı ürün başına zaman aşımını aştı; Intune koşusu güvenlik için durduruldu ve kalan ürünler işlenmedi. |

### Zamanlama

| Kimlik | Seviye | Olay | Açıklama |
|---|---|---|---|
| 1301 | Bilgi | Kanal planı güncellendi | Bir kanalın zamanlanmış yayın planı değiştirildi. |
| 1302 | Bilgi | Plan elle tetiklendi | Kanal planı 'şimdi çalıştır' ile tetiklendi. |
| 1340 | Bilgi | Kanal kilidi zorla bırakıldı (ayrıntı) | Takılı kalan kanal kilidi ve yayın günlüğünde bekleyen kayıtlar zorla kapatıldı (ayrıntı satırı; kullanıcı eylemini denetim kaydı yazar). |
| 1341 | Bilgi | Kanal işi başlatıldı | Bir kanal işi (yayın, süre doldurma, kaldırma, eski sürüm kapatma) kanal kilidi altında arka planda başlatıldı (ayrıntı satırı). |
| 1342 | Bilgi | Kanal işi ilerlemesi yazılamadı | Çalışan kanal işinin ilerleme kaydı (kilit, bilet, canlı bildirim) yazılamadı; iş sürüyor (ayrıntı satırı). |
| 1343 | Bilgi | Canlı bildirim köprüsü kapalı | Worker'dan uygulamaya canlı bildirim köprüsü yapılandırılmamış; Worker'daki işlerin ilerlemesi tarayıcılara anlık iletilmez. |
| 1344 | Bilgi | Canlı bildirim iletilemedi | Bir canlı bildirim (yayın ilerlemesi, kilit, görev durumu, bildirim) iletilemedi; sayfa bir sonraki yenilemede güncellenir (ayrıntı satırı). |
| 1345 | Bilgi | Kanal planı görevlere yansıtıldı | Kaydedilen kanal planı Worker görevlerine (zamanlanmış yayın) yansıtıldı (ayrıntı satırı). |
| 1346 | Bilgi | Görev listesi okunamadı | Worker görev listesi okunamadı; zamanlama sayfası boş liste gösterir (ayrıntı satırı). |
| 1347 | Bilgi | Rapor önbelleği ısıtıldı | Seçili raporlar varsayılan parametrelerle çalıştırılıp sonuç önbelleğine yazıldı (ayrıntı satırı). |
| 1348 | Bilgi | Kapanışta çalışan görevler iptal edildi | Zamanlayıcı (web uygulaması ya da ayrı Easy2Patch Worker hizmeti) dururken çalışan görevler iptal edildi; çalışmaları "Zamanlayıcı durduruldu" sonucuyla kapatıldı ve kiralamaları bırakıldı. |
| 1349 | Bilgi | Görev kataloğu eşitlendi | Zamanlayıcı başlarken bilinen görevlerin eksik satırları görev tablosuna eklendi (ayrıntı satırı). |
| 1350 | Bilgi | İsteğe bağlı görev adımı atlandı | Görev zamanlayıcısının isteğe bağlı bir adımı (bayat komut kapatma, ilerleme yazma, ayar tazeleme, kalp atışı) hata verdiği için atlandı (ayrıntı satırı). |
| 1351 | Bilgi | Görev komutu işlendi | Zamanlayıcı kuyruktaki bir görev komutunu (şimdi çalıştır, iptal, yeniden planla) işledi (ayrıntı satırı; isteği denetim kaydı yazar). |
| 1352 | Bilgi | Görev atlandı | Görevin ön kontrolü bu çalışmanın gereksiz olduğunu bildirdi ya da görev atlandı sonucuyla bitti (ayrıntı satırı). |
| 1353 | Bilgi | Görev başka bir örnekte çalışıyor | Görevin kiralaması başka bir zamanlayıcı örneğinde; bu tur atlandı (ayrıntı satırı). |
| 1354 | Bilgi | Görev hatayla sonlandı (ayrıntı) | Görevin çalışması beklenmeyen bir hatayla sonlandı; ayrıntı ve istisna burada, uyarıya giden hata olayı görev hatası izleyicisinindir (5302). |
| 1355 | Bilgi | Yayın kanal boşalınca çalışacak | Vadesi gelen otomatik yayın çalışması, kanalda başka bir yayın sürdüğü için bekletmeye alındı; kanal kilidi boşalınca hemen ardından bir kez çalışır (süre sınırı yok, çalışma atlanmaz). |
| 1356 | Bilgi | Bekleyen yayın başladı | Kanal kilidi boşaldı; kanalın boşalmasını bekleyen otomatik yayın çalışması başlatıldı. |
| 1357 | Bilgi | Kesilen görev yeniden planlandı | Zamanlayıcı durdurulurken iptal edilen ya da süreci sonlandırıldığı için yarıda kalan zamanlanmış görev çalışması hemen yeniden planlandı; yeni süreçte açılış beklemesi ve kaçırma kuralıyla bir kez daha çalışır. Yayın görevleri bu kurala girmez; aynı görev için günde en çok iki kez uygulanır. |
| 1358 | Bilgi | Başarısız görev yeniden denenecek | Zamanlanmış görev çalışması başarısız oldu; görev aynı gün belirli bir süre sonra yeniden denenir (günde en çok tanımlı deneme sayısı kadar). Atlanan çalışmalar (ör. otomatik eşitleme kapalı, lisans) yeniden denenmez. |
| 1359 | Bilgi | Görev çalışması uygulama kapalıyken geçti | Uygulama (ve zamanlayıcısı) kapalıyken (ör. güncelleme ya da IIS yeniden başlatma) bir görevin çalışma zamanı geçti; açılışta bir kez geç çalıştırıldı ya da sonraki zamana geçildi (aralığı en çok bir saat olan görevde ya da katalog eşitlemesinde; katalog açılışta tasarım gereği geç eşitlenmez). İşlem gerekmez (ayrıntı satırı). Yayın görevinin kaçırılması ve uzun aralıklı görevin (katalog eşitlemesi dahil) gecikmesi tekrar aralığının iki katını aştığı için hiç çalışmadan atlanması uyarı 3353 olarak yazılır. |
| 1361 | Bilgi | Zamanlanmış rapor tamamlandı | Bir rapor zamanlaması çalıştı; rapor üretildi ve seçili kanallardan teslim edildi. |
| 1362 | Bilgi | Zamanlanmış rapor atlandı | Bir rapor zamanlaması çalıştı ancak rapor üretilmedi ya da gönderilmedi (ör. lisans raporun kaynağını kapsamıyor, gönderilecek satır yok). |
| 1363 | Bilgi | Rapor zamanlayıcısı başladı | Rapor zamanlayıcısı zamanlamaları yükledi ve çalışmaya başladı (ayrıntı satırı). |
| 1364 | Bilgi | Eski rapor çıktıları temizlendi | Saklama süresini aşan zamanlanmış rapor çıktısı klasörleri silindi. |
| 1365 | Bilgi | Rapor klasöre teslim edildi | Zamanlanmış raporun dosyaları teslim klasörüne kopyalandı. |
| 1366 | Bilgi | Eski teslim dosyası silinemedi | Teslim klasöründe saklama süresini aşan bir dosya silinemedi; bir sonraki teslimde yeniden denenir (ayrıntı satırı). |
| 1367 | Bilgi | Zamanlamalara eski rapor varsayılanı yazıldı | Bir rapor parametresinin varsayılan değeri ya da seçilebilir bir değerin anlamı değişti; kayıtlı zamanlamalara eski varsayılan veya eski anlamı taşıyan değer açık değer olarak yazıldı, gönderdikleri kapsam değişmedi. |
| 1380 | Bilgi | Intune rapor verisi eşitlendi | Intune verisinin raporlar için okunması tüm adımlarıyla tamamlandı; raporlar yeni snapshot'ı gösterir. |
| 1381 | Bilgi | Intune rapor verisi ayrıntısı atlandı | Eşitlemeyi durdurmayan bir yan adım yapılamadı (önceki ayrıntılar, katalog eşleştirmesi, rapor önbellekleri ya da eski çalışma temizliği); eşitleme sürer (ayrıntı satırı). |
| 1382 | Bilgi | Pano Intune envanteri snapshot'tan yenilendi | Ana sayfanın Intune cihaz ve yazılım envanteri Intune rapor verisinden (snapshot) yeniden yazıldı; pano ve raporlar aynı sayıyı gösterir (ayrıntı satırı). |
| 1383 | Bilgi | Pano Intune envanteri kaynağı değişti | Ana sayfanın Intune envanteri artık başka kaynaktan doluyor: Intune rapor verisi (snapshot) açık ve tazeyse snapshot, değilse eski doğrudan Graph okuması. |
| 3301 | Uyarı | Plan boş | Zamanlanmış plan etkin ancak seçili ürün yok. |
| 3302 | Uyarı | Görev gecikti | Görev planlanan zamandan geç başladı. |
| 3320 | Uyarı | Eski plan satırı eşitlenemedi | Eski ayar ekranının okuduğu genel zamanlama satırı kanal planlarıyla eşitlenemedi; kanal planları geçerli kalır. |
| 3340 | Uyarı | Bekleyen yayın günlüğü kayıtları kapatılamadı | Yayın günlüğünde bekleyen kayıtlar kapatılamadı; kanal bir süre kilitli görünebilir. |
| 3341 | Uyarı | İş sonrası takip eşitlemesi başarısız | Kanal işinden sonra takip kayıtları hedef sistemle eşitlenemedi; kayıtlar bir sonraki yayında yeniden eşitlenir. |
| 3342 | Uyarı | Kanal planları varsayılanlarla oluşturuldu | Kanal planları ilk kez oluşturulurken mevcut zamanlama ayarları okunamadı; planlar kapalı olarak oluşturuldu. |
| 3343 | Uyarı | İlk kanal planları kaydedilemedi | İlk kez oluşturulan kanal planları kaydedilemedi; planlar bir sonraki okumada yeniden oluşturulur. |
| 3344 | Uyarı | Kanal etkinlik durumu eşitlenemedi | Kanal planlarının etkin / kapalı durumu genel ayarlara yazılamadı; kanal planları geçerli kalır. |
| 3345 | Uyarı | Kanal planı görevlere yansıtılamadı | Kaydedilen kanal planı Worker görevlerine yansıtılamadı; Easy2Patch Worker hizmeti planı bir sonraki eşitlemede yansıtır. |
| 3346 | Uyarı | Kanal çalışma durumu okunamadı | Kanalın plan ürün sayısı ya da son yayın durumu okunamadı; zamanlama sayfası eksik bilgi gösterir. |
| 3347 | Uyarı | Plan uygulama içinde çalıştırıldı | Kanal planı Easy2Patch Worker hizmeti yerine uygulama içinde başlatıldı (Worker çalışmıyor ya da komut yazılamadı). |
| 3348 | Uyarı | Rapor önbelleği ısıtması kısmen başarısız | Rapor önbelleği ısıtılırken bazı raporlar çalıştırılamadı; bu raporlar ilk açılışta canlı çalıştırılır. |
| 3349 | Uyarı | Rapor köprüsü çağrısı başarısız | Easy2Patch Worker hizmeti uygulamanın iç rapor uç noktasını (rapor önbelleği ısıtma ya da zamanlanmış rapor tetikleme) çağıramadı; bir sonraki turda yeniden dener. |
| 3350 | Uyarı | Görev zamanlayıcısı başlangıç temizliği | Zamanlayıcı başlarken önceki çalışmadan kalan görev kiralamaları bırakıldı ve yarıda kalan çalışmalar kapatıldı. |
| 3351 | Uyarı | Görev çalışması kapatılamadı | Görev çalışmasının sonucu kaydedilemedi ya da görev kiralaması bırakılamadı; kiralama süresi dolunca görev yeniden çalışabilir. |
| 3352 | Uyarı | Görev güvenli kipte çalıştırılmadı | Zamanlayıcı güvenli kipte; vadesi gelen görev çalıştırılmadı ve sonraki zamana ertelendi (görev başına bir kez yazılır). |
| 3353 | Uyarı | Görev çalışması kaçırıldı | Bir görevin çalışma zamanı geçti ve zamanında çalıştırılamadı (uygulama açıkken zamanlayıcı gecikti, ya da bir yayın görevi kaçırıldı); gecikmeye göre bir kez çalıştırıldı ya da atlandı. Uygulama kapalıyken geçen yayın dışı görev geç de olsa çalıştıysa, aralığı en çok bir saatse ya da gecikmesi tekrar aralığının iki katını aşmayan katalog eşitlemesiyse bunun yerine bilgi ayrıntı satırı 1359 yazılır. |
| 3354 | Uyarı | Görev bu hizmette tanımlı değil | Görev tablosundaki bir görevin bu sürümde karşılığı yok; görev sonraki zamana ertelendi. |
| 3355 | Uyarı | Görev ön kontrolü başarısız | Görevin çalışmadan önceki kontrolü hata verdi; görev bu tur çalıştırılmadı ve sonraki zamana ertelendi. |
| 3356 | Uyarı | Zincirli görev başlatılamadı | Bir görev bittikten sonra ardından çalışması gereken görev başlatılamadı; kendi zamanında çalışır. |
| 3357 | Uyarı | Görev kiralaması yenilenemedi | Çalışan görevin kiralaması yenilenemedi; neden kiralamanın veritabanındaki durumundan belirlenir (başka bir zamanlayıcı örneğinde, bırakılmış ya da veritabanı okunamadı). |
| 3358 | Uyarı | Zamanlayıcı veritabanı şemasını bekliyor | Zamanlayıcı veritabanı şeması hazır olmadığı için görevleri başlatmadı; şemayı belirli aralıklarla yeniden denetler. |
| 3359 | Uyarı | Worker sürümü veritabanından eski | Easy2Patch Worker hizmeti veritabanından ya da uygulamadan eski bir sürüm; görevleri çalıştırmıyor (boşta bekliyor). Bu sunucudaki Worker'ı uygulamayla aynı sürüme yükseltin ya da durdurun. |
| 3360 | Uyarı | Zamanlanmış rapor uyarılarla tamamlandı | Bir rapor zamanlaması çalıştı ancak bazı adımlar uyarı verdi (ör. bir kanalın teslimi başarısız, bir veri kümesi okunamadı); ayrıntı zamanlama geçmişinde. |
| 3361 | Uyarı | Zamanlanmış rapor adımı yeniden deneniyor | Zamanlanmış raporun bir adımı (e-posta, Teams, klasör teslimi) geçici bir hatayla başarısız oldu; kısa bir beklemeden sonra yeniden deneniyor. |
| 3362 | Uyarı | Yarıda kalan rapor koşuları kapatıldı | Uygulamanın önceki kapanışında yarıda kalan zamanlanmış rapor koşuları başarısız olarak işaretlendi. |
| 3363 | Uyarı | Zamanlanmış rapor çalışması kaçırıldı | Uygulama kapalıyken bir rapor zamanlamasının çalışma zamanı geçti; zamanlamanın kaçırma kuralına göre bir kez çalıştırıldı ya da atlandı. |
| 3364 | Uyarı | Rapor zamanlaması çakıştı | Bir rapor zamanlamasının çalışma zamanı geldiğinde önceki koşusu hâlâ sürüyordu; bu çalışma atlandı. |
| 3365 | Uyarı | Eski rapor çıktısı silinemedi | Saklama süresini aşan bir zamanlanmış rapor çıktısı klasörü silinemedi; bir sonraki temizlikte yeniden denenir. |
| 3366 | Uyarı | Rapor klasör teslimi başarısız | Zamanlanmış raporun dosyaları teslim klasörüne kopyalanamadı ya da teslim klasörü testi başarısız oldu. |
| 3367 | Uyarı | Zamanlamalara eski rapor varsayılanı yazılamadı | Tanımı değişen rapor parametreleri için kayıtlı zamanlamalara önceki kapsamı koruyan değer yazılamadı (yedek alınamadı ya da zamanlama kaydedilemedi). Zamanlamalar çalışırken önceki değerler bellekte uygulanır, gönderilen kapsam değişmez; yalnız zamanlama düzenleyicisi önceki değerleri göstermez. Geçiş bir sonraki açılışta yeniden denenir. |
| 3380 | Uyarı | Intune rapor verisi kısmen eşitlendi | Intune verisi okundu ancak bazı adımlar tamamlanamadı (çoğunlukla uygulama kaydında izin eksik); raporlar kalan veriyle ve bazı tablolarda önceki veriyle çalışır. |
| 3381 | Uyarı | Microsoft Graph Intune isteklerini sınırladı | Intune verisi okunurken Microsoft Graph çok sayıda isteği geciktirdi (429 / 503); eşitleme uzadı. |
| 3382 | Uyarı | Pano Intune yazılım envanteri korundu | Intune rapor verisinde cihazlarda bulunan yazılımlar adımı tamamlanamadı; ana sayfanın Intune yazılım envanteri silinmedi, önceki içerik gösterilmeye devam eder. |
| 5301 | Hata | Plan çalıştırılamadı | Zamanlanmış plan tetiklenemedi. |
| 5320 | Hata | Plan kaydedilemedi | Eski zamanlama uç noktasından gelen plan isteği Worker görevine işlenemedi. |
| 5340 | Hata | Kanal işi başarısız | Kanal işi (süre doldurma, kaldırma, eski sürüm kapatma) beklenmeyen bir hatayla durdu; işlenmeyen ürünler başarısız sayıldı. |
| 5341 | Hata | Kanal işi kapatılamadı | Kanal işinin sonucu kaydedilemedi ya da kanal kilidi bırakılamadı; kanal kilitli kalabilir. |
| 5342 | Hata | Görev zamanlayıcısı turu başarısız | Görev zamanlayıcısı bir turda hata verdi; görevler gecikebilir. Aynı hata en çok 5 dakikada bir yazılır. |
| 5343 | Hata | Görev kataloğu eşitlenemedi | Zamanlayıcı başlarken görev tablosunu bilinen görevlerle eşitleyemedi; yeni görevler çalışmayabilir. |
| 5344 | Hata | Görev komutu işlenemedi | Kuyruktaki bir görev komutu (şimdi çalıştır, iptal, yeniden planla) işlenirken hata oluştu; komut hata sonucuyla kapatıldı. |
| 5360 | Hata | Zamanlanmış rapor başarısız | Bir rapor zamanlaması çalıştı ancak rapor üretilemedi ya da hiçbir kanaldan teslim edilemedi; ayrıntı zamanlama geçmişinde. |
| 5361 | Hata | Rapor zamanlayıcısı çalışamadı | Rapor zamanlayıcısı başlatılamadı ya da bir zamanlama turu hata verdi; zamanlanmış raporlar gönderilmeyebilir. Aynı hata en çok 5 dakikada bir yazılır. |
| 5362 | Hata | Zamanlanmış rapor koşusu beklenmedik şekilde durdu | Zamanlanmış rapor koşusu, sonucu kaydedilmeden beklenmeyen bir hatayla durdu. |
| 5380 | Hata | Intune rapor verisi eşitlenemedi | Intune verisinin okunması başarısız oldu; veri tabloları değişmedi, raporlar önceki snapshot'ı göstermeye devam eder. |
| 5381 | Hata | Intune rapor verisi ilk kez eşitlenemedi | İlk Intune veri okuması başarısız oldu; henüz snapshot olmadığından Intune raporları boş kalır. |
| 7330 | Kritik | Görev zamanlayıcısı beklenmedik şekilde durdu | Zamanlayıcının ana döngüsü beklenmeyen bir hatayla sonlandı; ayrı Easy2Patch Worker hizmeti yeniden başlatılana kadar, web uygulamasında ise bir dakika sonraki yeniden denemeye kadar görevler çalışmaz. |
| 7331 | Kritik | Görev zamanlayıcısı ilerlemiyor | Zamanlayıcı turu uzun süredir bitmiyor (asılı kaldı) ya da üst üste hata veriyor; zamanlanmış görevler ve yayınlar çalışmıyor. Asılmada adım ve süre, hata serisinde başarısız tur sayısı ve son hata yazılır. |

### Görevler

| Kimlik | Seviye | Olay | Açıklama |
|---|---|---|---|
| 1303 | Bilgi | Görev başladı | Zamanlanmış görev çalışmaya başladı. |
| 1304 | Bilgi | Görev tamamlandı | Zamanlanmış görev başarıyla bitti. |
| 1305 | Bilgi | Görev iptal edildi | Görev kullanıcı isteğiyle iptal edildi. |
| 1306 | Bilgi | Zamanlayıcı başlatıldı | Zamanlayıcı servisi çalışmaya başladı. |
| 1307 | Bilgi | Zamanlayıcı durduruldu | Zamanlayıcı servisi durduruldu. |
| 1308 | Bilgi | Zamanlayıcı yeniden çalışıyor | Yanıt vermeyen zamanlayıcı (web uygulaması ya da ayrı Easy2Patch Worker hizmeti) yeniden kalp atışı gönderiyor ve vadesi geçmiş görev kalmadı. |
| 1309 | Bilgi | Zamanlayıcı web uygulamasıyla başladı | Web uygulamasının süreç içi zamanlayıcısı çalışmaya başladı; zamanlanmış görevler için ayrı bir hizmet kurulumu gerekmez. |
| 1310 | Bilgi | Web uygulamasının zamanlayıcısı durdu | Web uygulaması kapanırken (uygulama havuzunun durdurulması ya da geri dönüşümü) süreç içi zamanlayıcı durdu; çalışan görevler iptal edildi ve kiralamaları bırakıldı. |
| 1311 | Bilgi | Zamanlayıcı ayrı Worker hizmetine bıraktı | Aynı veritabanında canlı ve uyumlu bir Easy2Patch Worker hizmeti çalıştığı için web uygulamasının zamanlayıcısı bekliyor; görevleri o hizmet çalıştırır, hizmet durursa web uygulaması üstlenir. |
| 1312 | Bilgi | Zamanlayıcı görevleri üstlendi | Ayrı Easy2Patch Worker hizmeti durduğu ya da yanıt vermediği için web uygulamasının zamanlayıcısı görevleri yeniden çalıştırıyor. |
| 1313 | Bilgi | Web uygulamasının zamanlayıcısı ayarla kapalı | Worker:Hosting = External: zamanlanmış görevleri ayrı kurulmuş Easy2Patch Worker hizmeti çalıştırır; web uygulamasının zamanlayıcısı başlatılmadı. |
| 3303 | Uyarı | Görev zaman aşımı yaklaştı | Görev tanımlı sürenin büyük kısmını kullandı. |
| 3304 | Uyarı | Bayat kilit düşürüldü | Kalp atışı kesilen kanal kilidi otomatik kaldırıldı. |
| 3305 | Uyarı | IIS ayarları zamanlanmış görevleri durdurabilir | Web uygulamasının IIS uygulama havuzu boşta kapanabilir ya da açılışta yüklenmeyebilir; o zaman kullanıcı yokken zamanlanmış görevler çalışmaz. Değiştirilecek ayarlar Ayarlar › Zamanlama hizmet kartında gösterilir. |
| 3306 | Uyarı | Katalog eşitlemesi uzun süredir tamamlanmadı | Katalog eşitleme görevi etkin ama planına göre beklenen süre içinde tamamlanan ya da atlanan çalışması yok; katalog güncel olmayabilir. |
| 3307 | Uyarı | Katalog eşitleme görevi kapalı, katalog eski | Katalog eşitleme görevi kapalı ve katalog 7 günden uzun süredir güncellenmedi (zamanlanmış, elle ya da paketle başarılı eşitleme yok); yeni ürün sürümleri ve güvenlik güncellemeleri gelmiyor. |
| 3308 | Uyarı | İçe aktarma katalog eşitlemesini kapattı | Yapılandırma içe aktarması katalog eşitleme görevini kapattı; katalog bundan sonra kendiliğinden güncellenmez. |
| 5302 | Hata | Görev başarısız | Zamanlanmış görev hata ile sonlandı. |
| 5303 | Hata | Görev zaman aşımı | Görev tanımlı süre içinde bitmedi ve durduruldu. |
| 5304 | Hata | Envanter anlık görüntüsü başarısız | Envanter yenilemesi hata verdi; önceki veri korundu. |
| 7301 | Kritik | Zamanlayıcı yanıt vermiyor | Zamanlayıcı servisi kalp atışı göndermiyor. |

### Kimlik ve oturum

| Kimlik | Seviye | Olay | Açıklama |
|---|---|---|---|
| 1401 | Bilgi | Giriş başarılı | Kullanıcı portala giriş yaptı. |
| 1402 | Bilgi | Çıkış yapıldı | Kullanıcı oturumu kapattı. |
| 1403 | Bilgi | 2FA kuruldu | Kullanıcı ikinci faktörü ilk kez kurdu. |
| 1404 | Bilgi | 2FA sıfırlandı | Bir kullanıcının ikinci faktörü yönetici tarafından sıfırlandı. |
| 1405 | Bilgi | Kullanıcı kilidi açıldı | Kilitli kullanıcı yönetici tarafından açıldı. |
| 1406 | Bilgi | Parola değiştirildi | Kullanıcı parolasını değiştirdi. |
| 1407 | Bilgi | Oturum yenilendi | Erişim belirteci yenileme belirteciyle yenilendi. |
| 1408 | Bilgi | 2FA politikası değişti | Kullanıcı için 2FA zorunluluğu/muafiyeti değiştirildi. |
| 1409 | Bilgi | Rol üyeliği değişti | Bir role üye eklendi veya çıkarıldı. |
| 1410 | Bilgi | Oturum boşta kaldığı için kapandı | Kullanıcı ayardaki boşta kalma süresi boyunca işlem yapmadı; oturum sonlandırıldı. |
| 1411 | Bilgi | Oturum süresi doldu | Oturum girişten itibaren ayardaki mutlak süreyi doldurdu; oturum sonlandırıldı. |
| 1420 | Bilgi | Etki alanı kimlik bilgilerini reddetti | Kullanıcının kendi kimlik bilgileriyle LDAP bağlantısı reddedildi; giriş başarısız olarak kaydedilir (ayrıntı satırı). |
| 1460 | Bilgi | Kurtarma kodları yenilendi | Kullanıcı iki adımlı doğrulama kurtarma kodlarını yeniden üretti; önceki kodlar geçersiz oldu. |
| 1461 | Bilgi | Toplu iki adımlı doğrulama sıfırlaması kısmen uygulandı | Toplu sıfırlamada bazı kullanıcıların iki adımlı doğrulama kaydı yoktu veya kayıt sıfırlanamadı (yalnız bu durumda yazılır; sıfırlama hatasının ayrıntısı ayrıca yazılır). |
| 3401 | Uyarı | Giriş başarısız | Hatalı kullanıcı adı/parola. |
| 3402 | Uyarı | Kullanıcı kilitlendi | Ardışık hatalı giriş sınırı aşıldı. |
| 3403 | Uyarı | 2FA kodu hatalı | İkinci faktör kodu doğrulanamadı. |
| 3404 | Uyarı | Captcha başarısız | Görsel doğrulama kodu hatalı veya süresi dolmuş. |
| 3405 | Uyarı | Yetkisiz istek | Kullanıcı izni olmayan bir uç noktayı çağırdı. |
| 3406 | Uyarı | Oturum yenileme reddedildi | Yenileme belirteci geçersiz veya iptal edilmiş. |
| 3407 | Uyarı | Entra ID girişi 2FA'sız | Sağlayıcı ikinci faktör uygulamadı; yerel 2FA istendi. |
| 3408 | Uyarı | Oturum iptal deposuna erişilemedi | Güvenlik damgası ve kapatılan oturum listesi okunamadı ya da yazılamadı; erişim belirteci kendi süresi dolana kadar geçerli kalır. |
| 3409 | Uyarı | İçerik güvenliği ilkesi ihlali | Tarayıcı, içerik güvenliği ilkesine (CSP) uymayan bir kaynak bildirdi. Raporlama kipinde kaynak engellenmez; zorunlu kipe geçmeden önce ihlal giderilmelidir. Aynı ihlal saatte bir kez yazılır. |
| 3410 | Uyarı | Sunucu bilgisi gizlenmiyor | Çalışan web.config dosyasında IIS'in Server başlığını kaldıran ayar (requestFiltering removeServerHeader) ya da X-Powered-By başlığını kaldıran öğe yok; yanıtlar sunucu yazılımını açığa vurur. Yükseltme mevcut web.config dosyasını korur; uygulama bu dosyaya yazmaz. |
| 3420 | Uyarı | Bazı dizin nesneleri okunamadı | Dizin aramasında bulunan nesnelerin bir kısmı kullanıcıya / gruba dönüştürülemedi. |
| 3421 | Uyarı | Dizinde yinelenen hesap | Aynı userPrincipalName için birden çok sAMAccountName bulundu; giriş reddedildi. |
| 3423 | Uyarı | İç içe grup üyeliği okunamadı | AD girişinde kullanıcının iç içe güvenlik grubu üyelikleri (tokenGroups) okunamadı ya da çözülemedi; giriş doğrudan grup üyelikleriyle (yalnız yerleşik grup araması başarısızsa yerleşik gruplar olmadan) sürdü. Okunamayan iç içe gruplar üzerinden eşlenen roller bu oturumda verilmez. |
| 3460 | Uyarı | Kullanıcı / rol bilgisi okunamadı | Kullanıcı ve rol ekranlarının ek bilgisi (etkin oturum sayıları, kurtarma kodu sayıları, iki adımlı doğrulama kaydı, üyelik eklenme bilgisi) okunamadı; istek bu bilgi olmadan sürdü. |
| 3461 | Uyarı | Entra ID grupları kullanıcı belirteciyle okunamadı | Entra ID girişinde kullanıcının Microsoft Graph erişim belirteci kabul edilmedi ya da grup üyelikleri bu belirteçle okunamadı; uygulama kimliği deneniyor. |
| 3462 | Uyarı | Entra ID grupları okunamadı | Entra ID girişinde kullanıcının grup üyelikleri uygulama kimliğiyle de okunamadı; yalnız kullanıcıya doğrudan atanmış roller uygulanır. |
| 3463 | Uyarı | Giriş kilidi durumu okunamadı | Giriş öncesi hesap kilidi denetimi yapılamadı (giriş geçmişi ya da ayarlar okunamadı); giriş, kilit denetimi olmadan değerlendirildi. |
| 5401 | Hata | Dizin sorgusu başarısız | LDAP/Entra dizin araması hata verdi. |
| 5402 | Hata | Belirteç doğrulanamadı | Entra ID belirteci doğrulanamadı. |
| 5403 | Hata | Rol üyeliği kaydedilemedi | Rol üyelik değişikliği veritabanına yazılamadı. |
| 5404 | Hata | 2FA kurulum kodu (QR) üretilemedi | İki adımlı doğrulamayı ilk kez kuracak kullanıcı için doğrulayıcı uygulama kurulum kodu (QR) üretilemedi; kullanıcı kod giremeyeceği için giriş tamamlanmadı. Hata sürerse kullanıcının 2FA kaydını sıfırlayın ve hata ayrıntısını denetleyin. |
| 5420 | Hata | İki adımlı doğrulama sıfırlanamadı | Bir kullanıcının doğrulayıcı uygulama kaydı sıfırlanamadı. |
| 5460 | Hata | Kurtarma kodları silinemedi | İki adımlı doğrulama sıfırlanırken kullanıcının kurtarma kodları silinemedi; eski kodlar geçerli kalır. |
| 7401 | Kritik | Şüpheli giriş etkinliği | Kısa sürede çok sayıda farklı hesap için hatalı giriş. |
| 7402 | Kritik | Yönetici hesabı kilitlendi | Administrator/Root rolündeki hesap kilitlendi. |
| 7403 | Kritik | Root hesabıyla giriş yapıldı | Kapı açma (Root) hesabıyla portala giriş yapıldı. Bu hesap yalnız yetkili hesaplarla girilemediğinde kullanılır; beklenmiyorsa Root parolasını değiştirin ve yetkili hesapların girişini denetleyin. |
| 7404 | Kritik | Root hesabıyla değişiklik yapıldı | Kapı açma (Root) hesabı bir ayarı, rolü, kullanıcıyı ya da lisansı değiştirdi. İletide değişen nesne yer alır; beklenmiyorsa değişikliği geri alın ve Root parolasını değiştirin. |

### Ayarlar

| Kimlik | Seviye | Olay | Açıklama |
|---|---|---|---|
| 1501 | Bilgi | Ayar güncellendi | Bir ayar bloğu kaydedildi. |
| 1502 | Bilgi | Etki alanı eklendi | Yeni LDAP etki alanı tanımlandı. |
| 1503 | Bilgi | Etki alanı silindi | LDAP etki alanı kaldırıldı. |
| 1504 | Bilgi | Sertifika seçildi | İmzalama sertifikası değiştirildi. |
| 1505 | Bilgi | Zaman damgası sunucusu seçildi | İmzalamada kullanılacak zaman damgası sunucusu değiştirildi. |
| 1506 | Bilgi | Yapılandırma dışa aktarıldı | Seçilen ayar bölümleri bir dosyaya aktarıldı; gizli bilgiler parola korumalı dosyada taşınır. |
| 1507 | Bilgi | Yapılandırma içe aktarıldı | Bir yapılandırma dosyasındaki seçili bölümler uygulandı. |
| 1508 | Bilgi | Dosya indirme süre sınırı yükseltildi | Dosya indirme süre sınırı artık bütün indirmelerde geçerli olduğu için yükseltmede bir kez, indirme eskisinden erken kesilmesin diye en az işlem başına zaman aşımı kadar yapıldı. |
| 1520 | Bilgi | Yükseltme: SCCM Kurulum davranışı korundu | Yükseltmede genel E2PDTTool davranışı Kapalı olduğundan süreç çakışmasını SCCM kanalında SCCM Kurulum davranışı da yönetecek şekilde ayarlandı. |
| 1575 | Bilgi | Kullanılmayan uygulama ayarları kaldırıldı | Açılışta uygulama ayar dosyasından kullanılmayan eski anahtarlar kaldırıldı (değerler yazılmaz). |
| 1576 | Bilgi | Günlük ayar satırı okunamadı | Günlük veya entegrasyon ayar satırı okunamadı; mevcut ya da varsayılan değerler kullanılıyor (ayrıntı satırı). |
| 1577 | Bilgi | Otomatik veritabanı yükseltmesi kapalı | Açılışta veritabanı yükseltmesi ayarla kapatılmış; bekleyen şema değişiklikleri uygulanmıyor. |
| 1578 | Bilgi | Tanılama modu açıldı | Bir yönetici tanılama günlüğü modunu açtı; seçili toplayıcılar süre dolana dek tanılama günlüğüne yazar ve mod kendiliğinden kapanır. |
| 1579 | Bilgi | Tanılama modu kapatıldı | Bir yönetici tanılama günlüğü modunu süresi dolmadan kapattı; toplayıcılar durdu, geçici rapor sorgu günlüğü ayarları geri yüklendi. |
| 1580 | Bilgi | Tanılama modunun süresi doldu | Tanılama günlüğü modu süresi dolduğu için kendiliğinden kapandı; toplayıcılar durdu, geçici rapor sorgu günlüğü ayarları geri yüklendi. |
| 1590 | Bilgi | WSUS SSL'e çevrildi | WSUS sunucusu SSL'e çevrildi: IIS bağlaması, Require SSL, wsusutil configuressl, SUP ve Easy2Patch WSUS bağlantısı. |
| 1591 | Bilgi | WSUS non-SSL'e döndürüldü | Require SSL ve WSUS SSL ayarı kaldırıldı; SUP ve Easy2Patch WSUS bağlantısı HTTP portuna döndü. HTTPS bağlaması kalır. |
| 1592 | Bilgi | SCCM 3. taraf ayarları yapılandırıldı | SUP bileşeninde 3. taraf güncelleştirmeleri ve elle sertifika yönetimi açıldı; varsayılan istemci ayarlarında 3. taraf güncelleştirmeleri etkinleştirildi. |
| 1593 | Bilgi | SCCM 3. taraf ayarları geri alındı | SUP bileşeni ve varsayılan istemci ayarlarındaki 3. taraf değerleri yedekteki değerlere döndürüldü. |
| 1594 | Bilgi | İmza sertifikası istemcilere dağıtıldı | WSUS imza sertifikasının istemci güveni için yapılandırma öğesi ve temel çizgi oluşturuldu / güncellendi ve dağıtıldı. |
| 1595 | Bilgi | İmza sertifikası dağıtımı kaldırıldı | Easy2Patch'in oluşturduğu dağıtım, temel çizgi ve yapılandırma öğesi silindi. |
| 1596 | Bilgi | WSUS SSL adımı tamamlandı | WSUS SSL işleminin bir adımı tamamlandı (ayrıntı satırı). |
| 1597 | Bilgi | PFX sertifikası içe aktarıldı | PFX sertifikası WSUS sunucusunun bilgisayar deposuna dışa aktarılamaz olarak alındı. Parola saklanmaz. |
| 1598 | Bilgi | Özel anahtar okuma izni verildi | Seçili SSL sertifikasının özel anahtar dosyasına WSUS IIS havuzu için okuma izni verildi; önceki izinler WSUS sunucusunda yedeklendi. |
| 3501 | Uyarı | Ayar doğrulama uyarısı | Kaydedilen ayar önerilen aralığın dışında. |
| 3502 | Uyarı | Gizli alan maskesi çözümlenemedi | Maskeli gizli alan için saklı değer bulunamadı; boş kaydedildi. |
| 3503 | Uyarı | Yapılandırma dosyası açılamadı | Parola korumalı yapılandırma dosyası açılamadı: parola yanlış ya da dosya değiştirilmiş. |
| 3520 | Uyarı | Özel process çakışması ayarında process adı yok | Ürünün özel process çakışması ayarında process adı yok; katalogdaki process adları kullanıldı. |
| 3521 | Uyarı | Erteleme süresi yayında sınıra çekildi | Kayıtlı process çakışması erteleme bekleme süresi 5–60 dakika aralığının dışında; yayında aralıktaki değer kullanıldı. |
| 3522 | Uyarı | 60 dakikayı aşan erteleme süresi kayıtlı | Genel ya da ürüne özel process çakışması ayarında 60 dakikayı aşan erteleme bekleme süresi kayıtlı; yayında 60 dakika kullanılır. |
| 3523 | Uyarı | Process çakışması açılış bakımı çalışmadı | Açılışta process çakışması taşıması / erteleme taraması veritabanı hazır olmadığı için birkaç denemeden sonra çalışmadı; ayar sayfası taramayı kendisi yapar. |
| 3560 | Uyarı | Kayıtlı e-posta sunucuları okunamadı | Kayıtlı e-posta sunucusu ayarları okunamadı; sunucu listesi boş kullanıldı, uyarılar e-postayla gönderilemeyebilir. Aynı hata dakikada en çok bir kez yazılır. |
| 3561 | Uyarı | Bildirim ayarı kaydedilemedi | E-posta sunucusu listesi, rapor ve yayın bildirimi e-postalarının varsayılan sunucu ayarı ya da alıcının kanal ayarları kaydedilemedi; değişiklik kalıcı olmadı. |
| 3562 | Uyarı | Olay yönlendirmesi okunamadı | Olay yönlendirme ayarı okunamadı; uyarı kuralları için katalog varsayılanları kullanıldı (ayar en çok dakikada bir yeniden okunur). |
| 3575 | Uyarı | Ayar satırı çözümlenemedi | Veritabanındaki bir ayar satırının içeriği çözümlenemedi; ayar yerine varsayılan değerler kullanılıyor. |
| 3590 | Uyarı | WSUS SSL işlemi geri alındı | Bir adım başarısız olduğu için yapılan değişiklikler yedekten geri alındı. |
| 3591 | Uyarı | Özel istemci ayarları varsayılanın üzerine yazıyor | Yazılım güncelleştirmeleri grubunu yapılandıran özel istemci ayarları var; bu ayarların dağıtıldığı koleksiyonlarda varsayılan değer geçerli olmaz. |
| 3592 | Uyarı | Kök sertifika Easy2Patch sunucusunda güvenilir yapıldı | WSUS SSL sertifikasının kök sertifikası (yalnız açık anahtar) Easy2Patch sunucusunun güvenilen kök sertifika deposuna eklendi. |
| 5501 | Hata | Ayar kaydedilemedi | Ayar bloğu veritabanına yazılamadı. |
| 5502 | Hata | Ayar okunamadı | Ayar JSON'u çözümlenemedi; varsayılanlar kullanıldı. |
| 5503 | Hata | Yapılandırma içe aktarılamadı | İçe aktarma geri alındı; hiçbir ayar değişmedi. |
| 5520 | Hata | Etki alanı silinemedi | Seçili LDAP etki alanları ayarlardan silinemedi. |
| 5521 | Hata | Eski ayar dosyası aktarılamadı | Eski sürümün ayar dosyası veritabanına aktarılamadı. |
| 5522 | Hata | Dağıtım hedefleri okunamadı | SCCM dağıtım ayarları için koleksiyon veya dağıtım noktası listesi okunamadı. |
| 5523 | Hata | Process çakışması ayarı çözülemedi | Ürünün process çakışması ayarı (özel + genel) çözülemedi. |
| 5524 | Hata | Uygulama ayar dosyası yazılamadı | appsettings.json dosyasına yazılamadı. |
| 5590 | Hata | WSUS SSL işlemi başarısız | WSUS SSL işleminin bir adımı başarısız oldu. |
| 5591 | Hata | WSUS sunucusu durumu okunamadı | WSUS SSL sayfası WSUS sunucusunun durumunu okuyamadı (yerel ya da WinRM). |
| 5592 | Hata | SCCM durumu okunamadı | WSUS SSL sayfası SCCM ayarlarını (SUP, istemci ayarları) okuyamadı. |
| 5593 | Hata | WSUS SSL düzeltmesi başarısız | Kök sertifika güveni ya da özel anahtar okuma izni düzeltmesi tamamlanamadı; hiçbir şey değişmedi. |
| 5594 | Hata | PFX içe aktarma başarısız | PFX sertifikası WSUS sunucusuna alınamadı (parola, dosya ya da yetki). |
| 5595 | Hata | WSUS SSL işlemi yarıda kaldı | İşlem sürerken Easy2Patch yeniden başladı; işlem tamamlanmadı ve otomatik geri alma çalışmadı. |
| 7501 | Kritik | Ayar veri kaybı riski | Ayar JSON'u boş veya bozuk; kayıt reddedildi. |
| 7520 | Kritik | Uygulama ayar dosyası okunamıyor | appsettings.json okunamıyor; uygulama veritabanına bağlanamaz. |
| 7545 | Kritik | WSUS SSL geri alma başarısız | Başarısız işlemin geri alınması da tamamlanamadı; WSUS sunucusu yarım yapılandırılmış olabilir. |

### Bakım

| Kimlik | Seviye | Olay | Açıklama |
|---|---|---|---|
| 1601 | Bilgi | Bakım işlemi çalıştırıldı | Bir bakım işlemi başarıyla tamamlandı. |
| 1602 | Bilgi | Önbellek temizlendi | Bellek ve paylaşımlı önbellek temizlendi. |
| 1603 | Bilgi | Geçici klasör temizlendi | Katalogda olmayan yetim klasörler silindi. |
| 1604 | Bilgi | Şema doğrulandı | Veritabanı şeması beklenen sürümle uyumlu. |
| 1605 | Bilgi | Şema yükseltildi | Bekleyen migration'lar uygulandı. |
| 1660 | Bilgi | Algılama betiği şablonu eklendi | Yayının kullandığı algılama betiği şablonu veritabanında yoktu; güncel şablon eklendi. |
| 1661 | Bilgi | Algılama betiği şablonu güncellendi | Algılama betiği şablonu bilinen eski bir sürümdeydi; güncel şablonla değiştirildi. |
| 1662 | Bilgi | Başlangıç verisi uygulandı | Açılışta eksik varsayılan satırlar (roller, ayarlar, uyarı tanımları, zaman damgası sunucuları, kök hesap …) eklendi. |
| 1663 | Bilgi | Başlangıç verisi doğrulandı | Açılışta varsayılan satırlar denetlendi; eklenecek satır yoktu (ayrıntı satırı). |
| 1664 | Bilgi | Başlangıç verisi kapalı | Açılışta eksik varsayılan satırların eklenmesi ayarla kapatılmış. |
| 1665 | Bilgi | Statik kök hesap eklendi | Statik kullanıcı ayarına kök hesap eklendi; ilk girişte parola değişikliği istenir. Diğer statik kullanıcılar korunur. |
| 1670 | Bilgi | Eski sürüm listesi önbelleğe yazılamadı | Katalog kaynağından okunan eski sürüm listesi yerel önbelleğe yazılamadı; sonuç yine gösterilir (ayrıntı satırı). |
| 1671 | Bilgi | Katalog eşlemeleri okunamadı | Paketlerin katalogdaki eşlemeleri okunamadı; eski sürüm listesi eksik ya da katalog dışı gösterilebilir (ayrıntı satırı). |
| 1672 | Bilgi | Yeni kimlikli paket kayıtları okunamadı | Yeni kimlikle yayınlanmış paketlerin kayıtları okunamadı; WSUS'ta yalnız katalog paket kimlikleri aranır (ayrıntı satırı). |
| 1673 | Bilgi | Yayın günlüğü için katalog sürümü okunamadı | Eski sürüm kapatma işinin yayın günlüğü kaydı için katalog sürümü okunamadı; '-' kullanıldı (ayrıntı satırı). |
| 1674 | Bilgi | Geri bildirim için lisans bilgisi okunamadı | Geri bildirime eklenecek müşteri bilgisi lisanstan okunamadı; geri bildirim müşteri bilgisi olmadan gönderilir (ayrıntı satırı). |
| 1675 | Bilgi | Envanter toplama komutu kuyrukta | Envanter toplama görevine çalıştırma komutu kuyruğa alındı ya da zaten kuyruktaydı (ayrıntı satırı; kullanıcı eylemini denetim kaydı yazar). |
| 1676 | Bilgi | Sertifika deposu açılamadı | Parmak izi aramasında yerel makine sertifika depolarından bazıları açılamadı; bu depolar atlandı (ayrıntı satırı). |
| 1677 | Bilgi | WSUS imza sertifikası dışa aktarıldı | WSUS imza sertifikasının genel anahtarı (.cer) indirildi (ayrıntı satırı). |
| 1678 | Bilgi | Katalog kaynağı zamanında yanıt vermedi | Ürün ayrıntısındaki eski sürüm listesi için katalog kaynağı ekran süre sınırı içinde yanıt vermedi (ayrıntı satırı). |
| 1689 | Bilgi | Store göç kayıtları geri kondu | Aynı veritabanında standart pakete geçilip Store paketine dönülünce, yedek tabloya taşınmış Store göç kayıtları açılışta migration geçmişine geri kondu (02 betiği gerekmedi). |
| 1690 | Bilgi | Veritabanı oluşturuldu | Easy2Patch veritabanı yoktu; açılışta oluşturuldu. |
| 1691 | Bilgi | Mevcut şema algılandı | Mevcut Easy2Patch şemasının sürümü ve bekleyen eski yükseltme adımları belirlendi. |
| 1692 | Bilgi | Şema temel sürümle işaretlendi | Eski kurulumun şeması migration geçmişine temel sürüm olarak işlendi. |
| 1693 | Bilgi | Veritabanı yükseltmesi tamamlandı | Açılıştaki veritabanı yükseltme koşusu bitti; özet sayılar. |
| 1694 | Bilgi | Eski yükseltme adımı uygulandı | 4.0.x şemasının eksik bir yükseltme adımı uygulandı. |
| 1695 | Bilgi | Şema eksiği giderildi | Canlı şemada eksik olan nesne, migration'ların tanımıyla eklendi (yalnız ekleme). |
| 1696 | Bilgi | Şema doğrulandı | Canlı veritabanı şeması uygulamanın veri modeliyle karşılaştırıldı. |
| 1698 | Bilgi | Bekleyen migration'lar uygulanıyor | Bekleyen veritabanı migration'ları uygulanmaya başlandı (ayrıntı satırı). |
| 3601 | Uyarı | Bekleyen şema değişikliği | Uygulanmamış migration var. |
| 3602 | Uyarı | Disk alanı düşük | İndirme ya da geçici klasör sürücüsünde boş alan eşiğin altında. |
| 3603 | Uyarı | Geçici klasör büyük | Geçici klasör boyutu eşiği aştı. |
| 3604 | Uyarı | Disk eşikleri geçersiz | Kayıtlı disk uyarı eşikleri çelişkili; varsayılan eşikler kullanılıyor. |
| 3620 | Uyarı | Envanter anlık görüntüsü takassız yazıldı | Envanter tablosu atomik olarak değiştirilemedi; TRUNCATE + INSERT ile yeniden yazıldı. |
| 3621 | Uyarı | Paylaşımlı önbellek kaydı okunamadı | Paylaşımlı önbellek kaydı okunamadı; değer yeniden hesaplanıyor. |
| 3660 | Uyarı | Algılama betiği şablonu tanınmadı | Algılama betiği şablonunun içeriği tanınmadı; satır değiştirilmedi ve yayın bu şablonla başlamaz. |
| 3661 | Uyarı | Statik kullanıcı ayarı çözümlenemedi | Statik kullanıcı ayarı çözümlenemedi; müşteri verisi değiştirilmedi ve kök hesap eklenmedi. |
| 3662 | Uyarı | Başlangıç verisi eklenemedi | Bir başlangıç verisi grubunun eksik satırları eklenemedi; değişiklik geri alındı ve diğer gruplar sürdü. |
| 3670 | Uyarı | Eski sürüm listesi yerel önbellekten okunamadı | Paketin eski sürüm listesi yerel önbellekten okunamadı; liste mümkünse katalog kaynağından okunur. |
| 3671 | Uyarı | Eski sürüm listesi katalog kaynağından okunamadı | Paketin eski sürüm listesi katalog kaynağından okunamadı; liste kullanılamıyor olarak gösterilir. |
| 3672 | Uyarı | Geri bildirim gönderilemedi | Geri bildirim lisans sunucusuna iletilemedi. |
| 3673 | Uyarı | Saklama temizliği bir tabloyu budayamadı | Saklama temizliği bir tablonun süresi dolan kayıtlarını silemedi; bir sonraki çalışmada yeniden denenir. Denetim tabloları hiçbir zaman budanmaz. |
| 3674 | Uyarı | Yayın kilidi kaldırılmadı: süren yayın durduruluyor | Yayın kilitlerini kaldır işlemi süren yayını durdurdu ancak yayın (süren adımı) ya da hedefte yarım kalan işlemi henüz bitmedi; iki yayın aynı ürünü göndermesin diye kanal kilidi korunuyor ve iş bitince kendiliğinden kalkıyor. Süre sınırı yalnız hedefte yarım kalan işlem beklenirken bilinir. |
| 3689 | Uyarı | Store göç kayıtları geri konmadı | Store göç kayıtlarının yedek tablosu vardı ama Store tabloları veritabanında yoktu; kayıtlar geri konmadı, yedek tablo göçlerden önce kaldırıldı (kayıt adları yükseltme günlüğünde) ve Store göçleri tabloları yeniden oluşturur. |
| 3690 | Uyarı | Bilinmeyen migration kaydı | Migration geçmişinde bu sürümün bilmediği bir kayıt var (geliştirme kaydı ya da daha yeni sürüm); kayıt korunur ve yok sayılır. |
| 3693 | Uyarı | Şema eksiği açık kaldı | Canlı şemadaki bir eksik giderilemedi ya da otomatik giderilmesine izin verilmiyor. |
| 3694 | Uyarı | Migration'sız model değişikliği | Veri modelinde migration'ı olmayan bir değişiklik var (geliştirme hatası); şemaya otomatik eklenmez. |
| 3695 | Uyarı | Yükseltme özeti yazılamadı | Şema yükseltme koşusunun özet satırı veritabanına yazılamadı; yükseltme sonucu etkilenmedi. |
| 3696 | Uyarı | Şema eksiği giderilemedi | Canlı şemadaki eksik nesne oluşturulamadı; eksik olarak raporlanır. |
| 3697 | Uyarı | Eski yükseltme adımı uyarısı | 4.0.x yükseltme adımı uygulanırken veri ya da şemayla ilgili bir uyarı oluştu. |
| 3698 | Uyarı | Açılış sonrası şema denetimi tamamlanamadı | Hızlı açılışta açılıştan sonraya bırakılan şema doğrulaması ve başlangıç verisi adımı tamamlanamadı; uygulama çalışmaya devam eder. |
| 5601 | Hata | Bakım işlemi başarısız | Bakım işlemi hata ile sonlandı. |
| 5602 | Hata | Şema yükseltme başarısız | Migration uygulanamadı; uygulama önceki şemayla devam ediyor. |
| 5603 | Hata | Geçici klasör silinemedi | Geçici klasör veya alt klasörü silinemedi. |
| 5670 | Hata | Makine kimliği alınamadı | Lisans için kullanılan makine kimliği hesaplanamadı. |
| 5672 | Hata | Şema doğrulaması yapılamadı | Veritabanı şeması modelle karşılaştırılamadı; sonuç sorun olarak gösterilir. |
| 5690 | Hata | Eski yükseltme adımı başarısız | 4.0.x yükseltme adımı hata verdi ve geri alındı; veritabanı bu adımla değişmedi. |
| 5691 | Hata | Veritabanı yükseltmesi tamamlanamadı | Açılıştaki veritabanı yükseltmesi tamamlanamadı; ayar gereği uygulama eksik şemayla başladı. |
| 7601 | Kritik | Şema uyumsuzluğu | Veritabanı şeması uygulama sürümüyle uyumsuz. |
| 7602 | Kritik | Disk dolu | İndirme ya da geçici klasör sürücüsünde boş alan kalmadı; indirme ve yayın başarısız olabilir. |

### Lisans

| Kimlik | Seviye | Olay | Açıklama |
|---|---|---|---|
| 1701 | Bilgi | Lisans doğrulandı | Lisans sunucusundan geçerli lisans alındı. |
| 1702 | Bilgi | Kayıt yapıldı | Müşteri kaydı lisans sunucusuna gönderildi. |
| 1703 | Bilgi | E-posta doğrulandı | Kayıt e-postası doğrulandı. |
| 1704 | Bilgi | Demo istendi | Demo lisans isteği gönderildi. |
| 1705 | Bilgi | Lisans anahtarı onaylandı | Lisans anahtarı etkinleştirildi. |
| 1720 | Bilgi | Çevrim dışı lisans kopyası kaydedildi | Lisans sunucusundan alınan lisansın çevrim dışı kopyası kayıt defterine yazıldı (ayrıntı satırı). |
| 1721 | Bilgi | Kalıcı lisans kopyası kullanılıyor | Lisans sunucusuna ulaşılamadı ve bu çalışmada alınmış lisans yok; kalıcı son iyi lisans kopyası lisansın kendi bitiş tarihine kadar kullanılıyor, sunucu kısa aralıklarla yeniden deneniyor. |
| 1722 | Bilgi | Lisans önbelleği yenilendi | Lisans önbelleği temizlendi; lisans yeniden okunuyor (ayrıntı satırı). |
| 1723 | Bilgi | Lisans sunucusuna yeniden ulaşıldı | Geçici kesintiden sonra lisans sunucusu yeniden yanıt verdi; lisans çevrim içi okundu. |
| 3701 | Uyarı | Lisans süresi yaklaşıyor | Lisansın bitmesine az kaldı. |
| 3702 | Uyarı | Lisans istemci sayısı aşımı | Yönetilen cihaz sayısı lisans sınırını aştı. |
| 3703 | Uyarı | Lisans sunucusu yavaş | Lisans sunucusu yanıtı beklenenden uzun sürdü. |
| 3720 | Uyarı | Çevrim dışı lisans kopyası kaydedilemedi | Lisans doğrulandı ama çevrim dışı kopyası kayıt defterine yazılamadı; lisans sunucusuna ulaşılamadığında lisans kullanılamaz. |
| 3721 | Uyarı | Çevrim dışı lisans kopyası eski | Lisans sunucusuna ulaşılamadı ve çevrim dışı kopya izin verilen süreden eski; ücretsiz özellik seti kullanılıyor. |
| 3722 | Uyarı | Lisans sunucusuna geçici olarak ulaşılamadı | Lisans sunucusu yanıt vermedi ya da geçersiz yanıt döndü; bu çalışmada en son alınan geçerli lisans kullanılıyor ve kısa süre sonra yeniden deneniyor. |
| 3723 | Uyarı | Kalıcı lisans kopyasına erişilemedi | Kalıcı son iyi lisans kopyası veritabanına yazılamadı, okunamadı ya da silinemedi; lisans sunucusuna ulaşılamadığı sırada uygulama yeniden başlarsa lisans kullanılamayabilir. |
| 3724 | Uyarı | Kalıcı lisans kopyası geçersiz | Kalıcı son iyi lisans kopyası kullanılmadı (makine ya da lisans hesabı değişti, lisansın süresi doldu, lisans devre dışı, saat geri alındı ya da kopya çözülemedi); lisans sunucusuna yeniden ulaşıldığında yeni kopya oluşturulur. |
| 3760 | Uyarı | Lisans kullanımı okunamadı | Lisans kullanımı (envanterdeki farklı yönetilen cihaz sayısı) okunamadı; lisans ve hakkında sayfaları kullanımı boş gösterir. |
| 5701 | Hata | Lisans sunucusuna ulaşılamadı | Lisans servisi yanıt vermedi. |
| 5702 | Hata | Lisans kimlik bilgileri geçersiz | Lisans hesabı kullanıcı adı/parolası reddedildi. |
| 5703 | Hata | Lisans anahtarı geçersiz | Girilen lisans anahtarı kabul edilmedi. |
| 5704 | Hata | E-posta doğrulama kodu geçersiz | Girilen doğrulama kodu kabul edilmedi. |
| 5720 | Hata | Lisans okunamadı | Ne lisans sunucusundan ne de çevrim dışı kopyadan lisans okunabildi; ücretsiz özellik seti kullanılıyor. |
| 5721 | Hata | Kurulum kimliği alınamadı | Bu Easy2Patch kurulumunun kimliği (Intune damgası) belirlenemedi. |
| 7701 | Kritik | Lisans süresi doldu | Lisans bitti; kısıtlı mod. |
| 7702 | Kritik | Lisans devre dışı | Lisans sunucusu lisansı devre dışı bıraktı. |

### Bağlantı

| Kimlik | Seviye | Olay | Açıklama |
|---|---|---|---|
| 1801 | Bilgi | Bağlantı testi başarılı | Hedef sistem bağlantı testi başarılı. |
| 1802 | Bilgi | Keşif tamamlandı | SCCM/WSUS keşfi bir sunucu buldu. |
| 1820 | Bilgi | Microsoft Graph öğeleri okundu | Microsoft Graph'tan bir liste okundu (ayrıntı satırı). |
| 1821 | Bilgi | Intune hizmet yanıtı kaydedildi | Başarısız bir Microsoft Graph / Intune içerik deposu isteğinin yanıt gövdesi tanılama için kaydedildi (ayrıntı satırı; gövde kısaltılır ve maskelenir). |
| 1822 | Bilgi | Bağlantılar kuruluyor | Uygulama açıldıktan sonra lisansın kapsadığı ve yapılandırılmış hedeflerle bağlantılar arka planda kuruluyor (yardımcı hizmet uyandırılıyor, bağlantılar sınanıyor). |
| 1823 | Bilgi | Hedef bağlantısı hazır | Açılıştan sonra hedef sisteme bağlantı kuruldu. |
| 1824 | Bilgi | Yardımcı hizmet yeniden deneniyor | Yardımcı hizmet (/ConfigMgr) iş başlamadan önceki sınamada yanıt vermedi (uygulama havuzu yeni açılıyor olabilir); kısa bir beklemeden sonra bir kez daha sınanıyor. |
| 1825 | Bilgi | Easy2Patch uygulamasına yeniden ulaşılıyor | Worker hizmetinin dakikalık uyandırma denetimi, bir süre ulaşılamayan Easy2Patch uygulamasına yeniden ulaştı. |
| 1885 | Bilgi | Intune uygulama kaydı oluşturuldu | Easy2Patch için Entra ID'de uygulama kaydı oluşturuldu, izinler verildi ve bağlantı ayarına yazıldı. |
| 1886 | Bilgi | Uygulama kaydına izinler eklendi | Mevcut Intune uygulama kaydına eksik izinler eklendi ve yönetici onayı verildi. |
| 1887 | Bilgi | Entra yönetici oturumu açıldı | Uygulama kaydı sihirbazı için Entra yönetici oturumu (cihaz kodu) açıldı. |
| 1888 | Bilgi | Gizli anahtar rotasyonu başladı | Intune gizli anahtarının rotasyonu başladı (ayrıntı satırı). |
| 1889 | Bilgi | Gizli anahtar rotasyonu tamamlandı | Yeni gizli anahtar eklendi, sınandı ve bağlantı ayarına yazıldı. |
| 1890 | Bilgi | Rotasyon ayarı değişti | Intune gizli anahtarı otomatik rotasyon ayarı değiştirildi. |
| 1891 | Bilgi | Uygulama kaydı güncel, değişiklik yok | Intune uygulama kaydı zaten güncel; değişiklik yapılmadı (ayrıntı satırı). |
| 1892 | Bilgi | Eski gizli anahtar silindi | Rotasyondan sonra eski gizli anahtar Entra ID'den silindi. |
| 3801 | Uyarı | Bağlantı yavaş | Hedef sistem yanıtı beklenenden uzun sürdü. |
| 3802 | Uyarı | Proxy ile bağlantı | Doğrudan bağlantı kurulamadı; proxy üzerinden devam edildi. |
| 3820 | Uyarı | Veri sorgusu boş döndü | Bir rapor / envanter sorgusu veri döndürmedi; sonuç boş gösterilir. |
| 3821 | Uyarı | Envanter sorgularının bir kısmı başarısız | Bir sorgu dizisinin bir kısmı hata verdi; kalan sonuçlar kullanıldı. |
| 3822 | Uyarı | Intune hizmet isteği başarısız | Bir Microsoft Graph / Intune içerik deposu isteği başarısız; işlemin sonucunu çağıran yazar. |
| 3823 | Uyarı | SCCM konsolu kurulu değil | Configuration Manager konsolu bu sunucuda yok; SCCM özellikleri kullanılamaz. |
| 3824 | Uyarı | Hedef bağlantısı kurulamadı | Açılıştan sonraki denemelerin hiçbirinde hedef sisteme bağlanılamadı; durum arka planda sınanmaya devam eder. |
| 3825 | Uyarı | Bağlantı kurma görevi durdu | Açılışta bağlantıları kuran görev beklenmeyen bir hatayla durdu; bağlantılar ilk istekte sınanır. |
| 3826 | Uyarı | Easy2Patch uygulamasına ulaşılamıyor | Worker hizmetinin dakikalık uyandırma denetimi Easy2Patch uygulamasına birkaç dakikadır ulaşamıyor; uygulama havuzu durmuş ya da adres yanlış olabilir. |
| 3827 | Uyarı | SCCM veritabanı ile SMS Provider farklı siteyi gösteriyor | Ayarlardaki SCCM veritabanının sitesi ile SMS Provider'ın bağlı olduğu site farklı. Easy2Patch uygulamaları Provider'a yazar, takip eşitlemesi veritabanından okur; çoğaltma gecikirse yeni uygulama geç görünür. Kullanıcı eylemi gerekir. |
| 3885 | Uyarı | Intune gizli anahtarı bitmek üzere | Intune uygulama kaydının gizli anahtarının bitmesine az kaldı (30 / 14 / 7 / 1 gün eşikleri; otomatik rotasyon kapalıyken ya da başarısızken). |
| 3886 | Uyarı | Eski gizli anahtar silinemedi | Rotasyondan sonra eski gizli anahtar Entra ID'den silinemedi; yeni anahtar kullanımda, eskisi kendi bitişine kadar geçerli kalır ve sonraki çalıştırmada yeniden denenir. |
| 3887 | Uyarı | Intune zorunlu izin eksik | Intune uygulama kaydında Easy2Patch'in çalışması için gereken izinlerden bazıları verilmemiş. |
| 3888 | Uyarı | Entra yönetici oturumu açılamadı | Uygulama kaydı sihirbazının Entra yönetici oturumu açılamadı (engellendi / reddedildi / süre doldu). |
| 3889 | Uyarı | İzin yayılması süre içinde görünmedi | Verilen izinler bekleme süresi içinde yeni belirtece yansımadı; birkaç dakika sonra yeniden denetleyin. |
| 3890 | Uyarı | Kiracıda Defender yok; Defender izinleri atlandı | Kiracıda Microsoft Defender for Endpoint hizmet sorumlusu yok; Defender izinleri atlandı. |
| 5801 | Hata | Bağlantı testi başarısız | Hedef sistem bağlantı testi hata verdi. |
| 5802 | Hata | Veritabanı bağlantısı başarısız | SCCM/WSUS veritabanına bağlanılamadı. |
| 5803 | Hata | API bağlantısı başarısız | SCCM/WSUS API'ye ulaşılamadı. |
| 5804 | Hata | Intune belirteci alınamadı | Graph için uygulama belirteci alınamadı. |
| 5820 | Hata | Veri sorgusu başarısız | Rapor / envanter verisi okunamadı. |
| 5821 | Hata | Microsoft Graph verisi okunamadı | Intune / Entra ID verisi Microsoft Graph'tan okunamadı. |
| 5822 | Hata | Intune bağlantı ayarları eksik | Intune bağlantı ayarları eksik veya geçersiz; Intune işlemleri yapılamaz. |
| 5823 | Hata | SCCM konsol derlemesi bulunamadı | Configuration Manager konsolu klasöründe gereken derleme yok. |
| 5885 | Hata | Uygulama kaydı oluşturulamadı / güncellenemedi | Intune uygulama kaydı sihirbazı bir adımda başarısız oldu. |
| 5886 | Hata | İzin (yönetici onayı) verilemedi | Uygulamaya bir izin için yönetici onayı verilemedi. |
| 5887 | Hata | Gizli anahtar rotasyonu başarısız (eski anahtar korundu) | Intune gizli anahtarının rotasyonu başarısız oldu; eski anahtar korundu ve kullanılmaya devam eder. |
| 7801 | Kritik | Hedef sistem erişilemez | SCCM/WSUS/Intune hedefine ardışık bağlantı denemeleri başarısız. |
| 7835 | Kritik | Intune gizli anahtarının süresi doldu | Intune uygulama kaydının gizli anahtarının süresi doldu; Intune bağlantısı çalışmaz. |

### Sertifika

| Kimlik | Seviye | Olay | Açıklama |
|---|---|---|---|
| 1901 | Bilgi | Sertifika içe aktarıldı | PFX içe aktarıldı ve imzalama sertifikası olarak ayarlandı. |
| 1902 | Bilgi | Kendinden imzalı sertifika üretildi | WSUS için yeni kendinden imzalı sertifika üretildi. |
| 1903 | Bilgi | Sertifika dışa aktarıldı | Sertifika PFX olarak dışa aktarıldı. |
| 1904 | Bilgi | Zaman damgası sunucusu erişilebilir | Zaman damgası sunucusu kontrolü başarılı. |
| 1960 | Bilgi | WSUS imza sertifikası değiştirildi | WSUS imza sertifikası işlemi (kendinden imzalı üretim, PFX kurma, mevcut sertifikayı uygulama, silme) WSUS sunucusunda tamamlandı. |
| 1961 | Bilgi | Zaman damgası sunucuları denetlendi | Tanımlı zaman damgası sunucularının erişilebilirliği denetlendi ve tümüne ulaşıldı. |
| 3901 | Uyarı | Sertifika süresi yaklaşıyor | İmzalama sertifikasının bitmesine az kaldı. |
| 3902 | Uyarı | Zaman damgası sunucusuna erişilemiyor | Zaman damgası sunucusu kontrolü başarısız; yedek sunucu kullanılacak. |
| 3903 | Uyarı | Sertifika özel anahtarsız | Seçili sertifikanın özel anahtarı yok; imzalama yapılamaz. |
| 3920 | Uyarı | Geçici sertifika dosyası silinemedi | İçe aktarma için yazılan geçici PFX dosyası silinemedi; dosya özel anahtarı içerir. |
| 3921 | Uyarı | Sertifikanın özel anahtarı okunamıyor | İmza sertifikası listesindeki bir sertifikanın özel anahtarı uygulama havuzu hesabıyla açılamadı; sertifika seçilemez gösterilir. Sertifika başına bir kez yazılır. |
| 3960 | Uyarı | Zaman damgası sunucuları kullanılamıyor | Denetimde bazı zaman damgası sunucuları kullanılamadı: erişilemiyor, zaman aşımı, RFC 3161 değil ya da sertifikası bu sunucuda güvenilmiyor. Betik imzası yalnız kullanılabilir sunucuları kullanır (Details: adres=neden). |
| 5901 | Hata | Sertifika içe aktarılamadı | PFX okunamadı veya kod imzalama kullanımına sahip değil. |
| 5902 | Hata | Sertifika üretilemedi | Kendinden imzalı sertifika üretimi başarısız. |
| 5903 | Hata | Sertifika dışa aktarılamadı | PFX dışa aktarımı başarısız. |
| 5920 | Hata | Sertifika deposu okunamadı | Kod imzalama sertifikaları sertifika deposundan okunamadı. |
| 5960 | Hata | WSUS imza sertifikası işlemi başarısız | WSUS imza sertifikası işlemi, WSUS sunucusundaki yardımcı hizmete ulaşılamadığı ya da hizmet işlemi tamamlayamadığı için yapılamadı. |
| 7901 | Kritik | İmzalama sertifikası süresi doldu | İmzalama sertifikası geçerliliğini yitirdi; yayın yapılamaz. |
| 7902 | Kritik | İmzalama sertifikası yok | WSUS imzalama sertifikası tanımlı değil. |

### Bildirim

| Kimlik | Seviye | Olay | Açıklama |
|---|---|---|---|
| 2001 | Bilgi | Bildirim gönderildi | Bir bildirim kanalı üzerinden ileti gönderildi. |
| 2002 | Bilgi | Test iletisi gönderildi | Bildirim kanalı test iletisi başarıyla gönderildi. |
| 2003 | Bilgi | E-posta sunucusu eklendi | Yeni e-posta sunucusu tanımlandı. |
| 2004 | Bilgi | Varsayılan e-posta sunucusu değişti | Varsayılan e-posta sunucusu değiştirildi. |
| 2005 | Bilgi | Teams webhook eklendi | Yeni Teams webhook tanımlandı. |
| 2006 | Bilgi | Alıcı güncellendi | Alıcı eklendi veya değiştirildi. |
| 2007 | Bilgi | Bildirim yeniden kuyruğa alındı | Gönderilemeyen bir bildirim elle yeniden denenmek üzere kuyruğa alındı. |
| 2060 | Bilgi | Uyarı gönderildi | Uyarı kuralının iletisi seçili kanallardan (e-posta / Teams) alıcılara gönderildi. |
| 2061 | Bilgi | Bildirim anında iletilemedi | Uygulama içi bildirim kaydedildi ancak açık oturumlara anında iletilemedi; bildirim sayfa yenilenince görünür (ayrıntı satırı, dakikada en çok bir kez). |
| 2062 | Bilgi | Görev hatası izleyicisi turu atlandı | Başarısız görevler için uyarı üreten izleyici bu turda çalışamadı; bir sonraki turda yeniden dener (ayrıntı satırı). |
| 2080 | Bilgi | Rapor e-postası gönderildi | Bir rapor e-postası e-posta sunucusuna iletildi ya da test modunda .eml dosyası olarak yazıldı. |
| 2081 | Bilgi | E-posta sunucusu bağlantı testi başarılı | E-posta sunucusuyla bağlantı, şifreleme ve kimlik doğrulama ileti gönderilmeden sınandı. |
| 2082 | Bilgi | E-posta erişim belirteci alındı | E-posta gönderimi için kimlik sağlayıcısından erişim belirteci alındı (ayrıntı satırı). |
| 2083 | Bilgi | E-posta oturum belirteci yenilendi | Kimlik sağlayıcısının yenilediği e-posta hesabı oturum belirteci şifrelenerek ayarlara kaydedildi. |
| 2084 | Bilgi | Teams kartı gönderildi | Bir rapor bildirimi Teams gelen webhook'una kart olarak gönderildi. |
| 2085 | Bilgi | Teams yanıtı kaydedildi | Başarısız bir Teams gönderiminin yanıt gövdesi tanılama için kaydedildi (ayrıntı satırı; gövde kısaltılır ve maskelenir). |
| 2086 | Bilgi | E-posta ve Teams bağlantı adresi belirlendi | E-posta (uyarı kuralları, haftalık özet, zamanlanmış raporlar, dışa aktarma) ve Teams iletilerindeki bağlantıların hangi adresle gönderileceği ve bu adresin kaynağı (Genel adres ayarı, sitenin IIS bağlaması, App:PublicBaseUrl ayarı ya da sunucunun tam adı) uygulama açılırken bir kez yazılır. |
| 4001 | Uyarı | Bildirim gönderilemedi (yeniden denenecek) | Kanal geçici olarak yanıt vermedi. |
| 4002 | Uyarı | Alıcı kanal eksik | Alıcının eşleşen kanalı yok; bildirim atlandı. |
| 4003 | Uyarı | Bildirim kuyruğu işlemi başarısız | Bildirim kuyruğunda bir kayıt güncellenemedi; teslim sonucu ekranda eksik görünebilir. |
| 4060 | Uyarı | Uyarı gönderilemedi | Uyarı kuralının iletisi hiçbir kanaldan gönderilemedi; ayrıntı uyarı geçmişinde. Uyarı yolunda döngüye girmemek için uyarı seviyesindedir (varsayılan olarak uyarı kurallarına ve bildirimlere gitmez). |
| 4061 | Uyarı | Uyarı kısmen gönderildi | Uyarı kuralının iletisi bazı kanallardan ya da bazı alıcılara gönderilemedi; ayrıntı uyarı geçmişinde. Uyarı yolunda döngüye girmemek için uyarı seviyesindedir. |
| 4062 | Uyarı | Uyarı alıcıları okunamadı | Uyarı kuralının ya da uyarı kuralları ekranının alıcı listesi okunamadı; uyarı bu alıcılara gönderilemeyebilir. |
| 4063 | Uyarı | Uyarı kuralı işlenemedi | Olay uyarı kuralına göre değerlendirilirken ya da uyarı kaydedilirken hata oluştu; bu olay için uyarı gönderilmedi. Uyarı yolunda döngüye girmemek için uyarı seviyesindedir. |
| 4064 | Uyarı | Olay uyarı kurallarına iletilemedi | Olay uyarı kuralı motorunda işlenirken hata oluştu; bu olay için uyarı gönderilmemiş olabilir. Aynı hata dakikada en çok bir kez yazılır. |
| 4065 | Uyarı | Uygulama içi bildirim kaydedilemedi | Uygulama içi bildirim veritabanına yazılamadı; veritabanı yanıt vermiyorsa bildirim bekletilir ve veritabanı yanıt verince kaydedilir, diğer hatalarda düşer. Aynı hata dakikada en çok bir kez yazılır. |
| 4066 | Uyarı | Uyarı zamanlayıcısı turu başarısız | Bekleyen uyarı özetleri ve yükseltmeleri işlenirken hata oluştu; bir sonraki turda yeniden denenir. Aynı hata dakikada en çok bir kez yazılır. |
| 4080 | Uyarı | E-posta oturum belirteci kaydedilemedi | Kimlik sağlayıcısının yenilediği oturum belirteci ayarlara yazılamadı; eski belirteç geçersiz olursa gönderim durabilir. |
| 4081 | Uyarı | Rapor teslim ayarı okunamadı | Rapor teslimi için alıcı grupları, Teams webhook listesi ya da bildirim e-posta sunucusu ayarı okunamadı; son bilinen ya da varsayılan değer kullanılıyor. |
| 4082 | Uyarı | E-posta ve Teams bağlantıları sunucu adıyla gönderiliyor | Sitenin IIS bağlamalarında kullanılabilir ad yok ve kurulumun yazdığı site adresi (App:PublicBaseUrl) yok ya da sunucunun kendi adı; e-posta (uyarılar, haftalık özet, zamanlanmış raporlar, dışa aktarma) ve Teams bağlantıları sunucunun tam adıyla gönderilir. Sertifika bu adı kapsamıyorsa bağlantılar açılmaz. |
| 6001 | Hata | Bildirim gönderilemedi | Tüm denemeler başarısız; bildirim düştü. |
| 6002 | Hata | E-posta sunucusu testi başarısız | Test iletisi gönderilemedi. |
| 6003 | Hata | Teams webhook testi başarısız | Webhook test iletisi gönderilemedi. |
| 6004 | Hata | Syslog gönderimi başarısız | SIEM hedefine ileti gönderilemedi. |
| 6005 | Hata | Event Log yazımı başarısız | Windows Event Log'a yazılamadı. |
| 6006 | Hata | Bildirim kuyruğa alınamadı | Bildirim kuyruğa yazılamadı; ileti gönderilmedi. |
| 6020 | Hata | Uyarı verisi okunamadı | Uyarı kuralları, kanalları veya olayları veritabanından okunamadı; uyarılar iletilemeyebilir. |
| 6060 | Hata | Uyarı olay akışı durdu | Olayları uyarı kurallarına ileten arka plan akışı beklenmedik bir hatayla durdu; uygulama yeniden başlatılana kadar uyarı gönderilmez. |
| 6080 | Hata | Rapor e-postası gönderilemedi | Bir rapor e-postası gönderilemedi ya da e-posta sunucusu bağlantı testi başarısız oldu. |
| 6081 | Hata | Teams kartı gönderilemedi | Bir rapor bildirimi Teams gelen webhook'una gönderilemedi. |

### Denetim bütünlüğü

| Kimlik | Seviye | Olay | Açıklama |
|---|---|---|---|
| 2101 | Bilgi | Denetim kaydı yazıldı | Hash zincirine yeni denetim olayı eklendi. |
| 2102 | Bilgi | Denetim mührü oluşturuldu | Denetim zinciri mühürlendi (HMAC/TSA). |
| 2103 | Bilgi | Denetim dışa aktarıldı | İmzalı denetim arşivi üretildi. |
| 2104 | Bilgi | Denetim bütünlüğü doğrulandı | Hash zinciri doğrulaması başarılı. |
| 2105 | Bilgi | Denetim imza anahtarı oluşturuldu | Mühürler ve dışa aktarma için yeni imza anahtarı üretildi; parmak izi dış kayıtlarla karşılaştırılabilir. |
| 2106 | Bilgi | Mühre zaman damgası eklendi | Zaman damgası alınamamış bir mühre sonradan RFC 3161 belirteci eklendi. |
| 2107 | Bilgi | İsteğe bağlı denetim adımı atlandı | Denetim altyapısının isteğe bağlı bir adımı (yakalama görüntüsü, zaman damgası yeniden denemesi, ayna, kapanış mührü …) hata verdiği için atlandı; zincir etkilenmez (ayrıntı satırı). |
| 2108 | Bilgi | Denetim kaydının kopyası iletilemedi | Bir denetim kaydının Syslog / Event Log kopyası iletilemedi; kayıt zincirde durur (ayrıntı satırı). |
| 2109 | Bilgi | Zaman damgası isteği başarısız | Denetim mührü için RFC 3161 zaman damgası alınamadı; mühür zaman damgasız kalır ve yeniden denenir. Yalnız mühürleme yazar (betik imzasının zaman damgası denemeleri bu olayı yazmaz; ayrıntı satırı). |
| 2110 | Bilgi | Denetim mühürlemesi yeniden çalışıyor | Gecikmiş denetim mühürlemesi düzeldi: bekleyen kayıtlar mühürlendi ya da mühür bekleyen kayıt kalmadı (4101'in kapanışı). |
| 4101 | Uyarı | Denetim mührü gecikti | Mühür bekleyen denetim kayıtları, mühür aralığının iki katından uzun süredir mühürlenmedi (mühürlenecek yeni kayıt yoksa uyarı verilmez). Durum başlayınca bir kez, sürdükçe en çok saatte bir yazılır; düzelince 2110 yazılır. |
| 4102 | Uyarı | Mühür zaman damgası bekliyor | Mühür yazıldı ancak zaman damgası alınamadı; yeniden denenecek. |
| 4103 | Uyarı | Mühür zaman damgası kaydedilemedi | Bir mührün zaman damgası denemesi veritabanına kaydedilemedi; zaman damgası bir sonraki denemede yeniden alınır. |
| 4104 | Uyarı | Mühür sertifikayla imzalanamadı | Seçili sertifikayla imzalama başarısız oldu; mühür denetim imza anahtarıyla imzalandı. |
| 4105 | Uyarı | Denetim imza anahtarı kullanılamıyor | Denetim imza anahtarı okunamadı (ör. şema güncellemesi uygulanmadı); mühür eski HMAC anahtarıyla imzalandı. |
| 4106 | Uyarı | Eski denetim HMAC anahtarı okunamadı | Eski sürümden kalan denetim HMAC anahtarı ayarlardan okunamadı. |
| 4107 | Uyarı | Denetim imza anahtarı bu sunucuda çözülemedi | Etkin denetim imza anahtarı bu sunucuda çözülemedi (sunucu değişti ya da anahtar okunamıyor); yeni anahtar üretildi. |
| 4108 | Uyarı | Açılış denetim doğrulaması yapılamadı | Uygulama açılırken denetim zinciri doğrulanamadı; doğrulama bir sonraki mühürde yinelenir. |
| 4109 | Uyarı | Periyodik mühürleme turu başarısız | Zamanlanmış denetim mühürleme turu hata verdi; kısa süre sonra yeniden denenir. |
| 6101 | Hata | Denetim kaydı yazılamadı | Denetim olayı veritabanına yazılamadı. |
| 6102 | Hata | Denetim mührü başarısız | Zincir mühürlenemedi; neden, mührü atmaya çalışan süreç (API / Worker) ve hizmet hesabı olayın içindedir. |
| 8101 | Kritik | Denetim zinciri bozuk | Hash zinciri doğrulaması başarısız; kayıtlar değiştirilmiş olabilir. |

### CVE (eski adıyla Defender / CVE)

Defender taraması kaldırıldı; **2201, 2220, 2221, 4201, 4220, 6201, 6220** olayları yalnız eski günlük kayıtlarını okuyabilmeniz için listede durur, artık yazılmaz. Yükseltmede bir kez **2229** yazılır ("Defender kaldırıldı; ayarlar CVE kuralına taşındı").

| Kimlik | Seviye | Olay | Açıklama |
|---|---|---|---|
| 2201 | Bilgi | Defender taraması tamamlandı | Defender zafiyet eşleşmesi tamamlandı. |
| 2202 | Bilgi | CVE kuralı kapsamı değişti | Ürün CVE tabanlı otomatik yayın kuralının kapsamına eklendi/çıkarıldı (Yazılım ekranındaki CVE kuralı sütunu). |
| 2220 | Bilgi | Defender verisi okundu | Tarama için Defender makineleri, zafiyet kayıtları ve ürün adları okundu (ayrıntı satırı). |
| 2221 | Bilgi | Defender taraması yayını başlattı | Defender taramasında bulunan zafiyetli ürünlerin yayını başlatıldı. |
| 2222 | Bilgi | CVE otomatik yayın ayarı güncellendi | CVE tabanlı otomatik yayın ayarı (eşik, KEV anahtarı, kanallar, koşu sınırı, atama) kaydedildi. |
| 2223 | Bilgi | CVE otomatik yayın kuru koşudan çıktı | Sahip aday listesini onayladı; CVE tabanlı otomatik yayın sonraki koşudan itibaren gerçekten yayınlar. |
| 2224 | Bilgi | CVE otomatik yayın duraklatıldı | CVE tabanlı otomatik yayında yeni yayın başlamaz; yarıda kalan yayın tamamlanır. |
| 2225 | Bilgi | CVE otomatik yayın sürdürüldü | CVE tabanlı otomatik yayının duraklatması kaldırıldı; yeni yayınlar sonraki koşuda başlar. |
| 2226 | Bilgi | CVE otomatik yayın koşusu başladı | CVE tabanlı otomatik yayın koşusu aday listesini hesapladı ve başladı (kuru koşu ya da gerçek yayın). |
| 2227 | Bilgi | CVE otomatik yayın koşusu bitti | CVE tabanlı otomatik yayın koşusu bitti; ürün × kanal sonuçları koşu raporunda. |
| 2228 | Bilgi | Ürün CVE kuralıyla yayınlandı | CVE tabanlı otomatik yayın bir ürünü bir kanala gönderdi. |
| 2229 | Bilgi | Defender kaldırıldı; ayarlar CVE kuralına taşındı | Defender (MDE) taraması ve yayını kaldırıldı; eski Defender ayarı (eşik, kanallar, atama, hariç tutulanlar) bir kez CVE tabanlı otomatik yayına taşındı; kural kuru koşu kipinde başlar. |
| 2230 | Bilgi | Microsoft Store uygulaması CVE kuralıyla yayınlandı | CVE tabanlı otomatik yayın bir Microsoft Store uygulamasının güncel katalog sürümünü, uygulamanın kullanımdaki Store yayın yöntemleriyle bir kanala gönderdi. |
| 2250 | Bilgi | KEV listesi güncellendi | Aktif sömürülen açıklar listesi (CISA KEV) indirildi ve yerel kopya değişti. |
| 2251 | Bilgi | KEV listesi yeniden indirilebiliyor | Aktif sömürülen açıklar listesine (CISA KEV) erişim sorunu giderildi; KEV bilgisi yeniden gösterilir. |
| 2252 | Bilgi | CVE bilgisi olmayan ürün sayısı değişti | Kurulu eski sürümleri CVE açısından değerlendirilemeyen ürünlerin sayısı değişti; bu ürünlerde açık durumu bilinmiyor ("açık yok" sayılmaz). Sayı her değiştiğinde bir kez yazılır. |
| 2260 | Bilgi | CVE istihbaratı kaynaktan okundu | CVE istihbaratı (KEV / CWE) katalog kaynağından okundu (ayrıntı satırı). |
| 2261 | Bilgi | CVE istihbaratı önbelleği dolduruldu | Boş CVE istihbaratı önbelleği ilk istekte katalog kaynağından dolduruldu. |
| 2262 | Bilgi | İsteğe bağlı CVE adımı atlandı | CVE sorgusunun ya da kurulu sürüm değerlendirmesinin isteğe bağlı bir adımı hata verdiği için atlandı; sonuç bu adım olmadan üretildi (ayrıntı satırı). |
| 2280 | Bilgi | Güvenlik bülteni eşitlemesi tamamlandı | Güvenlik bülteni kaynakları eşitlendi; kayıtlar yerel bülten deposuna yazıldı. Erişilemeyen kaynak koşuyu düşürmez, ayrıca uyarı olayı yazılır. |
| 2281 | Bilgi | Güvenlik bülteni kaynağı test edildi | Ayarlar sayfasındaki Test düğmesiyle kaynağın erişim testi yapıldı; sonuç kaynak durumuna yazıldı. |
| 2282 | Bilgi | Yeni aktif sömürülen (KEV) bülten kaydı | Bülten eşitlemesi, aktif sömürülen açıklar listesinde (KEV) olan yeni kayıt(lar) ekledi; koşu başına tek olay yazılır. Kural kütüphanesindeki "KEV'li yeni bülten kaydı" şablonu bu olaya bağlıdır. |
| 4201 | Uyarı | Defender eşleşmesi kısmi | Bazı ürünler için CVE eşleşmesi yapılamadı. |
| 4220 | Uyarı | Defender taraması başlamadı: entegrasyon kapalı | Defender entegrasyonu kapalı olduğu için tarama ve yayın başlatılmadı. |
| 4226 | Uyarı | CVE otomatik yayın bir kanalı atladı | CVE tabanlı otomatik yayın bir kanala gönderim yapmadı (kanal planı kapalı, lisans yok ya da başlatma hatası). Meşgul kanal atlanmaz: koşu kanal boşalınca bir kez çalışır (olay 1355 / 1356). |
| 4227 | Uyarı | CVE kuralında makine süzgeci yok (Defender grubu kalktı) | Eski Defender taraması makineleri Entra grubuyla sınırlıyordu; CVE tabanlı otomatik yayında makine süzgeci yoktur, kural tüm envantere bakar. |
| 4228 | Uyarı | Halkalı üründe acil açık | CVE tabanlı otomatik yayın halkayla yönetilen bir üründe aktif sömürülen (KEV) ya da kritik (CVSS ≥ 9.0) açık buldu; ürün halka akışında kaldı. Aynı sürüm için açık kural dışı talep varsa yinelenmez. |
| 4230 | Uyarı | Microsoft Store uygulaması CVE kuralıyla gönderilmedi | CVE tabanlı otomatik yayın bir Microsoft Store uygulamasını bir kanala göndermedi (lisans Store uygulamalarını ya da uygulamanın Store yöntemini kapsamıyor, uygulama Store kataloğunda yok ya da yayın başlatılamadı). Kanal atlanmadı; diğer ürünler gönderildi. Zil bildirimi uygulama ve kanal başına bir kez yazılır. |
| 4250 | Uyarı | KEV listesi indirilemedi | Aktif sömürülen açıklar listesi (CISA KEV) indirilemedi; hata serisi başına bir kez yazılır, iş günde bir yeniden dener. |
| 4251 | Uyarı | KEV bilgisi gizlendi | Aktif sömürülen açıklar listesi (CISA KEV) uzun süredir indirilemediği için KEV bilgisi ekranlardan ve ortam skorundan kaldırıldı. |
| 4260 | Uyarı | CVE istihbaratı canlı okunamadı | Boş CVE istihbaratı önbelleği için katalog kaynağından canlı okuma başarısız oldu ya da zaman aşımına uğradı; kaynak bir süre denenmez. |
| 4261 | Uyarı | CVE değerlendirme isteği yeniden deneniyor | Kurulu sürüm CVE değerlendirme isteği geçici bir hatayla başarısız oldu; kısa bir beklemeden sonra yeniden deneniyor. |
| 4280 | Uyarı | Güvenlik bülteni kaynağına erişilemedi | Güvenlik bülteni kaynağı çekilemedi; hata serisi başına bir kez yazılır, iş ayarlanan aralıkla yeniden dener. Diğer kaynaklar işlenmeye devam eder. |
| 6201 | Hata | Defender taraması başarısız | Defender verisi alınamadı veya eşleşme hata verdi. |
| 6220 | Hata | Defender API isteği başarısız | Defender for Endpoint API isteği (belirteç, makine, zafiyet, yazılım) başarısız oldu. |
| 6221 | Hata | CVE listesi okunamadı | Defender CVE eşleme listesi veritabanından okunamadı. |
| 6226 | Hata | Ürün CVE kuralıyla yayınlanamadı | CVE tabanlı otomatik yayında bir ürün bir kanala gönderilemedi; koşu diğer ürünlerle sürdü. |
| 6230 | Hata | Microsoft Store uygulaması CVE kuralıyla yayınlanamadı | CVE tabanlı otomatik yayında bir Microsoft Store uygulaması bir kanala gönderilemedi; koşu diğer ürünlerle sürdü. |
| 6250 | Hata | Aktif sömürülen açık kurulu (KEV) | Aktif sömürüldüğü bilinen (CISA KEV) açığı bulunan ürünler cihazlarda kurulu. |
| 6260 | Hata | KEV denetimi başarısız | Kurulu ürünlerde aktif sömürülen açık (CISA KEV) denetimi hata verdi; denetim bir sonraki çalışmada yinelenir. |
| 6261 | Hata | CVE verisi üretilemedi | CVE sayfası için liste, özet, detay ya da kurulu sürüm verisi üretilemedi; istek hata ile yanıtlandı. |

### Özel uygulama

| Kimlik | Seviye | Olay | Açıklama |
|---|---|---|---|
| 2301 | Bilgi | Özel uygulama oluşturuldu | Yeni özel uygulama tanımı kaydedildi. |
| 2302 | Bilgi | Özel uygulama güncellendi | Özel uygulama tanımı değiştirildi. |
| 2303 | Bilgi | Özel uygulama silindi | Özel uygulama tanımı (ve isteğe bağlı dosyası) silindi. |
| 2304 | Bilgi | Dosya yüklendi | Parçalı yükleme tamamlandı. |
| 2320 | Bilgi | Yapılandırma dosyası eklendi | Ürüne yayında içeriğe kopyalanacak bir yapılandırma dosyası eklendi. |
| 2321 | Bilgi | Yapılandırma dosyası güncellendi | Yapılandırma dosyasının kullanılacağı kanallar değişti. |
| 2322 | Bilgi | Yapılandırma dosyası kaldırıldı | Yapılandırma dosyası üründen kaldırıldı; sonraki yayınlarda içeriğe kopyalanmaz. |
| 2323 | Bilgi | URL kaynağı indirilmeye başlandı | Özel uygulama sihirbazı kurulum dosyasını bilgilerini okumak için URL kaynağından indirmeye başladı. |
| 2324 | Bilgi | URL kaynağı indirildi | Özel uygulama sihirbazı kurulum dosyasını URL kaynağından indirdi ve bilgilerini okudu; dosya kayıtta yeniden indirilmeden kullanılır. |
| 2325 | Bilgi | URL kaynağı indirmesi iptal edildi | Özel uygulama sihirbazında URL kaynağının indirmesi iptal edildi; indirilen dosya atıldı. |
| 2360 | Bilgi | Kaynak adresine HEAD isteği başarısız | Özel uygulama kaynağı doğrulanırken HEAD isteği başarısız oldu; GET isteğiyle yeniden deneniyor. |
| 2361 | Bilgi | Dosya yükleme oturumu açıldı | Parçalı dosya yüklemesi için oturum açıldı. |
| 2362 | Bilgi | Ürün özel ayarları özelleştirme deposuna kopyalandı | Ürünün eski özel ayar kopyasındaki (katalogdan farklı) değerler ürün özelleştirme deposuna bir kez kopyalandı; eski kopya yerinde kalır. |
| 2378 | Bilgi | Ürün özelleştirmesi yayına uygulandı | Ürünün bu sürüme uygulanan özelleştirme bölümleri (ad, kurulum, dönüş kodları, simge, algılama betiği, dağıtım, ön / son betikler …) SCCM ya da Intune yayınına uygulandı. |
| 4301 | Uyarı | Kaynak dosya değişti | Özel uygulama kaynağının sağlama toplamı kayıtlı değerden farklı. |
| 4320 | Uyarı | Yapılandırma dosyası pakete eklenmedi | Ürünün yapılandırma dosyası yayında içerik klasörüne kopyalanamadı; diğer dosyalar kopyalandı. |
| 4321 | Uyarı | Yayınlanmış içerik okunamadı | Özel uygulamanın SCCM'e yayınlanmış içerik klasörü (yayın bilgisi, UNC erişimi, içerik okuma ya da zaman aşımı) okunamadı; istek hata döndürdü. |
| 4322 | Uyarı | URL kaynağı indirilemedi | Özel uygulama sihirbazı kurulum dosyasını URL kaynağından indiremedi ya da dosya kurala uymadı (adres, yönlendirme, tür, boyut, SHA-256); inen kısım silindi. |
| 4360 | Uyarı | Ürün dağıtım hedefleri okunamadı | Ürünün kanal bazlı dağıtım hedefleri ve koruma seçimi okunamadı; genel ayarlar kullanılıyor. |
| 4361 | Uyarı | Üretilen betikler yazılamadı | Özel uygulama için üretilen kurulum, kaldırma ve algılama betikleri içerik klasörüne yazılamadı. |
| 4362 | Uyarı | Özel uygulama kanal kullanımı kaydedilemedi | Özel uygulamanın dosya eşlemesi (hangi kanallarda kullanılacağı) kaydedilemedi. |
| 4363 | Uyarı | Özel uygulama plandan çıkarılamadı | Pasif yapılan ya da silinen özel uygulama kanalın yayın planından çıkarılamadı. |
| 4364 | Uyarı | Özel uygulama silme temizliği tamamlanamadı | Özel uygulama silindi ancak hedef sistemden kaldırma ya da dosya temizliği adımlarından biri tamamlanamadı. |
| 4365 | Uyarı | MSI özelliği okunamadı | Windows Installer paketinden bir özellik (ürün kodu, yükseltme kodu, üretici) okunamadı; değer boş bırakıldı. |
| 4366 | Uyarı | Ürün özelleştirmesi okunamadı | Ürünün özelleştirme deposu okunamadı; katalog ve genel ayar değerleri ile eski tablolardaki değerler kullanılıyor. |
| 4367 | Uyarı | Ürün özelleştirmesinin katalog değerleri okunamadı | Ürün özelleştirme penceresi bir kanalın katalog değerlerini (WSUS'ta güncelleme paketinin SDP dosyası ve algılama kuralları) okuyamadı; pencere bu kanalda katalog değeri göstermiyor, yayın etkilenmez. |
| 4378 | Uyarı | Ürün özelleştirmesinin bir parçası uygulanamadı | Ürün özelleştirmesinin bir parçası (simge biçimi, algılama betiği parametresi …) SCCM ya da Intune yayın nesnesine uygulanamadı; o parça için katalog değeri kullanıldı. |
| 6301 | Hata | Özel uygulama kaynağı doğrulanamadı | URL/UNC kaynağına erişilemedi veya sağlama toplamı tutmadı. |
| 6302 | Hata | İçerik üretimi başarısız | Kurulum/kaldırma/algılama betikleri üretilemedi. |
| 6320 | Hata | Algılama betiği şablonu yok | Özel uygulamayı kaydetmek için gereken algılama betiği şablonu bulunamadı. |
| 6321 | Hata | Özel uygulama kaydedilemedi | Özel uygulama oluşturma veya güncelleme başarısız. |
| 6322 | Hata | Özel uygulama dosyası yazılamadı | Özel uygulama dosyası indirme klasörüne yazılamadı. |
| 6323 | Hata | Ürün özel ayarları kaydedilemedi | Bir ürünün özel ayarları kaydedilemedi veya silinemedi. |
| 6324 | Hata | Yapılandırma dosyası kaydedilemedi | Ürün yapılandırma dosyası eklenemedi, güncellenemedi ya da kaldırılamadı. |
| 6360 | Hata | Ürün özelleştirmesi kaydedilemedi | Ürün özelleştirmesinin bir bölümü, seçeneği ya da varsayılana dönüşü kaydedilemedi. |

### Sistem

| Kimlik | Seviye | Olay | Açıklama |
|---|---|---|---|
| 2401 | Bilgi | Uygulama başlatıldı | API başlatıldı. |
| 2402 | Bilgi | Uygulama durduruluyor | API kapanıyor. |
| 2403 | Bilgi | Envanter anlık görüntüsü alındı | SCCM/WSUS/Intune envanteri yenilendi. |
| 2460 | Bilgi | İsteğe bağlı pano verisi okunamadı | Panoda veya ürün listesinde isteğe bağlı bir veri (yayın biletleri, KEV sayıları, dağıtım hata kodları …) okunamadı; değer bu veri olmadan üretildi (ayrıntı satırı). |
| 2461 | Bilgi | Ürün istatistikleri yenilendi | Ürün başına kurulu cihaz sayıları ve dağıtım durumu kanal kanal yeniden hesaplandı. |
| 2462 | Bilgi | Bağlantı keşfi tamamlandı | SCCM / WSUS sunucusu veya veritabanı adayları ağda arandı. |
| 2463 | Bilgi | Ortam skoru hesaplandı | Ortam skoru lisanslı ortamların verisinden yeniden hesaplandı ve anlık görüntü olarak saklandı. |
| 2464 | Bilgi | Cihaz kapsamı hesaplandı | Ürün başına cihaz kapsamı (Kurulu son sürüm / Gerekli / Eski sürüm yüklü) SCCM, WSUS ve Intune kaynaklarından yeniden hesaplandı; aynı bilgisayar Entra cihaz kimliği, seri numarası ya da adla eşlenip bir kez sayıldı. Kaynak başına durum, satır sayısı ve süre ayrıntı alanındadır. |
| 2470 | Bilgi | Sistem bilgisi alınamadı | Hakkında, sürüm veya Worker sağlığı yanıtı için ikincil bir bilgi (çevrim içi sürüm, makine kimliği, Worker hizmeti durumu, ürün listesi, şema sürümü) alınamadı; yanıt bu bilgi olmadan döndü (ayrıntı satırı). |
| 2475 | Bilgi | Rapor motoru hazır | Rapor tanımları doğrulandı, arama sözlüğü yüklendi ve rapor uç noktaları hizmete açıldı. |
| 2476 | Bilgi | Rapor motoru ayrıntısı | Rapor çalıştırmasının önbellek, yedek sorgu ve katalog denetimi ayrıntısı (ayrıntı satırı). |
| 2477 | Bilgi | Arama ayrıntısı | Birleşik arama, doğal dil yorumu veya arama geri bildirimi ayrıntısı (ayrıntı satırı). |
| 2478 | Bilgi | Arama listeleri yüklendi | Komut paletinin ya da doğal dil aramasının varlık sözlüğünün listeleri arka planda yeniden okundu. |
| 2479 | Bilgi | Arama sözlüğü değişti | Doğal dil aramasının yerel sözlük ekinde bir değişiklik kaydedildi ve arama motoru yeniden oluşturuldu. |
| 2480 | Bilgi | Arama günlüğü temizlendi | Doğal dil arama günlüğünün saklama süresini veya boyut sınırını aşan dosyaları silindi. |
| 2481 | Bilgi | Bağlantı keşfi adımı | SCCM / WSUS veritabanı keşfinin bir adımının sonucu (ayrıntı satırı). |
| 2483 | Bilgi | Dışa aktarma ayrıntısı | Belge üretimi, tarayıcıyla sayfa yakalama ve dışa aktarma tarayıcısının başlatılması / yeniden kullanılması / kapatılması ayrıntısı (ayrıntı satırı). |
| 2486 | Bilgi | Veritabanı başka bir örnekçe oluşturuldu | Veritabanı oluşturulurken başka bir uygulama örneği aynı veritabanını oluşturdu; yükseltme sürdü (ayrıntı satırı). |
| 2487 | Bilgi | Event Log kaynağı kaydedildi | Easy2Patch Event Log kaynağı kendi günlüğüne kaydedildi (Worker açılışı). |
| 2488 | Bilgi | Event Log kaynağı taşındı | Easy2Patch Event Log kaynağı başka bir günlükten kendi günlüğüne taşındı (Worker açılışı); eski günlük ve içindeki olaylar yerinde kalır. |
| 2489 | Bilgi | Açılış ısıtması tamamlandı | Uygulama başladıktan sonra ilk isteklerin beklememesi için yönlendirme, veri modeli, rapor tanımları ve giriş sayfası arka planda hazırlandı. |
| 2490 | Bilgi | Easy2Patch veritabanı yeniden kullanılabilir | Bir süre yanıt vermeyen Easy2Patch veritabanı yeniden yanıt veriyor; istekler ve arka plan görevleri normal çalışmaya döndü. |
| 2491 | Bilgi | Uygulama istek almaya hazır | Açılışta veritabanı yükseltmesi ve arka plan hizmetleri tamamlandı; uygulama istekleri karşılamaya başladı. Bu süre içinde gelen istekler 'güncelleniyor' sayfasıyla yanıtlanır. |
| 4401 | Uyarı | Yüksek bellek kullanımı | Süreç bellek kullanımı eşiği aştı. |
| 4410 | Uyarı | Sistem ileti kaynağı açılamadı | Hata kodu aramasında kullanılan bir ileti kaynağı bu sunucuda bulunamadı ya da açılamadı; bu kaynağın metinleri gösterilmez, arama bilgi tabanıyla sürer. Uyarı kaynak başına bir kez yazılır. |
| 4411 | Uyarı | Hata kodu bilgi tabanı yüklenemedi | Hata kodu aramasının bilgi tabanı okunamadı; arama yalnız kod yapısı ve sunucunun ileti metinleriyle sürer. |
| 4412 | Uyarı | Ortam sayısı kaynağı okunamadı | Hata kodu penceresindeki ortam sayılarından birinin kaynağı okunamadı ya da süre sınırını aştı; o kaynağın satırı gösterilmedi. |
| 4420 | Uyarı | İstek günlüğü yazılamadı | İstek günlüğü (t_RequestLogs) satırı yazılamadı; istek işlenmeye devam etti. |
| 4421 | Uyarı | Uygulama ayarı temizliği eksik kaldı | Kullanılmayan eski anahtarlar uygulama ayar dosyasından kaldırılamadı; uygulamayı etkilemezler. |
| 4422 | Uyarı | Eski imza aracı silinemedi | Artık kullanılmayan signtool.exe açılışta silinemedi; imza ürün içinde yapıldığından yayını etkilemez. |
| 4423 | Uyarı | Kaldırılmış eski API ucu çağrıldı | Kaldırılan eski (v1) bir API ucu çağrıldı; uç 410 Gone döndürdü. Uç nokta başına süreç başına bir kez yazılır; çağıranın yeni (v2) uca geçmesi gerekir. |
| 4424 | Uyarı | Arayüz sayfası açılamadı | Kullanıcının tarayıcısı bir arayüz sayfasının dosyasını yükleyemedi (genellikle sürüm yükseltmesinden önce açılmış bir sekme); arayüz sayfayı kendiliğinden yeniler. Aynı kullanıcı ve sayfa için saatte en çok bir kez yazılır. |
| 4425 | Uyarı | Arayüzde beklenmeyen hata | Kullanıcının tarayıcısında bir arayüz sayfası işlenirken beklenmeyen bir hata oluştu ve arayüz hata ekranını gösterdi. Aynı kullanıcı ve sayfa için saatte en çok bir kez yazılır; yığın izi yazılmaz. |
| 4460 | Uyarı | Pano verisi okunamadı | Pano, ürün dizini veya güncellik hesabı için bir veri kümesi okunamadı; hesap bu veri olmadan sürdü ve ilgili kart eksik görünebilir. |
| 4461 | Uyarı | Pano verisi yazılamadı | Panonun kalıcı anlık görüntüsü veya risk geçmişinin bakımı yazılamadı; değerler bir sonraki hesapta yeniden üretilir. |
| 4462 | Uyarı | Güvenlik kıyası okunamadı | Güvenlik kıyası verisi alınamadı; ekran boş sonuç gösterir. |
| 4463 | Uyarı | Arka plan önbelleği yenilenemedi | Bir arka plan önbelleği (CVE verisi, pano güncellik hesabı, hedefteki nesneler) yenilenemedi; önceki görüntü kullanılmaya devam ediyor. |
| 4464 | Uyarı | Skor kaynağı alınamadı | Ortam skorunun bir veri kaynağı alınamadı veya süre sınırını aştı; bu kaynağın ölçütleri hesaba veri yok olarak girdi ve veri kapsamı düştü. |
| 4465 | Uyarı | Giriş bilgi ekranı koşulu okunamadı | Giriş bilgi ekranının bir koşulu (katalog eşitlemesi, son yayın sonucu ya da kritik CVE durumu) okunamadı; bu koşul ekranda gösterilmedi, diğer koşullar gösterildi. |
| 4466 | Uyarı | Kapsam kaynağı okunamadı, son başarılı veri kullanılıyor | Cihaz kapsamı hesabında bir kaynak (SCCM, WSUS ya da Intune cihazları, dağıtım / güncelleme durumu veya envanter) okunamadı; bu kaynağın son başarılı verisi korunup bayat işaretiyle kullanıldı (hiç başarılı okuma yoksa kaynak hesaba girmedi). |
| 4467 | Uyarı | Store uygulama envanteri okunamadı | Store uygulamaları envanteri işi bir kaynağı (SCCM donanım envanteri ya da Intune anlık görüntüsü) okuyamadı; Store uygulamaları listesi bu kaynağın son başarılı Güncel / Eski / Yok / Bilinmiyor sayılarını bayat işaretiyle gösteriyor (hiç başarılı okuma yoksa sayılar boş kalır). İş her saat yeniden dener. |
| 4470 | Uyarı | Sistem bilgisinin bir kısmı okunamadı | Hakkında veya sunucu bilgisi yanıtının bir bölümü (şema sürümü, lisans bilgisi, klasör boyutları) okunamadı; yanıt bu bölüm olmadan döndü. |
| 4475 | Uyarı | Rapor sonuç önbelleği kullanılamadı | Rapor sonuçlarının veritabanı önbelleği okunamadı veya yazılamadı ya da kaynak veri sürümü denetlenemedi; raporlar canlı sorguyla ya da önbellekteki sonuçla (veri zamanıyla etiketli) çalışmaya devam eder. |
| 4476 | Uyarı | Easy2Patch kataloğu raporlar için okunamadı | Easy2Patch katalog veritabanı SCCM bağlantısı üzerinden okunamadı; katalogdan hesaplanan rapor bölümleri boş kalır. |
| 4477 | Uyarı | Arama kaynağı yanıt vermedi | Birleşik aramada bir kaynak hata verdi veya süresi içinde yanıt vermedi; diğer kaynakların sonuçları gösterildi (kaynak başına en çok 5 dakikada bir yazılır). |
| 4478 | Uyarı | Arama listelerinin bir kısmı yüklenemedi | Komut paleti veya varlık sözlüğü listelerinden bazıları okunamadı; okunan listeler kullanılıyor. |
| 4479 | Uyarı | Arama sözlüğü eki tam kullanılamıyor | Doğal dil aramasının yerel sözlük eki okunamadı ya da bazı kayıtları artık geçerli değil; bu kayıtlar kullanılmıyor ama dosyada korunuyor. |
| 4480 | Uyarı | Arama günlüğü yazılamadı | Doğal dil arama günlüğüne yazılamadı, eski dosyaları silinemedi veya günlük boyut sınırına ulaşıldı; arama bundan etkilenmez. |
| 4481 | Uyarı | Dışa aktarma tarayıcısı sorunu | PDF / PNG ve grafik görüntüleri için kullanılan tarayıcı bulunamadı, başlatılamadı, bağlantısı koptu veya kapatılamadı. |
| 4482 | Uyarı | Yürütme planı yakalama kapatıldı | SQL sunucusu SHOWPLAN iznini vermediği için rapor sorgularının yürütme planları performans günlüğüne yazılmıyor. |
| 4483 | Uyarı | Dışa aktarma oturum belirteci oluşturulamadı | Tarayıcının rapor sayfasını oturum açmış kullanıcı olarak göstermesi için gereken belirteç oluşturulamadı; PDF / PNG kimlik doğrulaması olmadan denenir. |
| 4484 | Uyarı | Rapor performans günlüğü yazılamadı | Rapor sorgularının performans günlüğü dosyasına yazılamadı; kayıtlar atlanıyor (en çok 5 dakikada bir yazılır). |
| 4486 | Uyarı | Event Log kaynağı kayıtlı değil | Easy2Patch Event Log kaynağı kayıtlı değil ve oluşturulamadı; olaylar başka bir günlüğe yazılıyor. |
| 4487 | Uyarı | Event Log kullanılamıyor | Windows Event Log kanalı açılışta kullanılamadı; olaylar yalnız günlük dosyasına ve diğer kanallara gider. |
| 4488 | Uyarı | Yardımcı istek gövdesi okunamadı | SCCM/WSUS yardımcısı gelen isteğin gövdesini çözümleyemedi; istek reddedildi. |
| 4489 | Uyarı | Ölçüm dinleyicileri başlatılamadı | Veritabanı ve HTTP isteklerinin performans ölçüm dinleyicileri başlatılamadı; performans günlüğü bu ölçümler olmadan sürer. |
| 4490 | Uyarı | Event Log kaynağı kaydedilemedi | Worker, Easy2Patch Event Log kaynağını kendi günlüğüne kaydedemedi (hizmet hesabının yönetici hakkı yok ya da kayıt reddedildi); olaylar mevcut kayda ya da Application günlüğüne yazılır. |
| 4491 | Uyarı | Süreç donması algılandı | Easy2Patch süreci ya da iş parçacığı havuzu en az 5 saniye yanıt vermedi; o anki durum ve son 10 dakikanın kara kutu kaydı tanılama günlüğüne yazıldı. |
| 4492 | Uyarı | Uzun süren istek algılandı | Bir istek 60 saniyeden uzun sürdü; o anki durum ve son 10 dakikanın kara kutu kaydı tanılama günlüğüne yazıldı. |
| 4493 | Uyarı | Yardımcı ısıtması tamamlanamadı | Açılış ısıtmasında SCCM/WSUS yardımcısının ısıtma adımı tamamlanamadı; açılış sürer ve yardımcıya ilk istek biraz daha yavaş olabilir. |
| 4494 | Uyarı | Veritabanı yükseltmesi yeniden denenecek | Açılıştaki veritabanı yükseltmesi veritabanına ulaşılamadığı, yetki yetmediği ya da başka bir uygulama örneği yükseltme yaptığı için yapılamadı; site 'güncelleniyor' sayfasını gösterir ve yükseltme kendiliğinden yeniden denenir. |
| 4495 | Uyarı | Arka plan hizmeti başlatılırken bekliyor | Açılışta bir arka plan hizmetinin başlatılması uzun sürüyor; uygulama bu hizmet başlayana kadar istek almaz ve 'güncelleniyor' sayfasını gösterir. |
| 6401 | Hata | İşlenmeyen hata | İstek işlenirken yakalanmamış istisna oluştu. |
| 6402 | Hata | Veritabanı bağlantı hatası | Easy2Patch veritabanına bağlanılamadı. |
| 6420 | Hata | Pano özellikleri okunamadı | Panoda gösterilecek özellikler (SCCM / WSUS / Intune) belirlenemedi. |
| 6421 | Hata | Sunucu bilgisi okunamadı | Sunucunun sistem veya sürücü bilgisi okunamadı. |
| 6422 | Hata | Veritabanı işlemi başarısız | Bir depo (repository) üzerinde veritabanı işlemi hata verdi. |
| 6423 | Hata | Hakkında bilgisi okunamadı | Hakkında sayfasının bilgileri (sürüm, katalog, lisans, makine kimliği) okunamadı. |
| 6460 | Hata | Pano sorgusu başarısız | Bir pano kartının verisi üretilemedi; istek hata ile yanıtlandı. |
| 6461 | Hata | Bağlantı keşfi başarısız | SCCM / WSUS sunucusu veya veritabanı adayları aranırken beklenmeyen bir hata oluştu. |
| 6462 | Hata | Cihaz kapsamı hesaplanamadı | Ürün başına cihaz kapsamı hesaplanamadı veya yazılamadı; önceki hesap sonucu korundu, bir sonraki çalışmada yeniden denenir. |
| 6475 | Hata | Rapor motoru başlatılamadı | Rapor tanımları doğrulanamadı veya rapor motoru başlatılamadı; rapor uç noktaları hata döndürür. |
| 6476 | Hata | Bağlantı keşfi beklenmeyen hatayla durdu | SCCM / WSUS veritabanı keşfi beklenmeyen bir hata nedeniyle yarıda kaldı; o ana kadar bulunan adaylar döndürüldü. |
| 6477 | Hata | Rapor sayfası yakalanamadı | PDF / PNG veya grafik görüntüleri için rapor sayfası tarayıcıyla yakalanamadı; belge biçimleri grafik görüntüsü olmadan üretilir. |
| 6478 | Hata | Dışa aktarma biçimi üretilemedi | Raporun bir dışa aktarma biçimi (Excel, Word, PowerPoint …) üretilemedi; diğer biçimler etkilenmez. |
| 6479 | Hata | Rapor bağlantı ayarları okunamadı | Raporların kullandığı Easy2Patch veritabanı bağlantısı ya da SCCM / WSUS bağlantı ayarları okunamadı; raporlar bir sonraki yenilemeye kadar kullanılamayabilir. |
| 6480 | Hata | Arka plan dışa aktarma işi tamamlanamadı | Bir raporun arka planda hazırlanan dışa aktarma dosyası üretilemedi ya da geçici dışa aktarma klasörüne kaydedilemedi; iş başarısız olarak işaretlendi. |
| 6486 | Hata | Günlük olay kuyruğu durdu | Syslog ve Event Log kanallarını besleyen arka plan kuyruğu beklenmedik bir hatayla durdu. |
| 6487 | Hata | Yardımcıda işlenmeyen hata | SCCM/WSUS yardımcısında bir istek işlenmeyen hatayla sonlandı. |
| 6488 | Hata | Easy2Patch veritabanı kullanılamıyor | Easy2Patch veritabanına art arda bağlanılamadı; istekler veritabanını denemeden yanıtlanıyor, arka plan görevleri başlatılmıyor ve bağlantı belirli aralıklarla tek denemeyle sınanıyor. |
| 6489 | Hata | Arka plan hizmeti hata verip durdu | Çalışan bir arka plan hizmeti hatayla sonlandı; hizmetin işi artık yürümüyor. |
| 6490 | Hata | Arka plan hizmeti temiz durmadı | Uygulama kapanırken bir arka plan hizmetinin durdurulması hata verdi; kapanış diğer hizmetler için sürdü. |
| 8401 | Kritik | Uygulama başlatılamadı | API açılışta kritik hata ile durdu. |
| 8402 | Kritik | Veritabanı migration başarısız (fail-fast) | Şema yükseltmesi başarısız; veriyi korumak için uygulama başlatılmadı (web sitesi 'başlatılamadı' sayfasını gösterir, kurulum sihirbazı hatayı bildirir). |
| 8451 | Kritik | Worker başlatılamadı | Easy2Patch Worker hizmeti veritabanı bağlantı dizesini bulamadığı için başlamadı. |
| 8452 | Kritik | Arka plan hizmeti başlatılamadı | Açılışta veritabanı yükseltmesinden sonra bir arka plan hizmeti başlatılamadı; uygulama istek almıyor ve 'başlatılamadı' sayfasını gösteriyor. |
| 8453 | Kritik | Arka plan hizmeti çöktü, uygulama durduruluyor | Bir arka plan hizmeti yakalanmamış hata verdi ve uygulama ayarı (BackgroundServiceExceptionBehavior=StopHost) gereği uygulama durduruluyor. |

### Halkalı dağıtım

Bu bölümde halkalı dağıtımın (halka hedefleme, onay kuyruğu, uygunluk koruması) olayları listelenir; halka hesabından cihaz çıkarma ve acil durdurma olayları da buradadır. Ayrıntı: [Halkalı yayın](../ayarlar/dagitim-ayarlari/halkali-yayin.md).

| Kimlik | Seviye | Olay | Açıklama |
|---|---|---|---|
| 2520 | Bilgi | Halka hedeflendi | Ürün sürümü halkanın hedeflerine dağıtıldı; halka sonucu ölçülmeye başladı (karar kaydı: hedefle). |
| 2521 | Bilgi | Halka geçti | Halka geçiş şartlarını sağladı (karar kaydı: geç); sonraki halka açılabilir. |
| 2522 | Bilgi | Halka sürdürüldü | Durdurulan halka ya da acil durdurma onayla sürdürüldü; ilerleme yeniden açıldı (karar kaydı: sürdür). |
| 2523 | Bilgi | Onay istendi | Onay kuyruğuna yeni talep girdi; onaylayan Onaylar sayfasından karar verir. |
| 2524 | Bilgi | Onay verildi | Talep gereken onay sayısına ulaştı; onaylanan işlem uygulanabilir. |
| 2525 | Bilgi | Onay kaydedildi, ikinci onay bekleniyor | Çift onaylı talebe ilk onay verildi; başka bir kişinin onayı gerekiyor. |
| 2526 | Bilgi | Halka koşusu yerini yeni sürüme bıraktı | Doğrulanmış yeni sürüm bu halkaya gidiyor; önceki sürümün koşusu kapandı (karar kaydı: yerini aldı, D11). |
| 2527 | Bilgi | Halka seti oluşturuldu | Yeni halka seti kaydedildi (boş şablon ya da şablondan); ürünlere atanabilir. |
| 2528 | Bilgi | Halka seti güncellendi | Halka setinin halkaları, hedefleri ya da geçiş şartları değiştirildi. |
| 2529 | Bilgi | Pencere oluşturuldu | Adlandırılmış açma / kurulum penceresi oluşturuldu. |
| 2530 | Bilgi | Pencere güncellendi | Adlandırılmış pencerenin kuralları değiştirildi; pencereyi kullanan her yere uygulanır. |
| 2531 | Bilgi | Pencere silindi | Kullanılmayan adlandırılmış pencere silindi. |
| 2532 | Bilgi | Ürünün halka ataması değişti | Ürün halkaya alındı, halkadan çıkarıldı, halka ayarları değişti ya da uygulama silindiği için halka ataması kapatıldı. |
| 2533 | Bilgi | Etki eşikleri değişti | Gönderim öncesi etki eşikleri (genel ya da ürüne özel) kaydedildi; eşikler yalnız sıkılaştırılabilir. |
| 2534 | Bilgi | Uygunluk eşiği aşıldı (onay istenmedi) | Gönderim öncesi etki önizlemesi eşiği aştı ya da etki hesaplanamadı; onay ilkesinde etki onayı kapalı olduğundan gönderim ikinci onaysız sürdü. |
| 2535 | Bilgi | Halka koşusu iptal edildi | Ürün halkadan çıkarıldı ya da "Hedeften kaldır" ile hedeften kaldırıldı (ürünün halka ataması korunur); açık koşusu iptal edildi ve koşuya bağlı bekleyen onay talepleri geri çekildi. Durdurma kapsamındaki dağıtımlar silinmez, kapalı kalır (acil durdurmadan çıkışta da açılmaz; gerekirse konsoldan elle açılır); durdurma kapsamı dışındaki dağıtımlar değişmez. |
| 2536 | Bilgi | Onay talebi geri çekildi | Bekleyen onay talebi talep sahibince ya da sistemce (koşunun yerini yeni sürüm aldı, etki onayı kapatıldı, karar kaydı yazılamadı, ürün halkadan çıkarıldı) geri çekildi; onay beklenen işlem uygulanmadı. |
| 2537 | Bilgi | Cihaz halka hesabından çıkarıldı | Kullanıcı halkadaki cihazları gerekçeyle geçiş hesabından çıkardı. Kurulum sürer, cihaz koleksiyonda / grupta kalır; uyum, CVE ve diğer raporlar değişmez. Cihaz sonuç bildirince hesaba kendiliğinden döner. |
| 2538 | Bilgi | Cihaz halka hesabına döndü | Hesap dışındaki cihazlar halkanın geçiş hesabına döndü: el ile geri alındı ya da el ile çıkarılan cihaz kesin bir sonuç (başarılı, başarısız, uygulanamaz) bildirdi. |
| 4520 | Uyarı | Halka bekliyor | En çok bekleme süresi doldu ama geçiş şartı tutmadı; sonraki halka açılmadı (karar kaydı: beklet). |
| 4521 | Uyarı | Onay reddedildi | Onaylayan talebi gerekçesiyle reddetti; işlem uygulanmadı. |
| 4522 | Uyarı | Onay zaman aşımına uğradı | Talebe süresi içinde karar verilmedi; talep zaman aşımı kararıyla kapandı, işlem uygulanmadı. |
| 4523 | Uyarı | Kural dışı gönderim | Halkalı ürün halka dışı hedefe gerekçe ve çift onayla gönderildi (Ç1; karar kaydı: kural dışı gönderim). |
| 4524 | Uyarı | Halka dışı dağıtım bulundu | Kanalda Easy2Patch'in oluşturmadığı bir dağıtım / atama / onay bulundu (dağıtım defterinde yok); halka bu ürün için atlanıyor (Ç1, 1.M). |
| 4525 | Uyarı | Uygunluk eşiği aşıldı | Gönderim öncesi etki önizlemesi eşiği aştı (sıfırdan kurulum oranı / sayısı ya da hedefte sunucu); gönderim ikinci onaya düştü (UK1, 1.N). |
| 4526 | Uyarı | Halkalı ürün dağıtılmadı | Halkalı ürünün halka hedefi bu koşuda belirlenemedi; ürün hiçbir hedefe dağıtılmadı (halka dışı ya da tüm hedeflere gönderim yok, D4; 1.B). |
| 4527 | Uyarı | Gönderim etki denetimi nedeniyle engellendi | Gönderim öncesi etki denetimi çalışamadı (istek eksik, hedef yok, onaylı plan geçersiz ya da onay / karar kaydı kullanılamıyor); kapalı varsayılanla ürün hiçbir hedefe gönderilmedi (UK1, 1.B-b). |
| 4528 | Uyarı | Halka hariç tutma koleksiyonu hazırlanamadı | Önceki halkaların cihazlarını hariç tutan Easy2Patch yardımcı koleksiyonu SCCM'de oluşturulamadı ya da eşitlenemedi; halka engellenmedi. Ölçümde cihaz yine en erken halkasında sayılır. |
| 4529 | Uyarı | Halka hariç grubu uygulanmadı | Intune halkasının hariç grubu aynı uygulamada dahil atamalı bir gruptu (çoğunlukla önceki halkanın grubu); dışlama o atamayı da iptal edeceği için yazılmadı, mevcut atama korundu. |
| 4530 | Uyarı | Hesap dışı cihaz oranı tavanı aşıldı | İlerleme kipi Otomatik halkada geçiş şartları tuttu ama geçiş hesabı dışındaki cihazların oranı tavanı (%30) aştı; halka kendiliğinden geçmedi, mevcut onay akışına düştü. Onay talebi başına bir kez yazılır. |
| 4531 | Uyarı | Gönderim atlandı — ürün acil durdurmada | Yayın / dağıtım / onay çalışması bu ürünü acil durdurma (genel "tüm dağıtımlar", ürün durdurması ya da halkasız üründe beklenmeyen yayılım durdurması) nedeniyle atladı; hedefe hiçbir şey gönderilmedi. Ürün ve çalışma başına bir kez yazılır. |
| 4532 | Uyarı | Halka koşusu iptal edilemedi | Ürün "Hedeften kaldır" ile hedeften kaldırıldı ya da özel uygulama silindi ama açık halka koşusu iptal edilemedi: koşu aynı anda başka bir işlem tarafından değiştirildi (bir kez yeniden denendi), iptal sırasında hata oluştu, silinen uygulamanın halka ataması kapatılamadı ya da görev dizisi yüzünden korunan nesne varken hangi nesnelerin silindiği okunamadı. Koşu açık kaldı. |
| 4533 | Uyarı | Halka seti okunamadı (halka olayı) | Halka olayı satırı yazılırken ürünün halka seti okunamadı; olay halka sırası bilgisi olmadan yazıldı. |
| 4534 | Uyarı | Halka seti okunamadı (tur satırı) | Tur açıklama satırı yazılırken ürünün halka seti okunamadı; satır halka sırası bilgisi olmadan yazıldı. |
| 4535 | Uyarı | Bekletme kararı okunamadı | Halkanın bekletme kararı okunamadı; tur açıklama satırı bekletme nedeni olmadan yazıldı. |
| 6520 | Hata | Halka durduruldu | Devre kesici açıldı: hata eşiği aşıldı; ilerleme dondu ve halkanın dağıtımı askıya alındı (karar kaydı: durdur, S1). |
| 6521 | Hata | Beklenmeyen yayılım | Gerçek yeni kurulum sayısı gönderimde kaydedilen beklenen etkinin eşiğini aştı; dağıtım askıya alındı (UK3, 1.N). |
| 6522 | Hata | Karar kaydı yazılamadı | Otomasyon kararı karar kaydına yazılamadı; karar kaydı olmadan işlem uygulanmaz. |
| 6523 | Hata | Dağıtım defterine yazılamadı | Kanala dağıtım / atama / onay yazıldı ama dağıtım defterine satır kaydedilemedi (Ç2, 1.M); dış dağıtım tespiti bu dağıtımı Easy2Patch dışı sayabilir. |
| 6524 | Hata | Acil durdurma uygulanmayı bekliyor | Acil durdurma bayrağı etkin, yeni hedefleme durdu; ancak bazı açık koşular aynı anda güncellendiği için henüz durdurulamadı. İlerletme turu (5 dk) her seferinde yeniden uygular. |
| 6525 | Hata | Halkadan çıkarılan ürünün dağıtımı silinmedi | Ürün halkadan çıkarılınca durdurma kapsamındaki dağıtım (askıya alınmış ya da etkin durdurmanın askıya alamadığı) kanaldan silinir. Bu dağıtım silinmedi: deneme sınırına kadar silinemedi, kayıtlı dağıtım kimliği ya da uygulama kaydı yok, SCCM yardımcısının yalnız bu dağıtımı sileceği doğrulanamadı, Intune ataması çıkarma anında kaldırılamadı (Intune yeniden denenmez) ya da aynı dağıtımı başka bir halka koşusu kullanıyor; bir daha denenmez. |
| 6526 | Hata | Halkasız dağıtım askıya alınamadı | Acil durdurma sırasında halkasız ürünün Easy2Patch dağıtımı (SCCM dağıtımı / Intune grup ataması) askıya alınamadı. Yeni gönderim yine durdu; askıya alma her ilerletme turunda deneme sınırına kadar yeniden denenir. Satır başına bir kez yazılır. |
| 6527 | Hata | Intune ataması filtreyle kapatılamadı | Durdurmada Intune ataması silinmeden "hiçbir cihaza uymayan" Easy2Patch filtresiyle kapatılır. Filtre izni yoksa (DeviceManagementConfiguration.ReadWrite.All) ya da filtre okunamadıysa atama eski yol gibi kaldırıldı; kopyası saklıdır ve açılışta geri eklenir. Durdurma yine uygulandı. Neden başına saatte bir kez yazılır. |
| 8520 | Kritik | Acil durdurma | Tüm halkalı koşular tek tuşla durduruldu; yeni hedefleme durdu ve halka dağıtımları askıya alındı (D20). |
| 8521 | Kritik | Genel acil durdurma — tüm dağıtımlar | Acil durdurma "Tüm dağıtımlar" kapsamıyla başlatıldı: halkalı koşular durdu, halkasız ürünlerde yeni yayın ve dağıtım durdu, mevcut dağıtımlar (elle oluşturulanlar ve kaldırma dağıtımları dahil) kapatıldı: SCCM'de devre dışı, Intune'da "hiçbir cihaza uymayan" filtreyle, WSUS onayları "Onaylanmadı"ya alındı (SUP kipinde güncelleştirme grubu dağıtımları devre dışı). Elle başlatılan kaldırma serbest. Durdurma kendiliğinden kalkmaz; "Acil durdurmadan çık" ile kalkar. |
| 8522 | Kritik | Ürün acil durdurması | Tek bir ürün (seçilen kanallarında) acil durduruldu: ürünün halkalı koşuları durdu, yeni sürüm yayını ve dağıtımı durdu, mevcut dağıtımları (elle oluşturulanlar, kaldırma dağıtımları ve güncellemesinin WSUS onayları ya da güncelleştirme grubu dağıtımları dahil) kapatıldı. Diğer ürünler çalışmaya devam eder; elle başlatılan kaldırma serbest. Durdurma "Acil durdurmadan çık" ile kalkar. |
| 8523 | Kritik | Acil durdurmadan çıkıldı | Acil durdurma (tüm halkalar, tüm dağıtımlar ya da tek ürün) tek tıkla, ikinci kişinin onayı olmadan kaldırıldı; neden zorunludur. "Evet" denirse yalnız Easy2Patch'in bu durdurmada kapattıkları yeniden açılır; "Hayır" denirse hepsi kapalı kalır ve yönetici elle açar (ya da sonradan "Kapalı bırakılanları şimdi aç"). Yeni yayın ve gönderim yeniden serbest; bekletilen yeni sürümler normal kurallarla sürer. |

## Artık üretilmeyen olaylar

Aşağıdaki olaylar güncel sürümde üretilmez. Eski Windows Olay Günlüğü, Syslog / SIEM ve günlük dosyası kayıtlarında bu kimliklerle karşılaşabilirsiniz; kimlikler yeniden kullanılmaz.

| Kimlik | Seviye | Olay | Not |
|---|---|---|---|
| 1099 | Bilgi | Katalog bilgi iletisi | eski kayıtlarda görülebilir |
| 1199 | Bilgi | Yayın bilgi iletisi | eski kayıtlarda görülebilir |
| 1299 | Bilgi | Dağıtım bilgi iletisi | eski kayıtlarda görülebilir |
| 1399 | Bilgi | Zamanlama bilgi iletisi | eski kayıtlarda görülebilir |
| 1499 | Bilgi | Kimlik ve oturum bilgi iletisi | eski kayıtlarda görülebilir |
| 1599 | Bilgi | Ayarlar bilgi iletisi | eski kayıtlarda görülebilir |
| 1699 | Bilgi | Bakım bilgi iletisi | eski kayıtlarda görülebilir |
| 1799 | Bilgi | Lisans bilgi iletisi | eski kayıtlarda görülebilir |
| 1899 | Bilgi | Bağlantı bilgi iletisi | eski kayıtlarda görülebilir |
| 1999 | Bilgi | Sertifika bilgi iletisi | eski kayıtlarda görülebilir |
| 2099 | Bilgi | Bildirim bilgi iletisi | eski kayıtlarda görülebilir |
| 2299 | Bilgi | Defender bilgi iletisi | eski kayıtlarda görülebilir |
| 2399 | Bilgi | Özel uygulama bilgi iletisi | eski kayıtlarda görülebilir |
| 2485 | Bilgi | Açılış iletisi | eski kayıtlarda görülebilir |
| 2499 | Bilgi | Sistem bilgi iletisi | eski kayıtlarda görülebilir |
| 3099 | Uyarı | Katalog uyarısı | eski kayıtlarda görülebilir |
| 3199 | Uyarı | Yayın uyarısı | eski kayıtlarda görülebilir |
| 3299 | Uyarı | Dağıtım uyarısı | eski kayıtlarda görülebilir |
| 3399 | Uyarı | Zamanlama uyarısı | eski kayıtlarda görülebilir |
| 3499 | Uyarı | Kimlik ve oturum uyarısı | eski kayıtlarda görülebilir |
| 3599 | Uyarı | Ayarlar uyarısı | eski kayıtlarda görülebilir |
| 3699 | Uyarı | Bakım uyarısı | eski kayıtlarda görülebilir |
| 3799 | Uyarı | Lisans uyarısı | eski kayıtlarda görülebilir |
| 3899 | Uyarı | Bağlantı uyarısı | eski kayıtlarda görülebilir |
| 3999 | Uyarı | Sertifika uyarısı | eski kayıtlarda görülebilir |
| 4099 | Uyarı | Bildirim uyarısı | eski kayıtlarda görülebilir |
| 4299 | Uyarı | Defender uyarısı | eski kayıtlarda görülebilir |
| 4399 | Uyarı | Özel uygulama uyarısı | eski kayıtlarda görülebilir |
| 4485 | Uyarı | Açılış uyarısı | eski kayıtlarda görülebilir |
| 4499 | Uyarı | Sistem uyarısı | eski kayıtlarda görülebilir |
| 5099 | Hata | Katalog hatası | eski kayıtlarda görülebilir |
| 5199 | Hata | Yayın hatası | eski kayıtlarda görülebilir |
| 5299 | Hata | Dağıtım hatası | eski kayıtlarda görülebilir |
| 5399 | Hata | Zamanlama hatası | eski kayıtlarda görülebilir |
| 5499 | Hata | Kimlik ve oturum hatası | eski kayıtlarda görülebilir |
| 5599 | Hata | Ayarlar hatası | eski kayıtlarda görülebilir |
| 5671 | Hata | WSUS imza sertifikası işlemi başarısız | eski kayıtlarda görülebilir |
| 5699 | Hata | Bakım hatası | eski kayıtlarda görülebilir |
| 5799 | Hata | Lisans hatası | eski kayıtlarda görülebilir |
| 5899 | Hata | Bağlantı hatası | eski kayıtlarda görülebilir |
| 5999 | Hata | Sertifika hatası | eski kayıtlarda görülebilir |
| 6099 | Hata | Bildirim hatası | eski kayıtlarda görülebilir |
| 6299 | Hata | Defender hatası | eski kayıtlarda görülebilir |
| 6399 | Hata | Özel uygulama hatası | eski kayıtlarda görülebilir |
| 6485 | Hata | Açılış hatası | eski kayıtlarda görülebilir |
| 6499 | Hata | Sistem hatası | eski kayıtlarda görülebilir |
| 8450 | Kritik | Açılış kritik hatası | eski kayıtlarda görülebilir |
