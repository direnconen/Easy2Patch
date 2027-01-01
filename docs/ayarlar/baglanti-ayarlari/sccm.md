# SCCM

[English](../../../docs-en/ayarlar/baglanti-ayarlari/sccm.md)

**Ayarlar › Bağlantı Ayarları › SCCM** sayfası Easy2Patch'in Configuration Manager'a nasıl bağlanacağını tanımlar. Bu sayfa **Advanced**, **Enterprise** ve **Demo** lisanslarında görünür.

![SCCM bağlantı ayarları](../../.gitbook/assets/ayarlar-sccm.png)

## Alanlar

| Alan | Varsayılan | Açıklama |
|---|---|---|
| **SMS Provider sunucusu** | — | SMS Provider rolünün kurulu olduğu sunucu (genellikle birincil site sunucusu). Alanın sağındaki **Keşfet** site bilgilerini bu sunucudan bulur. Zorunlu. |
| **API adresi** | Otomatik | Easy2Patch'in SCCM işlemleri için çağırdığı yardımcı web hizmetinin adresi. Varsayılan adres, Easy2Patch'i açtığınız adres ile `/ConfigMgr` yolundan oluşur (ör. `https://e2p.sirket.local/ConfigMgr`). Alanın yanında **otomatik** veya **düzenlendi** etiketi yazar. Yardımcı hizmet başka bir sunucuda kuruluysa değiştirin; **Otomatik adrese dön** simgesi varsayılana döndürür, **Adresi sına** simgesi adrese ulaşılıp ulaşılamadığını dener ("API adresi erişilebilir" / "API adresine ulaşılamadı"). |
| **Kimlik doğrulama türü** | Tümleşik | **Tümleşik**: Easy2Patch hizmetinin çalıştığı Windows hesabı kullanılır. **Servis hesabı**: aşağıdaki hesap kullanılır. |
| **Kullanıcı** / **Parola** | — | **Servis hesabı** seçiliyken SCCM'de gerekli yetkilere sahip hesap (ör. `CORP\svc-sccm`) ve parolası. Parola şifreli saklanır. |

SMS Provider alanına bir değer yazdığınızda **API adresi** boşsa otomatik adresle doldurulur.

**Sına** düğmesi SCCM bağlantısını dener, **Kaydet** değerleri saklar.

## Gerekli izinler

SCCM işlemlerini yapan hesabın (tümleşikte Easy2Patch hizmet hesabı, aksi hâlde girilen servis hesabı):

* Configuration Manager'da uygun bir güvenlik rolüne (ör. Full Administrator veya uygulama yönetimi kapsamı),
* SMS Provider sunucusunda **SMS Admins** grubu üyeliğine,
* WMI `root\SMS` ad alanında uzaktan etkinleştirme ve DCOM uzaktan başlatma / etkinleştirme izinlerine sahip olması gerekir.

Ağda SMS Provider'a 135/TCP ve dinamik RPC portları açık olmalıdır.

Easy2Patch sunucusunda **Configuration Manager konsolu** kurulu olmalıdır: [SCCM konsolu](../../sorun-giderme/sccm-wsus-yardimcisi.md#sccm-konsolu).

## API adresi neden var?

SCCM ve WSUS işlemleri, Easy2Patch sitesinin altında çalışan bir yardımcı uygulama (`/ConfigMgr` ve `/WSUS`) üzerinden yapılır. Standart kurulumda bu uygulama Easy2Patch ile aynı sitededir; bu yüzden adres otomatik oluşturulur ve değiştirmeniz gerekmez. Yardımcı hizmet HTTP 500 hatası veriyorsa [SCCM/WSUS yardımcısı ve API adresi](../../sorun-giderme/sccm-wsus-yardimcisi.md) sayfasına bakın.

## İlgili sayfalar

* Uygulama dağıtım varsayılanları: [Uygulama](../dagitim-ayarlari/uygulama.md)
* SCCM veritabanı (raporlar ve envanter): [Veritabanı](veritabani.md)
