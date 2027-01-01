# SIEM / Syslog

[English](../../../docs-en/ayarlar/gunluk-ve-entegrasyonlar/siem-syslog.md)

**Ayarlar › Günlük ve Entegrasyonlar › SIEM / Syslog** sayfası, Easy2Patch olaylarını Syslog üzerinden SIEM sisteminize (ör. bir güvenlik izleme platformu veya Syslog toplayıcısı) gönderir.

![SIEM / Syslog ayarları](../../.gitbook/assets/ayarlar-syslog.png)

## Ayarlar

| Alan | Varsayılan | Açıklama |
|---|---|---|
| **SIEM'e gönder** | Kapalı | Açıkken olay kataloğunda Syslog'a yönlendirilen olaylar aşağıdaki sunucuya gönderilir. |
| **Sunucu** | — | SIEM veya Syslog toplayıcısının adı ya da IP adresi (ör. `siem01.sirket.local`, `10.0.0.9`); gönderim açıkken zorunludur, en çok 253 karakter. `http://` gibi bir adres başı, `:514` gibi bir port, boşluk ve alt çizgi (`_`) yazılamaz; `999.999.1.1` gibi geçersiz bir IP adresi kabul edilmez. Geçersiz değer alanın altında bildirilir, **Kaydet** kapalı kalır ve **Test mesajı gönder** isteği reddedilir; port için **Port** alanını kullanın. |
| **Port** | 514 | Toplayıcının dinlediği port; Syslog için genellikle 514, TLS ile 6514. |
| **Protokol** | UDP | **UDP** hızlıdır ama teslimi garanti etmez; **TCP** teslimi garanti eder; **TLS** bağlantıyı şifreler (toplayıcının sertifikası Easy2Patch sunucusunda güvenilir olmalıdır). |
| **Biçim** | CEF | **CEF** ve **LEEF** yaygın SIEM biçimleridir; **JSON** yapılandırılmış veridir; **RFC 5424** standart Syslog biçimidir. Toplayıcınızın beklediği biçimi seçin. |
| **En düşük seviye** | Warning | Bu seviye ve üstündeki olaylar gönderilir (Information < Warning < Error < Critical). |
| **Facility** | user (1) | Mesajlara eklenen facility değeri (0–23); toplayıcı tarafında olayları ayırmak için kullanılır. Özel bir gereksinim yoksa varsayılanı bırakın. |
| **İleti dili** | English | SIEM'e gönderilen iletilerin dili (olay adları ve metinler). Alan adları her dilde aynıdır; toplayıcı kuralları bozulmaz. |
| **Alan düzeni** | v2: sabit alanlar | **v2** aynı bilgiyi her olayda hep aynı alana yazar (eylem, sonuç, neden, hedef sunucu, ilişki kimliği) ve iç kodlar yerine metin yazar. **v1** önceki düzeni korur; ayrıştırıcıları henüz taşınmamış toplayıcılar için uyumluluk seçeneğidir. Ayrıntı: [SIEM alanları (v1 / v2)](siem-alanlari.md). |
| **Tekrar bastırma (dk)** | 15 | Aynı nesne ve neden için aynı olay bu kadar dakika içinde bir kez gönderilir; tekrar sayısı sonraki iletiyle gider. **0** bastırmayı kapatır; kritik olaylar ve denetim kopyaları hiç bastırılmaz. |

**Test mesajı gönder** düğmesi toplayıcıya, gerçek olaylarla aynı biçim ve dilde bir test iletisi gönderir; **SIEM'e gönder** anahtarından ve **En düşük seviye** ayarından bağımsızdır. Sonuç düğmenin altındaki **Son test sonucu** kutusunda kalır: hedef (sunucu:port), protokol, biçim ve süre. **UDP**'de teslim onayı yoktur; "gönderildi" iletinin yola çıktığını söyler, iletiyi toplayıcıda arayın. **TCP** ve **TLS**'de bağlantı kurulamazsa kutu nedenini söyler.

## İleti içeriği

Her ileti tek başına anlaşılır bir cümle taşır: **olay — nesne — sonuç — (gerekiyorsa) ne yapılmalı**. İletide teknik kimlik (GUID) yazmaz; ürün, iş, rapor, sunucu gibi nesneler adıyla geçer. "Ne yapılmalı" cümlesi yalnız kullanıcının bir şey yapması gerektiğinde yazılır. Cümlenin yanında şunlar sabit alanlarda gider:

* olay kimliği (Easy2Patch olay kataloğundaki kimlik; ör. 5102),
* olay adı, seviye ve kategori,
* zaman, eylem (`act`) ve sonuç (`outcome`),
* neden, hedef sunucu, ilişki kimliği, ürün, kanal, hedef nesne, adım, öneri ve hata ayrıntısı,
* kalıcı kodlar (`e2pCause`, `e2pSuggestion`, `e2pStep` …) ve olayın kalan alanları.

Alanların tam sözlüğü ve v1 → v2 değişiklik listesi: [SIEM alanları (v1 / v2)](siem-alanlari.md).

**Olay kataloğu** sayfasında bir olayın ayrıntısını açtığınızda o olayın CEF biçimindeki örnek iletisini ve taşıdığı alanları görebilirsiniz ([Olay kataloğu ayarları](olay-katalogu-ayarlari.md)). Hassas değerler SIEM iletilerinde her zaman maskelenir.

## Hangi olaylar gönderilir?

Sayfanın altındaki **Olay kataloğu** listesinde her olayın yanında **SIEM'e gönder** anahtarı bulunur. **Tümünü aç** / **Tümünü kapat** görünen olayları topluca değiştirir; değişiklikleri **Gönderimi kaydet (N)** ile kaydedin. Bir olayın gönderilmesi için hem gönderiminin açık olması hem de seviyesinin **En düşük seviye** veya üstünde olması gerekir.

> [!NOTE]
> İletiler gönderilemezse kayıtlara bir olay yazılır. "SIEM gönderimi başarısız" hazır uyarı kuralıyla bu durumdan haberdar olabilirsiniz ([Uyarı kuralları](../uyarilar/uyari-kurallari.md)).

## Öneriler

* Üretimde **TCP** veya **TLS** kullanın; UDP ağ yoğunluğunda ileti kaybedebilir.
* SIEM'inizde Easy2Patch için ayrıştırıcı / kural yazarken olay kimliklerini temel alın; kimlikler sürümler arasında değişmez.
* Information düzeyindeki olayları da (ör. girişler, ayar değişiklikleri) göndermek istiyorsanız **En düşük seviye**'yi Information yapın ve ihtiyaç duymadığınız olayların gönderimini olay kataloğundan kapatın. Seviye süzgecinin altında kalan olaylar, gönderimleri açık olsa bile gönderilmez.
