# 03 — Plan par phases NEXUS (mode NEXUS-Sprint, 8 à 10 semaines)

Mode choisi : **NEXUS-Sprint** (produit déjà existant, marché supposé validé). La phase 0 est réduite à un mini-cadrage. Règles NEXUS conservées : preuves exigées, 3 tentatives max par tâche puis escalade, boucles Dev↔QA, porte de sortie par phase.

| Phase | Durée | Objectif | Agents clés |
|---|---|---|---|
| 0 Cadrage (allégé) | 2-3 j | Valider cible, offre, périmètre ; confirmer l'état des lieux | Product Manager, Feedback Synthesizer, Tool Evaluator |
| 1 Stratégie | 1 sem. | Architecture cible, priorités, registre des risques | Software Architect, Sprint Prioritizer, Senior PM, UX Architect |
| 2 Fondation | 1-2 sem. | Dépôt structuré, CI, tests de base, lint, build du zip | DevOps Automator, Developer Tooling Engineer, Test Automation Engineer |
| 3 Construction | 3-4 sem. | Dev↔QA sur le backlog P0/P1 | Frontend Dev, Minimal Change Engineer, Prompt Engineer, Evidence Collector, API Tester |
| 4 Durcissement | 1 sem. | Sécurité, perf, accessibilité, conformité, tests Firefox | AppSec, Secrets Engineer, Privacy Engineer, Performance Benchmarker, Accessibility Auditor, **Reality Checker** |
| 5 Lancement | 1 sem. | Distribution privée (archive signée/versionnée, mode d'installation), doc | Technical Writer, DevOps Automator |
| 6 Exploitation | continu | Mesure, support, correctifs | Analytics Reporter, Feedback Synthesizer, Jira Workflow Steward |

## Portes qualité
**Porte 0 → 1** : cible et offre décidées par la personne ; liste des modules à garder / masquer.
**Porte 1 → 2** : ADR sur la modularisation de `sidepanel.js` ; registre des risques R1-R10 validé ; backlog P0-P1 estimé.
**Porte 2 → 3** : dépôt structuré ; CI verte (lint + tests + build du zip + contrôle du `manifest.json`) ; zip reproductible ; README nettoyé (R5).
**Porte 3 → 4** : tous les tickets P0/P1 « fait » avec preuves (captures, traces, résultats de tests) ; aucune régression sur les modules existants ; revue de code passée.
**Porte 4 → 5 (Reality Checker, seul décideur)** : 0 faille critique/haute ouverte (XSS `innerHTML`, permissions, clés) ; parcours principal OK dans Chrome **et** Firefox (obligatoire), avec un vrai modèle IA ; accessibilité de l'interface vérifiée ; politique de confidentialité et consentement IA rédigés. Verdict par défaut « NEEDS WORK » tant que les preuves manquent.
**Porte 5 → 6** : archive de distribution privée validée et installation testée sur Chrome et Firefox ; guide utilisateur livré ; indicateurs en place.

## Activation (à copier)
```
Activate Agents Orchestrator in NEXUS-Sprint mode.

Project: QA Agent extension 3.191.0
Specification: projet/01-etat-des-lieux.md et projet/04-backlog.md
Timeline: 8-10 weeks. Skip Phase 0 except mini-framing.

Team: voir projet/02-equipe-agents.md
Begin at Phase 1 with architecture (ADR) and sprint planning.
Run Dev↔QA loops for all P0/P1 tasks.
Reality Checker approval required before launch.
Max 3 retries per task before escalation.
```

## Décisions prises (lydia, 25/12/2026)
1. Diffusion : **distribution privée** (pas de Chrome Web Store).
2. Offre payante : **branchement uniquement sur demande de lydia** (B14 en attente).
3. Navigateurs : **Chrome et Firefox**, tests sur les deux à chaque porte.
