<p align="center">
  <img src=".github/assets/banner.png" alt="Agent WhatsApp : un agent commercial IA pour les commerçants" width="100%">
</p>

<p align="center">
  <b>Français</b> · <a href="README.en.md">English</a>
</p>

<p align="center">
  <a href="https://agent.cybersds.fr"><img src="https://img.shields.io/badge/en%20ligne-agent.cybersds.fr-25d366?style=flat-square&labelColor=06231e" alt="agent.cybersds.fr"></a>
  <img src="https://img.shields.io/badge/statut-pilote%20en%20pr%C3%A9paration-e9a23b?style=flat-square&labelColor=06231e" alt="status">
  <img src="https://img.shields.io/badge/Nx-monorepo-ffffff?style=flat-square&logo=nx&logoColor=white&labelColor=06231e" alt="Nx">
  <img src="https://img.shields.io/badge/TypeScript-Zod-3178c6?style=flat-square&logo=typescript&logoColor=white&labelColor=06231e" alt="TypeScript and Zod">
</p>

<h3 align="center">Tu récupères les ventes que tu perds la nuit et quand tu es occupé.</h3>

---

## L'histoire

Au Bénin, une boutique vend d'abord sur WhatsApp. Soixante messages par jour, la moitié lus trop tard, une réponse trois heures après, et le client est parti ailleurs. On négocie, on demande le prix du pagne en indigo, on veut savoir si c'est livré demain.

**Agent WhatsApp** est un agent conversationnel branché sur le WhatsApp du commerçant. Il connaît le **catalogue réel** (produits, prix, stock), répond **dans le style** de la boutique, négocie dans les bornes fixées par le commerçant, prend la commande et l'adresse de livraison, puis prévient le commerçant avec une fiche propre. Pas de menu « tapez 1 », pas de FAQ scriptée : une vraie conversation. Et **aucune réponse inventée** : prix et stock viennent uniquement du catalogue.

Le projet est en préparation : la page d'annonce est en ligne et le moteur est en construction. Le pilote démarrera avec des commerçants au Bénin.

<table>
  <tr>
    <td width="72%"><img src=".github/assets/landing.jpg" alt="Page d'annonce de l'Agent WhatsApp"></td>
    <td width="28%"><img src=".github/assets/mobile.jpg" alt="La page sur téléphone"></td>
  </tr>
</table>

<sub>La conversation et le catalogue affichés sont des exemples fictifs.</sub>

## Ce que contient le dépôt

| Partie | Rôle |
|---|---|
| `index.html`, `styles.css`, `app.js`, `legal/` | La page d'annonce statique [agent.cybersds.fr](https://agent.cybersds.fr) et ses pages légales, sans build |
| `libs/domain` | Schémas Zod : profil commerçant, catalogue, négociation, livraison, conversation, commande ; export CSV et JSON |
| `libs/engine` | Moteur déterministe : machine à états, négociation, garde-fou contre les réponses inventées |
| `libs/llm-provider` | Interface `LlmProvider`, fournisseur factice pour les tests, client compatible OpenAI |
| `tools/demo-chat` | Banc d'essai local branché sur un modèle Ollama |
| `tools/spike` | Mesure du taux de JSON valide renvoyé par le modèle |

## Architecture visée

```mermaid
flowchart LR
    C([Client]) -- "WhatsApp" --> E[Moteur<br/>machine à états]
    E --> D[Domaine<br/>catalogue, règles]
    E --> L[LLM<br/>formulation]
    L -. "contrôlé par" .-> G[Garde-fou<br/>prix et stock]
    E --> O[Fiche de commande]
    O --> M([Commerçant])
```

Le modèle de langage ne fait que **formuler** : les prix, le stock et les décisions de négociation viennent du moteur et du catalogue.

## Démarrer en local

```bash
git clone https://github.com/predator229/whatsapp-agent.git
cd whatsapp-agent
npm ci
npm run typecheck
npm test
npm run chat                 # banc d'essai local (nécessite Ollama)
python3 -m http.server 8080  # aperçu de la page d'annonce
```

## Feuille de route

Avant la production : réception sécurisée des messages (signature vérifiée, dédoublonnage), persistance, limitation de débit par client, politique de conservation des données conforme au RGPD, puis ouverture du pilote.

---

<p align="center">
  <a href="https://cybersds.fr"><img src=".github/assets/cybershield.png" alt="CyberShield Dev Solutions" width="44"></a><br>
  <sub>Conçu et développé par <a href="https://cybersds.fr"><b>CYBERSHIELD DEV SOLUTIONS</b></a> · Parakou, Bénin</sub>
</p>
