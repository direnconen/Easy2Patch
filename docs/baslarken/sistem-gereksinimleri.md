# Sistem gereksinimleri

[English](../../docs-en/baslarken/sistem-gereksinimleri.md)

Easy2Patch tek bir Windows sunucusuna kurulur. Web arayüzü ve sunucu uygulaması IIS'te, zamanlanmış işleri yürüten zamanlayıcı da aynı uygulamanın içinde çalışır; ayrı bir Windows servisi kurulmaz. Veritabanı yerel ya da uzak bir SQL Server'da olabilir.

## Sunucu

| Bileşen | Gereksinim |
|---|---|
| İşletim sistemi | Windows Server 2016 (yapı 14393) veya üstü, 64 bit. Windows Server 2019, 2022 veya 2025 önerilir. |
| IIS | IIS 10; Web Sunucusu rolü ile varsayılan belge, statik içerik, HTTP hataları, HTTP günlüğü, statik sıkıştırma, istek filtreleme, ASP.NET 4.x ve .NET genişletilebilirliği 4.x, ISAPI uzantı ve filtreleri, WebSocket protokolü, uygulama başlatma (Application Initialization) ve IIS yönetim konsolu özellikleri. HTTP'den HTTPS'e yönlendirme istenirse HTTP yeniden yönlendirme özelliği. |
| Zamanlanmış işler | Zamanlayıcı web uygulamasının içinde çalışır. Uygulama havuzu **AlwaysRunning**, boşta kalma **0**, aralık tabanlı geri dönüşüm **kapalı** (günde bir kez gece belirli saatte geri dönüşüm olabilir) olmalı; uygulamada **ön yükleme** açık olmalı ve Windows özelliği **Application Initialization** kurulu olmalıdır. Ayrıntı ve kopyala-yapıştır betikler: [Kurulum ön koşulları — PowerShell betikleri](../kurulum/on-kosullar-powershell.md). Eski bir `Easy2PatchWorker` servisi varsa durdurulup devre dışı bırakılmalıdır. |
| Çalışma zamanı | **ASP.NET Core 10.0 Runtime – Windows Hosting Bundle**. IIS kurulduktan **sonra** kurulmalıdır; önce kurulduysa Onar seçeneğiyle yeniden çalıştırın. |
| SCCM/WSUS yardımcısı için | **.NET Framework 4.7.2** veya üstü (Windows Server 2019 ve sonrasında yerleşik olarak bulunur). |
| SCCM konsolu | SCCM kullanılacaksa Easy2Patch sunucusunda **Configuration Manager konsolu** kurulu olmalıdır. Konsolun dosyaları Easy2Patch paketinde bulunmaz; kurulu konsoldan okunur. Yalnız WSUS ya da yalnız Intune kullanılıyorsa gerekmez. |
| WSUS yönetim bileşeni | Easy2Patch sunucusu WSUS sunucusu değilse **WSUS yönetim API'si** özelliği (UpdateServices-API) kurulmalıdır. |
| Microsoft Edge | Raporların PDF ve PNG olarak dışa aktarılması ve dışa aktarılan belgelerdeki grafik görüntüleri için sunucuda kurulu olmalıdır. Kurulu değilse bu biçimler üretilemez ya da grafikler belgede yer almaz. |
| Sunucu sertifikası | Yerel bilgisayar **Kişisel** deposunda, özel anahtarlı, "Sunucu Kimlik Doğrulaması" kullanım amaçlı ve kullanıcıların tarayıcıya yazacağı adı (SAN) içeren bir sertifika. |
| Disk | Sistem sürücüsünde en az 2 GB boş alan; ayrıca kurulum dosyalarının indirileceği sürücüde, yayınlayacağınız ürünlerin toplam boyutuna yetecek kadar alan. İndirme sürücüsü **Ayarlar › Genel Ayarlar › Genel** sayfasından seçilir. |

> [!NOTE]
> Easy2Patch internetten çalışma zamanı indirmez. Hosting Bundle kurulum dosyasını Microsoft'un sitesinden başka bir makinede indirip sunucuya kopyalayın.

## Veritabanı

| Bileşen | Gereksinim |
|---|---|
| SQL Server | SQL Server 2016 veya üstü önerilir (en az 2014). Veritabanı uyumluluk düzeyi 130 veya üstü. |
| Easy2Patch veritabanı | Veritabanı ilk açılışta uygulama tarafından oluşturulur ve sonraki sürümlerde otomatik yükseltilir. Ayrıntı: [Veritabanı oluşturma ve yükseltme](../kurulum/veritabani.md). |
| SCCM ve WSUS veritabanları | Raporlar ve envanter için SCCM site veritabanına (genellikle `CM_<site kodu>`) ve WSUS veritabanına (`SUSDB`) okuma erişimi; WSUS aynı sunucudaysa SUSDB'de tek bir alanı güncelleme yetkisi. Bağlantılar arayüzden ayarlanır. |

