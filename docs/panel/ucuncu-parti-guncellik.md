# 3. parti yama uyumu

[English](../../docs-en/panel/ucuncu-parti-guncellik.md)

Bu kart, envanterinizdeki üçüncü parti kurulumların ne kadarının kataloğun **son sürümünde** olduğunu gösterir.

## Envanter kaynağı

Kartın tüm sayıları **tek bir envanter kaynağından** gelir: **SCCM** veya **Intune**.

* Lisansınız iki kaynağı da kapsıyorsa kart başlığında **Envanter kaynağı** seçicisi görünür (**SCCM** / **Intune**). Her kaynak ayrı hesaplanır; seçiminiz bu tarayıcıda hatırlanır.
* Tek kaynak varsa kaynağın adı başlıkta etiket olarak yazar.
* Lisans kapsamında envanter kaynağı yoksa kartta "Lisans kapsamında envanter kaynağı yok" yazar.

Başlıktaki **N cihaz envanterde** etiketi, seçili kaynağın envanterinde yazılım bilgisi bulunan cihaz sayısıdır.

## Yama uyumu oranı

Kartın büyük sayısı yama uyumu oranıdır:

**Yama uyumu oranı = Güncel ÷ (Güncel + Eski sürüm)**

| Değer | Anlamı |
|---|---|
| **Güncel** | Kataloğun son sürümünde olan kurulumlar. |
| **Eski sürüm** | Katalogda daha yeni sürümü bulunan kurulumlar. |
| **Katalog dışı** | Katalogda karşılığı bulunmayan kurulumlar. Bu kurulumlar orana katılmaz. |

**Katalog dışı** sayısı kurulum sayar: cihaz × uygulama adı birleşimi, ürün sayısı değil. Orana katılmaz ve üç durumu içerir: Easy2Patch kataloğunda hiç ürünü olmayan uygulamalar, ürünü katalogda olup **sürüm hattı katalogda bulunmayan** kurulumlar (ör. katalogda bir ürünün 8, 10 ve 11 sürüm hatları varken cihazdaki 9.x hattı) ve bir katalog paketine bağlanıp **kurulu sürümü okunamadığı** için karşılaştırılamayan kurulumlar. SCCM kaynağında sayıya tıklayınca **Katalog Dışı Uygulamalar** raporu açılır ([Rapor kataloğu](../raporlar/rapor-katalogu.md#katalog-dışı-uygulamalar-sccm)); sayı raporu görüntüleme ve SCCM uygulama yetkisi gerektirir, yoksa düz metin kalır.

Her cihazdaki her kurulum ayrı sayılır: bir ürün 100 cihazda kuruluysa 100 kurulumdur. Oran %80 ve üstündeyse yeşil, %60–80 arasında sarı, %60'ın altında kırmızı gösterilir. Çubuk grafik üç değerin oranını, altındaki açıklama sayıları gösterir.

## Güncellenmesi gereken yazılımlar

En çok cihazda eski sürümü bulunan ürünler (en fazla altı) listelenir. Her satırda:

* ürün adı ve üreticisi,
* envanterde görülen kurulu sürümler ve kataloğun **son sürüm**ü,
* güncellenmesi gereken **cihaz** sayısı,
* **Yayına al** düğmesi bulunur.

**Yayına al**, ürünü seçili kaynağın kanalında açar: SCCM kaynağında **Uygulamalar (SCCM)**, Intune kaynağında **Intune Uygulamaları**. Düğme ürünü hemen yayınlamaz; ürün listede seçili ve ayrıntısı açık olarak gelir, oradan plana ekleyebilir ya da hemen yayınlayabilirsiniz. Düğme yalnız o kanalda değişiklik yetkiniz varsa görünür.

Eski sürümü olan ürün yoksa "Eşleşen tüm kurulumlar güncel." yazar. **Yazılım yönetimine git** bağlantısı ilgili kanal sayfasını açar.

## Sayılar ve açılan liste

SCCM kaynağında ürün satırlarındaki **cihaz** sayısı, sayıya tıklayınca açılan **Ürün – Makineler (sanal durum)** raporuyla **aynı hesaplamadan** gelir: sayı, açılan listede güncellemesi gereken makinelerin sayısıdır. Hesaplama saatte bir yenilenir; ürünler de aynı hesaplamayla seçilir (en çok makinede güncelleme gereken ürünler).

* Kartın altında **Veriler saatlik olarak yenilenir · Son hesaplama: ss:dd** yazar. Açılan raporun başlığında da aynı an **Hesaplandı** olarak görünür.
* Raporda **Yenile**'ye basarsanız liste hemen yeniden hesaplanır; kart bir sonraki açılışta bu sonucu gösterir.
* Sayı henüz bu hesaplamadan gelmiyorsa (ilk kurulumdan sonraki ilk saat, rapor sonuç önbelleği kapalı ya da SCCM bağlantısı yok) sayı tıklanamaz; kartın altında **Veriler düzenli aralıklarla yenilenir** yazar.
* Çok büyük ortamlarda açılan liste satır sınırına ulaşırsa rapor bunu belirtir; raporun **Güncelleme gereken makine** kutusu kartla aynı sayıyı gösterir.
* Üstteki yama uyumu oranı ve Güncel / Eski sürüm / Katalog dışı sayıları envanter görüntüsünden gelir ve birkaç saatte bir yenilenir; ürün satırlarıyla aynı anda hesaplanmaz.
* Intune kaynağında Güncel / Eski sürüm / Katalog dışı sayıları Intune ürün – cihaz listesini o durumla açar.
