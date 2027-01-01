# Yayın kilitli kaldı

[English](../../docs-en/sorun-giderme/yayin-kilitli.md)

## Belirti

* Kanal sayfasında durum kartı uzun süredir **Yayınlama sürüyor** gösteriyor ve kilit şeridi kaybolmuyor.
* Kilit şeridindeki ilerleme yüzdesi ve adım değişmiyor.
* Yeni yayın denemeleri "Kanal kilitli: yayın sürüyor. İşlem bitince yeniden deneyin." iletisiyle reddediliyor; zamanlanmış planlar "Yayın atlandı: kanal kilitli" olayıyla atlanıyor.

## Önce: yayın gerçekten takıldı mı?

Büyük kurulum dosyalarının indirilmesi, SCCM içeriğinin dağıtım noktalarına gönderilmesi ve WSUS temizliği uzun sürebilir. Takıldığına karar vermeden önce:

1. Kilit şeridindeki **geçen süre**yi ve **adım**ı birkaç dakika izleyin; **İndiriliyor** adımında MB değeri artıyorsa yayın sürüyordur.
2. **Kayıtlar › Canlı akış** sekmesinde bu kanaldan yeni olay gelip gelmediğine bakın.
3. **Kayıtlar › Yayın** sekmesinde biletin ürünlerinin ilerleyip ilerlemediğini kontrol edin.
4. **Ayarlar › Zamanlama** sayfasında Easy2Patch servisinin **Çalışıyor** olduğunu doğrulayın (zamanlanmış yayınları servis yürütür).

## Kilit kendiliğinden kalkar mı?

Evet. Easy2Patch yayın sürerken kilide düzenli olarak sinyal yazar. Sinyal **30 dakikadan uzun süre** gelmezse (örneğin sunucu yeniden başlatıldıysa ya da çalışma beklenmedik şekilde sonlandıysa) kilit bayat sayılır ve bir sonraki yayın onu devralır. Bu durum kayıtlara yazılır; "Bayat kilit düşürüldü" hazır uyarı kuralıyla bildirim alabilirsiniz.

Ayrıca bir yayın çalışması **Zamanlanmış işlem zaman aşımı (saat)** (varsayılan 6 saat) süresini aşarsa durdurulur ([Genel](../ayarlar/genel-ayarlar/genel.md)).

### Şerit "hedefteki işlemi bitiriliyor" diyorsa

Bir ürün **İşlem başına zaman aşımı (sn)** süresini aştığında Easy2Patch o ürünü beklemeyi bırakır, ama hedefte başlamış işlem (ör. SCCM yardımcı hizmetinin uygulamayı oluşturması) sürebilir. Yayın biter ve sonucu yazılır; kanal kilidi ise bu işlem bitene dek korunur ve kilit şeridi **Zaman aşımına uğrayan ya da durdurulan ürünün hedefteki işlemi bitiriliyor** gösterir. Böylece sıradaki yayın aynı ürünü hedefe ikinci kez göndermez (SCCM'de aynı uygulamanın iki kopyası oluşmaz).

İşlem bitince kilit kendiliğinden kalkar ve bekleyen yayın başlar. Hedefteki işlem bitmezse kilit en geç **25 dakika** sonra yine kalkar (SCCM yardımcı hizmetine giden isteğin 20 dakikalık süre sınırı + 5 dakika pay).

Bu durum sık oluyorsa ürün zaman aşımını büyük paketlere göre yükseltin (en az 1200 sn önerilir) ve SCCM sunucusunun, içerik paylaşımının yanıt süresini denetleyin.

## Kilidi elle kaldırma

Beklemek istemiyorsanız ve yayının gerçekten takıldığından eminseniz:

1. **Ayarlar › Genel Ayarlar › Bakım** sayfasını açın.
2. **Yayın kilitlerini kaldır**'a tıklayın ve onaylayın.

Bu işlem sürmekte olan yayını **durdurur** ve kilidi yayın gerçekten durduktan sonra kaldırır; bekleyen yayın ondan önce başlamaz. Yayın Easy2Patch uygulamasında ya da ayrı Worker hizmetinde çalışıyor olabilir; ikisinde de durdurulur (Worker'daki yayın isteği birkaç saniye içinde görür).

* **Yayın durduysa** kilit hemen kalkar ve kanalda yeni yayın başlatabilirsiniz.
* **Yayın durduruluyorsa** kilit korunur ve iş bitince kendiliğinden kalkar; durum **3674** uyarı olayıyla kayıtlara yazılır. İki yayının aynı ürünü aynı anda hedefe göndermemesi için kilit bu sırada elle de kaldırılamaz. İki durum vardır:
  * Yarıda kalan ürünün hedefteki işlemi (ör. SCCM'de uygulama oluşturma) sürüyor: şerit **hedefteki işlemi bitiriliyor** gösterir; kilit işlem bitince, en geç **25 dakika** sonra kalkar.
  * Yayın, kesilmesi güvenli olmayan bir adımı bitiriyor (dağıtım adımı, yalnız dağıtım ya da yeniden gönderim, halka turu, eski sürüm kapatma): şerit **Yayın durduruluyor** gösterir; adım biter bitmez yayın durur ve kilit kalkar. Bu adımın süresi önceden bilinmez; hedefe gönderilen ile Easy2Patch kaydı arasında kesilmemesi için adım yarıda bırakılmaz.
* **Yayın yanıt vermiyorsa** ve kilidin "hâlâ çalışıyorum" sinyali de 90 saniyeden eskiyse (çalıştığı süreç kapanmış) yaklaşık 20 saniye beklendikten sonra kilit kaldırılır. Sinyal tazeyse yayın canlı sayılır ve kilit korunur; birkaç dakika sonra yeniden deneyin.

İşlem kayıtlara "Kilit zorla kaldırıldı" olarak, işlemi yapan kullanıcı ve adresiyle yazılır. Bakım işlemlerini Administrator ve kanal yöneticisi rolleri çalıştırabilir.

## Kilit kaldırıldıktan sonra

* Durdurulan yayının bitmemiş ürünleri **Başarısız** ("yayın durduruldu") veya **Yayınlanmadı** olarak kalabilir; durdurulan yayın dağıtım adımına geçmez. Ürünleri yeniden **Şimdi yayınla** ile gönderin ya da planın bir sonraki çalışmasını bekleyin.
* Yarıda kalan bir SCCM uygulaması veya Intune uygulaması hedefte eksik oluşturulmuş olabilir; **Bakım** penceresinden (hedefteki nesneler) kontrol edin, gerekirse **Yeniden gönder** ya da kaldırıp yeniden yayınlayın ([Hedefteki nesneler](../yazilim-yonetimi/hedefteki-nesneler.md)).
* Takılmanın nedenini **Kayıtlar › Hatalar** ve **Kayıtlar › Yayın** sekmelerinde araştırın: hedef sisteme bağlantı kopması, çok büyük bir paket, yanıt vermeyen bir dağıtım noktası gibi.
