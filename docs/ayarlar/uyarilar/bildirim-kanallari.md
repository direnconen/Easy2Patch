# Bildirim kanalları

[English](../../../docs-en/ayarlar/uyarilar/bildirim-kanallari.md)

**Ayarlar › Uyarılar › Bildirim Kanalları** sayfası, uyarı kurallarının ve zamanlanmış raporların kullandığı e-posta sunucularını, Teams web kancalarını ve alıcı listelerini tanımlar; gönderilen iletilerin akıbetini de **Teslim geçmişi** bölümünde gösterir. Sayfa dört bölümden oluşur.

![Bildirim kanalları sayfası](../../.gitbook/assets/ayarlar-bildirim-kanallari.png)

## E-posta sunucuları

**E-posta sunucusu ekle** ile yeni bir giden e-posta sunucusu tanımlayın. Önce **Teslim yöntemi**ni seçin; formdaki alanlar seçilen yönteme göre değişir.

| Teslim yöntemi | Ne zaman kullanılır |
|---|---|
| **SMTP sunucusu (kullanıcı adı ve parola)** | Kurum içi SMTP / Exchange sunucuları ve kullanıcı adı ile parola kabul eden sağlayıcılar. Oturum açılmayan iç aktarma (relay) sunucuları da bu yöntemle, **Kullanıcı adı** boş bırakılarak tanımlanır. |
| **Microsoft 365 – uygulama kaydıyla SMTP** | Parola yerine uygulama kaydıyla `smtp.office365.com` üzerinden gönderir. Uygulama kaydının `SMTP.SendAsApp` iznine sahip olması gerekir. |
| **Microsoft 365 – Microsoft Graph (önerilen)** | Uygulama kaydıyla Microsoft Graph üzerinden gönderir; SMTP bağlantısı gerekmez. Uygulama kaydının `Mail.Send` uygulama iznine sahip olması gerekir. SMTP kimlik doğrulamasının kapalı olduğu kiracılarda da çalışır. |

> [!NOTE]
> Microsoft 365 kullanıyorsanız **Microsoft 365 – Microsoft Graph (önerilen)** yöntemini seçin. Microsoft, SMTP'de kullanıcı adı ve parolayla oturum açmayı (temel kimlik doğrulama) kullanımdan kaldırmaktadır; yeni kurulumlarda Microsoft Graph ya da uygulama kaydıyla SMTP kullanın. Microsoft 365 tarafında yapılacak ayarlar: [Microsoft 365 ve Teams ayarları](microsoft-365-ve-teams.md).

### Alanlar

| Alan | Yöntem | Açıklama |
|---|---|---|
| **Ad** | Tümü | Listede, uyarı kurallarında ve teslim geçmişinde görünen ad (ör. "Varsayılan SMTP"). Zorunlu. |
| **Sunucu adı** | SMTP, Microsoft 365 SMTP | Giden e-posta sunucusunun adı veya IP adresi (ör. `smtp.corp.local`). Microsoft 365 için `smtp.office365.com`. Zorunlu. |
| **Port** | SMTP, Microsoft 365 SMTP | Varsayılan 587. **Bağlantı güvenliği** değişince port da buna göre değişir (587, 465 ya da 25); gerekirse elle değiştirin. |
| **Bağlantı güvenliği** | SMTP, Microsoft 365 SMTP | **STARTTLS (port 587)**, **SSL/TLS (port 465)** veya **Şifresiz** (aşağıya bakın). |
| **Kullanıcı adı** / **Parola** | SMTP | Sunucu oturum açma istiyorsa hesap bilgileri; istemiyorsa boş bırakın. Parola şifreli saklanır; düzenlerken boş bırakırsanız kayıtlı parola korunur. |
| **Posta kutusu** | Microsoft 365 SMTP | Uygulama kaydının adına oturum açacağı posta kutusu (ör. `easy2patch@contoso.com`). Zorunlu. |
| **Tenant ID** / **Client ID** | Microsoft 365 SMTP, Microsoft Graph | Microsoft 365 kuruluşunuzun dizin (kiracı) kimliği ve uygulama kaydının kimliği; uygulama kaydının **Genel bakış** sayfasında görünür. Zorunlu. |
| **Client secret** | Microsoft 365 SMTP, Microsoft Graph | Uygulama kaydında oluşturduğunuz istemci gizli anahtarının değeri (kimliği değil). Şifreli saklanır; düzenlerken boş bırakırsanız kayıtlı değer korunur. Süresi dolmadan yenileyin. |
| **Gönderen adresi** | SMTP, Microsoft 365 SMTP | E-postaların gönderen adresi (From). Sunucu bu adresten gönderime izin vermelidir; Microsoft 365'te oturum açan posta kutusunun adresi ya da o hesabın **Farklı Gönder** (Send As) izni olan bir adres olmalıdır. Zorunlu. |
| **Gönderen posta kutusu** | Microsoft Graph | İletilerin gönderileceği Microsoft 365 posta kutusu (From). Uygulama kaydının bu posta kutusundan gönderme izni olmalıdır. Zorunlu. |
| **Gönderen adı** | Tümü | Alıcının gördüğü gönderen adı (ör. "Easy2Patch"). |
| **Varsayılan** | Tümü | Uyarı kuralları ve zamanlanmış raporlar başka sunucu seçilmediğinde e-postaları bu sunucuyla gönderir. |

