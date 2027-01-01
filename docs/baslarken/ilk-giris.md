# İlk giriş

[English](../../docs-en/baslarken/ilk-giris.md)

Easy2Patch'e tarayıcıdan, kurulumda tanımlanan adresle erişilir (ör. `https://e2p.sirket.local`). Oturum açmadan hiçbir sayfa görüntülenmez; tüm girişler kayıt altına alınır.

## Giriş ekranı

**Oturum aç** ekranında şu alanlar bulunur:

![Easy2Patch giriş ekranı](../.gitbook/assets/giris.png)

| Alan | Açıklama |
|---|---|
| **Kullanıcı adı** / **Parola** | Tüm hesaplar için tek alan; hesap türü ya da etki alanı seçilmez. Kabul edilen biçimler aşağıdaki tabloda. |
| **Doğrulama kodu (görseldeki karakterler)** | Captcha açıksa görünür. Büyük/küçük harf ayrımı yoktur; **Yeni görsel** ile yeni kod istenir. |
| **Bu cihazda beni hatırla** | İşaretliyse oturum bu tarayıcıda 30 gün boyunca hatırlanır. Ortak kullanılan bilgisayarlarda işareti kaldırın. |
| **Microsoft Entra ID ile devam et** | Yalnızca **Ayarlar › Genel Ayarlar › Kimlik (LDAP / Entra ID)** sayfasında Entra ID kaydı yapılandırıldıysa görünür; kurum hesabınızla Microsoft giriş sayfası üzerinden oturum açarsınız. Kayıt yoksa düğme ekranda yer almaz. |

### Kullanıcı adı biçimleri

Easy2Patch giriş türünü yalnızca yazdığınız kullanıcı adından anlar. Easy2Patch'te tek etki alanı tanımlanabilir; `root` dışındaki her ad bu etki alanında doğrulanır:

| Yazdığınız | Hesap | Açıklama |
|---|---|---|
| `root` | Yerel | Yerleşik yerel yönetici hesabı. Easy2Patch'teki tek yerel hesaptır; başka yerel kullanıcı oluşturulmaz. Etki alanında `root` adlı bir hesap olsa bile `root` her zaman yerel hesap olarak doğrulanır. |
| `ETKİALANI\kullanıcı` | Etki alanı | Etki alanının kısa adı (NetBIOS, ör. `CORP\ayse`) ya da tam adı (ör. `corp.local\ayse`). Başka bir ad yazılırsa giriş hatalı parola gibi reddedilir. |
| `kullanici@alanadi.com` | Etki alanı | Kullanıcının oturum açma adı (UPN). Sonek etki alanının adından farklı olabilir; her zaman tanımlı etki alanında doğrulanır. |
| `kullanıcı` | Etki alanı | Tanımlı etki alanında doğrulanır. |

`ETKİALANI\root` ve `root@alanadi.com` etki alanı hesabı sayılır. Hangi biçimle girerseniz girin aynı kişi aynı Easy2Patch kullanıcısıdır: rolleriniz, iki adımlı doğrulama kaydınız ve oturumlarınız değişmez.

Etki alanı henüz tanımlanmadıysa yalnızca `root` ile giriş yapılabilir; başka bir ad yazıldığında "Etki alanı tanımlanana kadar yalnızca root hesabıyla giriş yapılabilir" iletisi görünür.

### Yerleşik yerel hesap

Kurulumla birlikte dizin bağlantısından bağımsız bir yerel yönetici hesabı gelir: kullanıcı adı **root**. Parolasını kurulum sırasında [kurulum sihirbazında](../kurulum/kurulum-sihirbazi.md) siz belirlersiniz.

1. **Kullanıcı adı** alanına `root`, **Parola** alanına sihirbazda belirlediğiniz parolayı yazın ve **Giriş yap**'a tıklayın.
2. Easy2Patch parolanın değiştirilmesini isterse **Parola değiştir** sayfası açılır. Bu sayfada **Mevcut parola**, **Yeni parola** ve **Yeni parola (tekrar)** alanlarını doldurun. Yeni parola en az 8 karakter olmalı ve mevcut paroladan farklı olmalıdır. **Parolayı değiştir**'e tıklayın.

> [!WARNING]
> Yerel hesap, dizin bağlantısı çalışmadığında da giriş yapabilmenizi sağlar. Parolasını güvenli bir yerde saklayın. Parolayı daha sonra **Ayarlar › Genel Ayarlar › Giriş (Captcha / 2FA)** sayfasındaki **Yerel hesap** kartından değiştirebilirsiniz.

