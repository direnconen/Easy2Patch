# Roller

[English](../../../docs-en/ayarlar/yonetim/roller.md)

**Ayarlar › Yönetim › Roller** sayfası, kullanıcıların Easy2Patch'te hangi yetkilerle çalışacağını belirler. Rol üyeleri etki alanı kullanıcıları ve grupları ya da Entra ID nesneleridir. Roller sabittir; yeni rol tanımlanmaz. Her rolün neyi görebildiği ve değiştirebildiği [Roller ve görünürlük](../../arayuz/roller-ve-gorunurluk.md) sayfasında ayrıntılı olarak listelenmiştir.

![Roller sayfası](../../.gitbook/assets/ayarlar-roller.png)

## Sayfanın düzeni

* **Soldaki liste:** Roller, kısa açıklamaları ve üye sayılarıyla. Bir role tıklayarak üyelerini görürsünüz.
* **Sağdaki liste:** Seçili rolün üyeleri.

| Sütun | Anlamı |
|---|---|
| **Üye türü** | **Kullanıcı** veya **Grup**. |
| **SamAccountName** | Hesabın veya grubun adı. |
| **Etki alanı** | Üyenin etki alanı; Entra ID nesnelerinde **Entra ID**, yerel hesaplarda **Yerel** etiketi. |
| **Eklenme** / **Ekleyen** | Üyenin role ne zaman ve kim tarafından eklendiği. |

**Üye ara…** kutusu üye listesinde arar.

## Role üye ekleme

1. Soldan rolü seçin ve **Role ekle**'ye tıklayın.
2. Açılan pencerede etki alanını seçin (**Tümü**, tanımlı etki alanı veya **Entra ID**).
3. **Dizinde ara…** kutusuna aradığınız kullanıcının veya grubun adını yazın (en az 2 karakter).
4. Sonuçlardan eklemek istediklerinizi işaretleyin. Sonuçlarda **Tür**, **UPN** ve **Kaynak** (**Active Directory**, **Entra ID**, **Yerel**) gösterilir.
5. **Rol ver**'e tıklayın. "Rol üyeleri güncellendi" iletisi görünür.

> [!NOTE]
> Bireysel kullanıcılar yerine etki alanı **gruplarını** rollere eklemeniz önerilir. Böylece işe başlayan veya ayrılan personel için yalnız dizindeki grup üyeliğini değiştirmeniz yeterli olur. Entra ID gruplarına göre rol vermek için Entra ID uygulama kaydında grup üyeliklerini okuma izni gerekir ([Kimlik](../genel-ayarlar/kimlik.md)).

### İç içe etki alanı grupları

Role eklenen bir Active Directory **güvenlik grubu**, iç içe üyelikleri de kapsar: kullanıcı A grubundaysa ve A grubu role eklenmiş B grubunun üyesiyse (iki ya da daha fazla düzey de olabilir), kullanıcı B grubunun rolünü alır. Birincil grup (ör. Domain Users) da sayılır. Giriş sırasında Easy2Patch, kullanıcının etki alanı denetleyicisinin hesapladığı güvenlik grubu listesini (`tokenGroups`) tek okumayla alır; döngülü grup yapıları sorun çıkarmaz. Okuma, etki alanında hizmet hesabı tanımlıysa o hesapla, tanımlı değilse giriş yapan kullanıcının kendi kimliğiyle yapılır. Oturum yenilemesi girişte bulunan aynı grup kümesini kullanır.

Sınırlar:

- Yalnız **güvenlik grupları** iç içe çözülür. **Dağıtım grupları** yalnız kullanıcı onlara doğrudan üyeyse sayılır (önceki davranış); rol vermek için güvenlik grubu kullanın.
- İç içe çözüm yalnız kullanıcının **kendi etki alanındaki** gruplar için yapılır; yerleşik gruplar (ör. Administrators, Users) da yalnız bu etki alanının **Builtin** kabından alınır. Üst / alt etki alanındaki gruplar (ormandaki evrensel gruplar dahil) ve güvenilen bir ormandaki gruplar (yabancı güvenlik sorumlusu, FSP üzerinden üyelik) iç içe yoldan eklenmez; kullanıcı böyle bir gruba **doğrudan** üyeyse önceki gibi sayılır.
- Bir grubu role eklemek, o grubun **bütün** doğrudan ve iç içe üyelerine rol verir. Örneğin yerleşik **Users** grubu Domain Users'ı içerdiğinden etki alanındaki herkesi kapsar; geniş grupları role eklemeyin.
- Dizindeki üyelik değişikliği bir sonraki girişte geçerli olur; açık oturumun grup kümesi girişte belirlenir (rolün kendisinden ya da Easy2Patch'teki grup kaydından çıkarma ise sonraki oturum yenilemesinde etkilidir).
- İç içe üyelikler okunamazsa ya da çözülemezse (ör. etki alanı denetleyicisi 15 saniye içinde yanıt vermiyor, okumayı yapan hesabın `tokenGroups` niteliğini okuma ya da grup arama izni yok) giriş engellenmez: yalnız doğrudan grup üyelikleri kullanılır (yalnız yerleşik grupların araması başarısızsa etki alanı grupları korunur, yerleşik gruplar eklenmez) ve **3423 İç içe grup üyeliği okunamadı** uyarısı yazılır ([Olay kataloğu](../../kayitlar/olay-katalogu.md)).

## Rolden üye çıkarma

1. Üye listesinde çıkarmak istediğiniz üyeleri işaretleyin (satıra tıklamak da işaretler).
2. **Rolden çıkar (N)**'e tıklayın ve onaylayın: "N üye '…' rolünden çıkarılacak."

Üye ekleme ya da çıkarma, etkilenen kullanıcıların açık oturumlarını sunucuda iptal eder; kullanıcı yeniden giriş yaptığında yeni yetkileriyle çalışır. Oturum yenilenirken roller veritabanından yeniden okunur. Bir kullanıcının oturumlarını elle sonlandırmak için **Kullanıcılar ve 2FA** sayfasındaki **Oturumları sonlandır** işlemini kullanın ([Kullanıcılar ve 2FA](kullanicilar-ve-2fa.md)).

## Root

Yerleşik `root` hesabı bu listede bir rol olarak yer almaz: sabit tek bir hesaptır, ona kullanıcı ya da grup eklenemez ve kullanıcı adı değiştirilemez; yalnız parolası **Giriş › Yerel hesap** kartından değiştirilir. Root bu sayfayı görür ve rol üyeliklerini değiştirebilir; yetkili hesaplarla giriş yapılamadığında doğru grupları yeniden **Administrator** ya da ilgili yönetici rolüne bağlamak için kullanılır. Root'un yaptığı her üyelik değişikliği **7404 Root hesabıyla değişiklik yapıldı** Kritik olayıyla, değişen rol ve üye adıyla yazılır. Ayrıntı: [Root hesabı](../../arayuz/roller-ve-gorunurluk.md#root-hesabı).

## Birden fazla rol

Bir kullanıcı doğrudan veya grupları üzerinden birden fazla role üye olabilir; bu durumda rollerin yetkileri birleşir. Örneğin hem **Update Manager** hem **Report Operator** rolündeki bir kullanıcı WSUS güncellemelerini yönetir ve raporları kullanır.

Rol üyelikleri ayar dışa aktarma dosyasına **Rol üyelikleri** bölümüyle yazılabilir ([Ayarları dışa / içe aktarma](../ayarlari-disa-ice-aktarma.md)). Her rol değişikliği **Kayıtlar › Etkinlik** sekmesine yazılır.
