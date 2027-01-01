# SCCM/WSUS yardımcısı ve API adresi

[English](../../docs-en/sorun-giderme/sccm-wsus-yardimcisi.md)

SCCM ve WSUS işlemleri, Easy2Patch sitesinin altında çalışan **SCCM/WSUS yardımcısı** üzerinden yapılır. Yardımcı, site klasöründeki `ConfigMgr` klasöründen IIS'te `/ConfigMgr` ve `/WSUS` uygulamaları olarak çalışır ve kendi uygulama havuzunu kullanır ([Site klasörü, IIS ve Easy2Patch servisi](../kurulum/site-klasoru-ve-iis.md)).

## Belirti: SCCM veya WSUS işlemleri HTTP 500 veriyor

* Bağlantı sınaması, yayın, eşitleme veya hedefteki nesneler listesi hata veriyor.
* İletide "WSUS yardımcı API'ye ulaşılamadı", "WSUS yardımcı API çağrısı başarısız" ya da HTTP 500 geçiyor.
* `https://<Easy2Patch adresi>/ConfigMgr/` adresi tarayıcıda hata veriyor ya da açılıyor ama her işlem 500 dönüyor.

### En sık neden: 32 bit uygulama havuzu

Yardımcının uygulama havuzunda **"32 bit uygulamaları etkinleştir" (Enable 32-Bit Applications)** ayarı **True** ise yardımcı açılır ama SCCM / WSUS işlemlerinin tamamı HTTP 500 ile sonuçlanır. Yardımcı yalnız **64 bit** çalışır.

**Çözüm:**

1. IIS Yöneticisi'ni açın ve **Uygulama Havuzları** altında yardımcının havuzunu seçin (standart kurulumda `ConfigMgr`; `/ConfigMgr` ve `/WSUS` uygulamalarının kullandığı havuz).
2. **Gelişmiş Ayarlar**'da **32 Bit Uygulamaları Etkinleştir** değerini **False** yapın.
3. Havuzu geri dönüştürün (Recycle) ve işlemi yeniden deneyin.

Havuzun **CLR sürümü** de **v4.0** olmalıdır (ana Easy2Patch havuzu ise "Yönetilen kod yok" ile çalışır; ikisini karıştırmayın).

### Diğer nedenler

| Neden | Çözüm |
|---|---|
| Havuz kimliğinin SCCM / WSUS'ta yetkisi yok | Havuz kimliğini SMS Admins ve WSUS Administrators gruplarına ekleyin; WMI / DCOM izinlerini verin ([Sistem gereksinimleri](../baslarken/sistem-gereksinimleri.md)). |
| WSUS yönetim API'si başlatılamıyor (WSUS **Test** düğmesi "WSUS yönetim API'si bu Easy2Patch sunucusunda başlatılamadı" der; eski sürümlerde "The type initializer for 'Microsoft.UpdateServices.Internal.Constants' threw an exception") | API açılışta WSUS kurulum anahtarını (`HKLM\SOFTWARE\Microsoft\Update Services\Server\Setup`) okur. **Easy2Patch sunucusu WSUS sunucusunun kendisiyse** yardımcı havuz kimliğini yerel **WSUS Administrators** grubuna ekleyin: `net localgroup "WSUS Administrators" "IIS AppPool\ConfigMgr" /add` (havuza bir hesap atadıysanız o hesabı yazın). Bu durumda bilgisayar hesabını (`ETKİALANI\SUNUCU$`) eklemek yetmez. **WSUS başka bir sunucudaysa** bu sunucuya `Install-WindowsFeature UpdateServices-API` ile API'yi kurun. Her iki durumda da ardından IIS'te ConfigMgr havuzunu geri dönüştürün (ya da `iisreset`); hata havuz yeniden başlayana kadar önbellekte kalır. |
| Yardımcı farklı bir sunucuda | **API adresi**ni o sunucunun adresine göre değiştirin (aşağıya bakın). |

## SCCM konsolu

SCCM işlemleri Configuration Manager konsolunun dosyalarını kullanır. Bu dosyalar Easy2Patch paketinde bulunmaz; kurulum, sunucudaki konsolu bulur ve yardımcıyı ona bağlar. Yalnız WSUS ya da yalnız Intune kullanıyorsanız konsol gerekmez.

