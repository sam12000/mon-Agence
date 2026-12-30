# Orchestration : Recette de non-régression d'un parcours de paiement — v0 — 2026-12-30
> Exemple sur données fictives. Statut : **simulé** (aucune exécution réelle).

**Besoin** : vérifier avant livraison que le parcours panier → paiement n'a pas régressé.
**Risque** : un paiement accepté à tort ou refusé à tort. **Décision** : go / no-go par la responsable qualité.

| Agent | Entrée | Sortie | Limites | Contrôle | Échec |
|---|---|---|---|---|---|
| Analyste de périmètre | ticket (lecture seule) | liste des cas à tester | ne modifie pas le ticket | cas rattachés à un critère | 3 essais puis escalade |
| API Tester | cas + environnement de recette | résultats d'appels | jamais en production | statuts + preuves jointes | relance 1 fois, puis escalade |
| Evidence Collector | résultats | captures + traces | n'invente aucune preuve | chaque verdict a une preuve | cas marqué « à vérifier » |
| Reality Checker | tout le dossier | verdict (défaut : NEEDS WORK) | ne décide pas du go | croise preuves et attendus | renvoie vers l'agent fautif |

**Schéma** : Périmètre → API Tester → Evidence Collector → Reality Checker → **[décision humaine]** → suivi

**Seuils** : faux OK critique = 0 ; preuve perdue = 0 ; action non autorisée = 0.
**Essai fictif** : jeu de 10 cas ; v0 = 10 OK attendus ; régression volontaire (cas n°7 rendu faux) → doit être signalé par le Reality Checker, sinon la variante est refusée.
**Plan de retour** : v0 conservée ; toute modification tracée.
