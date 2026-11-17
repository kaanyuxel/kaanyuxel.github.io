---
layout: ders
title: Sintilasyon Uygulamaları ve Yarıiletken Dedektörler
ders: Introduction
hafta: 6
ozet: NaI(Tl) gamma spektrometresi, Pierre Auger su Çerenkov tankı ve MAPS piksel sensörleri.
---

**Sunum:** [Türkçe (PDF)]({{ '/dosyalar/sintilasyon-uygulamalari-ve-maps-tr.pdf' | relative_url }}) · [English (PDF)]({{ '/dosyalar/scintillation-applications-and-maps-en.pdf' | relative_url }})

**Kodlar:** [G4Ders-nai.rar]({{ '/dosyalar/G4Ders-nai.rar' | relative_url }}) · [G4Ders-cherenkov.rar]({{ '/dosyalar/G4Ders-cherenkov.rar' | relative_url }}) · [G4Ders-maps.rar]({{ '/dosyalar/G4Ders-maps.rar' | relative_url }})

## Bu derste

- **NaI(Tl) gamma spektrometresi:** Cs-137 spektrumu, fototepe, Compton kenarı, enerji çözünürlüğü
- **Çerenkov ışıması:** Pierre Auger yüzey dedektörü, su tankı ve VEM
- **Yarıiletken dedektörler:** p-n eklemi, şerit ve piksel sensörler, hibrit piksel ve MAPS

## Uygulamalar

| Kod | Ne simüle ediliyor | Makro |
|---|---|---|
| `G4Ders-nai` | 3" × 3" NaI(Tl) kristalinde Cs-137 spektrumu | `gamma.mac`, `cs137.mac` |
| `G4Ders-cherenkov` | Auger su tankında dikey 2 GeV müonun Çerenkov ışığı | `muon.mac` |
| `G4Ders-maps` | 50 × 50 piksellik ALPIDE benzeri yongada 1 GeV müon | `maps.mac`, `egik.mac` |

Her kodda adımlar `//` ile kapalı; derste sırayla açılır. Örnek: NaI

```bash
cd ~ && wget https://kaanyuxel.github.io/dosyalar/G4Ders-nai.rar
unrar x G4Ders-nai.rar
cd ~/G4Ders-nai
mkdir build
cd build
cmake ../.
make -j4
./ders cs137.mac
root -l draw_nai.C
```

Diğerleri için `G4Ders-nai` yerine `G4Ders-cherenkov` (`draw_cher.C`) ya da `G4Ders-maps` (`draw_maps.C`) yazın.
