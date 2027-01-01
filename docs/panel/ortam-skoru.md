# Ortam skoru

[English](../../docs-en/panel/ortam-skoru.md)

**Ortam skoru**, yama ve güncelleme ortamınızın ne durumda olduğunu 0–100 arası tek bir puanla ve bir harf notuyla (A–E) özetler. Panelin en üstündeki skor kartları bu puanı gösterir; karta bastığınızda skorun neden böyle çıktığını tablo ve grafiklerle açıklayan **Skor ayrıntısı** sayfası açılır.

Skorun temel kuralı açıklanabilirliktir: her puan ölçülmüş bir sayıya, yazılı bir hedefe ve sabit bir ağırlığa bağlıdır. Ekranda gördüğünüz her ölçütün değeri, hedefi, kabul edilemez sınırı ve size kaç puan kaybettirdiği yazar; SCCM ve WSUS ölçütlerinde ve Intune rapor verisi eşitlenmişken rapor karşılığı olan Intune ölçütlerinde **Raporda aç** aynı sayıyı veren raporu aynı parametrelerle açar.

## Lisansa göre neler görünür

| Lisans | Skorda yer alanlar |
|---|---|
| **Free** | Skor yoktur; panelde skor kartları görünmez, skor ayrıntısı sayfası panele yönlenir. |
| **Standard** | Yama uyumu ve açık riski (WSUS kaynaklı ölçütler), WSUS ortamı, Yama Hattı. |
| **Advanced** | Standard'a ek olarak SCCM ortamı. |
| **Enterprise / Demo** | Advanced'e ek olarak Intune ortamı; Entra ID kimlik ve koşullu erişim ölçütleri, Defender for Endpoint ölçütleri. |

Lisansınızın kapsamadığı ortamlar hesaplanmaz ve gösterilmez. Lisanslı olup bağlantısı tanımlanmamış bir ortam kartta **Yapılandırılmadı** olarak görünür ve bağlantısı tanımlanana kadar genel skora katılmaz.

## Panelden skor ayrıntısına geçiş

* **Genel skor kartı**: büyük puan, harf, 7 günlük değişim, 30 günlük küçük trend, üç bileşen çipi (Yama uyumu · Ortam · Yama hattı) ve veri kapsamı. Tavan uygulandıysa kartta uyarı satırı görünür. Karta basınca skor ayrıntısının **Genel** sekmesi, bir çipe basınca o bileşenin sekmesi açılır.
* **Ortam kartları**: lisanslı her ortam (SCCM, WSUS, Intune) için puan, harf ve üç başlık çubuğu (Yapılandırma · Performans · Güvenlik). Karta basınca o ortamın sekmesi, bir çubuğa basınca o başlığın ölçüt tablosu açılır.
* Skor ayrıntısı sayfası menüde yer almaz; yalnız panelden açılır. Sayfanın üstündeki **Panel › Ortam skoru** yolu ile panele dönersiniz.
* İlk kurulumda skor henüz hesaplanmadıysa kartta **Skor hesaplanıyor** yazar; ilk hesap birkaç dakika sürebilir.

Skor her gün 06:30'da ve envanter istatistikleri yenilendikten sonra otomatik hesaplanır; bu iş **Ayarlar › Zamanlama** sayfasında görünür. Geçmiş anlık görüntüler 400 gün saklanır.

## Skor nasıl hesaplanır

### Bileşenler

```
GENEL SKOR (0–100, A–E)
├─ Yama uyumu ve açık riski ...... %45
├─ Ortam Sağlığı ................ %45
│     ├─ SCCM    Yapılandırma %30 · Performans %30 · Güvenlik %40
│     ├─ WSUS    Yapılandırma %30 · Performans %30 · Güvenlik %40
│     └─ Intune  Yapılandırma %30 · Performans %30 · Güvenlik %40
│                (Güvenlik = Kimlik ve Koşullu Erişim %50 + Cihaz Güvenliği %50)
└─ Yama Hattı ................... %10
```

