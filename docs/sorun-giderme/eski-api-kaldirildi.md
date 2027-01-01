# Eski (v1) API uçları kaldırıldı

[English](../../docs-en/sorun-giderme/eski-api-kaldirildi.md)

Easy2Patch'in eski (v1) programlama arayüzü kapatılmıştır. Bu sayfa, bir betik, entegrasyon ya da elle yazılmış bir istek `410 Gone` ve `endpoint_removed` koduyla yanıtlandığında ne yapacağınızı anlatır. Easy2Patch arayüzü (web uygulaması) yalnız yeni arayüzü (`/api/v2/…`) kullanır; arayüzü kullanan hiç kimse bu değişiklikten etkilenmez.

## Belirti

* Bir betik ya da araç, kök yoldaki eski bir adrese (örneğin `/Settings/…`, `/About/…`, `/Update/…`, `/Intune/…`, `/Application/…` biçiminde, `/api/v2` ile başlamayan bir adres) istek gönderiyor ve **HTTP 410** alıyor.
* Yanıt gövdesi şu biçimdedir:

  ```json
  {
    "type": "https://easy2patch/errors/endpoint_removed",
    "title": "endpoint_removed",
    "status": 410,
    "detail": "Bu eski (v1) API ucu kaldırıldı; yerine GET /api/v2/about kullanın.",
    "code": "endpoint_removed",
    "replacement": "GET /api/v2/about"
  }
  ```

  `detail` isteğin dilinde gelir (`Accept-Language` başlığı ya da `?lang=tr|en|de`). `replacement`, yeni arayüzdeki karşılığın yöntemini ve yolunu verir; karşılığı olmayan (işlevi kalmamış) bir uçta `null` olur.
* Olay günlüğünde ve SIEM'de **4423** (Uyarı, "Kaldırılmış eski API ucu çağrıldı") görünür. Olay, kapatılan her uç için uygulama çalıştığı sürece **bir kez** (ilk çağrıda) yazılır; çağıranın IP adresini ve oturum açmışsa kullanıcı adını içerir ([Olay kataloğu](../kayitlar/olay-katalogu.md)).
* Eski belge adresi `/api/v1/openapi.json` artık yoktur (HTTP 404). Arayüz sözleşmesi `/api/v2/openapi.json` adresindedir; Swagger sayfası (varsa) da bunu gösterir.

## Neden

Eski uçlar, lisans denetimini ve denetim kaydını (**Kayıtlar › Etkinlik**) atlıyordu. Bu yüzden her eylem sunucuda kapatıldı. Kapatma, adresin önekine göre değil, eski API denetleyicilerine göre yapılır: arayüzün kendi sayfaları (`/settings/…`, `/about` gibi) ve statik dosyalar etkilenmez.

Eski `/Login/*` adresleri daha önce kapatılmıştı ve kendi iletisiyle (`legacy_login_removed`) yanıt verir.

## Çözüm

1. Yanıttaki `replacement` alanına bakın ve çağrıyı yeni adrese taşıyın. Yeni arayüz ProblemDetails hata gövdesi, sayfalı listeler (`Items`, `Total`, `Page`, `PageSize`) ve izin tabanlı yetkilendirme kullanır; istek ve yanıt gövdeleri eskisiyle aynı değildir. Ayrıntı için `/api/v2/openapi.json` belgesine bakın.
2. Giriş için `POST /api/v2/auth/login` ve ilgili `/api/v2/auth/*` uçlarını kullanın.
3. `replacement` boşsa (`null`) bu işlev artık yoktur: ya kendiliğinden yapılıyordur (başlangıç verisi, zamanlanmış işler) ya da yeni arayüzde başka bir ekranın parçasıdır.

## Acil geri dönüş: eski uçları geçici olarak açma

Eski uçlara hâlâ bağımlı, taşınması bekleyen bir araç varsa kapı geçici olarak açılabilir. Site klasöründeki `appsettings.json` dosyasına şunu ekleyin:

```json
"LegacyApi": { "Enabled": true }
```

* Varsayılan **`false`**'tur (anahtar yoksa da kapalı). `true` olduğunda eski uçlar eskisi gibi çalışır; oturum gerektirirler ama yeni arayüzün lisans denetimi ve denetim kaydı bunlara uygulanmaz.
* Ayar her istekte okunur; dosya kaydedilince uygulamayı yeniden başlatmanız gerekmez.
* Bu yalnız geçici bir önlemdir; aracı yeni uca taşıyıp anahtarı yeniden `false` yapın (ya da satırı silin).

> [!WARNING]
> Eski uçları açık bırakmak, lisans ve denetim kurallarının dışında bir yol bırakır. Anahtarı yalnızca taşıma tamamlanana kadar açık tutun.

## Bakın

* [Olay kataloğu](../kayitlar/olay-katalogu.md): 4423
* [4.0 ve 4.x sürümlerinden yükseltme](../kurulum/yukseltme.md)