| İleti | Anlamı | Çözüm |
|---|---|---|
| "The Configuration Manager console is not installed on the Easy2Patch server." (olay **3823**) | Sunucuda konsol yok. | Konsolu Easy2Patch sunucusuna kurun, ardından aşağıdaki betiği çalıştırın. |
| "The Configuration Manager console is installed, but Easy2Patch is not linked to it." (olay **5823**) | Konsol Easy2Patch'ten sonra kurulmuş ya da yeri değişmiş. | Aşağıdaki betiği çalıştırın. |
| "A file of the Configuration Manager console was not found: …" (olay **5823**) | Konsol kurulumu eksik. | Konsolu onarın. |

Betiği yönetici olarak açılmış PowerShell'de çalıştırın (klasör farklıysa yolu değiştirin):

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File "C:\Program Files\Easy2Patch Web Edition\sccm-console.ps1"
```

Betik yalnız `ConfigMgr\Web.config` dosyasına konsolun klasörünü yazar; tekrar çalıştırılabilir. Yardımcı kendiliğinden yeniden açılır. Easy2Patch her kurulumda ve güncellemede bu adımı kendisi yapar.

"The WSUS administration API (UpdateServices-API) is not installed on the Easy2Patch server." iletisi SCCM ile ilgili değildir: `Install-WindowsFeature UpdateServices-API` ile API'yi kurun, ardından yardımcının uygulama havuzunu (`ConfigMgr`) geri dönüştürün.

## API adresi: otomatik mi, elle mi?

**Ayarlar › Bağlantı Ayarları › SCCM** ve **WSUS** sayfalarındaki **API adresi** alanı varsayılan olarak **otomatik**tir: Easy2Patch'i açtığınız adres ile `/ConfigMgr` yolundan oluşur (ör. `https://e2p.sirket.local/ConfigMgr`). Standart kurulumda yardımcı Easy2Patch ile aynı sitede olduğu için bu adresi değiştirmeniz gerekmez.

Adresi elle değiştirdiyseniz alanın yanında **düzenlendi** etiketi görünür. Ne zaman elle girilir?

* Yardımcı başka bir sunucuda kuruluysa.
* Easy2Patch'e kullanıcılar bir yük dengeleyici ya da ters vekil üzerinden, sunucunun kendisinin erişemediği bir adla erişiyorsa: sunucunun kendi kendine ulaşabildiği adresi girin.

**Otomatik adrese dön** simgesi alanı varsayılana döndürür. **Adresi sına** simgesi adrese ulaşılıp ulaşılamadığını hemen dener: "API adresi erişilebilir" veya "API adresine ulaşılamadı".

> [!NOTE]
> Otomatik adres, sayfayı açtığınız tarayıcı adresinden üretilir. Ayarları yalnız sunucunun kendisinde geçerli bir adresle (ör. `127.0.0.1`) açıp kaydederseniz yardımcıya bu adresle ulaşılmaya çalışılır; sayfayı kullanıcıların kullandığı tam adla (sertifikadaki adla) açıp kaydetmeniz önerilir.

## Sağlık denetimi

Tarayıcıdan `https://<Easy2Patch adresi>/ConfigMgr/` ve `https://<Easy2Patch adresi>/WSUS/` adreslerini açın; yardımcı çalışıyorsa çalıştığını belirten bir yanıt döner. Ardından kanal sayfasında **Bağlantıyı sına**'yı kullanın.

Yardımcı, ilk istekte açılır (soğuk açılış); uygulama havuzu yeniden başladıktan sonraki ilk yanıt birkaç saniyeden bir dakikaya kadar sürebilir. Easy2Patch açılışta yardımcıyı kendisi uyandırır ve bağlantıyı birkaç kez dener; durum bu sırada **Bağlantı sınanıyor** görünür. Kayıtlarda "Hedef bağlantısı kurulamadı" görüyorsanız IIS'te yardımcı uygulama havuzunun başlangıç modunun **AlwaysRunning**, boşta kalma süresinin **0** olduğunu ve Application Initialization özelliğinin kurulu olduğunu denetleyin.
