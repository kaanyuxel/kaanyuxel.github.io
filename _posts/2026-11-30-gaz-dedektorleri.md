---
layout: ders
title: Gaz Dedektörleri
ders: Introduction
hafta: 7
ozet: İyonlaşma, sürüklenme, çığ ve çalışma bölgeleri; orantılı sayaçtan GEM ve RPC'ye; Geant4'te Geiger sayacı.
---

**Sunum:** [Türkçe (PDF)]({{ '/dosyalar/gaz-dedektorleri-tr.pdf' | relative_url }}) · [English (PDF)]({{ '/dosyalar/gaseous-detectors-en.pdf' | relative_url }})

**Kod:** [G4Ders-geiger.rar]({{ '/dosyalar/G4Ders-geiger.rar' | relative_url }})

## Bu derste

- **Nasıl çalışır:** iyonlaşma (W, Fano), sürüklenme ve difüzyon, çığ (Townsend katsayısı, gaz kazancı)
- **Çalışma bölgeleri:** rekombinasyon, iyonlaşma odası, orantılı, sınırlı orantılı, Geiger
- **Sinyal:** Q = N · G · e
- **Okuma geometrileri:** orantılı sayaç, MWPC, sürüklenme tüpü, TPC, GEM, Micromegas, RPC
- **Geant4:** neyi simüle edebilir, neyi edemez

## Uygulama: Geiger / orantılı sayaç

Ar/CO₂ 70/30 dolu tüp, eksende 50 µm tungsten tel. 2200 V'ta orantılı sayaç, 3000 V'ta Geiger sayacı. Adımlar A–F `//` ile kapalı; derste sırayla açılır.

```bash
cd ~ && wget https://kaanyuxel.github.io/dosyalar/G4Ders-geiger.rar
unrar x G4Ders-geiger.rar
cd ~/G4Ders-geiger
mkdir build
cd build
cmake ../.
make -j4
./ders fe55.mac
root -l draw_geiger.C
```

Diğer makrolar: `muon.mac`, `sr90.mac`, `cs137.mac`, `geiger.mac`, `regimes.mac`, `vis.mac`. Süreleri README'de yazıyor (alan açık koşular birkaç dakika sürer).
