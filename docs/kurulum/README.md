# Kurulum ve yükseltme

[English](../../docs-en/kurulum/README.md)

Easy2Patch 4.2 tek bir site klasörü olarak teslim edilir ve Easy2Patch kurulum programıyla IIS'e kurulur. Kurulumdan sonra **kurulum sihirbazı** IIS sitesini, veritabanını, Active Directory bağlantısını, `root` parolasını ve yöneticileri ayarlar. Veritabanı ayrı bir betik çalıştırmadan oluşturulur ya da yükseltilir; mevcut verileriniz korunur.

| Sayfa | İçerik |
|---|---|
| [Kurulum sihirbazı](kurulum-sihirbazi.md) | Yeni kurulum ve kurtarma senaryoları, adımlar, gereken yetkiler, ön koşul denetimi, kayıt defterine yazılanlar |
| [Site klasörü, IIS ve Easy2Patch servisi](site-klasoru-ve-iis.md) | Teslim edilen klasör yapısı, IIS sitesi ve uygulama havuzları, zamanlayıcı ve gerekli IIS ayarları, ayar dosyaları |
| [Kurulum ön koşulları — PowerShell betikleri](on-kosullar-powershell.md) | IIS özellikleri, uygulama havuzu ve ön yükleme ayarları, rapor PDF/PNG (Edge) ön koşulları, eski servisin kapatılması ve salt okunur denetim betiği |
| [Gereksinimler ve izinler](gereksinimler-ve-izinler.md) | Çalışma zamanı gereksinimleri: lisans kopyası için kayıt defteri izni, klasör, sertifika, SQL, SCCM, WSUS, Intune/Graph hakları, ağ ve proxy; belirti ve olay numarasına göre |
| [SCCM ve WSUS veritabanı yetkileri](sccm-wsus-veritabani-yetkileri.md) | `CM_<site kodu>` ve `SUSDB` için gereken yetkiler; tek sunucu, dağıtık, LocalSystem, gMSA ve etki alanı hesabı için SQL betiği |
| [Veritabanı oluşturma ve yükseltme](veritabani.md) | İlk açılışta veritabanının oluşturulması, arka planda otomatik yükseltme ("güncelleniyor" sayfası), şema denetimi |
| [4.0 ve 4.x sürümlerinden yükseltme](yukseltme.md) | Yerinde yükseltme adımları, korunan ayarlar, geri alma |
| [Yedekleme önerileri](yedekleme.md) | Neyin, ne zaman ve nasıl yedekleneceği |

Ayarlarınızı başka bir sunucuya taşımak ya da Easy2Patch 3 ayar dosyasını içe aktarmak için [Ayarları dışa / içe aktarma](../ayarlar/ayarlari-disa-ice-aktarma.md) sayfasına bakın.

> [!NOTE]
> Kuruluma başlamadan önce [Sistem gereksinimleri](../baslarken/sistem-gereksinimleri.md) sayfasındaki önkoşulları, hizmet hesabını ve sunucu sertifikasını hazırlayın.