* **Yama uyumu ve açık riski**: uç noktalardaki yazılımların yama uyumu ve açık riski; ortamlar arasında cihaz adına göre tekil sayılır.
* **Ortam Sağlığı**: lisanslı ve bağlantısı tanımlı ortamların altyapı sağlığı. Her ortamın ağırlığı yönettiği cihaz payına göre belirlenir (her ortam en az %15, sonra toplam %100'e oranlanır). Ekranda "SCCM 5.000 cihaz → %71" gibi yazar.
* **Yama Hattı**: Easy2Patch'in kendi işleyişi: katalog güncelliği, yayın planları, yayın başarısı, hedef bağlantıları.

Aynı şey iki kez sayılmaz: uç noktalardaki yama uyumu ve açıklar yalnız Yama uyumu bileşeninde, Microsoft güncelleme uyumu yalnız güncellemeyi dağıtan ortamın Güvenlik başlığında sayılır; ortam başlıkları altyapıyı ölçer.

### Ölçüt puanı

* **Sayısal ölçüt**: her ölçütün bir hedefi (T) ve kabul edilemez sınırı (U) vardır. Puan bu ikisi arasında doğrusal hesaplanır ve 0–100'e kırpılır:

  `puan = 100 × (değer − U) / (T − U)`

  Örnek: aktif istemci oranında hedef %98, kabul edilemez %80, değer %92 → 100 × (92 − 80) / (98 − 80) = **66,7**.
* **Geçti/kaldı ölçütü**: geçti 100, kaldı 0. Kısmi denetimlerde karşılanan oran alınır (ör. uyumlu cihaz şartı MFA ile "veya" bağlıysa → 50).
* **Kritik kapsam ölçütleri** oranla değil eşikle puanlanır. Örnek: yönetici rolleri için MFA'da hedef %100, kabul edilemez %80; 15 rolden 11'i korunuyorsa (%73,3) puan **0**, 14'ü korunuyorsa **66,7**. Uyumluluk ilkesi kapsamı da cihaz sayısıyla aynı eşikle ölçülür (%100 / %80). Süresi geçmiş imza sertifikası **0** puan alır.

### Kaybedilen puan

Ölçüt tablolarındaki **Kaybedilen puan** sütunu, o ölçüt yüzünden **tablonun başlığındaki puandan** kaybedilen puandır: ölçütün başlık içindeki payı × (100 − puan). Sütunun toplamı 100 − başlık puanıdır; örneğin Kimlik ve Koşullu Erişim 75,6 ise satırların kaybı toplam 24,4 eder. Bir satırı açınca aynı ölçütün **genel skora etkisi** ayrıca yazar (genel skordaki payı × (100 − puan)). Bileşenler tablosundaki **Kayıp** sütunu ise genel skora göredir ve toplamı 100 − genel skordur (tavanlar hariç).

### Önem ağırlıkları

Ortam başlıklarında her ölçütün ağırlığı önemine göre sabittir:

| Önem | Ağırlık |
|---|---|
| Kritik | 10 |
| Yüksek | 6 |
| Orta | 3 |
| Düşük | 1 |

Yama uyumu ve Yama Hattı bileşenlerinin ölçütleri sabit iç ağırlık taşır (aşağıdaki tablolarda **Ağırlık** sütunu).

**Başlık puanı** = Σ(ağırlık × puan) / Σ(ağırlık); **ortam puanı** = 0,30 × Yapılandırma + 0,30 × Performans + 0,40 × Güvenlik; **genel skor** = 0,45 × Yama uyumu + 0,45 × Ortam + 0,10 × Yama Hattı. İç hesap bir ondalıkla yapılır, genel skor tam sayıya yuvarlanır. Skor ayrıntısının **Nasıl hesaplandı** satırı bu hesabı gerçek sayılarla gösterir (ör. `0,45 × 72 + 0,45 × 81 + 0,10 × 90 = 77,4 → 77`).

### Veri yoksa ölçüt hesaptan çıkar

Verisi alınamayan bir ölçüt (bağlantı tanımlı değil, izin eksik, kiracı lisansı yok, kaynak hatası, yeterli geçmiş yok) **0 da 100 de sayılmaz**: hesaptan çıkar, ağırlığı aynı başlıktaki diğer ölçütlere oranla dağılır ve **veri kapsamı** düşer.

* **Veri kapsamı** = verisi olan ölçütlerin ağırlığı / uygulanabilir ölçütlerin ağırlığı.
* Bir başlığın kapsamı **%60'ın altındaysa** başlık **Yetersiz veri** (gri) olur, puanlanmaz ve ağırlığı üst düzeyde diğer başlıklara dağılır.
* Okunamayan ya da verisi olmayan bir bileşen (ör. Yama uyumu ve açık riski) **hiçbir zaman 0 puan sayılmaz**: "Veri yok" yazar, geçmiş grafiğinde boşluk bırakır, "kayıp" üretmez ve ağırlığı diğer bileşenlere dağılır. Genel skor, kalan bileşenlerin kapsamı **%50'nin üstündeyse** kısmi (düşük kapsamlı) olarak hesaplanır; altındaysa Yetersiz veri olur. Ölçüt sürümü 2'den itibaren geçmiş kayıtlar da aynı kuralla yeniden puanlanır: katalogla eşleşen kurulumların hiçbiri güncel değilken eski sürümler varsa (G1) ya da güncel kurulum yokken eski kurulum varsa (G2) bu, yarım okunmuş envanter sayılır ve ölçüt "Veri yok" olur. KEV listesi kullanılamıyorsa KEV ölçütü (G3) puanlanmaz ve tavan uygulanmaz.
* Ortamınızda karşılığı olmayan ölçütler (ör. iOS cihaz yokken iOS ilkesi, P2 lisansı yokken risk ilkesi) **Uygulanmaz** yazar ve kapsamı düşürmez.

Skor ayrıntısının **Veri kapsamı** bölümü hesaba girmeyen her ölçütü ve nedenini listeler.

### Tavanlar

Ortalamaya gömülmemesi gereken üç durumda puan sınırlanır; ekranda "Tavan: … nedeniyle en çok 59" satırı ve şelale grafiğinde ayrı bir çubuk görünür:

| Durum | Sınır |
|---|---|
| CISA son tarihi geçmiş, aktif sömürülen açığı (KEV) kurulu cihaz var | Genel skor en çok **59** |
| Kiracıda MFA zorunluluğu yok (MFA isteyen etkin koşullu erişim ilkesi yok ve güvenlik varsayılanları kapalı) | Intune Güvenlik en çok **40** |
| WSUS eşitlemesi 7 günden uzun süredir başarılı değil | WSUS ortam skoru en çok **59** |

### Harf notları

| Harf | Puan |
|---|---|
| **A** | 90 ve üzeri |
| **B** | 75–89 |
| **C** | 60–74 |
| **D** | 40–59 |
| **E** | 40'ın altı |

Kartlardaki ve grafiklerdeki renkler de bu bantlara bağlıdır.

### Değişim ve kazanılabilir puan

* **Değişim**: 7 ve 30 gün önceki anlık görüntüye göre hesaplanır. Skor modeli değişirse eski ham değerler yeni modelle yeniden puanlanır; trend kırılmaz. Ekranda kullanılan model "Skor modeli 1" gibi yazar.
* **En çok puan kazandıracak 10 aksiyon**: her ölçüt tek başına hedefe çekilip genel skor yeniden hesaplanır; aradaki fark o aksiyonun kazandıracağı puandır (tahmin değil, tam hesap).
* Microsoft güncelleme ölçütlerinde yalnız **30 günden eski** güncellemeler sayılır; yeni yayımlanan aylık güncellemeler skoru hemen düşürmez.
* Ağırlıklar ve eşikler sabittir, kullanıcı tarafından değiştirilemez; böylece puanlar zaman içinde ve ortamlar arasında karşılaştırılabilir kalır.

## Ölçüt listesi

T = hedef, U = kabul edilemez sınır. Önem: K = Kritik, Y = Yüksek, O = Orta, D = Düşük.

### Yama uyumu ve açık riski (%45)

| Kod | Ölçüt | T / U | Ağırlık |
|---|---|---|---|
| G1 | 3. parti yama uyumu | %95 / %50 | 30 |
| G2 | Kritik açık maruziyeti | %0 / %10 | 20 |
| G3 | Aktif sömürülen açık (KEV) ¹ | %0 / %5 (+ tavan) | 20 |
| G4 | Açık kapatma hızı (kritik ≤ 14, yüksek ≤ 30 günde) | %90 / %40 | 15 |
| G5 | Desteği bitmiş işletim sistemi (genişletilmiş güvenlik güncellemesi alanlar ayrılır) | %0 / %10 | 15 |

¹ G3 yalnız CISA KEV listesi güncelken (son başarılı indirme 7 günden eski değilken) hesaplanır. Liste yoksa G3 "veri yok" sayılır: skora ne puan ekler ne düşürür, tavan uygulanmaz ve ölçüt skor ayrıntısında gösterilmez.

### SCCM

| Kod | Ölçüt | T / U | Önem |
|---|---|---|---|
| **Yapılandırma** | | | |
| S-Y1 | Sunucularda bakım penceresi | %100 / %70 | O |
| S-Y2 | Sınır grubu düzeni | kısmi | O |
| S-Y3 | Dağıtımda kalan eski güncelleme (yalnız Microsoft güncellemeleri; pay ve payda aynı kapsam, 3. parti eski kopyalar S-Y4'te) | %0 / %20 | Y |
| S-Y4 | Dağıtımda eski 3. parti kopyası | 0 / 20 | O |
| S-Y5 | İstemci sürüm birliği | %95 / %70 | D |
| **Performans** | | | |
| S-P1 | Aktif istemci | %98 / %80 | K |
| S-P2 | Sağlıklı istemci | %95 / %75 | Y |
| S-P3 | Son 7 günde tarama | %95 / %75 | K |
| S-P4 | Tarama başarısı | %95 / %80 | Y |
| S-P5 | Politika alma (7 gün) | %98 / %85 | O |
| S-P6 | İçerik dağıtımı | %99 / %90 | Y |
| S-P7 | Kurulum hatası olan makine | %1 / %10 | Y |
| S-P8 | Yeniden başlatma bekleyen | %5 / %25 | O |
| S-P9 | Uygulama dağıtım başarısı | %98 / %85 | Y |
| S-P10 | Site veritabanı doluluğu | %85 / %97 | D |
| **Güvenlik** | | | |
| S-G1 | Yüksek yama riskindeki makine | %2 / %20 | K |
| S-G2 | Microsoft güncelleme uyumu | %95 / %75 | K |
| S-G3 | Tam yetkili yönetici sayısı | ≤ 3 / ≥ 10 | Y |
| S-G4 | Yönetici atamaları grupla | %80 / %20 | O |

### WSUS

| Kod | Ölçüt | T / U | Önem |
|---|---|---|---|
| **Yapılandırma** | | | |
| W-Y1 | Reddedilmemiş eski güncelleme | %5 / %40 | Y |
| W-Y2 | Temizlik adayı oranı | %10 / %50 | O |
| W-Y3 | Eskimiş bilgisayar kaydı (30 gün) | %2 / %15 | O |
| W-Y4 | Gereksiz içerik | %5 / %30 | D |
| **Performans** | | | |
| W-P1 | Eşitleme başarısı (30 gün) | %100 / %80 | K |
| W-P2 | Son başarılı eşitleme | ≤ 1 gün / ≥ 7 gün (+ tavan) | K |
| W-P3 | Son 7 günde iletişim | %95 / %75 | Y |
| W-P4 | Hiç rapor göndermemiş | %0 / %10 | O |
| W-P5 | Kurulum hatası olan bilgisayar (30 gün) | %1 / %10 | Y |
| W-P6 | Güncelleme veritabanı doluluğu | %85 / %97 | O |
| **Güvenlik** | | | |
| W-G1 | Kritik güncellemesi eksik bilgisayar | %2 / %25 | K |
| W-G2 | Microsoft güncelleme uyumu | %98 / %85 | K |
| W-G3 | Güvenli WSUS bağlantısı | geçti/kaldı | Y |
| W-G4 | 3. parti imza sertifikası: betikleri gerçekte imzalayan sertifika (ayrı SCCM sertifikası açık ve seçiliyse o, değilse WSUS imza sertifikası); süre > 30 gün, anahtar ≥ 2048 bit, SHA-256; süresi geçmişse 0 | kısmi | K/O |

### Intune

| Kod | Ölçüt | T / U | Önem |
|---|---|---|---|
| **Yapılandırma** | | | |
| I-Y1 | Uyumluluk ilkesi kapsamındaki cihaz oranı | %100 / %80 | K |
| I-Y2 | İlkesiz cihaz uyumsuz sayılıyor | geçti/kaldı | Y |
| I-Y3 | Uyumluluk geçerlilik süresi | ≤ 30 gün | O |
| I-Y4 | Uyumsuzlukta engelleme süresi | ≤ 72 saat | O |
| I-Y5 | Güncelleme halkası kapsamı | %100 / %90 | K |
| I-Y6 | Halka son tarihleri | gecikme ≤ 7, son tarih ≤ 7, ek süre ≤ 3 gün | O |
| I-Y7 | Duraklatılmış halka yok | geçti/kaldı | Y |
| I-Y8 | Desteklenen özellik güncellemesi hedefi | destek sonu > 180 gün | O |
| I-Y9 | Apple sertifika ve kayıt programı süreleri | süresi geçmiş yok / 30 günden az kalan yok | K/Y |
| I-Y10 | Bağlayıcı sağlığı | etkin + son bağlantı ≤ 24 saat | Y |
| I-Y11 | Atanmamış ilke oranı | %5 / %20 | D |
| I-Y12 | Intune rol düzeni | ≤ 2 geniş rol ya da kapsamsız atama | D |
| **Performans** | | | |
| I-P1 | Eşitleme güncelliği (7 gün) | %95 / %80 | K |
| I-P2 | Bayat kayıt | %2 / %10 | O |
| I-P3 | Profil dağıtım başarısı | %98 / %90 | Y |
| I-P4 | Profil çakışması | %0 / %2 | O |
| I-P5 | Intune uygulama kurulum başarısı | %98 / %85 | Y |
| I-P6 | Windows güncelleme kurulum hatası | %2 / %10 | Y |
| I-P7 | Düşük disk alanı | %5 / %15 | O |
| I-P8 | Kullanıcı deneyimi skoru (referansa göre) | ≥ 0 / ≤ −10 | O |
| I-P9 | Açılış süresi (medyan) | 45 sn / 90 sn | D |
| I-P10 | Mavi ekran (30 gün) | %2 / %5 | O |
| I-P11 | Uygulama kararlılığı | %5 / %15 | D |
| **Güvenlik — Kimlik ve Koşullu Erişim (%50)** | | | |
| I-K1 | Temel kimlik koruması (+ tavan) | geçti/kaldı | K |
| I-K2 | Yönetici rolleri için MFA | %100 / %80 | K |
| I-K3 | Tüm kullanıcılar için MFA | geçti/kaldı | Y |
| I-K4 | Eski kimlik doğrulama engelli | geçti/kaldı | K |
| I-K5 | Yöneticiler için kimlik avına dayanıklı MFA | geçti/kaldı | Y |
| I-K6 | Riskli oturum ilkesi (P2) | geçti/kaldı | Y |
| I-K7 | Riskli kullanıcı ilkesi (P2) | geçti/kaldı | Y |
| I-K8 | Uyumlu cihaz şartı | kısmi | Y |
| I-K9 | Güvenlik bilgisi kaydı korumalı | geçti/kaldı | O |
| I-K10 | Cihaz kodu akışı engelli | geçti/kaldı | O |
| I-K11 | Yönetim portalları için MFA | geçti/kaldı | O |
| I-K12 | Raporlamada bekleyen ilke (30 günden eski) | adet | D |
| I-K13 | Acil erişim hesabı düzeni (≥ 2 hesap) | geçti/kaldı | O |
| I-K14 | Güvenilir konum düzeni | geçti/kaldı | O |
| I-K15 | Kullanıcı MFA kapsamı | %95 / %80 | Y |
| I-K16 | MFA'sız yönetici yok | 0 | K |
| I-K17 | Genel Yönetici sayısı | 2–4 | Y |
| I-K18 | Ayrıcalıklı rol yayılımı | < 10 | O |
| I-K19 | Tam zamanında yetki | oran | O |
| I-K20 | Riskli ayrıcalıklı hesap | 0 | Y |
| I-K21 | Zayıf kimlik doğrulama yöntemleri | geçti/kaldı | O |
| I-K22 | Bayat kimlik cihazları (90 gün) | %5 / %20 | D |
| **Güvenlik — Cihaz Güvenliği (%50)** | | | |
| I-C1 | Uyumluluk oranı | %95 / %85 | K |
| I-C2 | Windows yama uyumu | %90 / %70 | K |
| I-C3 | Sömürülen açığın gerisinde cihaz yok | geçti/kaldı | K |
| I-C4 | Disk şifreleme | %98 / %90 | Y |
| I-C5 | Kurtarma anahtarı yedekli | %100 / %95 | O |
| I-C6 | Antivirüs sağlığı | %98 / %90 | Y |
| I-C7 | Kurcalama koruması | %95 / %80 | O |
| I-C8 | Etkin kötü amaçlı yazılım yok | geçti/kaldı | K |
| I-C9 | Güvenlik duvarı | %98 / %90 | Y |
| I-C10 | Cihaz güvenliği ilke aileleri | kısmi | Y |
| I-C11 | Yerel yönetici parolası yönetimi | geçti/kaldı | Y |
| I-C12 | Defender koruma bağlantısı | geçti/kaldı | Y |
| I-C13 | Defender koruma katılımı | %98 / %80 | Y |
| I-C14 | Yüksek riskli cihaz | %0 / %5 | O |
| I-C15 | Jailbreak / root yok | geçti/kaldı | K |
| I-C16 | İş ortağı tehdit durumu | geçti/kaldı | K |
| I-C17 | Önyükleme bütünlüğü | %95 / %85 | O |
| I-C18 | Windows Hello for Business | geçti/kaldı | O |
| I-C19 | Uygulama koruma | kısmi | Y |

Microsoft Secure Score, Defender maruziyet skoru ve benzeri değerler skor ayrıntısında **bilgi** etiketiyle ayrı kutuda gösterilir; aynı denetimler iki kez sayılmasın diye skora katılmaz.

#### Intune ölçütleri hangi rapordan okunur

Intune rapor verisi eşitlemesi açıksa ve son eşitleme tazeyse (eşitleme aralığının 3 katı, en az 24 saat; yalnız elle eşitlemede 7 gün), aşağıdaki ölçütler Intune raporunun kendi özet sayılarından okunur. Skor ekranındaki sayı raporda gördüğünüz sayıyla aynıdır ve **Raporda aç** raporu aynı parametrelerle açar. Eşitleme kapalıysa, henüz eşitleme yapılmadıysa ya da son eşitleme eskiyse aynı ölçütler eskisi gibi doğrudan Microsoft Graph'tan okunur; bu durumda satırda rapor bağlantısı yoktur ve küçük **i** simgesi nedenini gösterir (bağlantı eksik, eşitleme kapalı, henüz eşitlenmedi ya da skor eşitlemeden önce hesaplandı).

| Ölçüt | Rapor · özet | Değer |
|---|---|---|
| I-C1 Uyumluluk oranı | Intune › Cihaz Uyumluluğu | Uyumluluk % |
| I-C4 Disk şifreleme | Intune › Disk Şifreleme (BitLocker) | Şifreli % |
| I-C6 Antivirüs koruması | Intune › Microsoft Defender Antivirüs Durumu | (cihaz − koruma verisi yok − koruma kapalı) / (cihaz − koruma verisi yok) |
| I-C7 Kurcalama koruması | Intune › Microsoft Defender Antivirüs Durumu | (cihaz − koruma verisi yok − kurcalama koruması kapalı) / (cihaz − koruma verisi yok) |
| I-C8 Etkin kötü amaçlı yazılım | Intune › Kötü Amaçlı Yazılım Tespitleri | Etkin tehdit bulunan cihaz sayısı (0 = geçti) |
| I-C9 Güvenlik duvarı | Intune › Microsoft Defender Antivirüs Durumu | (cihaz − güvenlik duvarı sağlıksız) / cihaz |
| I-C10 Endpoint security aileleri | Intune › Endpoint Security Politikaları | Temel korumaların hepsi olan cihaz % |
| I-C17 Önyükleme bütünlüğü | Intune › Cihaz Güvenlik Özellikleri (TPM, VBS, Credential Guard) | Secure Boot uygun / (uygun + eksik); rapor Secure Boot değerlendirmesi taşımıyorsa Graph sağlık kanıtlaması |
| I-P1 Eşitleme güncelliği | Intune › Eşitlenmeyen / Eski Cihazlar (son eşitleme < bugün − 7 gün) | Eşitleniyor / cihaz |
| I-P2 Bayat cihaz | Intune › Eşitlenmeyen / Eski Cihazlar (son eşitleme < bugün − 30 gün) | Eşitlenmiyor % |
| I-P3 Profil başarısı | Intune › Yapılandırma Profilleri Durumu | Başarı % |
| I-P4 Profil çakışması | Intune › Yapılandırma Profilleri Durumu | Çakışan durum / durum |
| I-P5 Easy2Patch uygulama kurulumu | Intune › Uygulama Kurulum Durumu (Yayınlayan = Easy2Patch) | Başarı % |
| I-P7 Düşük disk | Intune › Donanım Envanteri | Kritik boş alan / cihaz |
| I-Y5 Güncelleme halkası kapsamı | Intune › Windows Güncelleme Durumu (özet + halkalar) | Atanmış halkalardaki cihaz / Windows cihaz |
| I-Y6 Halka son tarihleri | Intune › Windows Güncelleme Durumu (halkalar) | Atanmış halkalarda erteleme ≤ 7, son tarih ≤ 7, ek süre ≤ 3 gün |
| I-Y7 Duraklatılmış halka | Intune › Windows Güncelleme Durumu (halkalar) | Atanmış halkalarda duraklatılmış yok |
| I-Y8 Özellik güncellemesi desteği | Intune › Windows Güncelleme Durumu (profiller) | Atanmış özellik güncellemesi profillerinde en az kalan destek günü |
| I-Y11 Atanmamış ilke | Intune › Politika ve Uygulama Atamaları | Atanmamış ilke / ilke |

Kimlik ve Koşullu Erişim ölçütleri (I-K…), Defender for Endpoint ölçütleri (I-C13, I-C14), I-Y12 (Intune rolleri) ve rapor karşılığı olmayan diğer Intune ölçütleri her zaman Microsoft Graph'tan okunur.

Bu değişiklikle skor modeli sürüm 3 oldu. Ağırlıklar, hedefler ve tavanlar değişmedi; daha önce hesaplanmış skorlar kendi saklı ham ölçümlerinden yeni modelle yeniden puanlanır, bu yüzden geçmiş eğilim kesintisiz ve karşılaştırılabilir kalır. Geçmiş skorların Intune ölçütleri o gün Graph'tan okunduğu için onlarda rapor bağlantısı görünmez.

### Yama Hattı (%10)

| Kod | Ölçüt | T / U | Ağırlık |
|---|---|---|---|
| H1 | Katalog güncelliği | ≤ 1 gün / ≥ 7 gün | 20 |
| H2 | Zamanlanmış yayın planları (etkin ve son çalışması başarılı) | kanal başına kısmi | 20 |
| H3 | Yayın başarısı (30 gün) | %98 / %80 | 20 |
| H4 | Kapsamda olup eski kalan ürün | %0 / %30 | 15 |
| H5 | Hedef bağlantıları | %100 / %50 | 15 |
| H6 | Zamanlayıcı kalp atışı | ≤ 2 dk / ≥ 15 dk | 10 |

## Intune izinleri

Intune, Entra ID ve Defender ölçütleri, Intune bağlantısında kullanılan uygulama kaydına verilen **salt okunur uygulama izinleriyle** okunur. **Ayarlar › Bağlantı Ayarları › Intune** sayfasındaki **İzin durumu** tablosu her iznin zorunlu mu, verilmiş mi ve hangi ölçütleri açtığını gösterir; **Yeniden denetle** düğmesi izinleri hemen yeniden denetler ([Intune](../ayarlar/baglanti-ayarlari/intune.md)).

| İzin | Hizmet | Gereklilik | Açtığı ölçütler |
|---|---|---|---|
| DeviceManagementManagedDevices.Read.All | Microsoft Graph | Zorunlu | I-P1, I-P2, I-P7–I-P11, I-C1, I-C4, I-C15, I-C16 |
| DeviceManagementConfiguration.Read.All | Microsoft Graph | Zorunlu | I-Y1–I-Y8, I-Y11, I-P3, I-P4, I-P6, I-C2, I-C3, I-C10, I-C11 |
| DeviceManagementServiceConfig.Read.All | Microsoft Graph | Zorunlu | I-Y9, I-Y10, I-C12, I-C18 |
| DeviceManagementApps.Read.All | Microsoft Graph | Zorunlu | I-Y9, I-C19 |
| DeviceManagementApps.ReadWrite.All | Microsoft Graph | Zorunlu (Intune yayını için zaten verilir) | Intune rapor dışa aktarmaları: I-Y1, I-P3, I-P4, I-P6, I-C6–I-C9, I-C17 |
| DeviceManagementRBAC.Read.All | Microsoft Graph | İsteğe bağlı | I-Y12 |
| Policy.Read.All | Microsoft Graph | Zorunlu | I-K1–I-K14, I-K21 |
| RoleManagement.Read.Directory | Microsoft Graph | Zorunlu | I-K16–I-K20 |
| AuditLog.Read.All | Microsoft Graph | İsteğe bağlı · **hassas** | I-K15, I-K16, I-K17 |
| Device.Read.All | Microsoft Graph | İsteğe bağlı | I-K22 |
| BitlockerKey.ReadBasic.All | Microsoft Graph | İsteğe bağlı | I-C5 (anahtarın kendisi okunmaz) |
| LicenseAssignment.Read.All | Microsoft Graph | Zorunlu | Kiracı lisansları (hangi ölçütlerin uygulanabilir olduğu) |
| SecurityEvents.Read.All | Microsoft Graph | İsteğe bağlı | Secure Score (yalnız bilgi) |
| Machine.Read.All | WindowsDefenderATP | İsteğe bağlı (Defender yeteneği) | I-C13, I-C14 |
| Score.Read.All | WindowsDefenderATP | İsteğe bağlı (Defender yeteneği) | Defender skorları (yalnız bilgi) |

* Bir iznin daha geniş eşdeğeri (ör. `.Read.All` yerine `.ReadWrite.All`, ya da `Directory.Read.All`) verilmişse izin karşılanmış sayılır; tabloda hangi izinle karşılandığı yazar.
* **AuditLog.Read.All hassastır**: MFA kayıt durumunun yanında oturum açma kayıtlarını da okuma yetkisi verir. Vermezseniz yalnız I-K15, I-K16 ve I-K17 hesaptan çıkar.
* Eksik izin skoru düşürmez: bağlı ölçütler "İzin eksik" nedeniyle hesaptan çıkar ve veri kapsamı azalır. Zorunlu izinlerden biri eksikse Intune ortam puanının önemli bir bölümü **Yetersiz veri** olabilir.
* **Kiracı lisansları** satırı Entra ID P1/P2, Intune ve Defender for Endpoint lisanslarının kiracıda olup olmadığını gösterir. P1/P2 gerektiren ölçütler lisans yoksa **Uygulanmaz** sayılır.

### İzinler nasıl verilir

1. Entra yönetim merkezinde **Uygulama kayıtları** › Intune bağlantısında kullandığınız uygulama › **API izinleri** › **İzin ekle** bölümünü açın.
2. **Microsoft Graph** › **Uygulama izinleri** altından yukarıdaki izinleri ekleyin. Defender izinleri **Kuruluşumun kullandığı API'ler** sekmesinde **WindowsDefenderATP** adıyla bulunur.
3. **Yönetici onayı ver** düğmesine basın.
4. Easy2Patch'te **Ayarlar › Bağlantı Ayarları › Intune** sayfasında **Yeniden denetle**'ye basın. Yeni izinler bir sonraki skor hesabında kullanılır.

## Yetersiz veri görünüyorsa: veri ön koşulları

Panelde bir başlık (ör. SCCM **Performans**) ya da bir bileşen çipi **Yetersiz veri** / **—** gösteriyorsa, imleci üzerine getirin: kapsamı en çok düşüren en çok üç ölçüt, durumu ve kaynağın kısa nedeniyle listelenir. Satıra basınca o başlığın ölçüt listesi açılır.

Kaynakta veri yoksa **beklemek sonucu değiştirmez**. Yalnız açık kapatma hızı (G4) için en az 30 günlük risk geçmişi gerekir. Skor ayrıntısının **Genel** sekmesindeki **Veri hazırlığı** kartı aşağıdaki ön koşulların her birinin durumunu (tamam / kısmen / eksik), işlerin son çalışmasını ve kaynağın kısa nedenini tek tabloda gösterir.

| Ekrandaki alan | Gereken ayar / izin | Toplanması gereken veri | Veriyi üreten |
|---|---|---|---|
| Genel skor | Lisans + bileşenlerin en az %50 kapsamı | Yama uyumu (%45), Ortam (%45), Yama hattı (%10) | **score.compute** işi |
| Yama uyumu — G1 (3. parti yama uyumu) | SCCM ya da Intune lisansı. SCCM istemci ayarlarında **Add/Remove Programs** donanım envanteri sınıfı açık | Cihaz bazlı kurulu yazılım envanteri | **inventory.snapshot** işi (3 saatte bir) |
| Yama uyumu — G2 / G4 (kritik açık, açık kapatma hızı) | Aynı | Günlük risk anlık görüntüsü; **G4 için en az 30 gün** | **inventory.statistic** işi |
| Yama uyumu — G3 (KEV) | Canlı katalog | CISA KEV listesi + cihaz bazlı envanter | **kev.sync** + inventory.snapshot |
| Yama uyumu — G5 (desteği bitmiş işletim sistemi) | SCCM / WSUS rapor bağlantısı ya da Intune | İşletim sistemi dağılımı | Raporlar |
| SCCM Yapılandırma | SCCM rapor veritabanı bağlantısı (CM_xxx üzerinde salt okuma, `db_datareader`) | Sınır grupları, bakım pencereleri, istemci sürümleri | SCCM raporları |
| SCCM Performans | Aynı bağlantı + SCCM'de **istemci sağlığı / istemci etkinliği** verisi + **yazılım güncelleştirme noktası taraması** | `v_CH_ClientSummary`, `v_UpdateScanStatus`, dağıtım noktası içerik durumu, veritabanı boyutu, tamamlanmış Easy2Patch uygulama dağıtımları | SCCM raporları + inventory.statistic |
| SCCM Güvenlik | Aynı bağlantı | **30 günden eski** Microsoft güncellemelerinin uyum durumu, risk kademesi, SCCM yönetici rolleri | SCCM raporları |
| WSUS Yapılandırma / Performans | WSUS (SUSDB) rapor bağlantısı | Eşitleme geçmişi, temizlik adayları, istemci bildirimleri, içerik deposu | WSUS raporları |
| WSUS Güvenlik | SUSDB bağlantısı + **WSUS bağlantısı tanımlı** (SSL ölçütü) + **imza sertifikası seçili ya da bilinir** | İstemcilerin 30 günden eski güncellemeler için uyum bildirimi | WSUS raporları + bağlantı ayarı |
| 3. parti yama uyumu kartı | G1 ile aynı | Cihaz bazlı kurulu yazılım envanteri | inventory.snapshot |

Envanter boşken **3. parti yama uyumu** kartı nedeni de yazar: iş kapalı, hiç çalışmadı, son çalışma hata verdi (hata iletisiyle) ya da çalıştı ama satır yazmadı. İş durumu **Kayıtlar › Görevler** sekmesindedir (inventory.snapshot = "Envanter anlık görüntüsü", inventory.statistic = "Ürün istatistikleri (kurulu/gerekli)"). Ayrıntı: [Gereksinimler ve izinler](../kurulum/gereksinimler-ve-izinler.md).

## Puanım neden düşük, nasıl yükseltirim?

1. **Tavana bakın.** Skor ayrıntısının **Genel** sekmesinde "Tavan" satırı varsa önce onu giderin: son tarihi geçmiş KEV açıkları, MFA zorunluluğu ya da WSUS eşitlemesi. Tavan kalkmadan diğer iyileştirmeler genel skoru 59'un üstüne çıkaramaz.
2. **En çok puan kazandıracak 10 aksiyonu izleyin.** Liste, hangi ölçütü hedefe çekmenin genel skoru kaç puan artıracağını tam hesapla gösterir; her satırdaki bağlantı ilgili ekranı ya da raporu açar.
3. **Şelale grafiğine bakın.** Puanın en çok hangi bileşende kaybedildiğini gösterir; ilgili sekmede **Kaybedilen puan** sütununa göre sıralayın.
4. **Veri kapsamını yükseltin.** Kapsam düşükse skor daha az ölçüte dayanıyordur. **Veri kapsamı** bölümündeki nedenlere göre eksik bağlantıları tanımlayın ve Intune izinlerini verin.
5. **Sık görülen nedenler ve çözümleri:**

| Belirti | Ne yapmalı |
|---|---|
| G1 / H4 düşük: eski kalan 3. parti ürünler | Eski kalan ürünleri yayın kapsamına alın, zamanlanmış yayın planını açın. |
| G2 / G3 düşük: kritik ya da sömürülen açıklar | **CVE** listesinde kritik ve KEV süzgeçleriyle ürünleri bulun, önce onları yayınlayın. |
| G5 düşük: desteği bitmiş işletim sistemi | Raporda listelenen cihazları yükseltin ya da genişletilmiş güvenlik güncellemesine alın. |
| SCCM / WSUS Performans düşük | Pasif ve tarama yapmayan istemcileri onarın; WSUS'ta eşitlemeyi ve temizliği düzenli çalıştırın. |
| Microsoft güncelleme uyumu düşük | 30 günden eski eksik güncellemeleri dağıtın; yeniden başlatma bekleyen makineleri tamamlayın. |
| Intune Kimlik ve Koşullu Erişim düşük | Yöneticiler ve tüm kullanıcılar için MFA isteyen koşullu erişim ilkelerini **açık** duruma getirin (yalnız raporlama modu puan kazandırmaz), eski kimlik doğrulamayı engelleyin. |
| Intune Cihaz Güvenliği düşük | Uyumluluk, disk şifreleme, antivirüs ve güvenlik duvarı ilkelerini tüm platformlara atayın. |
| Yama Hattı düşük | Kataloğun güncel olduğunu, zamanlanmış yayın planlarının etkin olduğunu ve hedef bağlantılarının sağlıklı olduğunu denetleyin. |

Değişikliklerin etkisi bir sonraki skor hesabında görünür. Hemen görmek için yetkiniz varsa skor ayrıntısında yeniden hesaplatabilirsiniz (en çok 10 dakikada bir).
