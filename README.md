<div align="center">

<img src="public/mascot.png" alt="CosmoLink Mascotte" width="120" />

# CosmoLink

**Il tuo universo in un solo link.**

Alternativa italiana gratuita a Linktree — crea la tua pagina link-in-bio personalizzata con temi spaziali, analytics reali e QR code con mascotte integrata.

[![Next.js](https://img.shields.io/badge/Next.js-16-black?style=flat-square&logo=next.js)](https://nextjs.org)
[![Supabase](https://img.shields.io/badge/Supabase-PostgreSQL-3ECF8E?style=flat-square&logo=supabase)](https://supabase.com)
[![Vercel](https://img.shields.io/badge/Deploy-Vercel-black?style=flat-square&logo=vercel)](https://vercel.com)
[![TypeScript](https://img.shields.io/badge/TypeScript-Strict-3178C6?style=flat-square&logo=typescript)](https://typescriptlang.org)
[![Ecosistema CosmoNet](https://img.shields.io/badge/Ecosistema-CosmoNet-6c5ce7?style=flat-square)](https://cosmonet.info)

[🚀 Demo live](https://cosmo-link.vercel.app) · [✨ Funzionalità](#-funzionalità) · [🐛 Segnala un bug](https://github.com/CosmoNetinfo/CosmoLink/issues) · [💬 Contatto](https://wa.me/393517064080)

</div>

---

## 📸 Screenshot

<!--
Aggiungi qui 3-4 immagini (pagina pubblica, editor, statistiche, QR code), per esempio:

<p align="center">
  <img src="docs/screenshots/pagina-pubblica.png" width="240" alt="Pagina pubblica CosmoLink" />
  <img src="docs/screenshots/editor.png" width="240" alt="Editor dei link" />
  <img src="docs/screenshots/statistiche.png" width="240" alt="Statistiche" />
</p>
-->

Prova subito la [demo live](https://cosmo-link.vercel.app).

---

## ✨ Funzionalità

### Piano Free
- ✅ Pagina pubblica personalizzata su `<dominio>/username`
- ✅ Fino a **5 link** con icone social auto-rilevate (150+ piattaforme)
- ✅ **12 temi gratuiti**
- ✅ Upload avatar (resize automatico 200×200px lato client)
- ✅ Link social nel profilo (Instagram, Twitter, YouTube, GitHub...)
- ✅ Analytics base: visite e click totali
- ✅ QR Code scaricabile con mascotte al centro (PNG 1024px)
- ✅ Blocchi separatori e intestazioni

### Piano PRO
- ⚡ **Link illimitati**
- ⚡ **Tutti i 24 temi**, compresi i 12 PRO con effetti animati di sfondo (aurora, stelle, griglia, grana, bolle di luce)
- ⚡ Personalizzazione completa: sfondo, colori, font, stile bottoni, border radius
- ⚡ Embed video YouTube e Vimeo nella pagina pubblica
- ⚡ Link programmati (attivazione/disattivazione automatica per data)
- ⚡ Link in evidenza (Featured)
- ⚡ Analytics avanzate: paesi, dispositivi, breakdown per link
- ⚡ Rimozione branding "Powered by CosmoLink"
- ⚡ QR Code personalizzato (colori custom)

---

## 🛠️ Stack tecnologico

| Layer | Tecnologia |
|---|---|
| Framework | Next.js 16 (App Router) + React 19 |
| Database | Supabase PostgreSQL |
| Auth | Supabase Auth (Email + Google OAuth) |
| Storage | Supabase Storage (avatar) |
| Styling | Tailwind CSS 4 + CSS Variables |
| Drag & Drop | @dnd-kit |
| Grafici | Recharts |
| Icone UI | lucide-react |
| Icone brand | Simple Icons CDN |
| Animazioni | Framer Motion |
| QR Code | qrcode.react |
| Deploy | Vercel |
| Linguaggio | TypeScript (strict mode) |

---

## 🚀 Installazione locale

### Prerequisiti
- Node.js ≥ 18
- pnpm (`npm install -g pnpm`)
- Account Supabase (gratuito su [supabase.com](https://supabase.com))

### 1. Clona il repository

```bash
git clone https://github.com/CosmoNetinfo/CosmoLink.git
cd CosmoLink
```

### 2. Installa le dipendenze

```bash
pnpm install
```

### 3. Configura le variabili d'ambiente

Crea il file `.env.local` nella root del progetto:

```env
NEXT_PUBLIC_SUPABASE_URL=https://tuoprogetto.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=la_tua_anon_key
SUPABASE_SERVICE_ROLE_KEY=la_tua_service_role_key
NEXT_PUBLIC_SITE_URL=http://localhost:3000
# Facoltative:
CRON_SECRET=un_segreto_lungo        # protegge /api/cron/keep-alive e i dettagli di /api/health
ADMIN_EMAILS=tua@email.it           # chi può aprire /dashboard/admin
NEXT_PUBLIC_MASCOT_URL=/mascot.png
NEXT_PUBLIC_MASCOT_LOGO_URL=/mascot-logo.png
```

> ⚠️ Non committare mai `.env.local` su Git — è già nel `.gitignore`

### 4. Configura il database Supabase

Vai su **Supabase Dashboard → SQL Editor** ed esegui i file in ordine:

```
supabase/migrations/001_profiles.sql
supabase/migrations/002_links.sql
supabase/migrations/003_tracking.sql
supabase/migrations/004_platforms.sql
supabase/migrations/005_themes.sql
supabase/migrations/006_storage.sql
supabase/migrations/007_seed_platforms.sql
supabase/migrations/008_seed_themes.sql
supabase/migrations/009_stripe_columns.sql
supabase/migrations/010_security_hardening.sql
supabase/migrations/011_pro_theme_effects.sql
```

### 5. Avvia il server di sviluppo

```bash
pnpm dev
```

Apri [http://localhost:3000](http://localhost:3000) nel browser.

---

## 📁 Struttura progetto

```
cosmolink/
├── src/
│   ├── app/
│   │   ├── [username]/        # Pagina pubblica SSR
│   │   ├── auth/              # Login, register, OAuth callback
│   │   ├── dashboard/         # Area protetta utente
│   │   │   ├── links/         # Editor link drag & drop
│   │   │   ├── appearance/    # Temi e personalizzazione
│   │   │   ├── analytics/     # Statistiche
│   │   │   ├── qrcode/        # Generatore QR
│   │   │   └── settings/      # Impostazioni account
│   │   └── api/               # Route API (tracking, OG image)
│   ├── components/
│   │   ├── ui/                # Componenti base (Button, Card, Input...)
│   │   ├── dashboard/         # Componenti dashboard
│   │   ├── public/            # Componenti pagina pubblica
│   │   └── shared/            # Logo, mascotte, PlatformIcon
│   ├── lib/                   # Helper: supabase, themes, analytics...
│   └── types/                 # TypeScript types globali
├── public/
│   ├── mascot.png             # Mascotte alieno blu CosmoNet
│   └── mascot-logo.png        # Versione logo piccola
└── supabase/
    └── migrations/            # File SQL migrations
```

---

## 🎨 Temi disponibili

24 temi in totale, definiti in `supabase/migrations/008_seed_themes.sql`: il flag `is_pro` decide quali sono riservati al piano PRO. Gli effetti animati dei temi PRO sono in `011_pro_theme_effects.sql` e si vedono solo con il piano PRO.

### 12 temi Free

| Tema | Stile |
|---|---|
| Cosmo | Viola scuro spaziale, tema ufficiale CosmoNet |
| Arctic | Azzurro ghiaccio, chiaro e pulito |
| Sunset | Gradiente corallo-arancio, bottoni bianchi |
| Forest | Verde bosco scuro |
| Sand | Crema caldo, font serif |
| Lavender | Lilla chiaro, bottoni arrotondati |
| Midnight | Nero assoluto, bottoni outline |
| Cloud | Grigio chiaro, bottoni scuri |
| Chalkboard | Blu lavagna, bottoni outline |
| Terracotta | Rosato chiaro, toni mattone |
| Peppermint | Verde menta chiaro |
| Steel | Grigio acciaio, angoli netti |

### 12 temi PRO

| Tema | Stile | Effetto animato |
|---|---|---|
| Nebula | Gradienti viola e rosa, galassie | Stelle |
| Solar | Dorato su fondo scuro, ombre | Bolle di luce |
| Rose | Glassmorphism con toni rosa | Aurora |
| Ocean | Blu profondo, bottoni outline | Aurora |
| Neon City | Cyberpunk, font monospaced, verde neon | Griglia |
| Mono | Minimalismo bianco/nero | Grana |
| Sakura | Rosa chiaro, bottoni arrotondati | Bolle di luce |
| Galaxy | Cosmico, gradiente multicolore | Stelle |
| Vino | Bordeaux, glass, font serif | Bolle di luce |
| Milano | Bianco minimal, angoli vivi | Grana |
| Cyber Stream | Viola e ciano, font monospaced | Griglia |
| Oliva | Verde oliva e oro | Aurora |

---

## 🔌 Icone piattaforme

CosmoLink rileva automaticamente la piattaforma dall'URL del link e mostra l'icona corretta tramite **[Simple Icons](https://simpleicons.org)** CDN (MIT License, 3000+ brand).

**Piattaforme supportate (150+):**
Social · Video · Musica · Dev · Professionale · Messaggistica · Creator · E-commerce · Gaming · Blog · Altro

L'icona appare automaticamente senza configurazione — basta incollare l'URL.

---

## 📊 Database schema

```
profiles       → dati utente, tema, piano, social links
links          → link dell'utente con posizione e stato
link_clicks    → tracciamento click (analytics)
profile_views  → tracciamento visite profilo
platforms      → 150 piattaforme con brand color e pattern URL
themes         → temi preset (gratuiti e PRO) con configurazione JSON completa
```

Tutte le tabelle hanno **Row Level Security (RLS)** attivo su Supabase.

---

## 🚢 Deploy su Vercel

1. Fai il push del repository su GitHub
2. Vai su [vercel.com](https://vercel.com) → "Add New Project" → importa il repo
3. Vercel rileva Next.js automaticamente
4. Aggiungi le variabili d'ambiente (stesse del `.env.local`, con `NEXT_PUBLIC_SITE_URL` = dominio Vercel)
5. Clicca **Deploy**

---

## 💳 Upgrade PRO

L'upgrade al piano PRO è gestito manualmente.  
Contatta via WhatsApp: [wa.me/393517064080](https://wa.me/393517064080)  
Oppure scrivi a: [cosmonet.info/assistenza](https://cosmonet.info/assistenza-pc-cellulari-remoto)

---

## 🤝 Contribuire

CosmoLink è un progetto dell'ecosistema **CosmoNet**. Per segnalare bug o proporre miglioramenti [apri una issue su GitHub](https://github.com/CosmoNetinfo/CosmoLink/issues).

---

## 📄 Licenza

© 2025 [CosmoNet](https://cosmonet.info) — DanyWolf. Tutti i diritti riservati.

---

<div align="center">

Fatto con ☕ e 🛸 da **DanyWolf** · [cosmonet.info](https://cosmonet.info)

</div>