## Hizmet hesapları ve izinler

İki bileşen (web uygulaması havuzu ve SCCM/WSUS yardımcısı havuzu) için tek bir etki alanı hizmet hesabı ya da grup yönetilen hizmet hesabı (gMSA) kullanmanız önerilir. Hesap verilmezse uygulama havuzları kendi havuz kimliğiyle, bu durumda ağdaki sistemlerde yetkiler sunucunun bilgisayar hesabına (`ETKİALANI\SUNUCU$`) verilmelidir.

| Kaynak | Gereken izin |
|---|---|
| Easy2Patch veritabanı | `db_owner` (uygulama şemayı yönetir). |
| İlk kurulum | Veritabanı yoksa uygulama onu oluşturur: hesaba geçici olarak `dbcreator` verin **ya da** veritabanı yöneticiniz boş bir `Easy2Patch` veritabanı oluşturup hesaba `db_owner` versin. |
| SCCM | Configuration Manager'da uygun bir güvenlik rolü (ör. Full Administrator veya uygulama ve yazılım güncelleme yönetimi kapsamı), SMS Provider sunucusunda **SMS Admins** grubu üyeliği, WMI `root\SMS` ad alanında uzaktan etkinleştirme ve DCOM uzaktan başlatma / etkinleştirme izinleri. |
| WSUS | WSUS sunucusunda **WSUS Administrators** grubu üyeliği. |
| SCCM ve WSUS veritabanları | `CM_<site kodu>` ve `SUSDB` üzerinde okuma (`db_datareader`). WSUS Easy2Patch ile aynı sunucudaysa SUSDB'de ek yetki gerekir: [SCCM ve WSUS veritabanı yetkileri](../kurulum/sccm-wsus-veritabani-yetkileri.md). |
| İçerik paylaşımı (SCCM) | Uygulama içeriğinin kopyalandığı paylaşıma yazma; SCCM site sunucusunun aynı paylaşımı okuyabilmesi. |
| İndirme klasörü | Ayarlarda başka bir indirme sürücüsü seçerseniz, web uygulaması hesabına o klasörde **Değiştirme** izni. |
| Windows | Etki alanı hizmet hesabı kullanıyorsanız hesabın uygulama havuzunu çalıştırabilmesi için gereken yerel haklar. |
| Intune | Intune uygulamalarını yönetme ve Entra ID gruplarını okuma izinleri verilmiş, yönetici onaylı bir Entra ID uygulama kaydı (Tenant ID, Client ID ve gizli anahtar). |

## Ağ bağlantı noktaları

| Yön | Bağlantı noktası | Açıklama |
|---|---|---|
| Gelen | 443/TCP | Web arayüzü, uygulama, SCCM/WSUS yardımcısı ve canlı bildirimler (WebSocket). |
| Gelen | 80/TCP (isteğe bağlı) | Yalnız HTTPS'e yönlendirme için. |
| Giden | 1433/TCP veya SQL örneğinin portu | SQL Server (Easy2Patch, SCCM ve WSUS veritabanları). |
| Giden | 135/TCP ve dinamik RPC portları (49152–65535) | SMS Provider (WMI / DCOM). |
| Giden | 8530/TCP veya 8531/TCP | WSUS (HTTP / HTTPS). |
| Giden | 443/TCP | Katalog ve lisans hizmetleri, üretici indirme adresleri; Intune kullanılıyorsa `graph.microsoft.com` ve `login.microsoftonline.com`. Ağınızda proxy varsa **Ayarlar › Genel Ayarlar › Proxy** sayfasından tanımlayın. |
| Yerel | 443/TCP | Easy2Patch servisi, aynı sunucudaki web uygulamasına bu adres üzerinden bağlanır. |

## Tarayıcı

Easy2Patch arayüzü güncel bir tarayıcıda kullanılmalıdır: Microsoft Edge, Google Chrome veya Mozilla Firefox'un güncel sürümleri. Arayüz Türkçe, İngilizce ve Almanca kullanılabilir; açık, koyu ve sistem temalarını destekler.

> [!NOTE]
> Çalışma sırasında gereken tüm izinlerin (lisans kopyası için kayıt defteri izni, klasör, sertifika, SQL, SCCM, WSUS, Intune hakları, ağ ve proxy) belirti ve olay numarasına göre listesi: [Gereksinimler ve izinler](../kurulum/gereksinimler-ve-izinler.md).
