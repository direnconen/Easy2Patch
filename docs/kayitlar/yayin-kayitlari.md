# Yayın kayıtları

[English](../../docs-en/kayitlar/yayin-kayitlari.md)

**Kayıtlar › Yayın** sekmesi her yayın çalışmasını bir **yayın bileti** olarak gösterir. Bir bilet; elle başlatılan bir yayını, bir planın çalışmasını, yeniden göndermeyi, süre doldurmayı veya kaldırmayı temsil eder.

## Yayın biletleri

Soldaki **Yayın biletleri** listesinde her bilet için:

* başlangıç zamanı,
* **Kanal** (Uygulamalar (SCCM), Güncellemeler (WSUS), Intune Uygulamaları, Intune Güncellemeleri),
* **Yayın türü** (**Zamanlanmış** / **Elle**),
* ürün sayısı ve varsa "N başarısız",
* durum (**Sürüyor**, **Tamamlandı**, **Başarısız**) ve **İlerleme**,
* **Başlatan** kullanıcı ve yayında kullanılan **Katalog** sürümü gösterilir.

Henüz yayın yoksa "Henüz yayın kaydı yok" yazar.

## Bilet ayrıntısı

Bir bilet seçtiğinizde sağda ayrıntısı açılır (seçim yapılmadıysa "Ürünleri görmek için bir bilet seçin"):

