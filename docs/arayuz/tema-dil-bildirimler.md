# Tema, dil ve bildirimler

[English](../../docs-en/arayuz/tema-dil-bildirimler.md)

Üst çubuğun sağ tarafında arayüzün görünümünü ve dilini değiştiren seçiciler ile bildirim zili bulunur. Bu tercihler kullanıcıya ve tarayıcıya özeldir; diğer kullanıcıları etkilemez.

## Dil

**TR · EN · DE** seçicisiyle arayüz dilini Türkçe, İngilizce veya Almanca yapabilirsiniz. Seçiminiz bu tarayıcıda hatırlanır; ilk açılışta tarayıcınızın dili kullanılır.

Dil seçimi şunları da etkiler:

* Sunucudan gelen metinler (olay adları, kayıt özetleri, rapor kataloğu, bildirimler) seçtiğiniz dilde gösterilir.
* Dışa aktardığınız raporlar dışa aktarmayı isteyen kullanıcının dilinde üretilir.

Günlük dosyalarına, Windows Olay Günlüğü'ne ve SIEM'e yazılan metinlerin dili arayüz dilinden bağımsızdır; her kanal için ayrı ayarlanır ([Günlük ve entegrasyonlar](../ayarlar/gunluk-ve-entegrasyonlar/README.md)).

## Tema

**Tema** seçicisinde üç seçenek vardır:

| Seçenek | Etki |
|---|---|
| **Açık** | Açık renkli arayüz. |
| **Koyu** | Koyu renkli arayüz. |
| **Sistem** | İşletim sisteminizin açık / koyu tercihini izler. |

## Bildirimler

Zil simgesi Easy2Patch'in uygulama içi bildirimlerini gösterir. Okunmamış bildirim varsa zilin üzerinde kırmızı bir sayı, sol menüde **Kayıtlar** öğesinin yanında da aynı sayı görünür.

Bildirimler şu durumlarda oluşur:

* Bir kanal yayını tamamlandığında veya başarısız olduğunda (sonuç özeti ve yayın kaydına bağlantı ile),
* Sunucuda bir işlem beklenmedik bir hatayla sonuçlandığında,
* Denetim kaydı mühürlenemediğinde,
* **Olay kataloğunda** "Uyarı kuralı" gönderimi açık olan Warning, Error veya Critical seviyesindeki bir olay oluştuğunda.

Zile tıkladığınızda son bildirimler listelenir. Bir bildirime tıklamak onu okundu olarak işaretler ve varsa ilgili sayfayı açar (ör. yayın kaydı). **Tümünü okundu say** tüm bildirimleri okundu yapar; **Kayıtları aç** **Kayıtlar** sayfasına götürür.

Lisansınızın kapsamadığı kanalın bildirimleri (ör. WSUS lisansında SCCM ya da Intune yayını) zilde görünmez ve okunmamış sayısına katılmaz; lisans geçerli değilken yalnız lisans bildirimleri görünür. Bir bildirimin bağlantısı yalnız görüntüleme yetkiniz olan sayfaları açar; **Kayıtları aç** için **Kayıtlar** görüntüleme yetkisi gerekir.

Bildirimler canlı olarak gelir; sayfayı yenilemeniz gerekmez.

> [!NOTE]
> Bildirimleri e-posta veya Teams ile de almak için **Ayarlar › Uyarılar** altındaki [Bildirim kanalları](../ayarlar/uyarilar/bildirim-kanallari.md) ve [Uyarı kuralları](../ayarlar/uyarilar/uyari-kurallari.md) sayfalarını kullanın.

## Ekrandaki kısa iletiler

Bir işlem başladığında, tamamlandığında ya da hata verdiğinde sağ altta kısa süreli iletiler görünür (ör. "Ayarlar kaydedildi", "Yayın başlatıldı"). Hata iletileri nedeni de gösterir; aynı ileti tekrar ediyorsa [Sorun giderme](../sorun-giderme/README.md) bölümüne bakın.
