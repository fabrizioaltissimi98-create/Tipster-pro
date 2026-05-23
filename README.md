# Tipster Pro 🎯

Bankroll tracker per tipster con obiettivo €150.000.

## 📱 Funzionalità
- Dashboard con progresso verso l'obiettivo
- Scommesse singole e **multiple** (più partite in un riquadro)
- Sistema Pending con countdown timer per le partite
- Segna WIN / LOSS con un tap
- Statistiche: P/L, ROI, Win Rate
- Salvataggio automatico (localStorage)
- Installabile come app sulla home del telefono (PWA)

## 🚀 Deploy su GitHub Pages

1. Crea un repository su GitHub (es. `tipster-pro`)
2. Carica tutti questi file nella root del repo
3. Vai su **Settings → Pages**
4. Source: **Deploy from a branch → main → / (root)**
5. Salva — dopo 1-2 minuti il sito sarà live su:
   `https://TUOUSERNAME.github.io/tipster-pro`

## 📲 Installare come app sul telefono

### iPhone
1. Apri il link su **Safari**
2. Tocca **Condividi** (↑)
3. **"Aggiungi a schermata Home"**
4. Conferma → l'app appare nella home!

### Android
1. Apri il link su **Chrome**
2. Tre puntini → **"Aggiungi a schermata Home"**
3. Conferma

## 📁 File
```
tipster-pro/
├── index.html      ← App principale
├── manifest.json   ← Configurazione PWA
├── sw.js           ← Service worker (offline)
├── icon-192.png    ← Icona app
├── icon-512.png    ← Icona app grande
└── README.md       ← Questo file
```
