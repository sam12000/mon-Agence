# 04 — Backlog priorisé

P0 = bloquant pour toute livraison, P1 = avant lancement, P2 = après lancement proche, P3 = confort.

| ID | Priorité | Phase | Tâche | Agent | Preuve attendue |
|---|---|---|---|---|---|
| B01 | P0 | 2 | Créer le dépôt structuré (voir README) et importer l'extension telle quelle | Developer Tooling Engineer | Arborescence + zip rebuild identique |
| B02 | P0 | 2 | CI : lint, vérification du manifest, build du zip | DevOps Automator | Pipeline vert |
| B03 | P0 | 2 | Tests de base : Playwright avec extension chargée (popup, panneau, Options) + tests unitaires des modules purs (`vercmp`, `safety`, `license`) | Test Automation Engineer | Rapport de tests |
| B04 | P0 | 4 | Revue systématique des `innerHTML` (356) : échappement ou `textContent` | AppSec Engineer + Minimal Change Engineer | Liste traitée, tests XSS |
| B05 | P0 | 4 | Revue des permissions : justifier `<all_urls>`, `tabCapture`, `debugger`; passer en hôtes facultatifs si possible | AppSec Engineer | ADR + manifest réduit |
| B06 | P1 | 4 | Stockage des clés API et jetons Jira (chiffrement, durée de vie, effacement) | Secrets & Credential Engineer | Note de conception + test |
| B07 | P1 | 2 | Réécrire le README : retirer l'ancienne doc du smoke runner, déplacer le journal dans CHANGELOG.md | Technical Writer | README propre |
| B08 | P1 | 3 | Valider les prompts avec un vrai modèle (Claude/Gemini) sur un jeu de cas | Prompt Engineer + API Tester | Résultats comparés |
| B09 | P0 | 2-4 | Tester sous Chrome ET Firefox, CI sur les deux (Firefox déclaré non testé ; vérifier `sidePanel`, `tabCapture`, `debugger` absents ou différents) | Test Automation Engineer | Matrice de compatibilité |
| B10 | P1 | 4 | Politique de confidentialité, consentement IA, mentions (RGPD) | Legal Compliance Checker + Privacy Engineer | Documents validés |
| B11 | P1 | 4 | Accessibilité de l'interface de l'extension elle-même | Accessibility Auditor | Rapport |
| B12 | P1 | 1 | ADR : découper `sidepanel.js` (3 693 lignes) en modules | Software Architect | ADR approuvé |
| B13 | P1 | 3 | Mise en œuvre du découpage sans changer le comportement | Frontend Dev + Minimal Change Engineer | Tests inchangés verts |
| B14 | EN ATTENTE | 5 | Brancher licence : clé publique, outil éditeur, liens de paiement. **Ne démarrer que sur demande de lydia.** | Payments & Billing Engineer | Activation de bout en bout |
| B15 | P2 | 4 | Performance du service worker et du panneau sur grosses pages | Performance Benchmarker | Mesures avant/après |
| B16 | P2 | 5 | Procédure de distribution privée : archive versionnée, guide d'installation Chrome/Firefox, mises à jour manuelles | Technical Writer + DevOps Automator | Guide testé |
| B17 | P2 | 3 | Vérifier l'exhaustivité de la liste blanche Jira (GET uniquement) avec tests | API Tester | Tests négatifs |
| B18 | P2 | 6 | Indicateurs d'usage anonymisés (si consentement) | Analytics Reporter | Tableau de bord |
| B19 | P3 | 3 | Justifier ou retirer `incognito: spanning` | Software Architect | ADR |
| B20 | P3 | 6 | Boucle de retours utilisateurs | Feedback Synthesizer | Synthèse mensuelle |
