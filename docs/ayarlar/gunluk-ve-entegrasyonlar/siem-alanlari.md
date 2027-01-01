# SIEM alanları (v1 / v2)

[English](../../../docs-en/ayarlar/gunluk-ve-entegrasyonlar/siem-alanlari.md)

Bu sayfa, Easy2Patch'in SIEM'e gönderdiği iletilerin alan sözlüğünü ve **v1 → v2 geçişinde SIEM ayrıştırıcılarında değişen alanları** anlatır. Ayar, **Ayarlar › Günlük ve Entegrasyonlar › SIEM / Syslog** sayfasındaki **Alan düzeni** seçimidir ([SIEM / Syslog](siem-syslog.md)).

* **v2 (varsayılan):** Aynı bilgi her olayda hep aynı alanda gider; iç kodlar yerine okunur metin yazılır; iletinin metni tek başına anlaşılırdır: **olay — nesne — sonuç — (gerekiyorsa) ne yapılmalı**. Yükseltilen kurulumlar da v2'ye geçer.
* **v1 (uyumluluk):** Önceki düzen olduğu gibi korunur. Ayrıştırıcıları henüz taşınmamış bir SIEM için **Alan düzeni**ni **v1** yapabilirsiniz; ileti metinleri v1'de de yeni şablonlarla yazılır.

> [!WARNING]
> SIEM kurallarınızı ileti metnine (`msg`) değil, **olay kimliğine** (`DeviceEventClassID` / `EventID`) ve aşağıdaki **`e2p` kodlarına** (ör. `e2pCause`, `e2pSuggestion`) bağlayın. Metinler dile ve sürüme göre iyileştirilir; olay kimlikleri ve `e2p` kodları değişmez.

## Örnek (v2, CEF)

```
CEF:0|Easy2Patch|Easy2Patch|4.1.21.1322|4475|Report result cache unavailable|5|cat=system act=report-data-check outcome=degraded rt=1791917257631 dvchost=SUNUCU01 reason=The operation timed out cs3=SCCM inventory report cs3Label=Target cs4=Source data version check cs4Label=Step cs5=If it persists, check the report account's database read access. cs5Label=Suggestion cs6=A task was canceled. cs6Label=ErrorDetail e2pCause=timeout e2pSuggestion=report-probe-uses-data-time e2pOperation=report-data-version-probe e2pReportId=sccm-inventory e2pObject=v_UpdateCIs e2pDatabase=CM_P01 e2pTimeoutSeconds=30 msg=The report result cache could not be used (source data version check): the operation timed out. Report 'SCCM inventory report', source object v_UpdateCIs. Time limit: 30 s.
```

## CEF alanları (v2)

| Anahtar | Anlamı | Not |
|---|---|---|
| `cat` | Olay kategorisi | catalog, publish, deploy, schedule, auth, settings … |
| `act` | Anlamsal eylem | publish, deploy, job-run, sign-in, settings-change, siem-send … (aşağıdaki liste) |
| `outcome` | Sonuç | success, failure, partial, skipped, degraded, retrying, denied |
| `rt`, `dvchost` | Olay zamanı (ms, UTC), olayı üreten Easy2Patch sunucusu | |
| `dhost` | Olayın ilgili olduğu hedef sistem | SCCM site sunucusu, WSUS, `graph.microsoft.com`, SIEM sunucusu … |
| `suser`, `src` | Eylemi yapan kullanıcı, istemci IP adresi | |
| `duser` | Hedef kullanıcı | ör. kilitlenen hesap |
| `fname`, `filePath` | Dosya adı, dosya yolu | Eskiden yol `request` alanına gidiyordu |
| `request` | URL ya da istek yolu | Denetim kopyalarında yer tutucusuz yol (`PUT api/v2/settings/Syslog`) |
| `reason` | Nedenin **metni** (ileti diliyle) | Ham istisna artık burada değil (`cs6`) |
| `externalId` | İlişki kimliği | Yayın bileti, görev çalışma kimliği, istek izi kimliği; denetim kopyasında denetim kaydı numarası |
| `cs1` / `cs1Label=Product` | Ürün ve sürümü | |
| `cs2` / `cs2Label=Channel` | Kanalın görünen adı | |
| `cs3` / `cs3Label=Target` | Hedef nesnenin adı | iş, rapor, uygulama, alıcı, anahtar … |
| `cs4` / `cs4Label=Step` | Adım ya da işlem (metin) | |
| `cs5` / `cs5Label=Suggestion` | Önerinin kısa metni | |
| `cs6` / `cs6Label=ErrorDetail` | Ham istisna metni (en çok 256 karakter) | Gizli değerler maskelidir |
| `cn1` / `cn2` / `cn3` | Süre (ms) / sayı / deneme | `cn2`, tekrar bastırmada bastırılan olay sayısını da taşır |
| `e2p<Alan>` | Kalıcı kodlar ve kalan tüm ham alanlar | `e2pCause`, `e2pSuggestion`, `e2pStep`, `e2pOperation`, `e2pSoftwareId`, `e2pTicket`, `e2pJobId`, `e2pHash` … |
| `msg` | Tek cümlelik özet | Olay — nesne — sonuç — gerekiyorsa ne yapılmalı |

