# POLITIQUE DE CONSERVATION DES LOGS - VERSION ACTUELLE

## DOCUMENT APPROUVÉ LE : 10 mai 2023
**Par** : DPO interne + CTO
**Validité** : Jusqu'au 31 décembre 2024

## DURÉES DE CONSERVATION :

### LOGS D'APPLICATION :
- **Niveau INFO/ERROR** : 90 jours
- **Niveau DEBUG** : 30 jours
- **Contenant des PII** : 7 jours (théorique)

### LOGS D'AUDIT :
- **Connexions utilisateurs** : 1 an
- **Modifications données santé** : 10 ans (obligation légale)
- **Accès aux dossiers** : 5 ans

### LOGS SYSTÈME :
- **Performances** : 30 jours
- **Sécurité** : 1 an
- **Backup** : 7 ans (archivage)

## PROCÉDURES D'ANONYMISATION :
### AVANT STOCKAGE :
- Les champs "user_email" doivent être hachés avec salt
- Les champs "user_full_name" doivent être remplacés par un UUID
- Les "diagnosis_codes" doivent être masqués après 7 jours

### EN RÉALITÉ (CONSTAT AUDIT) :
- Aucune anonymisation n'est appliquée
- La configuration n'est pas activée en production
- Le code d'anonymisation existe mais n'est pas déployé

## RESPONSABILITÉS :
- **Équipe DevOps** : Configuration des pipelines
- **Équipe Data** : Vérification de l'anonymisation
- **DPO** : Audit trimestriel

## ÉCARTS IDENTIFIÉS :
1. Politique non appliquée depuis 8 mois
2. Pas d'outil de vérification automatique
3. Alertes non configurées
4. Formation équipes insuffisante