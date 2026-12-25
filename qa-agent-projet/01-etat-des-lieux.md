# 01 — État des lieux de l'extension QA Agent 3.191.0

*Constats issus de la lecture du zip (155 fichiers, 5,1 Mo décompressé, ~31 900 lignes de JS). Rien n'a été exécuté ni modifié ; l'extension n'a pas été chargée dans un navigateur.*

## 1. Identité
- Manifest V3, service worker `background.js`, popup, panneau latéral, page Options, page Agents, guide.
- Permissions : `storage, tabs, sidePanel, scripting, alarms, notifications, downloads, webNavigation, tabCapture` ; facultative `debugger` ; hôtes `<all_urls>` ; `incognito: spanning`.
- Appels externes repérés : API Anthropic et Google Gemini (clés saisies par l'utilisateur dans `chrome.storage.local`) ; Jira en GET uniquement, liste blanche (README).

## 2. Fonctionnalités (d'après le README et les fichiers)
| Famille | Modules (fichiers principaux) |
|---|---|
| Exécution de tests par IA | chat de test, plan action→attendu, preuves/captures (`sidepanel.js`, `e2e.js`, `testcases.js`, `ticket-cases.js`) |
| Jira / Figma lecture seule | `jira.js`, `jira-mcp.js`, `figma.js`, `ac-validate.js` |
| Explorateur (chatbot libre) | `explorateur.js`, `explore.js`, `loup*.js` |
| Accessibilité | axe-core 4.10, RGAA 106 critères, clavier, lecteur d'écran (`a11y*.js`, `rgaa*.js`) |
| Autres contrôles | cyber, juridique, IHM/wording, performance, responsive, normes web |
| Automatisation | export Playwright/BDD (Cucumber + POM), n8n, rejeu (`automate.js`, `playwright.js`, `pw-scenarios.js`, `n8n.js`) |
| Données & mémoire | base de connaissances, mémoire des tests, oracle de scénarios, yopmail |
| Rapports | HTML, CSV, Markdown, rapports éditables versionnés (`rapport-html.js`, `rapport-edit.js`) |
| Produit | i18n 110+ langues, licence signée hors ligne (essai 3 j, Pro 5 €, Complète 10 €), Mock API |

Plus gros fichiers : `sidepanel.js` 3 693 lignes, `qa-alm.js` 1 084, `mechanic.js` 1 011.

## 3. Forces
- Garde-fous déjà pensés : lecture seule Jira, domaines autorisés, confirmation avant paiement/suppression, 20 actions max par étape, bouton Stop, identifiants non envoyés à l'IA, garde production.
- Historique de versions détaillé, limites documentées honnêtement dans le README.
- Une revue sécurité senior a déjà eu lieu (3.167.1, 3.188.1).

## 4. Risques et dette constatés
| # | Constat | Gravité |
|---|---|---|
| R1 | **Aucune suite de tests dans le dépôt** (le README 3.167.1 le dit : tests Puppeteer hors livrable). Des modules « jamais testés avec un vrai LLM » ou « non testés sous Firefox ». | Haute |
| R2 | `host_permissions: <all_urls>` + `scripting` + `tabCapture` + `debugger` facultatif : surface très large, point de blocage pour une validation Chrome Web Store (non visée : distribution privée). | Haute |
| R3 | ~356 occurrences de `innerHTML` : risque XSS (contenu de pages testées ou de tickets Jira injecté dans l'interface). Des correctifs ponctuels existent, pas de revue systématique. | Haute |
| R4 | Clés API Claude/Gemini en `chrome.storage.local` en clair ; jeton Jira idem. | Moyenne |
| R5 | Le **README mélange** un journal de versions et l'ancienne doc d'un « smoke runner » (parcours e-commerce, sélecteurs `product-layout`…), désormais obsolète. | Moyenne |
| R6 | `sidepanel.js` monolithique (3 693 lignes), fichiers globaux sans modules ES : maintenance et tests difficiles. | Moyenne |
| R7 | Licence : clé publique vide (`pubkey: null`), URLs de paiement vides : le volet commercial est **non branché**. | Moyenne |
| R8 | Envoi de contenu de pages et tickets à des IA cloud : consentement présent, mais RGPD/DPA et politique de confidentialité à formaliser pour une diffusion publique. | Moyenne |
| R9 | Pas de CI, pas de lint, pas de procédure de release reproductible dans le zip. | Moyenne |
| R10 | `incognito: spanning` : à justifier (données de test partagées entre fenêtres). | Basse |

## 5. Ce que je n'ai pas pu vérifier
Fonctionnement réel dans Chrome/Firefox, qualité des prompts avec un vrai modèle, état des outils éditeur (`outils/licence-generer.mjs`, absent du zip), exhaustivité des garde-fous Jira (lecture du code `jira-exec.js` non faite ligne à ligne).
