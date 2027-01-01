# Gönder menüsü

[English](../../docs-en/yazilim-yonetimi/gonder-menusu.md)

**Gönder menüsü**, Yazılım Yönetimi dışındaki ekranlarda bir ürünün adına tıkladığınızda açılır. Ürünü hangi kanala göndereceğinizi siz seçersiniz; ürün adına tıklamak sizi doğrudan SCCM kanalına götürmez.

Menü şu ekranlarda ürün adına tıklayınca açılır:

* **CVE › CVE listesi** — Ürün sütunu ve CVE kaydındaki **Etkilenen ürünler**
* **CVE › Kurulu sürümler** — Ürün sütunu
* **Panel** — Üçüncü taraf yama uyumu kartındaki ürün adları
* Genel arama (**Ctrl+K**) — ürün sonuçları

## Menüde ne görünür

Menüde, **lisansınızın kapsadığı**, **görüntüleme izniniz olan** ve ürünün **kataloğunda bulunduğu** kanallar için birer blok vardır. Lisanssız kanallar ve ürünün katalog karşılığı olmayan kanallar hiç gösterilmez.

| Kanal | Etiket |
|---|---|
| **SCCM uygulaması** | Yeni kurulum da yapabilir |
| **WSUS güncellemesi** | Yalnız kurulu cihazları günceller |
| **Intune uygulaması** | Yeni kurulum da yapabilir |
| **Intune güncellemesi** | Yalnız kurulu cihazları günceller |

Her blokta ürünün o kanaldaki **durumu** (**Yayınlanmadı**, **Yayınlandı**, **Dağıtıldı**, **Başarısız**, **Süresi geçmiş**; plandaysa **Planlı** etiketi) ve kanalın kendi kaynağından gelen **kurulu cihaz sayısı** yer alır. Ardından kanalın eylemleri sıralanır:

* **Zamanlanmış plana ekle** — ürünü kanalın planına ekler ([Zamanlanmış plan](zamanlanmis-plan.md)).
* **Şimdi yayınla** — tek seferlik yayın ([Şimdi yayınla](simdi-yayinla.md)).
* **Şimdi yayınla ve dağıt** — yalnız SCCM ve Intune uygulamalarında; yayınlar ve dağıtır.
* **Kanal sayfasında aç** — ürünü kanalın liste sayfasında seçili olarak açar.

Eylemler kanal sayfasındaki satır menüsüyle **aynı kurallara** uyar: yazma izniniz yoksa yalnız durum ve **Kanal sayfasında aç** görünür; kanal kilitliyse (çalışan bir yayın varsa) yerine "Bu kanalda bir yayın çalışıyor" notu görünür; hedefe bağlantı kopuksa yayın eylemleri nedeni yazılı olarak pasif görünür; özel uygulama kapalıysa plana ekleme ve yayın sunulmaz; zaten güncel yayınlanmış ürün için **Şimdi yayınla** görünmez. **Şimdi yayınla** ve **Şimdi yayınla ve dağıt**, kanal sayfasındaki aynı yayın penceresini açar; bu gönderim için eylem, amaç, bitiş zamanı ve hedefler orada değiştirilebilir.

Sonuçlar her zamanki yerlerde görünür: **Dağıtım kayıtları** ve kanalın **Etkin yazılımlar** listesi.

## Etkilenen ürünleri toplu göndermek için (CVE listesi)

1. **CVE › CVE listesi**'nde CVE satırlarının başındaki kutuları işaretleyin (sütun başlığındaki kutu sayfadaki tüm satırları seçer). Seçim sayfalar arasında korunur. Katalog ürünü olmayan satırlar seçilemez.
2. Araç çubuğundaki **Etkilenen ürünleri gönder (N)** düğmesine tıklayın. N, seçilen CVE'lerin **ürün sayısıdır**: aynı ürünü etkileyen birden çok CVE seçmiş olsanız da ürün bir kez sayılır.
3. Açılan pencerede **Gönderilecek kanal**'ı seçin, ardından **Ne yapılsın?** için **Şimdi yayınla**, **Şimdi yayınla ve dağıt** (yalnız uygulama kanalları) ya da **Zamanlanmış plana ekle**'yi seçin.
4. Pencere, kanala gidecek ürün sayısını ve **gönderilmeyecek** ürünleri nedenleriyle listeler:
   * **Bu kanalın kataloğunda yok** — ürünün seçilen kanalda karşılığı yok.
   * **Özel uygulama kapalı** — özel uygulama devre dışı.
   * **Gönderilecek yeni bir şey yok** — ürün zaten güncel olarak yayınlanmış (ya da planda).
5. **Devam et (N)** düğmesi, kalan ürünler için kanal sayfasındaki yayın penceresini (ya da plana ekleme penceresini) açar.

Kanalın tamamını ilgilendiren engeller (yazma izni yok, çalışan yayın, bağlantı kopuk) ürün başına değil, pencerede bir kez belirtilir ve **Devam et**'i pasif bırakır.

> [!NOTE]
> Bir kanalın ürün listesi sunucu yeniden başladıktan sonra hazırlanırken menüde "Kanal listesi hazırlanıyor" yazar; liste hazır olunca menü kendiliğinden tamamlanır.
