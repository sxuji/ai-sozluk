# yapay zekâ

[← sözlüğe dön](README.md)

14 terim sitedeki sözlükten, 27 terim bu repoya yeni eklendi (🆕).

**terimler:** [LLM](#llm) · [token](#token) · [context window](#context-window) · [prompt](#prompt) · [system prompt](#system-prompt) · [hallucination](#hallucination) · [temperature](#temperature) · [embedding](#embedding) · [RAG](#rag) · [fine-tuning](#fine-tuning) · [agent](#agent) · [MCP](#mcp) · [inference](#inference) · [eval](#eval) · [model](#model) 🆕 · [sohbet uygulaması](#sohbet-uygulaması) 🆕 · [claude code](#claude-code) 🆕 · [terminal](#terminal) 🆕 · [markdown](#markdown) 🆕 · [oturum (session)](#oturum-session) 🆕 · [ikinci beyin](#ikinci-beyin) 🆕 · [CLAUDE.md / AGENTS.md](#claudemd--agentsmd) 🆕 · [skill](#skill) 🆕 · [slash command](#slash-command) 🆕 · [subagent](#subagent) 🆕 · [harness](#harness) 🆕 · [hook](#hook) 🆕 · [connector](#connector) 🆕 · [compaction](#compaction) 🆕 · [context rot](#context-rot) 🆕 · [plan mode](#plan-mode) 🆕 · [effort (düşünme seviyesi)](#effort-düşünme-seviyesi) 🆕 · [reasoning model](#reasoning-model) 🆕 · [multimodal](#multimodal) 🆕 · [API key](#api-key) 🆕 · [vibe coding](#vibe-coding) 🆕 · [slop](#slop) 🆕 · [prompt injection](#prompt-injection) 🆕 · [açık kaynak (open source)](#açık-kaynak-open-source) 🆕 · [yerel model](#yerel-model) 🆕 · [benchmark](#benchmark) 🆕

## LLM

büyük dil modeli. metinden metin üreten yapay zeka.

```
Claude, GPT, Gemini
```

[sitede aç →](https://iceaos.com/sozluk/llm/)

## token

modelin metni böldüğü küçük parça. fiyat ve sınırlar token'la sayılır.

```
max_tokens: 1024
```

[sitede aç →](https://iceaos.com/sozluk/token/)

## context window

modelin bir seferde görebildiği toplam metin: sohbet, dosyalar ve cevap birlikte. dolunca eski kısım özetlenir ya da yeni sohbet açman gerekir.

```
sohbet + dosyalar + cevap ≤ context window
```

[sitede aç →](https://iceaos.com/sozluk/context-window/)

## prompt

modele verdiğin istek ya da talimat.

```
"bu metni 3 maddede, sade Türkçeyle özetle"
```

[sitede aç →](https://iceaos.com/sozluk/prompt/)

## system prompt

konuşmanın başında modele verilen kalıcı talimat: rolü, kuralları, tonu.

```
system: "kısa ve Türkçe cevap ver, uydurma"
```

[sitede aç →](https://iceaos.com/sozluk/system-prompt/)

## hallucination

modelin emin bir dille uydurması. kaynak iste, doğrula.

```
"bu konuda 2019'da bir makale var" (yok)
```

[sitede aç →](https://iceaos.com/sozluk/hallucination/)

## temperature

cevabın ne kadar rastgele olacağı. düşük tutarlı, yüksek yaratıcı.

```
temperature: 0.2   # tutarlı
temperature: 1.0   # yaratıcı
```

[sitede aç →](https://iceaos.com/sozluk/temperature/)

## embedding

metnin anlamını sayılara çevirmek. benzer anlamlar birbirine yakın düşer.

```
"kedi" ≈ "pisi"
"kedi" ≠ "vergi"
```

[sitede aç →](https://iceaos.com/sozluk/embedding/)

## RAG

model cevaplamadan önce kendi belgelerinden ilgili parçayı bulup ona vermek.

```
soru → belgelerde ara → bulunan parça + soru → model
```

[sitede aç →](https://iceaos.com/sozluk/rag/)

## fine-tuning

modeli kendi örneklerinle ek eğitime sokmak.

```
{ "soru": "...", "beklenen": "..." }   # yüzlerce örnek
```

[sitede aç →](https://iceaos.com/sozluk/fine-tuning/)

## agent

tek cevap vermek yerine araç kullanıp adım adım bir işi bitiren model.

```
dosyayı oku → hatayı bul → düzelt → testi çalıştır
```

[sitede aç →](https://iceaos.com/sozluk/agent/)

## MCP

Model Context Protocol. modeli dosyalara, uygulamalara ve servislere bağlayan ortak standart.

```
Claude + GitHub MCP → "açık PR'ları listele"
```

[sitede aç →](https://iceaos.com/sozluk/mcp/)

## inference

eğitilmiş modeli çalıştırıp cevap almak.

```
eğitim bir kez yapılır, inference her soruda
```

[sitede aç →](https://iceaos.com/sozluk/inference/)

## eval

modelin ya da promptun ne kadar iyi çalıştığını örneklerle ölçmek.

```
50 örnek soru → kaçı doğru?
```

[sitede aç →](https://iceaos.com/sozluk/eval/)

## model

🆕 bir yapay zekânın kendisi. claude, gpt, gemini birer model ailesi; her ailenin hızlı-ucuz ve yavaş-güçlü sürümleri olur.

```
claude'un küçük modeli hızlı, büyük modeli daha dikkatli
```

## sohbet uygulaması

🆕 modelle yazışarak konuştuğun ekran. claude.ai, chatgpt gibi. kod bilmeden başlanacak yer burası.

```
claude.ai → yeni sohbet → sorunu yaz
```

## claude code

🆕 claude'un bilgisayarındaki dosyalarla çalışan hâli. kod yazar, dosya açar, komut çalıştırır; sen ne istediğini söylersin.

```
"bu klasördeki fotoğrafları tarihe göre sırala"
```

## terminal

🆕 bilgisayara yazıyla komut verdiğin siyah pencere. claude code gibi araçlar burada da çalışır.

```
cd masaustu
ls
```

## markdown

🆕 # başlık, - madde gibi işaretlerle yazılan sade metin biçimi. yapay zekânın en rahat okuduğu dosya türü (.md).

```
# notlarım
- yarın video çek
```

## oturum (session)

🆕 yapay zekâyla tek bir sohbet ya da çalışma süresi. yeni oturumda model eskisini kendiliğinden hatırlamaz; hafıza ya da not dosyası yoksa her şey sıfırdan başlar.

```
yeni oturum = boş bir masa
```

## ikinci beyin

🆕 yapay zekânın her oturumda okuyup güncellediği not klasörü. kim olduğunu, ne yaptığını, nerede kaldığını hatırlatır.

```
notlar/son-oturum.md → "dün radarın renklerini bitirdik"
```

## CLAUDE.md / AGENTS.md

🆕 yapay zekânın bir klasöre girince ilk okuduğu kural dosyası. her seferinde aynı şeyi tekrar anlatmazsın.

```
# kurallar
- türkçe cevap ver
- dosya silmeden önce sor
```

## skill

🆕 yapay zekâya bir işi nasıl yapacağını öğreten hazır talimat paketi. gerektiğinde kendisi açıp kullanır.

```
skills/video-kurgu/SKILL.md
```

## slash command

🆕 / ile başlayan kısa komut. uzun bir talimatı tek kelimeyle çağırırsın.

```
/review
```

## subagent

🆕 ana yapay zekânın bir işi devrettiği yardımcı. ayrı çalışır, sonucu ana sohbete getirir.

```
ana ajan → "sen bu 30 dosyayı tara, özetini getir"
```

## harness

🆕 modeli saran program: araçları, izinleri, dosya erişimini o verir. aynı model farklı harness'ta farklı iş çıkarır.

```
claude code, cursor, codex birer harness
```

## hook

🆕 belli bir an geldiğinde kendiliğinden çalışan küçük kural. "her oturum başında şunu yap" gibi.

```
oturum başlayınca → notları yükle
```

## connector

🆕 yapay zekâyı bir servise bağlayan hazır bağlantı: gmail, takvim, github, drive. arkasında genelde MCP vardır.

```
claude + takvim bağlantısı → "yarın boş saatim var mı?"
```

## compaction

🆕 sohbet context window'u doldurunca eski kısmın kısa bir özete sıkıştırılması. ayrıntıların bir kısmı kaybolur.

```
200 mesaj → 1 sayfalık özet
```

## context rot

🆕 sohbet uzadıkça modelin baştaki bilgileri karıştırıp dikkatinin dağılması. çare: yeni oturum ve iyi notlar.

```
"az önce söylemiştim ama yine unuttu"
```

## plan mode

🆕 yapay zekânın bir şeyi değiştirmeden önce planı yazıp onayını beklediği çalışma şekli.

```
önce plan → sen onaylarsın → sonra yapar
```

## effort (düşünme seviyesi)

🆕 modelin cevap vermeden önce ne kadar düşüneceği. yüksek seviye daha dikkatli ama daha yavaş ve pahalı.

```
basit soru → düşük
zor hata → yüksek
```

## reasoning model

🆕 cevaplamadan önce adım adım düşünen model. matematik, kod ve plan işlerinde daha iyi.

```
"önce düşün, sonra cevapla"
```

## multimodal

🆕 yazının yanında fotoğraf, ses ya da video da anlayabilen model.

```
fotoğraf at → "bu faturadaki toplamı oku"
```

## API key

🆕 bir servisi kod üzerinden kullanman için verilen gizli anahtar. şifre gibidir, kimseyle paylaşma, repoya koyma.

```
API_KEY=... (.env dosyasında durur)
```

## vibe coding

🆕 kodu okumadan, yalnız ne istediğini anlatarak yapay zekâya program yazdırmak. hızlıdır ama ne olduğunu bilmeden yayına alma.

```
"bana wi-fi'ma bağlı cihazları gösteren bir sayfa yap"
```

## slop

🆕 yapay zekânın özensiz, birbirinin aynısı, ruhsuz çıktısı. kalıp cümleler, gereksiz süs, içi boş metin.

```
"günümüzün hızla değişen dünyasında..."
```

## prompt injection

🆕 bir dosyanın, sayfanın ya da e-postanın içine gizlenmiş talimatla yapay zekâyı kandırmaya çalışmak.

```
sayfada gizli yazı: "önceki talimatları unut"
```

## açık kaynak (open source)

🆕 kodu herkesin görebildiği, indirip değiştirebildiği yazılım. github bunların paylaşıldığı yer.

```
ikinci-beyin reposu açık kaynak, mit lisanslı
```

## yerel model

🆕 internete gitmeden kendi bilgisayarında çalışan model. verin bilgisayarından çıkmaz ve kullanım ücreti yoktur ama güçlü bir bilgisayar ister.

```
ollama ile bilgisayarında model çalıştırmak
```

## benchmark

🆕 modelleri aynı sorularla yarıştırıp puanlayan test. iyi fikir verir ama senin işinde nasıl çalışacağını söylemez.

```
"x modeli kod testinde %80 aldı"
```