### Bağlantı güvenliği

| Seçenek | Açıklama |
|---|---|
| **STARTTLS (port 587)** | Bağlantı açıldıktan sonra, oturum açmadan önce şifrelemeye geçilir. Microsoft 365 ve çoğu sağlayıcı için doğru seçimdir. |
| **SSL/TLS (port 465)** | Bağlantı baştan şifrelidir. |
| **Şifresiz** | Yalnız oturum açılmayan kurum içi aktarma sunucuları içindir (genellikle port 25). Kullanıcı adı girilmişse form uyarır: "Çoğu sağlayıcı şifresiz bağlantıda oturum açmayı reddeder. STARTTLS ya da SSL/TLS seçin." |

Port ile bağlantı güvenliği uyumlu olmalıdır: 587 ile **SSL/TLS** ya da 465 ile **STARTTLS** seçilirse şifreli bağlantı kurulamaz.

### Liste

Listede **Ad**, **Yöntem** (**SMTP**, **Microsoft 365 SMTP**, **Microsoft Graph**), **Sunucu adı**, **Güvenlik**, **Gönderen adresi** ve **Varsayılan** sütunları bulunur. Satırdaki işlemler: **Test e-postası gönder**, **Düzenle**, **Sil**; varsayılan olmayan sunucularda **Varsayılan yap**.

## Test ve tanılama

Bir e-posta sunucusunu iki yerden sınayabilirsiniz:

* **Form içinde:** **Alıcı adresi**ni yazıp **Test e-postası gönder**'e tıklayın. Test, kaydetmeden önce de formdaki değerlerle yapılır; ayarı kaydetmeden deneyebilirsiniz.
* **Listede:** satırdaki **Test e-postası gönder** simgesi kayıtlı ayarlarla test eder.

Teams web kancaları da aynı şekilde, formdaki ve satırdaki **Test iletisi gönder** ile sınanır.

Test sonucu şu bölümlerden oluşur:

