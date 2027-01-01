# Haftalık özet

[English](../../docs-en/panel/haftalik-ozet.md)

**Haftalık özet** sayfası seçili dönemde (hafta, ay veya yıl) katalogda yayımlanan güncellemeleri, kapattıkları açıkları ve ortamınızdaki etkilerini listeler. Üstteki göstergeler (yeni güncelleme, kapatılan açık, kritik, KEV, etkilenen ürün ve cihaz, planda veya yayında, kurulu ama planda değil) ile altındaki liste aynı kayıttan gelir; sayı ile liste birbirini tutar.

## Kartlarla listeyi süzme

Üstteki kartların her biri aynı zamanda bir süzgeçtir: karta basınca hem **Yüksek skorlu güncellemeler** bölümü hem alttaki güncelleme listesi o karta göre süzülür, kart seçili görünür. Aynı karta yeniden basınca süzgeç kalkar. **Yeni güncelleme** kartı "tümü" demektir: hiçbir süzgeç seçili değilken seçili görünür, basınca diğer bütün seçimleri kaldırır.

| Kart | Listede kalanlar |
|---|---|
| Yeni güncelleme | Dönemin bütün güncellemeleri (varsayılan) |
| Kapatılan açık | En az bir CVE kapatan güncellemeler |
| Kritik (CVSS ≥ 9) | En yüksek CVSS puanı 9 ve üstü olanlar |
| Aktif sömürülen (KEV) | CISA KEV listesindeki bir açığı kapatanlar |
| Ortamınızı etkileyen | Envanterinizde kurulu bir ürünü güncelleyenler |
| Etkilenen cihaz | Eski sürümü kurulu cihazı olan güncellemeler (Ortamınızı etkileyen ile aynı satırlar) |
| Planda veya yayında | En az bir kanalda planlanmış, yayınlanmış, dağıtılmış ya da yayını başarısız olanlar |
| Kurulu, planda değil | Envanterinizde kurulu olduğu hâlde hiçbir kanalda planlanmamış ve yayınlanmamış olanlar |

* Birden çok kart birlikte seçilebilir; listede **seçili kartların hepsine** uyan güncellemeler kalır (ör. KEV + Ortamınızı etkileyen = ortamınızda kurulu ve aktif sömürülen açığı kapatan güncellemeler).
* Süzgeç seçiliyken listenin üstünde kaç güncellemenin gösterildiği ve **Süzgeci temizle** düğmesi görünür. Seçili kartlara uyan güncelleme yoksa liste yerine bunu söyleyen ileti gösterilir.
* Seçim adres çubuğunda taşınır (`?f=kev,env`): sayfa yenilendiğinde korunur, bağlantı paylaşıldığında aynı süzgeçle açılır. Hafta, ay ve yıl görünümlerinin hepsinde çalışır.
* Envanter kaynağı lisanslı ve bağlı değilse **Ortamınızı etkileyen**, **Etkilenen cihaz** ve **Kurulu, planda değil** kartlarında tire (—) görünür; bu kartlar o durumda süzgeç olarak kullanılamaz.
* **Kapatılan açık** kartındaki sayı ayrık CVE sayısıdır, süzgeç ise güncelleme satırlarını gösterir; bu yüzden karttaki sayı ile kalan satır sayısı farklıdır. Diğer kartlarda (cihaz sayısı gösteren **Etkilenen cihaz** dışında) karttaki sayı kalan satır sayısına eşittir.

## Biten haftanın kaydı ve geç gelen kalemler

Biten hafta (Pazartesi–Pazar) **Pazartesi 06:00**'da **Haftalık özet anlık görüntüsü** göreviyle kayda alınır ve sonraki açılışlarda bu kayıttan okunur. Katalog saatlik eşitlendiği için bir güncelleme, yayın tarihi o haftaya düşse bile kayıttan **sonra** kataloğa girebilir (ör. Pazar günü yayımlanıp Salı günü kataloğa düşen bir ürün).

Bu yüzden görev **her gün 06:00**'da çalışır ve hafta bittikten sonraki **7 gün boyunca** biten haftanın kaydını yeniden hesaplar:

* Yeniden hesaplama kaydı **değiştirmez, birleştirir**: kayıttaki kalemler her zaman korunur (ürünün yeni sürümü çıkıp katalogda eski sürüm kalemi görünmez olsa bile geçen haftanın kalemi listeden kaybolmaz); katalogda sonradan gelen, yayın tarihi o haftaya düşen kalemler eklenir. Aynı ürünün farklı sürümü ayrı kalemdir.
* Sayılar birleşik listeden yeniden hesaplanır. Kalem eklenmediyse ve kalemlerin durumu değişmediyse kayıt yazılmaz (hesaplanma zamanı değişmez).
* 7 gün dolunca hafta **kesinleşir**; sonraki günlerde eski haftanın kaydına bir daha dokunulmaz (sonradan gelen kalem eklenmez).
* Sayfadaki **hesaplanma zamanı** son güncellemenin zamanını gösterir.
* Haftalık özet bildirimi (**Ayarlar › Bildirimler › Haftalık özet gönderimi**; e-posta / Teams) yalnızca **ilk yazımda bir kez** gönderilir. Günlük birleştirmede tekrar gönderilmez. İlk yazım normalde Pazartesi 06:00'dır; görev o gün çalışmadıysa (ör. servis kapalıydı) ilk yazım — ve bildirim — görevin çalıştığı ilk gün yapılır.
* Bir ürün kanallardan birinin listesi okunamadığı bir günde hesaplandıysa, o gün mevcut kalemlerin durumu güncellenmez; yalnızca yeni kalemler eklenir. Okunamayan kanalın kaydedilmiş durumu korunur, ayrık CVE sayısı katalog okunamazsa önceki değerinde kalır.

> [!NOTE]
> **Kayıtlar › Görevler** sekmesinde **Haftalık özet anlık görüntüsü** görevini **Şimdi çalıştır** ile elle çalıştırabilirsiniz: aynı birleştirmeyi hemen yapar. Bildirim yalnızca **kayıt gerçekten değiştiyse** (yeni kalem eklendi ya da bir kalemin durumu güncellendi) ve ayar açıksa yeniden gönderilir; değişiklik yoksa gönderilmez. Görev satırının iletisi "N kalem, geç gelen: K" gibi kaç kalemin yeni eklendiğini söyler (değişiklik yoksa "değişmedi"). Free lisansta görev çalışmaz.

Ay ve yıl görünümleri kayıttan değil, o anki katalogdan hesaplanır.
