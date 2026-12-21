<p align="center">
  <img src=".github/assets/banner.png" alt="WhatsApp Agent: an AI sales agent for merchants" width="100%">
</p>

<p align="center">
  <a href="README.md">Français</a> · <b>English</b>
</p>

<p align="center">
  <a href="https://agent.cybersds.fr"><img src="https://img.shields.io/badge/live-agent.cybersds.fr-25d366?style=flat-square&labelColor=06231e" alt="agent.cybersds.fr"></a>
  <img src="https://img.shields.io/badge/status-pilot%20in%20preparation-e9a23b?style=flat-square&labelColor=06231e" alt="status">
  <img src="https://img.shields.io/badge/Nx-monorepo-ffffff?style=flat-square&logo=nx&logoColor=white&labelColor=06231e" alt="Nx">
  <img src="https://img.shields.io/badge/TypeScript-Zod-3178c6?style=flat-square&logo=typescript&logoColor=white&labelColor=06231e" alt="TypeScript and Zod">
</p>

<h3 align="center">Win back the sales you lose at night and when you are busy.</h3>

---

## The story

In Benin, a shop sells on WhatsApp first. Sixty messages a day, half of them read too late, an answer three hours later, and the customer has gone elsewhere. People haggle, ask the price of the indigo wax print, want to know if it can be delivered tomorrow.

**WhatsApp Agent** is a conversational agent plugged into the merchant's WhatsApp. It knows the **real catalog** (products, prices, stock), answers **in the shop's own style**, haggles within the limits the merchant sets, takes the order and the delivery address, then notifies the merchant with a clean order sheet. No "press 1" menus, no scripted FAQ: a real conversation. And **no made-up answers**: prices and stock come only from the catalog.

The project is in preparation: the announcement page is live and the engine is being built. The pilot will start with merchants in Benin.

<table>
  <tr>
    <td width="72%"><img src=".github/assets/landing.jpg" alt="WhatsApp Agent announcement page"></td>
    <td width="28%"><img src=".github/assets/mobile.jpg" alt="The page on a phone"></td>
  </tr>
</table>

<sub>The conversation and catalog shown are fictional examples (French page).</sub>

## What's in the repository

| Part | Role |
|---|---|
| `index.html`, `styles.css`, `app.js`, `legal/` | The static announcement page [agent.cybersds.fr](https://agent.cybersds.fr) and its legal pages, no build |
| `libs/domain` | Zod schemas: merchant profile, catalog, negotiation, delivery, conversation, order; CSV and JSON export |
| `libs/engine` | Deterministic engine: state machine, negotiation, guard against made-up answers |
| `libs/llm-provider` | `LlmProvider` interface, mock provider for tests, OpenAI-compatible client |
| `tools/demo-chat` | Local test bench plugged into an Ollama model |
| `tools/spike` | Measures the rate of valid JSON returned by the model |

## Target architecture

```mermaid
flowchart LR
    C([Customer]) -- "WhatsApp" --> E[Engine<br/>state machine]
    E --> D[Domain<br/>catalog, rules]
    E --> L[LLM<br/>wording]
    L -. "checked by" .-> G[Guard<br/>prices and stock]
    E --> O[Order sheet]
    O --> M([Merchant])
```

The language model only **words** the replies: prices, stock and negotiation decisions come from the engine and the catalog.

## Run it locally

```bash
git clone https://github.com/predator229/whatsapp-agent.git
cd whatsapp-agent
npm ci
npm run typecheck
npm test
npm run chat                 # local test bench (needs Ollama)
python3 -m http.server 8080  # preview the announcement page
```

## Roadmap

Before production: secure message intake (verified signature, deduplication), persistence, per-customer rate limiting, GDPR-compliant data retention, then the pilot opens.

---

<p align="center">
  <a href="https://cybersds.fr"><img src=".github/assets/cybershield.png" alt="CyberShield Dev Solutions" width="44"></a><br>
  <sub>Designed and built by <a href="https://cybersds.fr"><b>CYBERSHIELD DEV SOLUTIONS</b></a> · Parakou, Benin</sub>
</p>