* **Sonuç:** **Test başarılı** ya da **Test başarısız**, sunucunun yanıtı (ör. `535 5.7.139 Authentication unsuccessful, SmtpClientAuthentication is disabled for the Tenant.`) ve testin süresi.
* **Ne yapmalı:** bilinen hatalarda sorunun adı ve yapılacak iş (ör. **SMTP AUTH kapalı** — posta kutusu için Authenticated SMTP'yi açın ya da teslim yöntemini "Microsoft 365 – Microsoft Graph" yapın). Başlıkların listesi ve çözümleri: [Bildirim gönderilemiyor](../../sorun-giderme/bildirim-gonderilemiyor.md).
* **Adımlar:** her adımın durumu (**Başarılı**, **Uyarı**, **Başarısız**, **Bilgi**) ve süresi. Hatanın hangi adımda oluştuğu buradan anlaşılır.
* **Sunucuyla yazışma:** açılır bölüm; Easy2Patch ile sunucu arasındaki komutlar ve yanıtlar satır satır (`C:` Easy2Patch'in gönderdiği, `S:` sunucunun yanıtı).

| Adım | Ne denetlenir |
|---|---|
| **Ayarların denetimi** | Zorunlu alanlar ve seçilen yöntem. |
| **Microsoft 365 oturum açma** | Microsoft 365 yöntemlerinde uygulama kaydıyla erişim belirteci alınması. |
| **Sunucuya bağlanma** | Sunucuya ağ bağlantısı (ad çözümleme ve port). |
| **Şifreli bağlantı** | Şifreleme ve sunucu sertifikası. **Şifresiz** seçildiyse yapılmaz. |
| **Sunucu yetenekleri** | Sunucunun sunduğu oturum açma yöntemleri (ör. `AUTH LOGIN PLAIN XOAUTH2`). |
| **Oturum açma** | Kullanıcı adı ve parola ya da belirteçle oturum açma. Kullanıcı adı boşsa yapılmaz. |
| **İletiyi gönderme** | İletinin sunucuya teslimi. |
| **Bağlantıyı kapatma** | Oturumun düzgün kapatılması. |
| **İsteği gönderme** / **Sunucu yanıtı** | Teams testinde kartın gönderilmesi ve Teams'in yanıtı (ör. `HTTP 202 Accepted`). |

Sunucuyla yazışmada parolalar, kullanıcı adları, gizli anahtarlar ve erişim belirteçleri `********` olarak gizlenir; ileti içeriği yalnız boyutuyla gösterilir. Destek talebi açarken bu bölümü kopyalayabilirsiniz. Örnek:

```
C: AUTH LOGIN
S: 334 Username:
C: ********
S: 334 Password:
C: ********
S: 535 5.7.139 Authentication unsuccessful, SmtpClientAuthentication is disabled for the Tenant.
```

## Teams web kancaları

Microsoft, Teams'teki Office 365 bağlayıcılarını (gelen web kancası) kullanımdan kaldırdı. Bildirim almak istediğiniz kanal için Teams **İş akışları** ile bir adres oluşturun: Teams'te kanalı açın, **•••** → **İş akışları** → **Web kancası isteği alındığında bir kanala gönder** seçeneğini seçin, adımları tamamlayın ve sonda gösterilen adresi kopyalayın. Ayrıntı: [Microsoft 365 ve Teams ayarları](microsoft-365-ve-teams.md).

Ardından **Teams ekle**'ye tıklayın:

| Alan | Açıklama |
|---|---|
| **Ad** | Listede, alıcılarda, uyarı kurallarında ve teslim geçmişinde görünen ad (ör. "BT Operasyon kanalı"). Zorunlu. |
| **Web kancası adresi** | Teams'te oluşturulan adres (`https://` ile başlar). Adres gizli tutulur; kayıtlıyken maskeli görünür, düzenlerken boş bırakırsanız kayıtlı adres korunur. |
| **Varsayılan** | Alıcı listesine bağlı kanal yoksa bildirimler bu kanala gönderilir. |

Adresi yapıştırdığınızda türü hemen gösterilir:

* **Teams iş akışı adresi** — adres doğru; bildirimler Adaptive Card olarak gönderilir.
* "Eski bağlayıcı adresi. Microsoft bunları kullanımdan kaldırıyor, iletiler ulaşmayabilir; bunun yerine bir iş akışı adresi oluşturun." — adres bir Office 365 bağlayıcısına ait. Easy2Patch bu adrese bağlayıcının kart biçimiyle göndermeyi sürdürür, ancak bağlayıcı kapatıldığında bildirimler durur. Kanal için bir iş akışı adresi oluşturup değiştirin.
* "Bu bir Microsoft Teams ya da Power Automate adresi değil." — adres kaydedilemez.

Listede **Ad**, **Tür** (**İş akışı**, **Eski bağlayıcı** ya da **Diğer adres**), maskeli **Web kancası adresi** ve **Varsayılan** sütunları bulunur. Satırdaki işlemler: **Test iletisi gönder**, **Düzenle**, **Sil**. Varsayılan kanalı değiştirmek için kanalı düzenleyip **Varsayılan** anahtarını açın.

## Alıcılar

Alıcı listeleri, uyarı kurallarında ve rapor zamanlamalarında tek adla seçilen kişi ve kanal gruplarıdır. **Yeni alıcı** ile ekleyin:

| Alan | Açıklama |
|---|---|
| **Ad** | Alıcı listesinin adı (ör. "BT Operasyon"). Zorunlu. |
| **E-posta adresleri** | Bu listeye gönderilecek adresler. Yazıp Enter'a basın; virgül, noktalı virgül veya boşlukla da ayırabilirsiniz. |
| **Teams kanalları** | Bu listeye bildirim gönderilecek Teams kanalları (yukarıda tanımlananlardan). |

Bir alıcı listesinde e-posta adresi ya da Teams kanalından **en az biri** bulunmalıdır.

## Teslim geçmişi

Uyarıların, raporların ve testlerin her e-posta ve Teams iletisi önce sıraya alınır, sonra gönderilir. **Teslim geçmişi** bölümü bu iletileri teslim durumlarıyla gösterir. Gönderilemeyen bir ileti hemen düşmez: Easy2Patch onu artan bekleme aralıklarıyla otomatik olarak yeniden dener.

| Durum | Anlamı |
|---|---|
| **Bekliyor** | İleti gönderilmeyi ya da yeniden denenmeyi bekliyor; zamanı **Sonraki deneme** sütunundadır. |
| **Gönderiliyor** | İleti şu anda gönderiliyor. |
| **Gönderildi** | E-posta sunucusu ya da Teams iletiyi kabul etti. |
| **Başarısız** | Tüm denemeler başarısız oldu; ileti artık otomatik olarak denenmez. |
| **İptal edildi** | İleti gönderilmeden iptal edildi. |

Bölümün üstündeki **Bekliyor**, **Gönderiliyor**, **Gönderildi** ve **Başarısız** sayılarına tıklayarak listeyi o duruma süzebilirsiniz; **Durum** seçimi (**Tüm durumlar** ya da bir durum) da aynı işi yapar. **Yenile** listeyi günceller.

| Sütun | Açıklama |
|---|---|
| **Oluşturulma** | İletinin sıraya alındığı zaman. |
| **Kanal** | **E-posta** ya da **Teams**. |
| **Kaynak** | **Uyarı** (uyarı kuralının anında bildirimi), **Uyarı özeti** (saatlik ya da günlük özet), **Üst düzeye iletme** (onaylanmayan bildirimin ikinci alıcı grubuna gönderimi), **Sistem bildirimi** (olay ve olay ayrıntısına göre tanımlanmış uyarıların bildirimi), **Rapor** (zamanlanmış rapor) veya **Test**. |
| **Sunucu / kanal** | İletiyi gönderen e-posta sunucusu ya da Teams kanalı. |
| **Alıcı** | E-posta adresi ya da alıcı listesi. |
| **Konu** | E-posta konusu ya da Teams kartının başlığı. |
| **Durum** | Yukarıdaki durumlardan biri. **Başarısız** iletilerde **Yeniden dene** düğmesi bulunur. |
| **Deneme** | Kaçıncı denemede olunduğu ve en çok kaç deneme yapılacağı (ör. 2/6). |
| **Sonraki deneme** | Bekleyen iletinin bir sonraki deneme zamanı. |
| **Son hata** | Son denemede sunucudan ya da Teams'ten gelen yanıt; altında **Ne yapmalı** başlığı (ör. **SMTP AUTH kapalı**). |

Sorunu giderdikten sonra (ör. sunucu ayarını düzelttikten ya da Teams adresini yeniledikten sonra) **Başarısız** iletilerde **Yeniden dene**'ye tıklayın; "İleti yeniden gönderilecek" iletisi görünür ve ileti **Bekliyor** durumuna geçer.

## Bildirim bağlantıları hangi adresle gider

Gönderilen iletilerdeki **aç** bağlantıları aynı site adresini kullanır: haftalık özet, uyarı kuralı bildirimleri ve Teams'teki **Easy2Patch'te aç** düğmesi, zamanlanmış raporlardaki rapor ve ek dosya indirme bağlantıları, rapor dışa aktarma e-postası ve Teams sınama kartı. Bu adres, Easy2Patch'in çalıştığı sitenin IIS'teki adıdır; alıcı bağlantıya tıkladığında tarayıcı bu adrese gider.

Uygulama başlarken sitenin IIS bağlamalarını okur ve adresi şu sırayla seçer:

1. **Kurulumun yazdığı site adresi, bilerek verilmiş bir adsa.** Kurulumun uygulama yapılandırmasına yazdığı site adresi sunucunun kendi adı değilse (ör. ters vekil ya da takma ad: `https://patch.kurum.com`) bu adres kullanılır; Entra girişi de bu adrese döner.
2. **IIS'te adı verilmiş bağlama.** Sitenin bağlamalarından biri ana bilgisayar adı taşıyorsa bu ad kullanılır (ör. `https://e2p.kurum.local`). Birden çok adlı bağlama varsa **https** olanlar ve noktalı tam adı olanlar tercih edilir. Sunucunun kısa adı (ör. `e2psrv01`) taşıyan bir bağlama ad sayılmaz.
3. **Kurulumun yazdığı adres, sunucunun kendi adıysa.** Adlı bağlama yoksa bu adres kullanılır; sunucunun kısa adı yazılmışsa tam adı kullanılır.
4. **Sunucunun tam adı.** Hiçbiri yoksa sunucunun tam adı kullanılır (ör. `https://e2psrv01.kurum.local`). Sunucunun kısa adı hiçbir durumda kullanılmaz.

Bu adres için Easy2Patch'te ayrı bir ekran ayarı yoktur; IIS bağlaması ve kurulumun yazdığı değer belirler. Kurulumun yazdığı değer değişirse uygulama yeni değeri yeniden başlatmadan kullanır.

### Bağlantılar açılmıyorsa

Son sıraya (sunucunun tam adına) düşüldüğünde bağlantılar, sertifika bu adı kapsamıyorsa "bağlantı sıfırlandı" ya da sertifika adı uyuşmazlığı hatasıyla açılmaz. En iyi çözüm, sitenin **https** bağlamasına sertifikanın kapsadığı bir ana bilgisayar adı vermektir. Bu adın şu koşulları sağlaması gerekir:

* **Sertifika:** Sertifika bu adı kapsamalı (ör. `e2p.kurum.local` için ya da bu adı içeren bir sertifika).
* **Ad çözümleme:** Kullanıcıların bilgisayarları bu adı sunucuya çözümleyebilmeli (iç DNS kaydı).

IIS Yöneticisi'nde yapılacaklar:

1. Siteyi seçin ve **Bağlamalar**'a tıklayın.
2. **https** bağlamasını seçip **Düzenle**'ye tıklayın.
3. **Ana bilgisayar adı** alanına adı yazın (ör. `e2p.kurum.local`) ve **Tamam**'a tıklayın.
4. Uygulama havuzunu yeniden başlatın. Adres yalnız uygulama başlarken okunduğu için yeniden başlatma gerekir.

### Açılışta yazılan kayıt

Uygulama her açılışta seçtiği adresi ve kaynağını (IIS bağlaması, kurulum adresi ya da sunucu adı) olay **2086** ile uygulama günlüğüne yazar. Sunucunun tam adına düşüldüğünde bunun yerine **4082** uyarısı yazılır: sitenin IIS bağlamalarında ad olmadığını ve bağlantıların sunucu adıyla gittiğini belirtir. Bu uyarıyı görürseniz yukarıdaki adımları uygulayın.

### Bu değişiklikten etkilenmeyenler

* Daha önce gönderilmiş e-postalardaki bağlantılar değişmez; yeni adres yalnız bundan sonra gönderilen iletilerde kullanılır.
* Microsoft Entra ile girişteki dönüş adresi bu seçimden etkilenmez.

Sorun devam ederse destek ekibine (support@easy2patch.com) hangi bağlantı adresinin göründüğünü ve günlükteki uyarının metnini iletin.

## İpuçları

* Kural ve raporların bir kişiye bağlı kalmaması için kişisel adresler yerine ekip posta kutularını ve dağıtım listelerini kullanın.
* E-posta sunucunuz yalnız belirli sunuculardan aktarıma izin veriyorsa Easy2Patch sunucusunun IP adresini SMTP sunucusunda izinli listeye ekletin.
* Bir değişiklikten sonra önce form içindeki test ile deneyin, sonra kaydedin; test sonucundaki **Sunucuyla yazışma** bölümü sorunun nerede olduğunu gösterir.
* Parolalar, client secret değerleri ve web kancası adresleri ayar dışa aktarma dosyasına yalnız **Gizli bilgileri dahil et** seçildiğinde yazılır.
