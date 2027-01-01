# Sık sorulan sorular

[English](../../docs-en/sorun-giderme/sss.md)

## Yayın ve plan

**Bir ürünü plana eklemek onu hemen yayınlar mı?**
Hayır. **Zamanlanmış plana ekle** yalnız ürünü kanalın planına alır; ürün bir sonraki planlı çalışmada yayınlanır. Hemen göndermek için **Şimdi yayınla**'yı kullanın ([Zamanlanmış plan](../yazilim-yonetimi/zamanlanmis-plan.md), [Şimdi yayınla](../yazilim-yonetimi/simdi-yayinla.md)).

**Elle yayın planı değiştirir mi?**
Hayır. **Şimdi yayınla** tek seferliktir; plan olduğu gibi kalır ve sonuç satırda "elle" olarak işaretlenir.

**Plandan çıkarmak hedefteki nesneyi siler mi?**
Hayır. Ürün yalnız sonraki planlı çalışmalara dahil edilmez. Hedefteki nesneyi kaldırmak için **Hedefteki nesne** grubundaki kaldırma işlemlerini kullanın.

**Aynı ürünü birden fazla kanalda yayınlayabilir miyim?**
Evet. Her kanal bağımsızdır: bir ürün hem **Uygulamalar (SCCM)** hem **Güncellemeler (WSUS)** planında olabilir. Ürünün **Process çakışması** özel ayarı tüm kanallarda geçerlidir; kurulum özel ayarlarının **Genel** bölümü SCCM ve Intune'da ortaktır.

**Bir kanalda yayın sürerken başka bir kanalda yayın yapabilir miyim?**
Evet. Kilit kanal başınadır; diğer kanallar etkilenmez ([Yayın penceresi ve kilit](../yazilim-yonetimi/yayin-penceresi-ve-kilit.md)).

**WSUS'a yayınlanan güncellemeleri ayrıca onaylamam gerekir mi?**
Evet. **Güncellemeler (WSUS)** kanalı güncellemeyi WSUS'a yayınlar; onay ve dağıtım WSUS'ta ya da SCCM'de (yazılım güncelleştirme grupları, otomatik dağıtım kuralları) kurumunuzun yama süreciyle yapılır.

**Easy2Patch istemcilere ayrı bir yazılım kurar mı?**
Hayır. Easy2Patch mevcut SCCM, WSUS ve Intune altyapınızı kullanır; güncellemeler istemcilere bu sistemlerin kendi istemcileriyle ulaşır. Process çakışması denetimi yayınlanan paketin içinde gelir.

## Sayılar ve veriler

**Kurulu cihaz sayıları neden hemen değişmiyor?**
Envanter ve ürün istatistikleri Easy2Patch servisi tarafından varsayılan olarak üç saatte bir yenilenir. Dağıtımdan sonra istemcilerin envanter göndermesi de zaman alır ([Görevler](../kayitlar/gorevler.md)).

**Listede "—" ne anlama geliyor?**
O sayı için envanter verisi yok: ilgili veritabanı bağlantısı tanımlı değil, envanter henüz toplanmadı ya da ürün hiçbir cihazda bulunmuyor.

**Bazı katalog ürünleri neden listede yok?**
Free lisansta yalnız ücretsiz katalog ürünleri listelenir. Ayrıca bir katalog ürününün o kanal için paketi yoksa ürün o kanalda listelenmez.

**Panelde "Katalog dışı" kurulumlar ne demek?**
Envanterde bulunan ama katalogda karşılığı olmayan yazılımlardır; yama uyumu oranına katılmazlar. Bunları yönetmek için özel uygulama olarak ekleyebilirsiniz ([Özel uygulamalar](../yazilim-yonetimi/ozel-uygulamalar.md)).

## Lisans

**Free lisansla ne yapabilirim?**
Yalnız **Güncellemeler (WSUS)** kanalını, katalogdaki ücretsiz ürünlerle kullanabilirsiniz ([Lisans türleri](../baslarken/lisans-turleri.md)).

**Lisansım biterse ne olur?**
Easy2Patch hiçbir kanalı çalıştırmaz ve katalog eşitlenmez; Free lisans özelliklerine de düşmez. Yalnız lisansı yenilemek için gereken sayfalar açık kalır. Daha önce hedef sistemlere yayınlanmış nesneler yerinde kalır.

