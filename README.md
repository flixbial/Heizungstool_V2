# Heizungstool – Veröffentlichung (Monorepo)

Dieses Repository enthält **zwei getrennte Websites** (Next.js) mit **gemeinsam geteilter Rechen- und Textlogik** in `packages/core`.

## Apps

- `apps/beratung` – **Eigentümer & Vermieter** (Beratungs-Website)
- `apps/mieter` – **nur Mieter** (separate Mieter-Website)

## Gemeinsames Package

- `packages/core` – Berechnung, Förderrechner, Narrative/Reporttexte

## Basis-Version (Free)

- Berichtdruck ist **möglich**, aber **nur in kurzer Variante**.
- Der **Förderrechner ist vollständig** enthalten.

## Lokal starten

```bash
npm install

# Beratung
npm run dev:beratung

# Mieter
npm run dev:mieter
```

## Build

```bash
npm run build:beratung
npm run build:mieter
```

## Deployment auf Vercel (2 Projekte)

Lege in Vercel **zwei Projekte** an:

1) **Beratung**
- Root Directory: `apps/beratung`
- Build Command: `npm run build`
- Output: Next.js

2) **Mieter**
- Root Directory: `apps/mieter`
- Build Command: `npm run build`

> Beide Apps nutzen npm workspaces. Vercel installiert im Repo-Root und baut anschließend die gewählte App.

## Logo

Das Logo wird im Bericht aus `/public/logo.png` geladen.

- `apps/beratung/public/logo.png`
- `apps/mieter/public/logo.png`

