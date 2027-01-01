# Kimlik (LDAP / Entra ID)

[English](../../../docs-en/ayarlar/genel-ayarlar/kimlik.md)

**Ayarlar › Genel Ayarlar › Kimlik (LDAP / Entra ID)** sayfası, kullanıcıların etki alanı veya Entra ID hesaplarıyla giriş yapabilmesi ve rollere kullanıcı / grup eklenebilmesi için dizin bağlantılarını tanımlar.

![Kimlik sayfası, dizin bağlantıları](../../.gitbook/assets/ayarlar-kimlik.png)

## Dizin bağlantıları listesi

Sayfadaki **Dizin bağlantıları** listesi her bağlantıyı bir satırda gösterir:

| Sütun | Anlamı |
|---|---|
| **Tür** | **Active Directory** veya **Entra ID**. |
| **Ad** | Etki alanı adı veya Entra ID kaydının görünen adı. |
| **Ayrıntı** | NetBIOS adı ve port ya da Tenant ID. |
| **Hesap** | Dizin aramalarında kullanılan servis hesabı ya da Client ID. |
| **Durum** | Active Directory için **Güvenli** (TLS) / **Güvensiz**; Entra ID için **Yapılandırıldı** / **Gizli anahtar eksik**. |

Satırdaki simgeler: **Bilgi** (ayrıntılar), **Sına** (bağlantıyı dener), **Düzenle**, **Sil**.

Her türden **yalnızca bir** dizin bağlantısı tanımlanabilir: bir etki alanı ve bir Entra ID kaydı. Bir bağlantı varken o türün ekleme düğmesi görünmez. Önceki sürümlerden yükseltilen kurulumlarda birden fazla etki alanı varsa hepsi listelenir ve girişte kullanılmaya devam eder; "Her türden yalnızca bir dizin bağlantısı tanımlanabilir…" uyarısı görünür, fazla olanları silebilirsiniz.

## Active Directory etki alanı ekleme

1. **Etki alanı ekle**'ye tıklayın.
2. **LDAP etki alanı** penceresini doldurun:

| Alan | Varsayılan | Açıklama |
|---|---|---|
| **Sunucu adı / Etki alanı FQDN** | — | Etki alanı denetleyicisinin adı ya da etki alanının tam adı (ör. `corp.local`). Kullanıcı ve grup aramaları ile etki alanı girişleri bu sunucuya yapılır. Zorunlu. |
| **Port** | 636 | Güvenli bağlantıda genellikle 636, güvensiz bağlantıda 389. TLS anahtarı değişince port da buna göre güncellenir. |
| **NetBIOS** | — | Etki alanının kısa adı (ör. `CORP`, en fazla 15 karakter). Kullanıcılar `KISAAD\kullanıcı` biçiminde giriş yaptığında etki alanını tanımak için kullanılır. |
| **TLS · Güvenli** | Açık | Açıkken dizin sunucusuyla şifreli bağlantı kurulur; parolalar ağda açık metin olarak gitmez. Dizin sunucusunun sertifikası Easy2Patch sunucusunda güvenilir olmalıdır. |
| **Kimlik doğrulama** | Açık | Açıkken dizin aramaları aşağıdaki servis hesabıyla yapılır. Kapalıyken giriş yapan kullanıcının kendi kimlik bilgileri kullanılır. |
| **Kullanıcı adı** / **Parola** | — | Dizinde okuma yetkisi olan servis hesabı (ör. `CORP\svc-e2p` veya `svc-e2p@corp.local`). Parola şifreli saklanır; düzenlerken boş bırakırsanız kayıtlı parola korunur. |

3. **Sına** ile bağlantıyı deneyin, sonra **Kaydet**'e tıklayın.

> [!WARNING]
> Güvensiz (389, TLS kapalı) bağlantı yalnız test ortamlarında kullanılmalıdır. Üretimde TLS'yi açık tutun ve dizin sunucusunun sertifikasını Easy2Patch sunucusuna güvenilir hâle getirin.

## Entra ID kaydı ekleme

Entra ID ile giriş için Entra yönetim merkezinde bir **uygulama kaydı** gerekir:

* Uygulama kaydında **Tek sayfalı uygulama (Single-page application)** platformu altında yönlendirme adresi olarak `https://<Easy2Patch adresiniz>/login/entra` ekleyin. Kayıtlı bir Entra ID bağlantısının **Bilgi** penceresi eklenmesi gereken tam adresi ("Uygulama kaydına eklenecek yönlendirme adresi") gösterir.
* Kullanıcı girişi için temsilci (delegated) `User.Read` izni yeterlidir. Grup üyeliğine göre rol verecekseniz yönetici onaylı `GroupMember.Read.All` iznini ekleyin.
* Bir gizli anahtar (client secret) oluşturun.

