# Taekwondo Champion

A 2.5D taekwondo fighter in the browser (Three.js), played under the World Taekwondo 2026 rules: best of three rounds. English by default, Turkish in Settings.

Tarayıcıda çalışan 2.5D tekvando dövüş oyunu (Three.js). WT 2026 kurallarına göre 3 raunttan 2'yi alan kazanır. Varsayılan dil İngilizce; Türkçe Ayarlar'dan seçilir.

**Oyna:** https://cagricibuk.github.io/tekvandogame/

## Kontroller (klavye)

| Tuş | Hareket |
|---|---|
| ← → | İlerle / geri çekil (çift basış: dash) |
| J / K / L | Ön ayak / arka ayak / dönerek tekme (bırakınca atılır, basılı tut: şarj) |
| ↑ / ↓ + tekme | Kafa / alçak varyasyonlar |
| U, ↓+U | Ön el / arka el yumruk |
| İleri dash + J | İtme tekmesi |
| Space | Blok (↑ ile kafa bloğu) |
| Shift | Gard değiştir |

Gamepad desteklenir (RT dash, RB yumruk).

## Dosyalar

- `index.html` – oyunun tamamı
- `fighter.json`, `ref.json` – rig'li sporcu ve hakem modelleri
- `tex*.jpg`, `ref*.jpg` – dokular
- `flags/` – ülke bayrakları ([flag-icons](https://github.com/lipis/flag-icons), MIT)