Yuvalar sabittir: `cs1…cs6` ve `cn1…cn3` her olayda aynı anlama gelir; değeri olmayan yuva yazılmaz. Başlıktaki olay adı (`Name`) değişken içermez ve en çok 60 karakterdir. CEF satırı en çok 1024 bayttır; sığmayan en düşük öncelikli `e2p` alanları yazılmaz (kodlar önce yazılır).

## Diğer biçimlerdeki karşılıkları

| Anlam | LEEF 2.0 | JSON | RFC 5424 (SD `e2p@58000`) |
|---|---|---|---|
| Özet | `msg` | `summary` (+ `message`) | ileti gövdesi (MSG) |
| Eylem / sonuç | `action`, `outcome` | `action`, `outcome` | `action`, `outcome` |
| Neden | `reason` | `reason` | `reason` |
| Ürün / kanal / hedef | `product`, `channel`, `target` | `product`, `channel`, `target` | `product`, `channel`, `target` |
| Hedef sunucu | `dstHost` | `targetHost` | `targetHost` |
| Adım / öneri / hata | `step`, `suggestion`, `errorDetail` | `step`, `suggestion`, `errorDetail` | `step`, `suggestion`, `errorDetail` |
| İlişki kimliği | `correlationId` | `correlationId` | `correlationId` |
| Kullanıcı / IP / hedef kullanıcı | `usrName`, `src`, `dstUser` | `actor`, `actorIp`, `targetUser` | `actor`, `actorIp`, `targetUser` |
| Dosya / yol / URL | `fileName`, `filePath`, `url` | `fileName`, `filePath`, `request` | `fileName`, `filePath`, `request` |
| Süre / sayı / deneme | `duration`, `count`, `attempt` | `durationMs`, `count`, `attempt` | `durationMs`, `count`, `attempt` |
| Kodlar ve ham alanlar | `e2p<Alan>` | `props` (ham alanlar aynen) | `e2p<Alan>` |

JSON'da ayrıca `schema` (`v2`), `vendor` (`Easy2Patch`) ve `version` bulunur. RFC 5424'te MSGID `E<olay kimliği>` (ör. `E5101`) olarak gelir. Dört biçim aynı kayıttan üretilir; aynı olgular hepsinde vardır.

## Eylem (`act`) değerleri

Kategori varsayılanı: `catalog-sync`, `publish`, `deploy`, `job-run`, `sign-in`, `settings-change`, `maintenance`, `license-check`, `connect`, `certificate`, `notify`, `audit`, `defender-scan`, `custom-app`, `system`. Bazı olaylar özel değer taşır: `siem-send` (6004), `eventlog-write` (6005), `report-data-check` (4475), `api-request` (6401), `schema-upgrade`, `disk-check`, `timestamp-check` …

Denetim kopyalarında: `sign-in`, `sign-out`, `password-change`, `mfa`, `job-run`, `publish`, `export`, `test`, `view`, `settings-change` ve `<nesne>-create` / `<nesne>-update` / `<nesne>-delete` (ör. `domain-delete`).

## v1 → v2: ayrıştırıcıda değişenler

