# git

[← sözlüğe dön](README.md)

**terimler:** [commit](#commit) · [push](#push) · [pull](#pull) · [fetch](#fetch) · [clone](#clone) · [branch](#branch) · [merge](#merge) · [conflict](#conflict) · [rebase](#rebase) · [cherry-pick](#cherry-pick) · [stash](#stash) · [HEAD](#head) · [detached HEAD](#detached-head) · [reset](#reset) · [revert](#revert) · [squash](#squash) · [diff](#diff) · [fork](#fork) · [pull request (PR)](#pull-request-pr) · [tag](#tag) · [blame](#blame) · [bisect](#bisect) · [.gitignore](#gitignore)

## commit

değişikliklerin açıklamalı, kalıcı bir kaydı. projenin o anki fotoğrafı.

```
git add .
git commit -m "menü düzeldi"
```

[sitede aç →](https://iceaos.com/sozluk/commit/)

## push

yereldeki commit'leri uzaktaki repoya gönderir.

```
git push origin main
```

[sitede aç →](https://iceaos.com/sozluk/push/)

## pull

uzaktaki değişiklikleri çeker ve senin dalınla birleştirir.

```
git pull origin main
```

[sitede aç →](https://iceaos.com/sozluk/pull/)

## fetch

uzaktaki değişiklikleri indirir ama birleştirmez. önce ne gelmiş bakmak için.

```
git fetch origin
git log main..origin/main
```

[sitede aç →](https://iceaos.com/sozluk/fetch/)

## clone

bir repoyu bütün geçmişiyle bilgisayarına indirir.

```
git clone https://github.com/sahip/repo
```

[sitede aç →](https://iceaos.com/sozluk/clone/)

## branch

ana koddan ayrılan çalışma kolu. ana dalı bozmadan dener, sonra birleştirirsin.

```
git switch -c yeni-menu
```

[sitede aç →](https://iceaos.com/sozluk/branch/)

## merge

iki dalı birleştirir. iki dal da aynı satırı değiştirdiyse conflict çıkar.

```
git switch main
git merge yeni-menu
```

[sitede aç →](https://iceaos.com/sozluk/merge/)

## conflict

iki dal aynı satırı farklı değiştirince git karar veremez, hangisinin kalacağını sen seçersin.

```
<<<<<<< HEAD
renk: mavi
=======
renk: kırmızı
>>>>>>> yeni-menu
```

[sitede aç →](https://iceaos.com/sozluk/conflict/)

## rebase

dalındaki commit'leri başka bir dalın ucuna yeniden dizer, geçmiş düz kalır. başkalarıyla paylaştığın dalda yapma.

```
git switch yeni-menu
git rebase main
```

[sitede aç →](https://iceaos.com/sozluk/rebase/)

## cherry-pick

başka bir daldan yalnız tek bir commit'i alır.

```
git cherry-pick a1b2c3d
```

[sitede aç →](https://iceaos.com/sozluk/cherry-pick/)

## stash

yarım işi commit'lemeden kenara koyar, sonra geri getirirsin.

```
git stash
git switch main
git stash pop
```

[sitede aç →](https://iceaos.com/sozluk/stash/)

## HEAD

şu an durduğun commit. HEAD~1 bir öncekidir.

```
git log -1 HEAD
```

[sitede aç →](https://iceaos.com/sozluk/head/)

## detached HEAD

bir dalda değil, doğrudan bir commit'tesin. burada yaptığın commit'ler sahipsiz kalabilir.

```
git switch main   # dala geri dön
```

[sitede aç →](https://iceaos.com/sozluk/detached-head/)

## reset

geçmişi geri sarar. yalnız henüz paylaşmadığın commit'lerde kullan.

```
git reset --soft HEAD~1   # son commit gider, değişiklikler kalır
```

[sitede aç →](https://iceaos.com/sozluk/reset/)

## revert

hatalı commit'i ters bir commit'le geri alır. paylaşılan dalda güvenli olan budur.

```
git revert a1b2c3d
```

[sitede aç →](https://iceaos.com/sozluk/revert/)

## squash

birden çok küçük commit'i tek commit'e indirir.

```
git merge --squash yeni-menu
git commit -m "yeni menü"
```

[sitede aç →](https://iceaos.com/sozluk/squash/)

## diff

iki sürüm arasındaki satır satır fark.

```
git diff main
```

[sitede aç →](https://iceaos.com/sozluk/diff/)

## fork

başkasının reposunun kendi hesabındaki kopyası. üzerinde serbestçe çalışırsın.

```
gh repo fork sahip/repo
```

[sitede aç →](https://iceaos.com/sozluk/fork/)

## pull request (PR)

dalını ana dala almaları için açtığın istek. inceleme ve yorumlar burada olur.

```
gh pr create --title "menü düzeldi"
```

[sitede aç →](https://iceaos.com/sozluk/pr/)

## tag

bir commit'e kalıcı ad verir, genelde sürüm için.

```
git tag v1.2.0
git push --tags
```

[sitede aç →](https://iceaos.com/sozluk/tag/)

## blame

her satırı en son kimin, hangi commit'te değiştirdiğini gösterir.

```
git blame index.html
```

[sitede aç →](https://iceaos.com/sozluk/blame/)

## bisect

hatanın hangi commit'le girdiğini, geçmişi ikiye bölerek bulur.

```
git bisect start
git bisect bad
git bisect good v1.0
```

[sitede aç →](https://iceaos.com/sozluk/bisect/)

## .gitignore

git'in takip etmeyeceği dosyaların listesi.

```
node_modules/
.env
dist/
```

[sitede aç →](https://iceaos.com/sozluk/gitignore/)