**Lisans neden bu sunucuya bağlı?**
Lisans, Easy2Patch sunucusunun makine kimliğine bağlanır. Sunucuyu değiştirecekseniz destek ekibine makine kimliğiyle başvurun.

## Kurulum ve taşıma

**Ayarlarımı yeni bir sunucuya nasıl taşırım?**
Eski sunucuda **Ayarları dışa aktar** (gizli bilgiler dahil, parolalı), yeni sunucuda **Ayarları içe aktar** kullanın. Veritabanını taşıyorsanız ayar aktarımına gerek kalmaz ([Ayarları dışa / içe aktarma](../ayarlar/ayarlari-disa-ice-aktarma.md)).

**Easy2Patch 3 ayarlarımı kullanabilir miyim?**
Evet; Easy2Patch 3 ayar dosyasını **Ayarları içe aktar** ile uygulayabilirsiniz.

**Yükseltmede verilerim silinir mi?**
Hayır. Yükseltmeler yalnız ekleme yapar ve değişiklikten önce veritabanının yedeğini alır ([Veritabanı oluşturma ve yükseltme](../kurulum/veritabani.md)).

## Güvenlik ve gizlilik

**Easy2Patch dış hizmetlerle hangi bilgileri paylaşır?**

* **Katalog eşitleme:** katalog indirilir.
* **Kurulu sürüm değerlendirmesi** (açıksa): yalnız ürün kimliği ve kurulu sürüm gönderilir; cihaz adları gönderilmez.
* **Lisans işlemleri:** lisans hesabınız, makine kimliği ve kayıt bilgileri lisans hizmetine gönderilir.
* **Geri bildirim gönder:** yalnız yazdığınız mesaj ve ürün bilgisi iletilir.
* Kurulum dosyaları üreticilerin adreslerinden indirilir.

**Captcha için dış bir hizmet kullanılıyor mu?**
Hayır. Captcha kodu Easy2Patch sunucusunda üretilir ve doğrulanır.

**Kayıtlar silinebilir mi?**
Hayır. Denetim kayıtları yalnız eklenir; zincirlenir ve mühürlenir ([Bütünlük doğrulama](../kayitlar/butunluk-dogrulama.md)).

## Arayüz

**Arayüz dili nasıl değiştirilir?**
Üst çubuktaki **TR · EN · DE** seçicisiyle. Seçim tarayıcınızda hatırlanır ([Tema, dil ve bildirimler](../arayuz/tema-dil-bildirimler.md)).

**Plan saatleri hangi saat dilimine göre?**
Kanal planları sunucunun saat dilimine göredir; son ve sonraki çalışma zamanları sizin saatinizle gösterilir. Zamanlanmış raporlarda saat, planı oluşturan kişinin saat dilimiyle girilir.

**Yükseltmeden sonra bir sayfa açılmıyor ya da "Sayfa yüklenemedi" ekranı çıkıyor. Ne yapmalıyım?**
Yükseltmeden önce açılmış bir tarayıcı sekmesi, yeni sürümde artık bulunmayan sayfa dosyalarını isteyebilir. Easy2Patch bu durumda sayfayı bir kez kendiliğinden yeniler ve yeni sürümle açar; çoğu zaman fark edilmez. Sayfa bir dakika içinde yine açılamazsa **Sayfa yüklenemedi** ekranı çıkar: **Yenile** düğmesiyle yeniden deneyin ya da **Ana sayfaya dön** ile başlangıç sayfasını açın. Sorun sürerse tarayıcı önbelleğini temizleyin. Beklenmeyen bir arayüz hatasında **Beklenmeyen bir hata oluştu** ekranı çıkar; sayfayı yenileyin, sorun sürerse destek ekibine (support@easy2patch.com) bildirin. Açık bir sayfanın üstünde açılan bir pencere (örneğin **Gönder**) ya da seçilen arayüz dili yüklenemezse sayfa kendiliğinden yenilenmez (doldurduğunuz bilgiler kaybolmasın diye); **Sayfanın bir bölümü yüklenemedi** uyarısındaki **Yenile** düğmesini kullanın. Bu durumlar sunucunun olay günlüğüne yazılır (olay 4424 / 4425; aynı kullanıcı ve sayfa için saatte en çok bir kez; yalnız sayfa adresi, hata türü, sürüm ve hata iletisinin ilk satırı; adres sorguları, e-posta adresleri ve kimlikler maskelenir, sayfa verisi gönderilmez), bkz. [Olay kataloğu](../kayitlar/olay-katalogu.md).
