# CONTRATS AVEC SOUS-TRAITANTS - RÉSUMÉ

## 1. LOGSTASH HOSTING PROVIDER : "CloudLogs Inc"
**Contrat signé** : 15 juin 2023
**Durée** : 2 ans
**SLA** : 99.95% uptime

**Clauses RGPD pertinentes** :
- Article 12: "Le sous-traitant garantit l'anonymisation des données personnelles avant stockage"
- Article 15: "En cas de violation, notification sous 48h"
- Article 22: "Audits de sécurité annuels"

**Statut** : Contrat en vigueur
**Contact** : compliance@cloudlogs.com

## 2. ELASTICSEARCH MANAGED SERVICE : "DataSearch Pro"
**Contrat signé** : 1 mars 2023
**Durée** : 3 ans

**Clauses RGPD** :
- Article 8: "Chiffrement des données au repos et en transit"
- Article 10: "Accès limité au personnel autorisé"
- PAS de clause spécifique sur l'anonymisation

**Notification envoyée** : Non (violation non encore notifiée)

## 3. AWS S3 STORAGE
**Conditions générales** : Acceptées automatiquement
**Responsabilité** : Partagée (modèle AWS)

**Conformité** : 
- AWS est conforme au RGPD
- Mais la responsabilité de l'anonymisation incombe au client

## OBSERVATION AUDIT CNIL :
"La clause d'anonymisation avec CloudLogs Inc n'est pas respectée. Le sous-traitant pourrait être co-responsable."


# EXTRACT CONTRAT CLOUDLOGS INC - CLAUSES AMBIGUËS

## ARTICLE 12 - TRAITEMENT DES DONNÉES
"Le Prestataire s'engage à mettre en œuvre les mesures techniques appropriées pour garantir la protection des données personnelles, **incluant mais non limité à** l'anonymisation des données avant stockage."

**Note juridique :** "incluant mais non limité à" crée une obligation non spécifique.

## ARTICLE 15 - EXPORT DE DONNÉES
"À des fins de support technique, le Client autorise le Prestataire à réaliser des exports temporaires de données de log pour le diagnostic d'incidents."

**Ticket support #1182 (15 août 2023) :**
> **De :** support@cloudlogs.com
> **À :** infra@healthtrack.com
> **Objet :** Diagnostic incident de performance
> 
> Bonjour,
> 
> Pour investiguer les latences du 14 juillet, nous avons besoin d'un export des logs bruts sur la période 2023-07-10 à 2023-07-18.
> 
> Pouvez-vous fournir un accès temporaire au bucket S3 ou effectuer l'export de votre côté ?
> 
> Cordialement,
> L'équipe support CloudLogs

**Réponse (16 août 2023) :**
> Export réalisé vers cloudlogs-diagnostic-2023-07.healthtrack.com
> Accès révoqué après 48h comme convenu.