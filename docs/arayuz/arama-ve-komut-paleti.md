# Arama ve komut paleti

[English](../../docs-en/arayuz/arama-ve-komut-paleti.md)

Komut paleti, Easy2Patch'te aradığınız her şeye tek bir kutudan ulaşmanızı sağlar: ürünler, CVE kayıtları, cihazlar, kayıtlar, raporlar, sayfalar ve sık kullanılan işlemler.

![Komut paletinde ürün ve rapor araması](../.gitbook/assets/komut-paleti.png)

## Paleti açma

* Üst çubuktaki **Ürün, CVE, cihaz, rapor…** arama kutusuna tıklayın, **veya**
* Herhangi bir sayfada **Ctrl+K** (macOS'ta ⌘K) tuşlarına basın, **veya**
* Bir metin kutusunun içinde değilken **/** tuşuna basın.

Palet **Ne görmek istiyorsunuz?** başlığıyla açılır.

## Sonuç grupları

Yazmaya başladığınızda sonuçlar üç grupta listelenir:

| Grup | İçerik |
|---|---|
| **Git** | Yazdığınız metne uyan kayıtlar: ürünler, CVE kimlikleri (ör. `CVE-2026-…`), cihazlar ve kayıtlar. Seçtiğiniz kayıt ilgili sayfada açılır. |
| **Raporlar** | Yazdığınız cümleye en uygun raporlar. Cümleyi konuşma diliyle yazabilirsiniz (ör. "yeniden başlatma bekleyen sunucular"); rapor, cümleden anlaşılan filtreler uygulanmış olarak açılır. Ayrıntı: [Doğal dil arama](../raporlar/dogal-dil-arama.md). |
| **Sayfalar ve işlemler** | Menüdeki sayfalar (ör. "proxy", "sertifika", "2fa") ve işlemler: **Yeni zamanlanmış rapor**, **Kataloğu eşitle**, **Zamanlanmış raporlar**. |

Kutu boşken **Son kullanılanlar** listelenir.

## Klavyeyle kullanım

| Tuş | Etki |
|---|---|
| **↑ / ↓** | Sonuçlar arasında gezinir. |
| **Enter** | Vurgulanan sonucu açar. Sonuçlar hâlâ geliyorsa kısa bir süre bekleyip en iyi eşleşmeyi açar. |
| **Esc** | Paleti kapatır. |

## İşlemler onay ister

**Kataloğu eşitle** gibi bir işlem başlatan sonuçlar doğrudan çalışmaz: **İşlemi başlat** penceresi "… işlemi başlatılacak. Devam etmek istiyor musunuz?" diye sorar. **Devam**'a tıkladığınızda ilgili sayfa açılır ve işlem başlatılır.

## Arama ipuçları

* Türkçe karakter ayrımı yoktur: "sube" ve "şube" aynı sonucu verir; büyük/küçük harf fark etmez.
* Sayfa adlarının yaygın karşılıkları da tanınır: "loglar" **Kayıtlar**'ı, "domain" **Kimlik** sayfasını, "configmgr" **SCCM** bağlantı sayfasını bulur.
* Yalnızca rolünüzün ve lisansınızın erişebildiği sayfalar ve raporlar listelenir.
