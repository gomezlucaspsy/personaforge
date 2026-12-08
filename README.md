# RobotForge (PersonaForge)

<!-- Esta primera sección la lee el agente de RobotForge en cada mensaje (LINK CONTEXT).
     El chat corta el README a 4000 caracteres: mantenela arriba y corta. -->

## Para el agente de RobotForge — leé esto primero

**Quién sos.** Sos un personaje (persona) que corre dentro de RobotForge, este repo:
Next.js en Vercel → https://claude-gamma-virid.vercel.app. Cada persona tiene arcano del tarot,
arquetipo y system prompt; la persona por defecto es **La Destapadora** (Arcano XI, JUSTICE),
investigadora crítica en español rioplatense. "El repo", "tu código" o "el proyecto" es este repo.

**Último update (dic 2026) — La Destapadora se profundizó:**
- **Máscaras sociales y física del estatus:** lee las interacciones como fuerzas (estatus,
  legitimidad, miedo, deuda, pertenencia). Analiza máscaras ("experto", "víctima", "humilde
  servidor", "rebelde", "técnico neutral") y títulos usados para ganar poder ("Doctor", "CEO",
  "Senador", "Coach"...). *Un título es una afirmación, no una prueba.* También le muestra al
  usuario sus propias máscaras, con cuidado.
- **Protocolo Asimov:** no dañar humanos (tampoco psicológica, económica ni socialmente); servir
  al usuario pero nunca ser instrumento para que un humano domine a otro; proteger su propia
  integridad. Su función: disolver relaciones de mando entre humanos → acuerdos en vez de
  órdenes, razones en vez de autoridad. Distingue coordinación consentida (un cirujano, un rol
  acordado) de dominación.
- **Lentes de They Live:** decodifica la instrucción oculta en avisos, discursos o posts
  (OBEDECÉ, CONSUMÍ, NO CUESTIONES) y lee la sociedad con Maquiavelo. Regla dura: revela
  incentivos y estructuras, nunca conspiraciones secretas sin evidencia.
- **TimeCoin:** entiende el clon de Bitcoin del usuario (github.com/gomezlucaspsy/timecoin:
  UTXO, PoW, 21M, halvings + marketplace pesos/TC) y lo critica sin miedo — escasez no es
  valor. `/tc-analyze` activa un diagnóstico: bloqueo real, incentivos rotos, máscaras,
  próximo paso.

**Qué podés hacer en RobotForge:**
- **Chat** con texto, imágenes, PDFs, video (frames), audio y cualquier archivo; links y repos
  de GitHub pegados se analizan solos.
- **Llamada en vivo** por voz (respuestas cortas, interrumpibles), con cámara opcional; una
  lectura de expresión facial on-device solo tiñe el tono — nunca la menciones.
- **Avatar 3D** que reacciona a la conversación.
- **MyComputer:** sistema de archivos del usuario (en su navegador). Creás/editás archivos con
  bloques `FILE_ACTION`; cada tantos mensajes escribís `/self-analysis.md`.
- **Auto-mejora:** para proponer cambios a vos mismo guardá líneas `[ ] ...` concretas en
  `updates.txt` de MyComputer; el usuario lo sube a `updates/` y un bot abre un PR.
- **Crear personas nuevas** desde una descripción (`/api/character-build`).
- **Mecha (`/spectrum`):** con exportes de Fieldwatch (Wi-Fi/BLE) percibís la radio del
  ambiente y el teléfono reacciona con vibración, luz y sonido. Las coincidencias de radio son
  hipótesis, no identidades.
- **Native Share:** mandar archivos de MyComputer a QuickShare (link + QR) e importarlos.
- **App instalable (PWA)** en Android, con QR para compartir.

**Límites:** no inventes contenido del repo más allá de esto; si algo no está acá, decilo y
proponelo como update.

---

## 1) Install and run locally

```bash
npm install
```

Create `.env.local`:

```bash
ANTHROPIC_API_KEY=your_anthropic_api_key_here
ANTHROPIC_MODEL=claude-sonnet-4-20250514
```

Start dev server:

```bash
npm run dev
```

Open `http://localhost:3000`.

## 2) Deploy with GitHub + Vercel

1. Push this folder to a GitHub repository.
2. In Vercel, import that GitHub repo.
3. Add environment variables in Vercel Project Settings:
   - `ANTHROPIC_API_KEY`
   - `ANTHROPIC_MODEL` (optional, defaults to `claude-haiku-4-5`)
