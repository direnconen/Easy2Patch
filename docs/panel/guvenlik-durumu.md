# Güvenlik durumu

[English](../../docs-en/panel/guvenlik-durumu.md)

Bu kart, katalog ürünlerine bağlı CVE kayıtlarını (CVE eşleşmesi) özetler. Ayrıntılı liste için **CVE** sayfasına geçebilirsiniz ([CVE](../cve/README.md)).

## Göstergeler

| Gösterge | Anlamı |
|---|---|
| **Kritik riskli ürün** | En yüksek CVSS skoru 9,0 ve üzeri olan açığı bulunan katalog ürünü sayısı. |
| **Son 90 günde yeni CVE** | Son 90 günde yayımlanan ve katalog ürünleriyle eşleşen yeni CVE sayısı. |
| **Bilinen CVE'li eski kurulum** | Bilinen CVE'si olan ürünlerin eski sürümlü kurulum sayısı (cihaz × ürün). |
| **Aktif sömürülen (KEV) ürün** | Kurulu ürünlerden, ürün hattında aktif sömürüldüğü bilinen (CISA KEV listesindeki) açığı bulunanlar; altında kurulu oldukları cihaz sayısı yazar. |

KEV göstergesi yalnız CISA KEV listesi güncelken görünür (liste `www.cisa.gov` adresinden günde bir indirilir; son başarılı indirme 7 günden eskiyse ya da sunucu bu adrese erişemiyorsa gösterge hiç çizilmez). Bkz. [Erişilmesi gereken adresler](../kurulum/erisilmesi-gereken-adresler.md#cisa-kev-listesi-wwwcisagov).

KEV göstergesinin altında iki ek satır görünebilir:

* **CISA son tarihi geçmiş: N** — Bu ürünlerin KEV açıklarından CISA'nın düzeltme için verdiği son tarihi geçmiş olanlar.
* **Kurulu sürümde açık — ürün: N · kurulum: M** — [Kurulu sürüm değerlendirmesi](../cve/kurulu-surumler.md) sonucu varsa, aktif sömürülen açığı **kurulu sürümde hâlâ açık** olan ürünler ve kurulumlar. Bu satır, açığın ürün hattında değil gerçekten sizin kurulu sürümünüzde bulunduğunu doğrular; önceliklendirmede en güçlü işarettir.

## Önem derecesi dağılımı

CVE'lerin CVSS bandına göre dağılımı:

| Bant | CVSS |
|---|---|
| **Kritik** | 9,0 ve üzeri |
| **Yüksek** | 7,0 – 8,9 |
| **Orta** | 4,0 – 6,9 |
| **Düşük** | 0,1 – 3,9 |

Bir banda tıkladığınızda CVE listesi o banda süzülmüş olarak açılır.

## Aylık yeni CVE

Her ay yayımlanan ve katalog ürünleriyle eşleşen yeni CVE sayısını gösteren eğilim grafiği.

## Bağlantılar

* **Kritik riskli ürün** kutusuna tıklamak CVE listesini **Kritik** bandına süzülmüş olarak açar.
* **Bilinen CVE'li eski kurulum** kutusuna tıklamak **Uygulamalar (SCCM)** kanalını kritik riskli ürünlere süzülmüş ve kurulu cihaz sayısına göre sıralanmış olarak açar.
* **CVE listesine git** — CVE listesini açar.
* **Kritik ürünleri gör** — CVE listesini **Kritik** bandına süzülmüş olarak açar.
