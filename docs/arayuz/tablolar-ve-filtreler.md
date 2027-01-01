# Tablolar, filtreler ve formlar

[English](../../docs-en/arayuz/tablolar-ve-filtreler.md)

Easy2Patch'teki listeler ve ayar formları aynı davranışları paylaşır. Bu sayfa her yerde geçerli olan kullanım şekillerini özetler.

## Sıralama

Bir sütun başlığına tıklayarak listeyi o sütuna göre sıralayabilirsiniz. Başlık menüsünde **Artan sırala**, **Azalan sırala** ve **Sıralamayı kaldır** seçenekleri bulunur. Sayısal sütunlar (ör. kurulu cihaz, CVSS) ilk tıklamada büyükten küçüğe sıralanır.

## Sütun süzgeçleri

Süzülebilen sütunların başlığında bir süzgeç simgesi bulunur. Süzgeç türü sütunun içeriğine göre değişir:

| Süzgeç | Kullanım |
|---|---|
| Metin | Kutunun yanındaki seçiciden **İçerir**, **İle başlar**, **İle biter**, **Eşittir** veya **İçermez** seçilir; yazdığınız metne göre satırlar kalır ya da elenir. Seçenekler tüm listelerde aynıdır. |
| Sayı | **En az** ve **En çok** değerleriyle bir aralık verirsiniz (ör. boyutu 100 MB'tan büyük ürünler). |
| Tarih | **Başlangıç** ve **Bitiş** tarihleriyle aralık verirsiniz. |
| Liste | Seçeneklerden bir veya birkaçını işaretlersiniz; uzun listelerde **Seçeneklerde ara** kutusu vardır. |
| Evet / Hayır | **Tümü**, **Evet** veya **Hayır**. |

Etkin süzgeçler tablonun üstünde "N sütun süzgeci etkin" satırında etiket olarak görünür. Etiketin çarpısı o süzgeci, **Süzgeçleri temizle** hepsini kaldırır. Hiçbir satır kalmazsa "Süzgeçlere uyan kayıt yok" yazar.

Büyük listelerde (ürün listeleri, hedefteki nesneler) sıralama ve süzgeç sunucuda uygulanır; yalnız görünen sayfa değil, tüm kayıtlar süzülür.

## Sayfalama

Uzun listelerin altında gösterilen aralık ("26–50 / 833"), sayfa başına satır sayısı (15, 25, 50 veya 100) ve sayfa düğmeleri (**İlk sayfa**, **Önceki sayfa**, **Sonraki sayfa**, **Son sayfa**) bulunur.

## Açıklama simgesi (?)

Alan, sütun ve kart başlıklarının yanındaki **?** simgesi o öğenin ne anlama geldiğini açıklar. Sayısal ayarlarda açıklamanın altında **En az**, **En çok** ve **Varsayılan** değerleri, açma / kapama ayarlarında varsayılan durum (**Açık** / **Kapalı**) gösterilir.

Açıklama balonu fareyle **?** üzerine gelindiğinde açılır, fare uzaklaşınca kapanır. **?** simgesine tıklamak (dokunmatik ekranda dokunmak) balonu sabitler: fare uzaklaşsa da açık kalır; sayfada başka bir yere tıklayınca ya da **Esc** tuşuna basınca kapanır. Klavyede **Tab** ile **?** simgesine gelindiğinde de balon açılır. **?** simgesine tıklamak yanındaki anahtarı, onay kutusunu ya da sütun sıralamasını değiştirmez.

## Ayar formları

* **Kaydet** düğmesi yalnız sayfada bir değişiklik yaptığınızda etkinleşir. Kayıt başarılı olduğunda "Ayarlar kaydedildi" iletisi görünür.
* Geçersiz bir değer girdiğinizde alan kırmızıyla işaretlenir ve neden geçersiz olduğu yazar (ör. "60 ile 3600 arasında bir değer girin."). İşaretli alanlar düzeltilmeden kaydedilemez: "Kaydetmeden önce işaretli alanları düzeltin."
* Bağlantı içeren sayfalarda **Sına** düğmesi girdiğiniz değerleri kaydetmeden dener; sonuç formun altında gösterilir.
* Parola, gizli anahtar ve web kancası adresi gibi değerler sunucuda şifreli saklanır. Kayıtlı bir değer ekranda maskeli görünür; alanı boş bırakır ya da değiştirmezseniz kayıtlı değer korunur.
* Rolünüz yalnız görüntülemeye izin veriyorsa sayfanın üstünde "Salt okunur görünüm: değişiklik yapamazsınız" yazar ve alanlar değiştirilemez.

## Pencereler

Açılan pencereler (onaylar, sihirbazlar, ayrıntılar) başlık çubuğundan tutularak sürüklenebilir. Geri alınamayan işlemler (silme, kaldırma, süresini doldurma) her zaman ayrı bir onay penceresiyle sorulur.