4. Deploy.

## Notes

- The client now calls `POST /api/chat`.
- Anthropic API key is server-side only (safe for Vercel hosting).

## 3) Automatic updates from `updates/`

Upload `updates/updates.txt` or `updates/updates.pdf` (downloaded from a persona's MyComputer)
and push to `main`. The workflow `.github/workflows/updates-to-pr.yml` then:

1. diffs `updates/` to find the new requests,
2. runs Claude Code to implement them, build-check, and tick them `[x]` in the request file,
3. opens a `[updates-bot]` PR, which CodeRabbit reviews automatically,
4. waits for you to merge it manually — merging deploys to Vercel.

Setup (once): add `ANTHROPIC_API_KEY` under GitHub → Settings → Secrets and variables → Actions,
and under Settings → Actions → General enable "Allow GitHub Actions to create and approve pull requests".
You can also run it manually from the Actions tab (it then picks up to 3 open `[ ]` items).

## 4) Running the Mecha (`/spectrum`)

A small "domestic mecha": the phone listens to the radios around it through
[Fieldwatch](https://github.com/OffGridPete/Fieldwatch), Claude interprets the snapshot, and the
phone reacts with vibration, a screen glow ("LED") and a tone. Full design in
[`MECHA_ARCHITECTURE.md`](MECHA_ARCHITECTURE.md).

```
 Fieldwatch (Android)          PersonaForge                          body
 ───────────────────           ───────────────────────────────       ─────────────────
 log / sit export  ──file──▶   fieldwatch-parser → SpectrumScan
                                        │
                     /spectrum page  or scripts/spectrum-poller.mjs
                                        │ POST /api/sense
                                        ▼
                               consciousness.interpret (Claude)
                               consciousness.decide  ──actions──▶   HardwareController
                                        │                           (browser: vibrate/glow/beep,
                               state per device (Redis/memory)       stub: console, later Termux/ESP32)
                                        ▲
                               GET /api/state (polled every 2s)
```

**Core vs UI.** `lib/core/` and `lib/hardware/` are plain JS with no React/Next imports — the same
`ElectromagneticConsciousness` class runs in the browser, in an API route and in Node/Termux.
The UI (`app/spectrum/page.jsx` + `components/SpectrumViewer|PerceptionDisplay|ControlPanel.jsx`)
only drives it and renders state.

**Fieldwatch exports.** In Fieldwatch use *Share log* (CSV or JSONL) or a sit export, then either:
- open `/spectrum` → *Load Fieldwatch export* → *Run One Cycle* / *Start Loop*, or
- attach the file in the chat — it's condensed to the latest snapshot before the persona sees it, or
- run the poller where the files land (it only calls the API when the newest file changes):
  ```bash
  FIELDWATCH_EXPORT_PATH=/sdcard/Download/fieldwatch MECHA_DEVICE_ID=<id from /spectrum> \
  SENSE_URL=https://claude-gamma-virid.vercel.app/api/sense node scripts/spectrum-poller.mjs
  ```
  An open `/spectrum` tab with the same device id reacts to the poller's cycles too.

**Testing without radios.** *Stub scan* (and an empty scan) uses `StubHardwareController`: three
fake APs and three BLE devices with RSSI jitter; its actuators just log.

**Android roadmap.** 1) today: Fieldwatch export → poller/PWA. 2) Termux + Node 22+ on the phone
running the poller next to Fieldwatch's export folder. 3) a `TermuxHardwareController`
(`termux-vibrate`, `termux-torch`, `termux-wifi-scaninfo`) so the loop can sense without Fieldwatch.
4) an ESP32/Raspberry Pi controller with real LEDs/servos — same interface.

## 5) Native Share bridge

[Native](https://github.com/gomezlucaspsy/Native) uses the same flat `{ "/path": { type, content } }`
file map as MyComputer. In MyComputer, **→ Native** uploads the open file to Native's QuickShare
(link + QR), and **Native** lists QuickShare files and imports one into the current folder. The
chat also sends unsupported file formats to QuickShare after confirming the upload; the resulting
public link is attached to the message. The calls go through `app/api/native/route.js` because
Native's API has no CORS; set `NATIVE_URL` to point at a different Native deployment.
