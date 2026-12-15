<div align="center">

<img src="https://avatars.githubusercontent.com/u/369273020?v=4" width="72" height="72" alt="Modern Tech Systems" />

# Modern Tech Systems

*AI agents, ledgers & custom software for WhatsApp-native businesses.*

<sub>Independent software studio · Sukkur, Pakistan · shipping across Pakistan, the Gulf & beyond</sub>

<br />

<a href="https://8g4xcu35wd.apps.bot-hosting.cloud"><img alt="Website" src="https://img.shields.io/badge/website-C96442?style=flat-square&labelColor=1C1917" /></a>
<a href="https://wa.me/923192925034"><img alt="WhatsApp" src="https://img.shields.io/badge/whatsapp-%2B92_319_2925034-292524?style=flat-square&labelColor=1C1917&logo=whatsapp&logoColor=F5F4EF" /></a>
<a href="mailto:team.mtsystems@gmail.com"><img alt="Email" src="https://img.shields.io/badge/email-team.mtsystems-292524?style=flat-square&labelColor=1C1917&logo=gmail&logoColor=F5F4EF" /></a>

</div>

> **One thesis.** A business should never lose a conversation, an order, or a number.

<div align="center">
<sub><b>6</b> systems live &nbsp;·&nbsp; <b>114</b> surahs shipped &nbsp;·&nbsp; <b>6,236</b> ayahs &nbsp;·&nbsp; <b>8</b> reciters &nbsp;·&nbsp; <b>4</b> room types &nbsp;·&nbsp; <b>10+</b> interactions in one page</sub>
</div>

## Featured work

<img src="https://8g4xcu35wd.apps.bot-hosting.cloud/images/work/as-lubricants-dashboard.jpg" width="100%" alt="A.S. Lubricants distribution dashboard" />

### A.S. Lubricants — Distribution ERP

<kbd>LIVE</kbd> <sub>client · 2026</sub>

A live distributor runs on numbers that must agree. We replaced spreadsheet workflows with one auditable system — inventory, customer ledgers, billing and WhatsApp receipts — in daily production use, under active support.

<sub><b>Scope</b> inventory · ledgers · billing · receipts &nbsp;&nbsp; <b>Stack</b> SQL · WhatsApp Cloud API</sub>

