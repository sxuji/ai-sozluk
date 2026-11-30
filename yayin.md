# yayın

[← sözlüğe dön](README.md)

**terimler:** [build](#build) · [deploy](#deploy) · [staging](#staging) · [production](#production) · [rollback](#rollback) · [hotfix](#hotfix) · [CI/CD](#cicd) · [environment variable](#environment-variable) · [semver](#semver) · [breaking change](#breaking-change) · [deprecated](#deprecated) · [feature flag](#feature-flag) · [changelog](#changelog)

## build

kaynak kodu yayınlanacak hale getirmek: derleme, paketleme, küçültme.

```
npm run build
```

[sitede aç →](https://iceaos.com/sozluk/build/)

## deploy

yeni sürümü sunucuya, yayına almak.

```
npx wrangler deploy
```

[sitede aç →](https://iceaos.com/sozluk/deploy/)

## staging

canlıya benzeyen deneme ortamı. önce burada denenir.

```
staging.site.com   # önce burada dene
```

[sitede aç →](https://iceaos.com/sozluk/staging/)

## production

gerçek kullanıcıların gördüğü canlı ortam.

```
NODE_ENV=production npm start
```

[sitede aç →](https://iceaos.com/sozluk/production/)

## rollback

sorun çıkınca bir önceki sürüme dönmek.

```
npx wrangler rollback
```

[sitede aç →](https://iceaos.com/sozluk/rollback/)

## hotfix

canlıdaki acil hata için sırayı beklemeden çıkan küçük düzeltme.

```
git switch -c hotfix/odeme-hatasi
```

[sitede aç →](https://iceaos.com/sozluk/hotfix/)

## CI/CD

her gönderimde testlerin otomatik koşması (CI) ve geçerse otomatik yayına alınması (CD).

```
on: push
jobs:
  test:
    runs-on: ubuntu-latest
```

[sitede aç →](https://iceaos.com/sozluk/ci-cd/)

## environment variable

koda yazılmayan ayar ve gizli değerler. .env dosyası repoya girmez.

```
# .env
API_KEY=gizli-deger

// kodda
process.env.API_KEY
```

[sitede aç →](https://iceaos.com/sozluk/env/)

## semver

sürüm numarası düzeni: major.minor.patch.

```
2.4.1 → 3.0.0   eskisini bozar
2.4.1 → 2.5.0   özellik ekler
2.4.1 → 2.4.2   hata düzeltir
```

[sitede aç →](https://iceaos.com/sozluk/semver/)

## breaking change

eski kullanımı bozan değişiklik. güncelleyen herkes kodunu düzeltmek zorunda kalır.

```
// v2: giris(ad, sifre)
// v3: giris({ ad, sifre })
```

[sitede aç →](https://iceaos.com/sozluk/breaking-change/)

## deprecated

hâlâ çalışıyor ama kaldırılacak. yerine yenisini kullan demek.

```
"abc".substr(1)   // deprecated
"abc".slice(1)    // bunu kullan
```

[sitede aç →](https://iceaos.com/sozluk/deprecated/)

## feature flag

kodu yayına alıp özelliği bir anahtarla açıp kapatmak.

```
if (flags.yeniMenu) yeniMenuyuGoster();
```

[sitede aç →](https://iceaos.com/sozluk/feature-flag/)

## changelog

her sürümde nelerin değiştiğini yazan liste.

```
## 2.5.0
- eklendi: karanlık mod
- düzeldi: menü kayması
```

[sitede aç →](https://iceaos.com/sozluk/changelog/)