| Konu | v1 (eski) | v2 (yeni) |
|---|---|---|
| `cs1…cs6` anlamı | Olaydan olaya değişirdi (alanların sırasına göre) | Sabit: Product, Channel, Target, Step, Suggestion, ErrorDetail. Eski `cs` alanları `e2p<Alan>` olarak gider |
| `reason` | Ham istisna metni (ya da kod); bazı olaylarda iki `reason` | Neden metni, tek alan. Ham istisna `cs6` (ErrorDetail) |
| Kodlar (Cause, Suggestion, Step, Operation, Reason) | `cs` yuvalarında ya da `reason` / öneri olarak ham kod | `e2pCause`, `e2pSuggestion`, `e2pStep`, `e2pOperation`, `e2pReason`; `cs5` önerinin kısa metni |
| `request` | URL ve dosya yolu | Yalnız URL / istek yolu; dosya yolu `filePath`, dosya adı `fname` |
| `act`, `outcome` | Yalnız bazı olaylarda (denetimde ham rota) | Her olayda anlamsal değer |
| `dhost`, `duser`, `externalId`, `fname`, `filePath` | Yoktu | Yeni |
| `cn` yuvaları | Yalnız `cn1` = süre | `cn1` süre, `cn2` sayı, `cn3` deneme |
| İlişki | Yalnız bazı olaylarda bilet GUID'i `cs` içinde | `externalId` |
| `msg` | Bazı olaylarda yalnız başlık; GUID, ham kod, ham istisna içerebilirdi; 400 karaktere kadar | Nesne adıyla tek cümle (en çok yaklaşık 200 karakter); GUID ve ham kod yok; öneri cümlesi yalnız kullanıcının bir şey yapması gerekiyorsa ve kısa |
| Başlık (`Name`) | Olay adı | Aynı ad, en çok 60 karakter |
| Denetim kopyası | `cs1` AuditId, `cs2` Hash, `cs3` PrevHash, `cs4` Target (tür:kimlik), `act` ham rota | `externalId` = AuditId, `e2pHash`, `e2pPrevHash`, `cs3` hedef adı + `e2pTargetId` (tür:kimlik), `act` anlamsal, rota `request` |
| JSON `product` | Hep `Easy2Patch` | Etkilenen ürün; sabit değer `vendor` alanında |
| LEEF | `usrName`, `src` ve ham alanlar | + `action`, `outcome`, `reason`, `dstHost`, `correlationId`, `product`, `channel`, `target`, `step`, `suggestion`, `errorDetail` … |
| Başarısız denetim özeti | "Ayar güncellendi: Syslog — BAŞARISIZ (yetki yok)" | "Başarısız deneme (yetki yok, HTTP 403): Ayar güncellendi: Syslog" |

Olay kimlikleri, seviyeler, kategoriler ve `e2p` kod değerleri iki şemada da aynıdır.

## Tekrar bastırma

Aynı olay (olay kimliği + işlem + neden + nesne) **Tekrar bastırma (dk)** süresi içinde (varsayılan 15 dakika) SIEM'e bir kez gönderilir; aradaki tekrarlar sayılır ve sayı sonraki iletide `cn2` (Count), `e2pSuppressed` ve iletinin sonundaki "(önceki iletiden bu yana N kez daha)" ifadesiyle gider. **0** bastırmayı kapatır. **Kritik** olaylar ve **denetim kopyaları** hiç bastırılmaz; dosya günlüğü, Windows Event Log ve uygulama içi uyarılar etkilenmez.

## Ayrıştırma örnekleri

Aşağıdakiler örnektir; alan adları SIEM ürününüzün CEF / LEEF eşlemesine göre değişebilir.

**Microsoft Sentinel (KQL, CEF):**

```kusto
CommonSecurityLog
| where DeviceVendor == "Easy2Patch" and DeviceEventClassID == "5101"
| extend Cause = extract("e2pCause=([^ ]+)", 1, AdditionalExtensions)
| project TimeGenerated, Activity, DeviceAction, EventOutcome, Reason, DestinationHostName, Message, Cause
```

**Splunk (SPL, CEF / Syslog):**

```
index=siem "CEF:0|Easy2Patch|" | rex "\|(?<event_id>\d{4})\|(?<name>[^|]*)\|(?<severity>\d+)\|" | rex "e2pCause=(?<cause>\S+)" | rex "externalId=(?<correlation_id>\S+)" | stats count by event_id, cause
```

**QRadar (LEEF):** `action`, `outcome`, `reason`, `correlationId` ve `e2p<Alan>` anahtarlarını özel olay özelliği (custom event property) olarak tanımlayın; olayı `EventID` ile eşleyin.

**ArcSight (CEF):** `cs1Label…cs6Label` sabit olduğundan ayrıştırıcıda `deviceCustomString1…6` alanlarını Product, Channel, Target, Step, Suggestion, ErrorDetail olarak adlandırabilirsiniz; `act`, `outcome`, `dhost`, `duser`, `fname`, `externalId` standart alanlardır.

## Windows Event Log

Event Log kaydı aynı özeti kullanır: ilk satır olay adı, ikinci satır özet, gerekiyorsa üçüncü satır önerinin tam cümlesi; sonra kategori · seviye · olay numarası (kanal dilinde) ve alanlar yerel etiketleriyle ("Ürün (Title): …"). Alan anahtarları dilden bağımsızdır ([Windows Event Log](windows-event-log.md)).

Olay kimliklerinin tam listesi için [Olay kataloğu](../../kayitlar/olay-katalogu.md) sayfasına bakın.