Ardından Easy2Patch'te:

1. **Entra ID ekle**'ye tıklayın.
2. **Entra ID kaydı** penceresini doldurun:

| Alan | Açıklama |
|---|---|
| **Görünen ad** | Listede ve giriş düğmesinde görünen ad (ör. şirketinizin adı). Giriş ekranındaki düğme "Microsoft Entra ID ile devam et (görünen ad)" olur. |
| **Tenant ID** | Entra ID kiracınızın kimliği (Directory (tenant) ID); uygulama kaydının **Genel bakış** sayfasında bulunur. |
| **Client ID** | Uygulama kaydının kimliği (Application (client) ID). |
| **Gizli anahtar** | Uygulama kaydında oluşturduğunuz gizli anahtarın **değeri** (kimliği değil). Şifreli saklanır; düzenlerken boş bırakırsanız kayıtlı anahtar korunur. Süresi dolmadan yenileyin. |
| **Bu bilgileri Intune bağlantısına da uygula** | Açıkken Intune bağlantısındaki Tenant ID, Client ID ve gizli anahtar da bu değerlerle değiştirilir; tek uygulama kaydı iki iş için kullanılır. Intune bağlantısını değiştirme yetkiniz yoksa pasiftir. |

3. **Sına** ile deneyin, sonra **Kaydet**'e tıklayın.

### Intune bağlantısından bilgi alma

Intune bağlantısı zaten tanımlıysa aynı uygulama kaydını Entra ID için yeniden yazmanız gerekmez; **Entra ID kaydı** penceresinde (ekleme ve düzenleme) **Intune bağlantısından al** düğmesi görünür. Düğme **Bu bilgileri Intune bağlantısına da uygula** kutusunun tersini yapar: Intune'dan Entra ID formuna alır.

* **Ne zaman görünür:** Intune bağlantı ayarlarını görüntüleme yetkiniz (`settings.connection.intune.view`) ve lisansınızda Intune özelliği varsa, ayrıca Intune bağlantısında Tenant ID ve Client ID doluysa. Aksi hâlde düğme hiç görünmez.
* **Ne doldurur:** **Tenant ID** ve **Client ID** Intune bağlantısındakilerle doldurulur. Intune bağlantısında gizli anahtar tanımlıysa **Gizli anahtar** alanı boş kalır ve altında "Intune bağlantısındaki gizli anahtar kullanılacak" notu görünür. **Görünen ad** değişmez; onu siz yazın.
* **Gizli anahtar sunucuda kalır:** Anahtarın değeri tarayıcıya hiç gelmez ve ekranda görünmez. **Sına** ve **Kaydet** sırasında sunucu, Intune bağlantısında kayıtlı anahtarı kendisi kullanır.
* **Kimlikler eşleşmelidir:** Intune'daki anahtar yalnız Intune bağlantısındaki Tenant ID ve Client ID ile kullanılabilir. Bu kimliklerden birini değiştirirseniz ya da kendi gizli anahtarınızı yazarsanız Intune anahtarı kullanılmaz (not kaybolur) ve yazdığınız anahtar geçerli olur. Kimlikler farklı olduğu hâlde sunucuya ulaşırsa kayıt "Intune'daki gizli anahtar yalnızca Intune bağlantısındaki Tenant ID ve Client ID ile kullanılabilir." iletisiyle reddedilir.
* **Uygula kutusuyla birlikte kullanılmaz:** Intune anahtarı kullanılırken **Bu bilgileri Intune bağlantısına da uygula** kutusu gizlenir; Intune'a zaten aynı değerler vardır.
* **Gereken yetkiler:** Formu açmak ve kaydetmek için **Kimlik** yetkisi (`settings.identity.write`); düğme için ek olarak Intune bağlantısını görüntüleme yetkisi (`settings.connection.intune.view`). Yetki yoksa sunucu isteği 403 ile reddeder.

Entra ID kaydını silmek Entra ID ile girişi kapatır: "… Entra ID kaydı silinecek ve Entra ID ile giriş kapanacak. Emin misiniz?"

## Sonraki adım

Dizin bağlantısını tanımladıktan sonra kullanıcıları ve grupları **Ayarlar › Yönetim › Roller** sayfasında rollere ekleyin ([Roller](../yonetim/roller.md)). Role üye olmayan bir kullanıcı kimliği doğrulansa bile giriş yapamaz.
