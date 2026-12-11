# web ve api

[← sözlüğe dön](README.md)

**terimler:** [API](#api) · [endpoint](#endpoint) · [JSON](#json) · [webhook](#webhook) · [rate limit](#rate-limit) · [payload](#payload) · [CORS](#cors) · [cache](#cache) · [CDN](#cdn) · [DNS](#dns) · [latency](#latency) · [idempotent](#idempotent) · [race condition](#race-condition) · [edge case](#edge-case) · [dependency](#dependency) · [lockfile](#lockfile) · [linter](#linter) · [refactor](#refactor) · [tech debt](#tech-debt) · [regex](#regex) · [cron](#cron)

## API

programların birbiriyle konuştuğu kapı. ne sorabileceğin ve ne cevap alacağın bellidir.

```
await fetch('https://api.site.com/users')
```

[sitede aç →](https://iceaos.com/sozluk/api/)

## endpoint

bir API'de belli bir işi yapan adres.

```
GET    /users/42
POST   /orders
```

[sitede aç →](https://iceaos.com/sozluk/endpoint/)

## JSON

veriyi taşımak için kullanılan metin biçimi.

```
{ "ad": "deniz", "seviye": 12 }
```

[sitede aç →](https://iceaos.com/sozluk/json/)

## webhook

bir şey olunca karşı tarafın senin adresine kendiliğinden haber göndermesi. sen sormazsın, o söyler.

```
POST https://site.com/hook
{ "olay": "yeni_siparis" }
```

[sitede aç →](https://iceaos.com/sozluk/webhook/)

## rate limit

belli sürede yapabileceğin istek sınırı. aşarsan 429 döner.

```
HTTP 429 Too Many Requests
Retry-After: 30
```

[sitede aç →](https://iceaos.com/sozluk/rate-limit/)

## payload

isteğin ya da cevabın taşıdığı asıl veri.

```
fetch(url, { method: 'POST', body: JSON.stringify({ ad: 'deniz' }) })
```

[sitede aç →](https://iceaos.com/sozluk/payload/)

## CORS

tarayıcının, bir sitenin başka bir alan adından veri çekmesine izin verip vermediği kural. sunucu izin vermezse tarayıcı cevabı engeller.

```
Access-Control-Allow-Origin: https://iceaos.com
```

[sitede aç →](https://iceaos.com/sozluk/cors/)

## cache

tekrar hesaplamamak için sonucu bir süre saklamak. "değişikliğim görünmüyor"un yarısı budur.

```
Cache-Control: public, max-age=3600
```

[sitede aç →](https://iceaos.com/sozluk/cache/)

## CDN

dosyaları dünyanın her yerindeki sunuculardan, kullanıcıya en yakından veren ağ.

```
<script src="https://cdn.jsdelivr.net/npm/lenis"></script>
```

[sitede aç →](https://iceaos.com/sozluk/cdn/)

## DNS

alan adını sunucunun IP adresine çeviren sistem. değişikliğin yayılması saatler sürebilir.

```
nslookup iceaos.com
```

[sitede aç →](https://iceaos.com/sozluk/dns/)

## latency

isteğin gidip cevabın gelmesine kadar geçen gecikme.

```
ping discord.com
```

[sitede aç →](https://iceaos.com/sozluk/latency/)

## idempotent

aynı isteği kaç kez gönderirsen gönder sonucun aynı kalması.

```
PUT  /users/42   # 5 kez = 1 kez
POST /orders     # 5 kez = 5 sipariş
```

[sitede aç →](https://iceaos.com/sozluk/idempotent/)

## race condition

iki iş aynı anda aynı şeye dokununca sonucun hangisinin önce bittiğine bağlı kalması. bazen olan, bazen olmayan hata.

```
// iki kişi aynı anda son koltuğu aldı
if (koltuk.bos) koltuk.sahip = kisi;
```

[sitede aç →](https://iceaos.com/sozluk/race-condition/)

## edge case

nadir ama olabilen durum. hataların çoğu burada saklanır.

```
ad = ""
liste = []
adet = 0
```

[sitede aç →](https://iceaos.com/sozluk/edge-case/)

## dependency

projenin kullandığı dış paket.

```
npm install lenis
```

[sitede aç →](https://iceaos.com/sozluk/dependency/)

## lockfile

herkesin birebir aynı paket sürümlerini kurmasını sağlayan dosya (package-lock.json).

```
npm ci
```

[sitede aç →](https://iceaos.com/sozluk/lockfile/)

## linter

kodu çalıştırmadan hata ve tutarsızlık arayan araç.

```
npx eslint .
```

[sitede aç →](https://iceaos.com/sozluk/linter/)

## refactor

davranışı değiştirmeden kodu düzenlemek.

```
// önce: 80 satırlık tek fonksiyon
// sonra: 3 küçük, adı belli fonksiyon
```

[sitede aç →](https://iceaos.com/sozluk/refactor/)

## tech debt

hızlı çözüm için bugün borçlanıp yarın düzeltmen gereken kod.

```
// TODO: bunu düzgün yap
```

[sitede aç →](https://iceaos.com/sozluk/tech-debt/)

## regex

metin içinde kalıp arama dili. ^ başlangıç, $ son, \d rakam.

```
/^\d{3}-\d{4}$/.test("555-1234")   // true
```

[sitede aç →](https://iceaos.com/sozluk/regex/)

## cron

zamanlanmış işin ne zaman çalışacağını yazan ifade.

```
*/5 * * * *   # her 5 dakikada
0 9 * * 1     # pazartesi 09:00
```

[sitede aç →](https://iceaos.com/sozluk/cron/)
