# CVE

[English](../../docs-en/cve/README.md)

**CVE** sayfası, katalogdaki ürünlerle eşleşen güvenlik açıklarını (CVE) ve kurulu sürümlerinizdeki açık durumunu gösterir. Sayfa üç sekmeden oluşur:

| Sekme | İçerik | Sayfa |
|---|---|---|
| **CVE listesi** | Katalog ürünleriyle eşleşen tüm CVE kayıtları; önem, KEV, etkilenen cihaz ve yayın durumu | [CVE listesi](cve-listesi.md) |
| **Kurulu sürümler** | Envanterdeki kurulu sürümlerin açık CVE ve KEV değerlendirmesi; güncellemenin kapatacağı açıklar. Sekme yalnız kurulu sürüm değerlendirmesi açıkken görünür. | [Kurulu sürümler](kurulu-surumler.md) |
| **CVE bilgisi olmayan** | Kurulu sürümleri değerlendirilemeyen ürünler: "açık yok" değil "bilinmiyor". Sayaçla görünür; SCCM ya da Intune envanteri olan lisanslarda bulunur. | [CVE bilgisi olmayanlar](cve-bilgisi-olmayanlar.md) |

## Temel kavramlar

| Kavram | Anlamı |
|---|---|
| **CVE** | Kamuya açıklanmış bir güvenlik açığının kimliği (ör. `CVE-2026-12345`). |
| **CVSS** | Açığın 0–10 arası önem skoru. Bantlar: **Kritik** ≥ 9,0 · **Yüksek** 7,0–8,9 · **Orta** 4,0–6,9 · **Düşük** 0,1–3,9. |
| **KEV** | CISA'nın "aktif sömürülen açıklar" (Known Exploited Vulnerabilities) listesi. KEV'deki bir açık sahada saldırganlarca kullanılmaktadır; CISA her biri için bir düzeltme son tarihi belirler. |
| **CWE** | Açığın zayıflık sınıfı (ör. CWE-787 sınır dışı yazma). |
| **KEV bilgisinin kaynağı** | KEV listesi CISA'nın yayımladığı listeden (`www.cisa.gov`) günde bir kez indirilir (görev **Aktif sömürülen açıklar listesi (KEV)**). KEV bilgisi yalnız liste başarıyla indirildiyse ve son başarılı indirme **7 günden eski değilse** gösterilir; aksi hâlde KEV kutuları, sütunları ve süzgeçleri hiçbir ekranda görünmez (0 ya da "—" değil). Ayrıntı: [Erişilmesi gereken adresler](../kurulum/erisilmesi-gereken-adresler.md#cisa-kev-listesi-wwwcisagov). |
| **Ürün hattı ve kurulu sürüm** | Bir CVE bir ürünün belirli sürümlerini etkiler. **CVE listesi** ürün hattı düzeyindedir; **Kurulu sürümler** sekmesi açığın sizin kurulu sürümünüzde gerçekten bulunup bulunmadığını gösterir. |

Ortamınızın genel güvenlik ve yama uyumu değerlendirmesi artık tek bir skorla, **Panel** üzerindeki **Ortam skoru** ve skor ayrıntısı sayfasında gösterilir; bu sayfada ayrı bir kıyas sekmesi bulunmaz.

Bu sayfayı görüntülemek için rolünüzün CVE görüntüleme yetkisi olması yeterlidir (Report Operator ve Service hariç tüm roller).