| Bölüm | İçerik |
|---|---|
| **Biletteki ürünler** | Her ürünün zamanı, sonucu (**Yayınlandı**, **Dağıtıldı**, **Başarısız**, **Atlandı**…) ve iletisi. **Ürünü aç** ürünü kanal sayfasında açar. |
| **Dağıtımlar** | Bu biletle oluşturulan dağıtım / atamalar ve sonuçları. |
| **Ne oldu?** | Bileti tek cümleyle anlatır: kim, ne zaman, hangi kanalda kaç ürün yayınladı ve sonuç. Başarısız ürün varsa ilk başarısız ürünün adı ve nedeni de yazılır (ör. `İlk hata: Contoso Agent 2.0 — Access denied.`); hedef sistemin hata metni varsa o, yoksa ürün satırındaki ileti. |
| **İlgili denetim kayıtları** | Biletle ilişkili **Etkinlik** kayıtları; **Tümünü gör** **Etkinlik** sekmesini bu bilete süzülmüş açar. |
| **Koşu notları** | Yalnız olduysa görünür: koşunun **Yayın kilitlerini kaldır** ile durdurulduğu, son SCCM takip eşitlemesinde takip kaydı olmayan Easy2Patch uygulaması sayısı (olay 3126 ile aynı sayım) ve zaman aşımına uğrayan işlem sayısı (olay 5109 ile aynı; hedefteki iş arkada sürebilir). Uygulamalar (SCCM) biletlerinde **Destek kontrol listesi** bağlantısı ne yapılacağını anlatır ([Uygulamalar (SCCM)](../yazilim-yonetimi/uygulamalar-sccm.md#destek-kontrol-listesi)). |
| **Yayın hataları (olay 5101)** | Başarısız ürün varsa görünür. **Hatalar** sekmesini olay 5101'e (ürün yayını başarısız) ve biletin günlerine süzülmüş açar; tek başarısız ürün varsa onun adıyla da süzer. SCCM'in tam hata metni bu kayıttadır. |
| **Takip kaydı hataları (olay 5121)** | Yalnız SCCM'de uygulaması olup takip kaydı tamamlanamayan ürün varsa görünür; **Hatalar** sekmesini olay 5121'e ve biletin günlerine süzülmüş açar. |

İletiyi destek talebine eklemek için **Kopyala** düğmesini kullanabilirsiniz.

## Başarısız bir yayını incelemek

1. **Yayın** sekmesinde başarısız bileti seçin.
2. **Biletteki ürünler** listesinde **Başarısız** satırın iletisini okuyun; ileti hangi adımda ve neden başarısız olduğunu söyler (ör. indirme hatası, hedefe bağlantı, içerik paylaşımı izni).
3. Gerekirse **İlgili denetim kayıtları**'ndan ayrıntılı olaylara geçin ya da **Yayın hataları (olay 5101)** bağlantısıyla **Hatalar** sekmesindeki ayrıntıyı açın.
4. Sorunu giderip ürünü kanal sayfasından yeniden yayınlayın.

Paneldeki **Son yayın** satırının oku ve bildirim zilindeki yayın bildirimleri de bu sekmeye götürür.

> [!NOTE]
> Eski yayın biletleri **Saklama temizliği** görevi tarafından saklama süresine göre budanır (varsayılan her gün 02:00). Ayrıntılı yayın geçmişi (bilet günlükleri, ürün ve dağıtım satırları) **Ayarlar › Günlük ve Entegrasyonlar › Günlük ayarları** sayfasındaki **Yayın geçmişi saklama (gün)** ayarına göre budanır (varsayılan 180 gün; 30–3650). Her ürünün (kanal başına) en yeni kaydı silinmez; ürün satırlarındaki son durum bundan etkilenmez. Denetim kayıtları (**Etkinlik**) budanmaz.

## Halka turu kayıtları

Halkalı dağıtımda **Halka ilerletme** görevi her 5 dakikada bir açık halkaları ölçer. Hiçbir şey yapmayan tur (halka geçmedi, açılmadı, bekletilmedi, yerini alan ya da kaldırılan sürüm yok, gönderim yeniden denenmedi, tur başı iş ve hata yok) **Yayın biletleri** listesinde görünmez ve sayılmaz, **Etkinlik** sekmesinde de "Yayın tamamlandı" satırı **yazmaz**; bu tur yalnızca ölçüm yapmıştır ve plan çalıştı anlamına gelmez. Bir halka geçtiğinde, açıldığında, bekletildiğinde, bir gönderim yeniden denendiğinde ya da bir hata olduğunda bilet listede kalır ve **Etkinlik** sekmesinde (**Tür** süzgeci: **Yayın**) **Halka turu · Google Chrome 157 · halka geçti** gibi ürün ve olayla bir satır yazılır. Hata varsa satır "kısmen tamamlandı" başlığıyla uyarı olarak yazılır ve **Halkalı dağıtım › Koşular** sekmesinde turu incelemenizi söyler. Önceki sürümlerin yazdığı satırlar değiştirilmez.

Kanalda turun tek işi son 14 günde dağıtılmış ürünlerin **yayılım izlemesiyse** (halkalı dağıtımda ölçülecek, açılacak ya da geçirilecek halka yoksa) görev **bilet açmaz**. İzleme yine 5 dakikada bir yapılır ve her ürünün son ölçümü kaydedilir. Ürünlerden biri sınırı aşarsa ya da ölçümü hata verirse görev bileti her zamanki gibi açar ve gereğini yapar (ör. beklenmeyen yayılımda dağıtımı askıya alır); bu bilette kanalın izlenen ürünlerinin hepsi görünür. Bu yüzden yalnız izleme yapılan günlerde listede halka turu bileti görmezsiniz. Bazı ürünlerin cihaz verisi henüz gelmemişse ya da kanalda ürünün dağıtımı bulunmuyorsa bu durum bilet açtırmaz; ölçüm veri geldiğinde yapılır. Bekleyen bir acil durdurma, onaylanmış ama henüz uygulanmamış bir sürdürme ya da yeniden denenecek bir askıya alma / geri getirme varsa görev yalnız izleme için de bileti açar; bu işler bilet içinde yapılır.

### Halka turu bileti nasıl okunur

Halka turu bir yayın değildir. Hiçbir ürünü yeniden yayınlamaz; ürünleri kontrol eder, gerekirse bir halkayı geçirir, açar ya da bekletir. Bilet listede **{kanal} · Halka turu · N halkalı · M izlenen** diye görünür. **Başlatan** alanında **Otomatik halka turu (5 dakikada bir)**, **Yayın türü** alanında **Otomatik (5 dakikada bir)** yazar.

**Ne oldu?** cümlesi turun kaç ürünü kontrol ettiğini ve bunların neden turda olduğunu söyler. Örnek:

> Otomatik halka turu 18 Kas 18:10 tarihinde Uygulamalar (SCCM) kanalında 3 ürünü kontrol etti: 2 ürün halkalı dağıtımda, 1 ürün son 14 günde dağıtıldığı için yayılım izlemesinde. Bu turda hiçbir halka ilerletilmedi; her ürünün durumu aşağıda.

Bir ürün tura üç nedenle girer. Satırın iletisinin başındaki etiket nedeni gösterir:

| Etiket | Neden turda | Satırda ne yazar |
|---|---|---|
| **Halkalı** | Ürün bir halka setine atanmış. | Halkanın adı ve sırası (ör. Pilot (2/3)) ile durumu: en az bekleme ne zaman doluyor, şu anki başarı oranı ve gereken oran, hangi şart tutmuyor, halka geçti / açıldı / beklemede. |
| **İzlenen** | Ürün bir halka setine atanmış ve son 14 günde gönderimi yapıldı (koşu dışında yapılan ya da birden çok halkaya giden gönderim; koşusu o arada bitmiş olabilir). Easy2Patch halkadaki ürünlerin gönderimlerini 14 gün boyunca **beklenmeyen yayılım** için izler: dağıtım beklenenden çok daha fazla cihaza giderse dağıtımı askıya alır. Halkaya alınmamış ürünün gönderimi izlenmez. | Hedef cihaz sayısı ve sınır, sorun olup olmadığı ve izlemenin biteceği tarih. |
| **Durdurma/temizlik** | Ürünün yalnız durdurma, askı, silme ya da kopya işi vardı. | Ürünün tura neden girdiği; halka ilerletilmez. |

Yayılım sınırı aşılırsa satırda aşılan ölçüt (hedef cihaz ya da yeni kurulum sayısı) sınırıyla yazar ve ürünün dağıtımı askıya alınır. Sürdürmek için **Halkalı dağıtım** ekranındaki durdurma çubuğundan sürdürme talebi açın. Devre kesici bir halkalı koşuyu durdurduğunda da satır bunu ölçütüyle söyler.

Ürün satırlarında **Sonuç** sütunu **Kontrol edildi** yazar; bu, tur o ürün için sorunsuz çalıştı demektir. Hata olan satırda **Başarısız** yazar. Halka notları (ör. halka açma penceresi dışında, onay bekleniyor, acil durdurma etkin) aynı iletide kendi dilinizde yazar. Tanınmayan bir not kodu olduğu gibi gösterilir, böylece hiçbir bilgi kaybolmaz.

> [!NOTE]
> Halka turu halkaya alınmamış ürünün gönderimini denetlemez. Önceki sürümler halkasız ürünlerin gönderimini de 14 gün izliyordu; bu yüzden eski biletlerde halkasız ürünler **İzlenen** satırıyla görünebilir. Güncellemeden sonraki ilk halka turu bu izlemeleri kapatır; ürün halkadan çıkarıldığında da açık izlemesi kapanır. Daha önce beklenmeyen yayılım yüzünden askıya alınmış halkasız bir dağıtım varsa olduğu gibi kalır; **Halkalı dağıtım** ekranındaki durdurma çubuğundan sürdürülür. Sürdürme onaylanınca ürün bir kez **Durdurma/temizlik** satırıyla tura girer.

> [!NOTE]
> Bu bölümden önceki sürümlerin yazdığı halka turu biletlerinde ürünün turda bulunma nedeni kayıtlı değildir. Bu biletlerde cümle yalnız toplam ürün sayısını verir ("halkalı ürünler ve son 14 günde dağıtılmış, yayılım izlemesindeki ürünler"), satırlarda da açıklama yazmaz.

## Ekrandaki ilerleme ve atlanan çalışmalar

* Yayın penceresindeki ve kanal şeridindeki ilerleme, yayın sunucuda çalışırken en çok **30 saniye** gecikmeyle güncellenir; gerçek durum ekrandakinden biraz ilerde olabilir. Yayın sonucu (bilet durumu ve ürün sonuçları) gecikmeden etkilenmez.
* Hiçbir şey değişmediyse zamanlanmış bir çalışma hiç başlamaz: bilet açılmaz, kanal kilitlenmez ve bu sekmede kayıt oluşmaz. Çalışma **Kayıtlar › Görevler** sekmesinde **atlandı: değişiklik yok** olarak görünür. Ayrıntı ve **Tam yayın denetimi aralığı (saat)** ayarı için bkz. [Genel ayarlar](../ayarlar/genel-ayarlar/genel.md#değişmemiş-çalışmaların-atlanması).
