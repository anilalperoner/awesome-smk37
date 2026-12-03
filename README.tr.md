# Awesome SMK-37

**[English](README.md)**

**M-VAVE SMK-37** klavyeleri (SMK-37 Pro, SMK-37 Elite, MKE-P37 ve Pro paketlerini kullanan Donner Starrykey 37
Play) için her şey: özel firmware'ler, kurulum araçları, yedek ve kurtarma, kendi firmware'ini yazmak, belgeler ve
topluluk.

Sürümleri ve kurulum düğmeleriyle tam ve güncel firmware kataloğu
**[The Firmware Hub](https://thefirmwarehub.com/smk37/)**'da. Bu liste firmware'leri ne yaptıklarına göre gruplar
ve bir kataloğun tutmadığını ekler: araçlar, rehberler ve arkalarındaki kaynak kod.

Modeller: **P** Pro · **E** Elite · **M** MKE-P37. Yazarlarının ve The Firmware Hub'ın listelediği gibi, Aralık
2026; kurmadan önce her projeye bak.

**Hepsinden önce:** [tam flash yedeği al](#yedek-ve-kurtarma). Cihazının kalibrasyonu ve Bluetooth eşleşmesi başka
hiçbir yerde yok.

## İçindekiler

- [Firmware'ler](#firmwareler)
- [Kurulum ve geçiş](#kurulum-ve-geçiş)
- [Yedek ve kurtarma](#yedek-ve-kurtarma)
- [Kendi firmware'ini yazmak](#kendi-firmwareini-yazmak)
- [MIDI kontrolcü olarak](#midi-kontrolcü-olarak)
- [Belgeler ve tersine mühendislik](#belgeler-ve-tersine-mühendislik)
- [Topluluk](#topluluk)

## Firmware'ler

### Synth'ler

| Firmware | Yapan | Model | Ne |
|---|---|---|---|
| [OberVave](https://github.com/zvenson/obervave) | zvenson | P E M | sekiz sesli analog tarzı polifonik synth, dört kanal, efektler |
| [FMini-1 SMK](https://github.com/ruppert/fmini-1) | Guilherme Ruppert | P E M | bir Minimoog modeli (beta) |
| [P-Vox](https://github.com/HanzVolt/P-Vox) | Hans Volt | E | 64 adımlı sequencer'lı Polivoks tarzı synth |
| [DUELL](https://github.com/oscillr/DUELL) | OSCILL/R | P E M | tek ekranda yan yana iki synth |
| [Vector37](https://github.com/genkigenki/Vector37) | genkigenki | P E M | dönen harmoniklerle overtone synth, MIDI çıkışlı |
| [Speak37](https://github.com/genkigenki/Speak37) | genkigenki | P E M | çalınan notaları söyleyen ve konuşan bir synth |
| [YANKI](https://github.com/anilalperoner/yanki-smk37-pro) | Anıl Öner | P | kendi kendine kaçan space delay'li mono synth, 16 makine efekti |
| [winampFM Synth](https://github.com/genkigenki/winampFM/tree/smk37) | Hericdk, port genkigenki | P E M | Winamp 2 kılığında bir synth groovebox |

### Groovebox'lar, davullar ve sampler'lar

| Firmware | Yapan | Model | Ne |
|---|---|---|---|
| [Felucca SMK](https://github.com/ChanceTheMaker/felucca-smk) | Chance Roth | P E | synth ve step sequencer, simülatörü ve editörüyle |
| [Skiff](https://github.com/illuminus5/skiff) | illuminus5 | P E M | altı kanallı synth ve davul groovebox'ı (V016 ister); Starrykey paketi de var |
| [Snoop37](https://github.com/genkigenki/sloop-fm1/tree/snoop37) | isod89 (SLOOP), port genkigenki | P E M | pad renkli ve davullu SLOOP groovebox'ı |
| [Mewcoder](https://github.com/MiloMeowzers/mewcoder-smk37) | MiloMeowzers | E | vocoder ve harmonizer'lı, SLOOP tabanlı groovebox |
| [OpenVALive](https://github.com/Tom-Rfid/OpenVALive_SMK-37) | Tom-Rfid | P E | basınca duyarlı padli, dört kanallı canlı loop groovebox'ı |
| [ORBIT](https://github.com/genkigenki/orbit/tree/smk37) | dspaudio, port genkigenki | P E M | OP-1 benzeri ekranlı dört kanallı groovebox |
| [Melodee](https://github.com/genkigenki/melodee/tree/smk37) | keremimo, port genkigenki | P | tuşlara, padlere ve faderlere yayılan groovebox |
| [FOMAJAM](https://github.com/konsumer/fomajam) | konsumer | P E M | dokuz kanallı davul makinesi ve sampler |
| [X0X](https://github.com/genkigenki/fm1-x0x/tree/smk37) | Charles Vestal, port genkigenki | P E M | 909, 808, iki 303 ve break çalar |
| [CHOPPAH](https://github.com/anilalperoner/choppah-smk37-pro) | profikid, port Anıl Öner | P | performans padli Amen break chopper (beta) |
| [Ketch](https://github.com/genkigenki/fm1-tracker-ketch/tree/smk37) | risseraka, port genkigenki | P E M | bir tracker: şarkı, zincir, cümle, enstrüman |

### Üretken ve ambient

| Firmware | Yapan | Model | Ne |
|---|---|---|---|
| [AMB-1](https://github.com/genkigenki/fm1-amb/tree/smk37) | Charles Vestal, port genkigenki | P E M | Music for Airports'tan esinli ambient makinesi |
| [DUB-1](https://github.com/genkigenki/fm1-dub/tree/smk37) | sbegueria, port genkigenki | P E M | üretken dub techno |
| [ZEN-1](https://github.com/genkigenki/zen-1/tree/smk37) | aceyprime, port genkigenki | P E M | üretken Japon ambient sahneleri |
| [MAKU](https://github.com/genkigenki/MAKU37) | okumurari, port genkigenki | P E M | hiç durmayan ambiyans |
| [Makkuro37](https://github.com/genkigenki/Makkuro37) | genkigenki | P E M | sekiz mikrotonal drone |
| [AISLING](https://github.com/stephencummins/smk37-aisling) | Stephen Cummins | E | üretken İrlanda ambient enstrümanı |
| [FRASIL](https://github.com/styvesgoupil/frasil) | Styves Goupil | E (P M denenmedi) | drone, akor ve reverb |

### Tuşlular ve orglar

| Firmware | Yapan | Model | Ne |
|---|---|---|---|
| [Erik37](https://github.com/genkigenki/erik37) | genkigenki | P E M | sample'lı konser kuyruklu piyanosu |
| [Frodhes](https://github.com/leonardoMirabal/frodhes) | Leonardo Mirabal | P E M | fiziksel modelli elektrik piyano |
| [FMEL-1](https://github.com/genkigenki/fmel-1/tree/smk37) | Antonio Altea, port genkigenki | P E M | Mellotron tarzı bant sesleri |
| [B3 ORGAN](https://github.com/R-Jeb/setBfree-fm1) | R-Jeb | E (P M emülatörde) | setBfree üzerinde tonewheel org |
| [OrGigs](https://github.com/orgelbobo/orgigs) | Bobo | E | çok sayıda ton üreteci ve modeli olan org |

### Akorlar, oyun ve öğrenme

| Firmware | Yapan | Model | Ne |
|---|---|---|---|
| [ChoralRoot](https://github.com/genkigenki/ChoralRootFM1/tree/smk37) | Quixotic7, port genkigenki | P E M | Orchid tarzında akor enstrümanı |
| [FoMni](https://github.com/genkigenki/fm1-fomni/tree/smk37) | Charles Vestal, port genkigenki | P E M | Omnichord tarzı akor arpı |
| [Polly](https://github.com/genkigenki/fm1-polly/tree/smk37) | Charles Vestal, port genkigenki | P E M | General MIDI sesli cep aranjörü |
| [GHOULBOX](https://github.com/genkigenki/Felucca/tree/ghoulbox-smk37) | Jason Persinger, port genkigenki | P E M | dungeon synth: drone'lar ve bir hurdy-gurdy kolu |
| [Rainbow Mode](https://github.com/genkigenki/RAINBOW37) | joshbartlettband-web, port genkigenki | P E M | çocuklar için renk kodlu padli müzik oyuncağı |
| [Mini Maestro](https://github.com/Silveran/mini-maestro) | Silveran | E | piyano öğretmeni |

### M-VAVE'den

| | |
|---|---|
| Stok firmware (V016 ve öncesi) | M-VAVE'in kendisi; geçmişi ve notları [smk-37-pro-docs](https://github.com/jonathaslacerda/smk-37-pro-docs)'ta. Çoğu özel firmware V016'dan başlar. |
| [SMK37 OPEN](https://github.com/m-vave/smk37_open) | M-VAVE'in Pro ve Elite için resmi açık firmware'i (ikili bir SDK üzerinde GPL-3.0 uygulama), [tarayıcı workbench'iyle](https://open.m-vave.com/smk37-workbench): sekiz kanal, DX7 / 303 / 808 motorları, Bluetooth ses |

## Kurulum ve geçiş

- [genkigenki'nin SMK-37 kurulum aracı](https://genkigenki.github.io/smk37/): çoğu port ve genkigenki'nin kendi firmware'leri için tek bir tarayıcı sayfası.
- Her projenin kendi kurulum aracı: README'sinden ya da [Firmware Hub](https://thefirmwarehub.com/smk37/) kartından.
- `fm1_install.py`: [fm1-base](https://github.com/charlesvestal/fm1-base)'in ve Felucca'nın komut satırı kurulum
  aracı; SMK-37 katmanı stok V016 paketini ve SMK port adlarını tanımasını sağlar.
- [smk37-switch](https://github.com/anilalperoner/smk37-switch): tek bir paket klasöründen firmware'ler arasında geç:
  SHA-256 kontrolü, nereden nereye, iki özel firmware arasında V016 üzerinden.
- [The Firmware Hub Web Player](https://play.thefirmwarehub.com/): kurmadan önce tarayıcıda dene.

## Yedek ve kurtarma

- [smk37-first-backup](https://github.com/anilalperoner/smk37-first-backup): 1 MiB flash'ın tam yedeği tek komutla
  (Linux), hiçbir şey yazılmaz; kopyaları sonra kontrol eden bir script de var.
- [fm1-to-smk37 docs/02](https://github.com/genkigenki/fm1-to-smk37/blob/main/docs/02-update-and-recovery.md):
  güncelleme protokolü, yedek yöntemleri, hafiften ağıra kurtarma, stoka dönüş.
- [jl-uboot-tool](https://github.com/kagaimiq/jl-uboot-tool): çipin boot modunda flash'ı okur ve yazar.
- [The Firmware Hub bilgi bankası](https://thefirmwarehub.com/kb/): kurulum, kurtarma ve kullanım notları.
- Hiçbir şeye cevap vermeyen klavye için USB_KEY dongle'ları, FM-1 için yapıldı (aynı çip; SMK'da denenmedi):
  [FM-1 Transporter](https://github.com/kurogedelic/FM-1-transporter),
  [MvaveFM1Unbricker](https://github.com/Quixotic7/MvaveFM1Unbricker).

## Kendi firmware'ini yazmak

- [fm1-to-smk37](https://github.com/genkigenki/fm1-to-smk37): port kiti: donanım, flash haritası, güncelleme ve
  kurtarma, SLOOP ve Felucca fork'larını portlamak, kontrol eşlemesi, tuzaklar.
- [smk37-porting-guide](https://github.com/anilalperoner/smk37-porting-guide): fm1-base uygulaması portlamak, adım
  adım (EN / TR).
- [hello-smk37](https://github.com/anilalperoner/hello-smk37): fm1-base üzerinde her kontrolü okuyan bir başlangıç uygulaması.
- [smk37-dsp-lab](https://github.com/anilalperoner/smk37-dsp-lab): bir sesi önce bilgisayarda dene: YANKI'nin motoru,
  metin bir partisyondan WAV'a.
- [fm1-base](https://github.com/charlesvestal/fm1-base) ve [felucca-bsp](https://github.com/hugelton/felucca-bsp):
  yeni firmware'lerin çoğunun üzerine kurulduğu platform ve kart desteği.
- [Felucca](https://github.com/hugelton/Felucca) ([SMK dalı](https://github.com/genkigenki/Felucca/tree/smk37))
  ve [SLOOP](https://github.com/isod89/sloop-fm1) ([SMK dalı](https://github.com/genkigenki/sloop-fm1/tree/smk37)):
  portların çoğunun geldiği iki aile.
- [SMK37 OPEN kaynak ve SDK](https://github.com/m-vave/smk37_open): M-VAVE'in kendi geliştirme kiti.
- [The Firmware Hub araçları](https://thefirmwarehub.com/tools/) ve [başvuru kuralları](https://thefirmwarehub.com/submit/).

## MIDI kontrolcü olarak

- [smk37-midi-map](https://github.com/anilalperoner/smk37-midi-map): stok firmware'de her kontrolün ne gönderdiği,
  ölçülmüş; kendi ayarın için bir kayıt aracıyla.
- [fl-studio-smk37](https://github.com/anilalperoner/fl-studio-smk37): o haritadan yapılmış bir FL Studio kontrolcü
  script'i.

## Belgeler ve tersine mühendislik

- [smk37-faq](https://github.com/anilalperoner/smk37-faq): stok klavye için sorular-cevaplar ve sorun giderme: USB,
  Bluetooth, DAW kurulumu, synth, sequencer, güncellemeler (EN / TR), her cevap kaynağıyla.
- [smk-37-pro-docs](https://github.com/jonathaslacerda/smk-37-pro-docs): donanım notları, kullanım kılavuzu, DX7
  SysEx bankaları, stok firmware geçmişi.
- [smk37-firmware-custom-mod](https://github.com/amalahama/smk37-firmware-custom-mod): stok V016 üzerine bir yama
  (Bluetooth MIDI düzeltmesi) ve firmware yapısı üzerine notlar.
- [jielie](https://github.com/kagaimiq/jielie) ve [jl-misctools](https://github.com/kagaimiq/jl-misctools): JieLi
  çipleri, `.fwsc` kabı, paket açma araçları.
- [FM-1-RE](https://github.com/AL-255/FM-1-RE): SMK-37'nin kardeşi FM-1'in tersine mühendisliği.

## Topluluk

- [Elektronauts: SMK-37 Pro başlığı](https://www.elektronauts.com/t/m-vave-smk-37-pro-affordable-dx7-emulator/234750)
- [M-VAVE forumu](https://forum.m-vave.com)
- [The Firmware Hub](https://thefirmwarehub.com/)

## Katkı

Eksik bir şey mi var ya da bir link mi taşındı? Issue ya da pull request aç: adı, yapanı, çalıştığı modeller, ne
olduğuna dair bir satır ve kaynak kodunun linki. Firmware'lerin kaynağı açık olmalı; M-VAVE'in kendi dosyalarını ya
da birinin flash yedeğini dağıtan hiçbir şey olmaz.

Resmi değildir, M-VAVE ile bağı yoktur. Bu listenin lisansı: [CC0-1.0](LICENSE).
