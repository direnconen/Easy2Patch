# Doğal dil arama

[English](../../docs-en/raporlar/dogal-dil-arama.md)

Raporları adını bilmeden, ne görmek istediğinizi bir cümleyle yazarak bulabilirsiniz. Arama kutusu **Raporlar** sayfasının en üstündedir; aynı arama komut paletinin **Raporlar** grubunda da çalışır ([Arama ve komut paleti](../arayuz/arama-ve-komut-paleti.md)).

## Nasıl yazılır?

Kutuya konuşma diliyle yazın. Örnekler:

* "yönetim için güncelleme uyumluluk özeti"
* "yeniden başlatma bekleyen sunucular"
* "WSUS eksik kritik güncellemeler"
* "iletişim kurmayan bilgisayarlar"
* "disk alanı azalan bilgisayarlar"
* "dağıtım noktalarında içerik durumu"
* "geçen hafta güncellemesi yüklenemeyen sunucular"

Cümlenizde **konu** (güncelleme, uygulama, disk, istemci), **kaynak** (SCCM / WSUS), **durum** (başarısız, eksik, bekleyen), **kapsam** (sunucu, istemci, bir koleksiyon veya grup adı) ve **tarih** ("son 30 gün", "geçen ay") belirtmek sonucu netleştirir. Olumsuz ifadeler de anlaşılır.

## Sonuç

Arama, cümleye en uygun raporu bulur ve şunları gösterir:

* **Eşleşme gücü:** **Güçlü eşleşme**, **Olası eşleşme** veya **Zayıf eşleşme**.
* **Uygulanacak filtreler:** Cümleden çıkarılan filtreler ve hangi ifadeden geldikleri (ör. "'sunucular' ifadesinden"). Rapor bu filtrelerle açılır.
* **Bu raporda uygulanamayan filtreler:** Cümlede geçen ama raporda karşılığı olmayan filtreler.
* **Neden bu rapor?:** Eşleşmenin gerekçesi.
* **Bu raporda karşılığı olmayan kelimeler** ve **Anlaşılmayan kelimeler**.

**Aç** düğmesi raporu filtrelerle açar.

### Birden fazla olası rapor

"Birden fazla rapor uygun görünüyor; doğru olanı seçin veya cümleye konu / kaynak ekleyin." iletisi görünürse **Diğer olası raporlar** listesinden seçebilir ya da önerilen netleştirmeleri kullanabilirsiniz: "… belirtin:" satırındaki seçeneklerden birine tıklamak ("Cümleye '…' ekle") ilgili kelimeyi cümlenize ekler.

### Kısmi eşleşme ve sonuç yok

* **Kısmi eşleşme:** "Cümledeki kelimeler anlaşıldı ancak hiçbir rapor bu birleşime tam uymuyor." En yakın raporlar listelenir.
* **Sonuç yok:** "Bu ifadeye uyan bir rapor bulunamadı. Konu, kaynak (SCCM / WSUS) veya durum belirten bir kelime ekleyin." Kaynak adları lisansın kapsadığı kaynaklardan üretilir; lisansınız yalnız WSUS'u kapsıyorsa kaynak adı geçmez.
* Yazım hatalarında **Şunu mu demek istediniz?** önerisi çıkar.

## Geri bildirim

Sonucun altında **Bu sonuç doğru muydu?** sorusu bulunur:

* **Evet, doğru rapor** — geri bildiriminiz kaydedilir.
* **Hayır, doğru rapor başka** — **Doğru rapor hangisi?** listesinden doğru raporu seçebilirsiniz. Cümle, seçtiğiniz raporla birlikte arama sözlüğüne **önerilen ifade** olarak iletilir; yönetici onayından sonra aramalarda kullanılır.

## Arama sözlüğü (yöneticiler için)

Aramanın kurumunuzun dilini daha iyi anlaması için **Arama sözlüğü** sayfası kullanılır. Sayfa menüde yer almaz; Easy2Patch adresinin sonuna `/settings/search-lexicon` ekleyerek açılır ve ayarları görüntüleme yetkisi gerektirir.

| Sekme | Ne yapılır |
|---|---|
| **İnceleme kuyruğu** | Son aramalardan sözlüğe eklenmesi gerekenler: anlaşılmayan kelimeler, sonuç bulunamayan cümleler, yanlış bulunan aramalar (👎) ve geri bildirimden gelen **önerilen ifadeler**. Önerilen bir ifadeyi **Onayla** ile hemen kullanıma alabilir, **Kavrama bağla** veya **Rapora bağla** ile sözlüğe ekleyebilirsiniz. Üstte dönem seçimi ve arama istatistikleri (arama, rapor bulunan, kısmi eşleşme, sonuç yok, doğru / yanlış) bulunur. |
| **Sözlük eklemeleri** | Eklediğiniz **eş anlamlılar** (ör. "çuvallayan" → Başarısız) ve **ifade → rapor** bağlantıları (ör. "aylık yama toplantısı listesi" → Haftalık Eksik Güncelleme Aksiyon Listesi). İfadeye en fazla birkaç parametre değeri bağlanabilir; rapor bu değerlerle açılır. Her ekleme rapor tanımlarına göre denetlenir; uygun olmayan ekleme gerekçesiyle reddedilir. |
| **Cümle dene** | Bir cümlenin kelime kelime nasıl anlaşıldığını gösterir: kavramlar, tarih ve eşik ifadeleri, puan bileşenleri, uygulanacak ve uygulanamayan filtreler. Denemeler arama günlüğüne yazılmaz. |
| **Değişiklik geçmişi** | Sözlük eklemelerindeki her değişiklik, zamanı ve önceki / sonraki hâliyle (en yeni üstte). |
| **Dışa / içe aktar** | Tüm eklemeleri JSON dosyası olarak indirir; başka bir sunucuya aktarmak veya yedeklemek için kullanılır. İçe aktarırken **Mevcut eklemelerle birleştir** veya **Mevcut eklemelerin yerine geçsin** seçilir; dosyada uygun olmayan bir kayıt varsa hiçbir değişiklik yapılmaz. |

Arama günlüğü ve sözlük eklemeleri yalnız Easy2Patch sunucusunda tutulur; kullanıcı adı veya adres bilgisi kaydedilmez. Kaydedilen bir sözlük değişikliği aramalara hemen yansır ve aynı cümle her zaman aynı sonucu verir.
