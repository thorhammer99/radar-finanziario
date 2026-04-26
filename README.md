# Radar Finanziario

App Material Design 3 per la gestione guadagni mensili per categoria.

## Sviluppo locale

```bash
npm install
npm run dev
```

Poi apri http://localhost:5173 nel browser.

## Build per produzione

```bash
npm install
npm run build
```

Il risultato finisce nella cartella `dist/`.

## Deploy su Vercel

### Opzione A — Drag & drop via CLI (più semplice se hai già la dist)

1. Installa la CLI Vercel (una volta sola):
   ```bash
   npm install -g vercel
   ```
2. Esegui il build:
   ```bash
   npm install && npm run build
   ```
3. Lancia:
   ```bash
   vercel
   ```
   La prima volta ti chiede di fare login (con GitHub/Google/email), poi conferma le risposte di default. In ~30 secondi sei online.

### Opzione B — Via GitHub (auto-deploy ad ogni push, consigliato)

1. Pusha il progetto su un repository GitHub.
2. Vai su https://vercel.com → "Add New Project" → "Import Git Repository".
3. Seleziona il repo. Vercel rileva automaticamente Vite e usa le impostazioni di `vercel.json`.
4. Click "Deploy". In ~30 secondi è online.
5. Ogni push su `main` ri-deploya automaticamente.

### Opzione C — Drag & drop dal sito (la più immediata)

1. Esegui `npm install && npm run build` in locale.
2. Vai su https://vercel.com/new → in fondo trovi "Deploy without Git".
   *(Se non lo vedi, usa l'Opzione A con la CLI.)*

## Note

- I dati vengono salvati in `localStorage` del browser: restano sul dispositivo, non vengono inviati da nessuna parte.
- `vercel.json` configura: SPA fallback, header di sicurezza (CSP, anti-clickjacking, HSTS), caching ottimizzato.
- Il logo è in `public/logo.png` e funge anche da favicon e Apple touch icon.
- Piano gratuito Vercel: 100 GB di banda al mese, build illimitati, HTTPS automatico.
