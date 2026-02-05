**Ticket INFRA-229 : ILM Policy failing after ES upgrade**
Créé : 2023-10-20
Statut : En attente
Priorité : P3

**Description :**
Les politiques ILM ne s'appliquent plus depuis la mise à jour ES 7.17.3.
Les index ne sont pas supprimés automatiquement après 90 jours.

**Impact :**
- Croissance non contrôlée du stockage (+40% mensuel)
- Rétention effective > 90 jours (contraire à la politique)
- Données anciennes toujours accessibles

**Cause probable :**
Changement de format dans l'API ILM entre 7.16 et 7.17.

**Action :**
Réécrire les policies selon nouvelle syntaxe.
Estimé : 2 jours de travail.

**Note :**
Ticket backloggé - ressources allouées à la migration Kubernetes.