### Etki alanı hesabı ve Entra ID

Etki alanı veya Entra ID hesabıyla giriş için önce yöneticinin:

1. **Ayarlar › Genel Ayarlar › Kimlik (LDAP / Entra ID)** sayfasında dizin bağlantısını tanımlaması ([Kimlik](../ayarlar/genel-ayarlar/kimlik.md)),
2. **Ayarlar › Yönetim › Roller** sayfasında kullanıcıyı veya üyesi olduğu grubu bir role eklemesi ([Roller](../ayarlar/yonetim/roller.md)) gerekir.

Kimliği doğrulanan ama hiçbir role üye olmayan kullanıcı "Hesabınız doğrulandı ancak Easy2Patch'te tanımlı bir rolünüz yok; erişim için yöneticinize başvurun" uyarısını görür.

## İki adımlı doğrulama (2FA)

**Ayarlar › Genel Ayarlar › Giriş (Captcha / 2FA)** sayfasında **Girişte 2FA kullan** açıksa, parolanın ardından bir kimlik doğrulayıcı uygulamasındaki (ör. Microsoft Authenticator) 6 haneli kod istenir.

### İlk kurulum

1. Parolanızla giriş yaptıktan sonra **Kimlik doğrulayıcıyı kurun** ekranı açılır.
2. Ekrandaki QR kodu kimlik doğrulayıcı uygulamanızla tarayın. QR kod yerine **QR kodu oluşturulamadı** uyarısı çıkarsa sayfayı yenileyip yeniden giriş yapın. Sorun sürerse yöneticinize başvurun.
3. Uygulamanın ürettiği 6 haneli kodu **Doğrulama kodu** alanına yazıp **Doğrula**'ya tıklayın.
4. **Kurtarma kodları** gösterilir: kimlik doğrulayıcınıza erişemediğinizde kullanabileceğiniz 10 adet tek kullanımlık koddur. Kodlar **yalnızca bu ekranda** gösterilir. **Kopyala** veya **Metin dosyası olarak indir** ile saklayın, **Kodları güvenli bir yere kaydettim** kutusunu işaretleyip **Kaydettim, devam et**'e tıklayın.

### Sonraki girişler

