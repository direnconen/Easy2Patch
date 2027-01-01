# Lisans türleri ve kapsadıkları

[English](../../docs-en/baslarken/lisans-turleri.md)

Easy2Patch'te görebildiğiniz her ekran, kart, rapor ve menü öğesi lisansınıza göre belirlenir. Lisansınızın kapsamadığı bir özellik **gizlenir**; pasif bir düğme olarak beklemez. Aynı kural sunucuda da uygulanır: lisans dışı bir işlem, arayüz dışından denense bile reddedilir.

## Lisans türleri

| Lisans | WSUS güncellemeleri | Katalog | SCCM uygulamaları | Intune uygulama / güncelleme | CVE tabanlı otomatik yayın |
|---|---|---|---|---|---|
| **Free** | Var | Yalnız ücretsiz katalog ürünleri | — | — | — |
| **Standard** | Var | Tam katalog | — | — | — |
| **Advanced** | Var | Tam katalog | Var | — | Var (SCCM envanteri; WSUS ve SCCM kanalları) |
| **Enterprise** | Var | Tam katalog | Var | Var | Var |
| **Demo** | Var | Tam katalog | Var | Var | Var |

* **Free:** Yalnız **Güncellemeler (WSUS)** kanalı kullanılır ve katalogda yalnız ücretsiz olarak işaretlenmiş ürünler eşitlenir.
* **Standard:** **Güncellemeler (WSUS)** kanalı tam katalogla kullanılır.
* **Advanced:** Standard'a ek olarak **Uygulamalar (SCCM)** kanalı, SCCM bağlantı ve uygulama dağıtım ayarları ile SCCM envanterine dayalı **CVE tabanlı otomatik yayın** (WSUS ve SCCM kanalları) açılır.
* **Enterprise:** Advanced'e ek olarak **Intune Uygulamaları**, **Intune Güncellemeleri**, Intune envanteri ve CVE tabanlı otomatik yayının Intune kanalı açılır.
* **Demo:** Süreli bir denemedir; süresi boyunca Enterprise ile aynı özellikleri sunar.

## Lisansa göre değişen yerler

| Yer | Etki |
|---|---|
| **Yazılım Yönetimi** menüsü | Yalnız lisanslı kanallar listelenir. |
| **Panel** | Üçüncü parti yama uyumu kartındaki envanter kaynağı seçimi (SCCM / Intune) yalnız lisanslı kaynakları sunar. |
| **Ayarlar** | SCCM bağlantısı ve uygulama dağıtım ayarları Advanced ve üstünde; CVE tabanlı otomatik yayın ayarları Advanced ve üstünde; Intune bağlantısı ve Intune dağıtım ayarları Enterprise ve Demo'da görünür. **Ayarlar** ana sayfasındaki kartlarda gereken lisans bir etiketle belirtilir. |
| **Veritabanı** bağlantı sayfası | SCCM veritabanı kartı Advanced ve üstünde, WSUS veritabanı kartı tüm geçerli lisanslarda görünür. |
| **Raporlar** ve komut paleti | Lisans dışı kaynakların raporları ve sayfaları listelenmez. |
| **Zamanlanmış görevler** | Lisans dışı kanalların zamanlanmış yayınları ve CVE tabanlı otomatik yayın görevi çalışmaz. |
| **Katalog eşitleme** | Free lisansta yalnız ücretsiz ürünler, Standard ve üstünde lisanslı katalog eşitlenir. Lisans türü değiştiğinde katalog yeniden eşitlenir. |

## Süresi dolmuş, devre dışı ya da tanımsız lisans

Lisansın süresi dolmuşsa, lisans devre dışı bırakılmışsa ya da hiç lisans etkinleştirilmemişse Easy2Patch **hiçbir kanalı** çalıştırmaz; Free lisansın özelliklerine de düşmez:

* Yayın, dağıtım, zamanlanmış plan ve katalog eşitleme yapılmaz.
* Kayıtlar, Kullanıcılar, Roller ve Bakım sayfaları kapanır.
* Yalnız lisansı yeniden etkinleştirmek için gereken sayfalar açık kalır: **Lisans**, **Hakkında** ve lisans sunucusuna erişim için gereken genel ayarlar (ör. **Proxy**).

Bu durumda lisans gerektiren bir sayfayı açtığınızda "Geçerli bir lisans yok — Ürünü kullanmaya başlamak için Lisans sayfasından lisansınızı etkinleştirin." uyarısını görürsünüz. Lisansı etkinleştirmek için **[Lisans](../lisans/README.md)** bölümüne bakın.

> [!WARNING]
> Lisansın bitiş tarihini **Lisans** sayfasından izleyin. **Ayarlar › Uyarılar › Uyarı Kuralları** sayfasındaki hazır "Lisans süresi yaklaşıyor" kuralını etkinleştirerek süre dolmadan e-posta veya Teams bildirimi alabilirsiniz.

## Lisans neden bir özelliği gizliyor?

Rolünüz bir sayfayı görmeye yetkili olduğu hâlde lisansınız o sayfayı kapsamıyorsa, sayfa yerine "Bu özellik lisansınızda yok" uyarısı ve **Lisans sayfası** bağlantısı gösterilir. Rolünüz yetkili değilse "Bu alana erişim yetkiniz yok" uyarısı görünür; bu durumda yöneticinize başvurun. Roller için **[Roller ve görünürlük](../arayuz/roller-ve-gorunurluk.md)** sayfasına bakın.
