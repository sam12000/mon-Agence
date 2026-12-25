# Projet QA Agent — pilotage avec les Agency Agents (méthode NEXUS)

Extension Chrome/Firefox (Manifest V3) **QA Agent v3.191.0** : agents de test, lecture Jira et Figma en lecture seule, audit accessibilité/RGAA, cyber, juridique, performance, Explorateur (chat IA), export Playwright/BDD, Mock API, licence commerciale.

## Contenu du dossier
| Fichier | Rôle |
|---|---|
| `01-etat-des-lieux.md` | Ce que contient l'extension, forces, risques constatés |
| `02-equipe-agents.md` | Équipe d'agents retenue, par rôle (fichiers du dépôt agency-agents) |
| `03-plan-nexus.md` | Plan par phases NEXUS, portes qualité, critères de sortie |
| `04-backlog.md` | Backlog priorisé (P0 à P3) rattaché aux phases |
| `source/` | Copie **intacte** du zip d'origine (rien n'a été modifié) |

## Structure cible du dépôt de l'extension (à mettre en place en phase 2)
```
mon-agence/
  extension/            # contenu actuel du zip (manifest.json à la racine)
  tests/                # unitaires (modules purs), e2e Playwright avec extension chargée
  docs/                 # guide, ADR (décisions), registre des risques, manuel
  tools/                # build/zip, lint, licence-generer.mjs (outil éditeur, hors zip)
  .github/workflows/    # CI : lint, tests, empaquetage, contrôle du manifest
  CHANGELOG.md          # extrait du README actuel
  projet/               # ces documents NEXUS (état des lieux, plan, backlog)
```

## Décisions (lydia)
Distribution privée ; offre payante branchée seulement sur demande ; Chrome et Firefox.

## Comment lancer
Voir `03-plan-nexus.md`, section « Activation » : un prompt prêt à copier pour l'Agents Orchestrator en mode NEXUS-Sprint.