* Parolanın ardından kimlik doğrulayıcıdaki kodu girin.
* **Bu cihaza 30 gün güven** işaretlenirse aynı tarayıcıda 30 gün boyunca kod sorulmaz. Ayrıntılar aşağıda ([Bu cihaza 30 gün güven](#bu-cihaza-30-gün-güven)).
* Kimlik doğrulayıcınıza erişemiyorsanız **Kurtarma kodu kullan** bağlantısıyla kurtarma kodlarınızdan birini girin. Her kod yalnızca bir kez kullanılır; girişten sonra kaç kod kaldığı gösterilir.
* Kurtarma kodunuz da yoksa yöneticiniz **Ayarlar › Yönetim › Kullanıcılar ve 2FA** sayfasından iki adımlı doğrulama kaydınızı sıfırlayabilir; bir sonraki girişte kurulum yeniden istenir.

Entra ID ile giriş yapan bir kullanıcının Entra ID oturumunda çok faktörlü doğrulama uygulanmamışsa Easy2Patch kendi iki adımlı doğrulamasını ister.

### Bu cihaza 30 gün güven

Doğrulama kodunu girerken **Bu cihaza 30 gün güven** kutusunu işaretlerseniz, o tarayıcıdan yapacağınız sonraki girişlerde 30 gün boyunca yalnız kullanıcı adı ve parola istenir.

* Güven yalnız kodu girdiğiniz **tarayıcı ve hesap** içindir. Başka bir tarayıcıda, gizli pencerede ya da başka bir bilgisayarda kod yine sorulur.
* Parola, hesap kilidi ve rol denetimi aynen uygulanır. Güven yalnız 6 haneli kod adımını atlar.
* Süre, kutuyu işaretlediğiniz günden başlar. Girişlerle uzamaz; 30 gün dolunca kod bir kez daha sorulur.
* Kurtarma koduyla yapılan girişte cihaza güven verilmez (**Bu cihaza 30 gün güven** kutusu bu kipte görünmez).
* Aynı tarayıcıda birden çok hesap (ör. kendi hesabınız ve `root`) en çok 5 hesaba kadar ayrı ayrı güvenilir olabilir.
* Ortak kullanılan bilgisayarlarda kutuyu işaretlemeyin.

Güven şu durumlarda hemen sona erer ve sonraki girişte kod yeniden sorulur:

* Yönetici **Ayarlar › Yönetim › Kullanıcılar ve 2FA** sayfasında **2FA sıfırla** ya da **Oturumları sonlandır** işlemini yaptığında,
* Yerel hesabın parolası değiştiğinde (güvenilen tüm cihazlar için güven sona erer),
* Tarayıcının çerezlerini sildiğinizde.

Güvenle yapılan her giriş **Kayıtlar › Etkinlik** sekmesine "2FA sorulmadı: güvenilen cihazdan giriş" olarak yazılır. Güvenin verilmesi de ayrıca kaydedilir.

> [!NOTE]
> **Gereksinim:** Tarayıcı Easy2Patch adresi için çerezlere izin vermelidir. Güven bilgisi betiklerin okuyamadığı, yalnız giriş adresine gönderilen bir çerezde tutulur. Easy2Patch HTTPS ile açılıyorsa (doğrudan ya da ters vekil HTTPS bildiriyorsa) çerez yalnız HTTPS bağlantısında gönderilir. Sunucuda yalnız çerezin özeti saklanır.
>
> **Ters vekil (TLS'yi vekilde sonlandıran kurulum):** Vekil, tarayıcının HTTPS kullandığını `X-Forwarded-Proto: https` (ya da `Forwarded: proto=https`) başlığıyla bildirmelidir; IIS ARR'nin `X-ARR-SSL` ve `Front-End-Https: on` başlıkları da tanınır. Başlık gelmezse güven yine çalışır, ancak çerez "yalnız HTTPS" işaretsiz yazılır. Bağlantı doğrudan `http://` ise ya da vekil `http` bildiriyorsa çerez işaretsiz yazılır; aksi halde tarayıcı çerezi kabul etmez.

### Kurtarma kodlarını yenileme

**Parola değiştir** sayfası (Easy2Patch adresinin sonuna `/change-password` ekleyerek açılır) kimlik doğrulayıcısı kurulu hesaplar için **İki adımlı doğrulama kurtarma kodları** kartını da gösterir. Kart kaç kodun kullanılabilir olduğunu gösterir; kodlarınız azaldığında (2 veya daha az) uyarı çıkar. **Yeni kodlar üret**'e tıklayın; yeni kodlar yalnız bir kez gösterilir ve öncekilerin tümü geçersiz olur.

## Giriş sırasında görülebilecek iletiler

| İleti | Anlamı ve yapılacak işlem |
|---|---|
| Kullanıcı adı veya parola hatalı | Bilgileri kontrol edin. İletinin yanında kalan deneme hakkı gösterilir. |
| Çok fazla başarısız deneme. Hesap N dakika kilitlendi. | Hatalı deneme sınırı aşıldı. Süre dolunca yeniden deneyin ya da yöneticiniz **Kullanıcılar ve 2FA** sayfasından kilidi açsın. Deneme sayısı ve kilit süresi **Ayarlar › Genel Ayarlar › Genel** sayfasındadır. |
| Görseldeki kod hatalı; yeni görsel üretildi | Captcha yanlış girildi; yeni görseldeki kodu yazın. |
| Doğrulama süresi doldu; yeniden giriş yapın | İki adımlı doğrulama adımı zaman aşımına uğradı; giriş ekranından baştan başlayın. |
| Doğrulama kodu hatalı | Kimlik doğrulayıcıdaki güncel kodu girin; telefonunuzun saatinin doğru olduğundan emin olun. |
| Sunucuya ulaşılamıyor; giriş seçenekleri yüklenemedi | Easy2Patch web uygulaması yanıt vermiyor. [Sorun giderme](../sorun-giderme/README.md) bölümüne bakın. |
| Entra ID ile giriş yapılandırılmamış | Entra ID kaydı tanımlı değil ya da silinmiş. |
| Etki alanı tanımlanana kadar yalnızca root hesabıyla giriş yapılabilir | Henüz etki alanı tanımlanmadı. `root` ile girip **Kimlik** sayfasında etki alanını ekleyin. |

Oturumu kapatmak için sol menünün altındaki **Oturumu kapat** simgesine tıklayın.