[Open live system →](https://aslubricants.alwaysdata.net/login) <sub>· login required</sub>

<img src="https://pcechotel.com/wp-content/uploads/2017/12/DSC08020-scaled-e1780402050264.jpg" width="100%" alt="Pakistan Club Inn interior" />

### PCE C Hotel — Pakistan Club Inn

<kbd>LIVE</kbd> <sub>client · 2026</sub>

An executive-class hotel in Sukkur. Room catalogue with nightly rates across four room types, gallery, restaurant and wedding-venue pages — and a booking flow that lands straight in the front desk's WhatsApp. The team edits rooms and rates themselves.

<sub><b>Scope</b> rooms · rates · gallery · WhatsApp booking &nbsp;&nbsp; <b>Stack</b> WordPress · custom theme</sub>

[Visit pcechotel.com →](https://pcechotel.com/)

<img src="https://8g4xcu35wd.apps.bot-hosting.cloud/images/work/rabta-dashboard.png" width="100%" alt="Rabta vehicle communication dashboard" />

### Rabta — Vehicle Communication

<kbd>PROTOTYPE</kbd> <sub>FYP · 2026</sub>

Let someone reach a vehicle owner without handing their number to every plate scanner on the road. React Native app with QR pairing, best-effort plate recognition, WebSocket chat and JWT sessions.

<sub><b>Scope</b> QR pairing · AI LPR · realtime chat &nbsp;&nbsp; <b>Stack</b> React Native · FastAPI · WebSockets · JWT</sub>

[Read case study →](https://8g4xcu35wd.apps.bot-hosting.cloud/work.html#rabta) <sub>· OCR accuracy not yet measured</sub>

## Also shipped

### Rah-e-Hidayat — Digital Quran

<kbd>LIVE</kbd> <sub>product · 2026</sub>

All **114 surahs** and **6,236 ayahs** with Uthmani Arabic plus Urdu, Roman Urdu and English — word-by-word highlighting, ayah-synchronised recitation across **8 reciters**, and an AI Q&A that answers *only* with citations from the Quran and Sahih Bukhari & Muslim. Bookmarks, notes, hifz mode, 30 juz navigation.

<sub><b>Scope</b> 3 translations · AI Q&amp;A · khatmah planner &nbsp;&nbsp; <b>Stack</b> Next.js · Vercel · retrieval-grounded AI</sub>

[Read it live →](https://rah-e-hidayat.vercel.app/)

### MTS Sales OS — AI Sales Consultant

<kbd>LIVE</kbd> <sub>product · 2026</sub>

A multi-channel sales consultant live on WhatsApp and the web. Qualifies FYP, project and business leads, sends demos, handles Roman-Urdu and English voice notes, and hands a structured brief to a founder call instead of a dead-end chat.

<sub><b>Scope</b> qualification · demo delivery · voice · handover &nbsp;&nbsp; <b>Stack</b> Node.js · Groq · Edge TTS · signed webhooks</sub>

[Talk to the agent →](https://8g4xcu35wd.apps.bot-hosting.cloud/demos/retail.html)

### Quetta Rangeen Hotel — Classic Radio

<kbd>LIVE</kbd> <sub>experience · 2026</sub>

A 2D retro radio that plays Pakistani classics: dial, album art, playlist, share, and the chai ritual — with the now-playing state kept honest. It is also the reference build for our reusable radio module, below.

<sub><b>Scope</b> playlist engine · now-playing state · share · Urdu UI &nbsp;&nbsp; <b>Stack</b> Vanilla JS · Tailwind · HTML5 Audio</sub>

[Tune in →](https://quetta-hotel.vercel.app/)

### Happy Birthday — Interactive Keepsake

<kbd>LIVE</kbd> <sub>experience · 2026</sub>

Not a template card. A wax-seal unlock, music box, heartbeat counter, typed letter, invisible-ink P.S., "open when" envelopes, a starlight jar of twelve reasons, sky lanterns, mic-powered candle blow-out and a scratch-to-reveal pass — all configurable and exportable per person.

<sub><b>Scope</b> 10+ interactions · device mic · canvas scratch · config export &nbsp;&nbsp; <b>Stack</b> React · Tailwind · Web Audio · Netlify</sub>

[Open the surprise →](https://happy-birthday-wishh.netlify.app)

<sub>Before MTS: telecom & ISP operations — Jazz Head Office (Deodar project) and Click2Net network support.</sub>

## The module

The Quetta radio was not a one-off page — we pulled the player out into a module we drop into any project. Same engine, different skin and playlist.

```
mts-radio
├── playlist engine   queue · shuffle · repeat · resume position
├── transport         play · pause · seek · next · prev
├── presentation      dial · album art · marquee · theme tokens
├── integrations      share sheet · deep links · analytics hooks
└── contracts         ready · trackchange · seek · error
```

```js
import { createRadio } from "./mts-radio";

const radio = createRadio({
  mount: "#player",
  playlist: "quetta-rangeen",
  theme: "classic",   // swap the skin, keep the engine
});

radio.play();
radio.on("trackchange", (track) => updateNowPlaying(track));
```

## The spine

Every agent we ship follows the same architecture — signed at the edge, typed in the middle, human at the end.

```mermaid
flowchart LR
  A["WhatsApp · Web · Voice"] --> B["Signed webhook"]
  B --> C["Typed agent"]
  C --> D["Lead store"]
  D --> E["Human handoff"]
  classDef w fill:#1C1917,stroke:#C96442,stroke-width:1.5px,color:#F5F4EF
  class A,B,C,D,E w
```

```json
{
  "channel": "whatsapp",
  "event": "message",
  "signature": "sha256.verified",
  "state": "DISCOVERY",
  "next": "qualify"
}
```

<sub>No unsigned payload reaches the model. No model output reaches a customer without a state that allows it.</sub>

## Stack

**Channels** &nbsp; <img alt="WhatsApp Cloud API" src="https://img.shields.io/badge/WhatsApp_Cloud_API-292524?style=flat-square&logo=whatsapp&logoColor=F5F4EF" /> <img alt="Meta Business" src="https://img.shields.io/badge/Meta_Business-292524?style=flat-square&logo=meta&logoColor=F5F4EF" /> <img alt="HMAC" src="https://img.shields.io/badge/HMAC_SHA--256-C96442?style=flat-square" />

**Build** &nbsp; <img alt="Node.js" src="https://img.shields.io/badge/Node.js-292524?style=flat-square&logo=nodedotjs&logoColor=F5F4EF" /> <img alt="Next.js" src="https://img.shields.io/badge/Next.js-292524?style=flat-square&logo=nextdotjs&logoColor=F5F4EF" /> <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-292524?style=flat-square&logo=fastapi&logoColor=F5F4EF" /> <img alt="React" src="https://img.shields.io/badge/React-292524?style=flat-square&logo=react&logoColor=F5F4EF" /> <img alt="React Native" src="https://img.shields.io/badge/React_Native-292524?style=flat-square&logo=react&logoColor=F5F4EF" />

**Intelligence** &nbsp; <img alt="Groq" src="https://img.shields.io/badge/Groq_LLM-292524?style=flat-square" /> <img alt="Edge TTS" src="https://img.shields.io/badge/Edge_TTS-292524?style=flat-square" /> <img alt="Retrieval" src="https://img.shields.io/badge/Retrieval_Grounded-C96442?style=flat-square" />

**Ship** &nbsp; <img alt="SQL" src="https://img.shields.io/badge/SQL-292524?style=flat-square" /> <img alt="WordPress" src="https://img.shields.io/badge/WordPress-292524?style=flat-square&logo=wordpress&logoColor=F5F4EF" /> <img alt="Vercel" src="https://img.shields.io/badge/Vercel-292524?style=flat-square&logo=vercel&logoColor=F5F4EF" /> <img alt="Netlify" src="https://img.shields.io/badge/Netlify-292524?style=flat-square&logo=netlify&logoColor=F5F4EF" />

## Process

1. **Discover** — we map the workflow that hurts, not the one in the brief. One founder, one call, real questions.
2. **Design** — data model and states first, screens second. If the ledger does not reconcile on paper, it will not reconcile in code.
3. **Build** — small releases against the live business, with the people who will use it testing as we go.
4. **Handover** — documentation, admin training, and a system your team can run without us on retainer.

## Trust

**Security** — signed webhooks, secrets in environment only, PII-free logs. Verification happens before a single model token is spent.

**Reliability** — typed state machines, retries with intent, and an automatic handoff to a human whenever confidence drops.

**Ownership** — clear documentation and a handover your team can actually run. Systems should not depend on us staying.

---

<div align="center">

### Have a system to build?

<sub>Tell us what is slowing the business down. We reply with a point of view — not a brochure.</sub>

<br />

<a href="https://wa.me/923192925034"><img alt="Book a call" src="https://img.shields.io/badge/Book_a_15--min_call-C96442?style=flat-square&labelColor=1C1917&logo=whatsapp&logoColor=F5F4EF" /></a>
<a href="https://8g4xcu35wd.apps.bot-hosting.cloud/work.html"><img alt="All projects" src="https://img.shields.io/badge/All_projects-292524?style=flat-square&labelColor=1C1917" /></a>
<a href="https://sumairali.dev/"><img alt="Portfolio" src="https://img.shields.io/badge/Founder_portfolio-292524?style=flat-square&labelColor=1C1917" /></a>

<br /><br />

<sub><b>NDA-friendly</b> · <b>Senior-led</b> · <b>Human-in-the-loop</b></sub>

<sub>© 2026 Modern Tech Systems · Sukkur, Pakistan · team.mtsystems@gmail.com</sub>

<sub><i>Software should feel like an advantage — not a cost centre.</i></sub>

</div>
