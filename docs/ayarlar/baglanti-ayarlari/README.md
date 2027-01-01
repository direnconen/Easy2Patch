# Bağlantı Ayarları

[English](../../../docs-en/ayarlar/baglanti-ayarlari/README.md)

**Ayarlar › Bağlantı Ayarları** grubu, Easy2Patch'in yayın hedeflerine (SCCM, WSUS, Intune), rapor ve envanter için kullandığı veritabanlarına nasıl bağlanacağını tanımlar. Kurulu sürüm CVE değerlendirmesi için ayrı bir bağlantı yoktur; katalog kaynağı bağlantısı kullanılır.

| Sayfa | Ne bağlanır | Lisans |
|---|---|---|
| [Veritabanı](veritabani.md) | SCCM site veritabanı ve WSUS veritabanı (SUSDB) | SCCM kartı Advanced ve üstü; WSUS kartı tüm geçerli lisanslar |
| [SCCM](sccm.md) | SMS Provider ve SCCM yardımcısı | Advanced, Enterprise, Demo |
| [WSUS](wsus.md) | WSUS sunucusu ve WSUS yardımcısı | Tüm geçerli lisanslar |
| [Intune](intune.md) | Entra ID uygulama kaydıyla Intune kiracısı | Enterprise, Demo |

SCCM, WSUS ve veritabanı sayfalarındaki **Keşfet** düğmesi bilgileri ortamınızdan otomatik bulmaya çalışır ([Otomatik keşif](otomatik-kesif.md)).

## Bağlantının durumu nerede görünür?

* Kanal sayfalarının durum kartında: **Bağlantı sağlıklı** / **Bağlantı sorunu** ve **Bağlantıyı sına** düğmesi.
* Dağıtım ayarları sayfalarının üstündeki bağlantı şeridinde.
* **Hakkında** sayfasındaki **Bileşenler** listesinde (**Yapılandırıldı** / **Yapılandırılmadı**).

Kullanmadığınız bir kanalın bağlantısını yapılandırmanız gerekmez. Yapılandırılmamış bir kanalda yayın veya hedef işlemi denenirse "… bağlantısı yapılandırılmamış." iletisiyle reddedilir ([Bağlantı yapılandırılmamış](../../sorun-giderme/baglanti-yapilandirilmamis.md)).
