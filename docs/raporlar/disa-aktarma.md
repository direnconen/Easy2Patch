# Dışa aktarma ve yazdırma

[English](../../docs-en/raporlar/disa-aktarma.md)

## Dışa aktarma

Rapor sayfasındaki **Dışa aktar** menüsü raporu **geçerli filtrelerle** bir dosyaya aktarır. Menüde sunucunun desteklediği biçimler iki grupta listelenir:

| Grup | Biçimler |
|---|---|
| **Belge** | PDF · Word · PowerPoint · HTML · PNG görüntü |
| **Veri** | Excel (.xlsx) · CSV · JSON · XML |

Her biçimin yanında tahmini boyut bilgisi gösterilebilir. Bir biçimi seçtiğinizde sağ altta "Dışa aktarılıyor — … — PDF hazırlanıyor…" iletisi görünür; dosya hazır olduğunda indirilir ve "Dışa aktarma tamamlandı" iletisinde dosya adı ile boyutu yazar.

* Dışa aktarılan dosya, dışa aktarmayı isteyen kullanıcının **dilinde** ve **saat diliminde** üretilir.
* Sonuç son çalıştırmayla aynıdır; raporu yeniden çalıştırmadan aynı veri aktarılır.
* "Dışa aktarma uyarılarla tamamlandı" iletisi, dosyanın üretildiğini ama bazı parçaların (ör. grafik görüntüleri) eklenemediğini gösterir; uyarının ayrıntısı iletide yazar.
* "Bu biçim sunucuda kullanılamıyor." iletisi, sunucunun o biçimi üretemediğini gösterir. PDF ve PNG çıktıları için sunucuda Microsoft Edge kurulu olmalıdır ([Sistem gereksinimleri](../baslarken/sistem-gereksinimleri.md)).

Bir tablonun yalnız satırlarına ihtiyacınız varsa tablonun **CSV indir (N satır)** düğmesi o tablonun süzülmüş satırlarını doğrudan indirir. Grafikler **PNG indir** ile tek tek kaydedilebilir.

### Biçime göre içerik

* **SQL metni yalnız JSON ve XML dışa aktarımlarında** bulunur. Excel, HTML, PDF, Word, PowerPoint ve CSV dosyalarında sorgu metni yoktur.
* **Excel:** **Parametreler** sayfasında iki sütun vardır: **Parametre** ve **Değer**. Raporun adı, kategorisi ve çalıştırma zamanı sayfanın üstünde, parametre tablosu altındadır. Sayfanın adı belge diline göre değişir (Parametreler, Parameters, Parameter); bu yüzden dosyayı betikle okuyorsanız sayfa adı yerine çalışma kitabındaki **`E2P_Parameters`** tanımlı adını kullanın. Gizli iç parametreler Excel'de görünmez.
* **HTML:** Tablo başlığı sabittir; sayfayı kaydırırken görünür kalır, yazdırmada her sayfada tekrarlanır. Raporlar ekranından **Dışa aktar** ile indirdiğiniz HTML dosyasında başlığa tıklayarak sütunu sıralayabilirsiniz; sayı ve tarih sütunları görünen metne değil değerine göre (10, 9'dan sonra gelir; tarihler takvim sırasına göre), metin sütunları alfabetik sıralanır. Aynı başlığa yeniden tıklamak sırayı ters çevirir. **Zamanlanmış rapor ekindeki** HTML dosyasında betik bulunmaz: sıralama yoktur, ancak sabit başlık ve tüm veri vardır. Bunun nedeni, e-posta geçitlerinin betikli HTML eklerini zararlı sayıp karantinaya alabilmesidir.
* **Bilgisayar Güncelleme Özeti:** Excel ve CSV dosyasında özet tablonun yanında her satırı bir makine ve update olan düz bir sayfa bulunur; böylece makine × update süzülebilir.
* **PDF ve zamanlanmış rapor:** grafikler varsayılan olarak ilk 10 kategoriyi gösterir ([Rapor görüntüleme](rapor-goruntuleme.md#grafikler)).

## Yazdırma

**Yazdır / PDF** düğmesi tarayıcınızın yazdırma penceresini açar. Raporu yazıcıya gönderebilir ya da tarayıcının "PDF olarak kaydet" seçeneğiyle dosyaya kaydedebilirsiniz.

**Dışa aktar › PDF** ise belgeyi sunucuda üretir: menü, filtre çubuğu ve etkileşimli öğeler gizlenir, başta raporun **Parametreler**'i (uygulanan filtreler) listelenir; rapor varsayılan değerlerle çalıştırıldıysa "Rapor varsayılan değerlerle çalıştırıldı." yazar. Paylaşacağınız ya da arşivleyeceğiniz belgeler için bu yolu tercih edin.

## Düzenli gönderim

Aynı raporu her hafta veya her ay belirli kişilere göndermek için raporu **Zamanla** düğmesiyle zamanlayın; ek olarak PDF, Excel veya CSV seçebilirsiniz ([Zamanlanmış raporlar](zamanlanmis-raporlar.md)).
