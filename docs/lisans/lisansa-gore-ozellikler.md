# Lisansa göre görünen özellikler

[English](../../docs-en/lisans/lisansa-gore-ozellikler.md)

Lisans türünüz, Easy2Patch'te hangi menülerin, sayfaların, kartların, raporların ve zamanlanmış görevlerin çalışacağını belirler. Lisansın kapsamadığı özellikler **gizlenir**; sunucu da aynı kuralı uygular ve lisans dışı işlemleri reddeder.

| Özellik | Free | Standard | Advanced | Enterprise / Demo |
|---|---|---|---|---|
| Güncellemeler (WSUS) kanalı | Var (yalnız ücretsiz katalog ürünleri) | Var | Var | Var |
| Uygulamalar (SCCM) kanalı | — | — | Var | Var |
| Intune Uygulamaları ve Intune Güncellemeleri | — | — | — | Var |
| Store Uygulamaları sayfası ve Store kataloğu eşitlemesi (yetenek `store.apps`); yayın ayrıca hedefin (SCCM ya da Intune) yeteneğini ister | — | — | Var (SCCM'e yayın) | Var |
| CVE tabanlı otomatik yayın, **CVE kuralı** sütunu (yetenek `cve.autopublish`) | — | — | Var (SCCM envanteri; WSUS ve SCCM kanalları) | Var |
| Özel uygulama ekleme | — | — | SCCM kanalında | SCCM ve Intune kanallarında |
| Özel uygulamayı düzenleme ve silme: kayıtlı hedeflerden lisansın kapsamadığı olanlar (ör. Enterprise → Advanced geçişinden kalan Intune hedefi) sihirbazda, özette ve silme sonucunda listelenmez ve kaydederken gönderilmez; lisans dışı hedef işaretli kayıt isteği 403 `license_capability` ile reddedilir (kayıt silinmez, değişmez); silme lisans dışı hedefe dokunmaz | — | — | SCCM hedefi | SCCM ve Intune hedefleri |
| Ayarlar › Bağlantı › SCCM, Ayarlar › Dağıtım › Uygulama | — | — | Var | Var |
| Ayarlar › Bağlantı › Intune, Ayarlar › Dağıtım › Intune | — | — | — | Var |
| Veritabanı sayfasında SCCM veritabanı kartı | — | — | Var | Var |
| Ayarlar › Zamanlama sayfasında kanal plan kartı | Yalnız WSUS | Yalnız WSUS | WSUS ve SCCM | Dört kanal |
| Ayarlar › Dağıtım › Güncelleme sayfasında **Eşitlemeyi tetikle** satırı, Ayarlar › Bağlantı › WSUS sayfasında **Bağımsız WSUS** seçeneği | — | — | Var | Var |
| Ortam skorunun Defender for Endpoint ölçütleri ve Defender referans skorları (yetenek `defender`; yayınla ilgisi yok) | — | — | — | Var |
| CVE tabanlı otomatik yayın: Ayarlar › Dağıtım › CVE tabanlı otomatik yayın sayfası (kendi izin anahtarları `settings.deployment.cveautopublish.view` / `.write`, kendi lisans yeteneği `cve.autopublish`), Ayarlar › Zamanlama'daki kartı, `cve.autopublish` görevi ve olayları | — | — | Var | Var |
| Bakım işlemleri: **Eski Defender takip verisini temizle** / **Silinmiş özel ürün dosyalarını temizle** | — / — | — / — | — / Var | Var / Var |
| Ayarlar › Günlük ve Entegrasyonlar › **Olay kataloğu** ve Ayarlar › Uyarı kuralları'nda olay / kategori seçimi: SCCM yayın olayları | — | — | Var | Var |
| Aynı listelerde Intune yayın / uygulama kaydı olayları ve CVE olayları | — | — | — | Var |
| Ayarlar › Uyarı kuralları listesi: lisansın kapsamadığı olaya, kanala ya da hazır kurala bağlı kurallar listelenmez (silinmez; lisans kapsamına girince yeniden görünür) | Yalnız WSUS ve ortak olaylar | Yalnız WSUS ve ortak olaylar | + SCCM | Tümü |
| Kayıtlar › Hatalar ve Kayıtlar › Dağıtım: lisansın kapsamadığı bileşenin ya da kanalın satırları (satırlar silinmez) ve **Hata türü** süzgecindeki türler | WSUS | WSUS | WSUS ve SCCM | Tümü |
| Ayarlar › Günlük ayarları › bileşen başına seviye: **Yayın (SCCM)**, **Intune**, **Defender** satırları (kayıtlı seviyeler korunur) | — | — | SCCM | Tümü |
| Panel › 3. parti yama uyumu envanter kaynağı | — | — | SCCM | SCCM ve Intune |
| Panel › **Açık kapatma** kartı ve Güvenlik kartındaki kurulum sayıları (**Bilinen CVE'li eski kurulum**, KEV kurulu cihaz / kurulu sürümde açık): kurulum envanterinden gelir; lisansın kapsamadığı kaynağın eski envanter satırları (ör. Enterprise → Standard geçişinden kalanlar) hesaba girmez, kapsam dışı olduğunda kart ya da kutu hiç görünmez | — | — | SCCM | SCCM ve Intune |
| Panel › **Bekleyen işler**: başarısız yayın, kapsamda dağıtılmamış ürün sayıları ve son yayın yalnız lisanslı kanallardan sayılır | WSUS | WSUS | WSUS ve SCCM | Tümü |
| Panel › Güvenlik kartı: ürünlerin cihaz sayıları (kritik riskli ürün kapsamı, KEV cihaz sayısı) yalnız lisansın kapsadığı kaynakların envanterinden gelir | WSUS | WSUS | WSUS ve SCCM | Tümü |
| CVE listesi ve kayıt ayrıntısı: **Cihaz** sayısı yalnız lisansın kapsadığı kaynakların envanterinden gelir | WSUS | WSUS | WSUS ve SCCM | Tümü |
| CVE › **Kurulu sürümler** sekmesi ve sayfası (kurulu sürüm değerlendirmesi SCCM ya da Intune envanterinden okunur; ürün CVE penceresindeki "Kurulu sürümlerde" özeti de dahil) | — | — | Var | Var |
| Bildirim zili: lisansın kapsamadığı kanalın ve olayın bildirimleri gösterilmez, bağlantıları yalnız görüntüleme yetkiniz olan sayfaları açar; lisans geçerli değilken yalnız lisans bildirimleri görünür; **Kayıtları aç** için Kayıtlar görüntüleme yetkisi gerekir | WSUS ve ortak olaylar | WSUS ve ortak olaylar | + SCCM | Tümü |
| Arama: kaynak seçenekleri, "sonuç yok" metni, Ayarlar › Arama sözlüğü (ifadeler, inceleme kuyruğu, deneme) ve rapor teknik kataloğu yalnız lisanslı kaynakları kapsar; **Son kullanılanlar** her açılışta lisans ve yetkiyle yeniden denetlenir | WSUS | WSUS | WSUS ve SCCM | Tümü |
| Katalog eşitleme | Ücretsiz ürünler | Tam katalog | Tam katalog | Tam katalog |

Panel, CVE, Raporlar, Kayıtlar ve diğer ayarlar tüm geçerli lisanslarda bulunur; içerdikleri veri lisansın kapsadığı kaynaklarla sınırlıdır. Örneğin Advanced lisansta raporlarda ve panelde Intune verisi gösterilmez.

## Lisans etkin değilse

Lisans süresi dolmuşsa, devre dışı bırakılmışsa ya da hiç etkinleştirilmemişse:

* Yazılım Yönetimi kanalları, katalog eşitleme, zamanlanmış görevler ve yayınlar çalışmaz.
* Kayıtlar, Kullanıcılar, Roller ve Bakım sayfaları kapanır.
* Ayarlar › Genel Ayarlar altında **Kimlik** (AD / Entra ID), **Bakım** ve **Giriş ayarları** sayfaları menüden kalkar; adresle açılırsa "Geçerli bir lisans yok" iletisi görünür. Geçerli lisans yoksa lisans maskesi bu sayfaların izinlerini düşürür: Kimlik `settings.identity.*`, Giriş `settings.login.*`, Bakım `settings.general.licensed.view`. **Lisans** ve **Proxy** açık kalır; böylece Root dahil yetkili kullanıcılar lisansı (gerekirse proxy üzerinden) etkinleştirebilir.
* Açık kalan sayfalar: **Lisans**, **Hakkında** ve lisans hizmetine erişim için gereken genel ayarlar (ör. **Proxy**).

Lisansı yeniden etkinleştirdiğinizde ekranlar ve görevler kendiliğinden geri gelir.

## Lisans mı, rol mü?

Bir sayfayı göremiyorsanız nedeni lisans ya da rolünüz olabilir:

* "**Bu özellik lisansınızda yok**" — rolünüz yetkili ama lisansınız bu bölümü kapsamıyor.
* "**Bu alana erişim yetkiniz yok**" — rolünüz bu sayfayı görüntüleyemiyor; yöneticinize başvurun ([Roller ve görünürlük](../arayuz/roller-ve-gorunurluk.md)).
