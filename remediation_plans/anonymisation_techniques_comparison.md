# COMPARAISON DES TECHNIQUES D'ANONYMISATION

## MÉTHODE 1 : HACHAGE (CURRENTELEMENT CONFIGURÉE)
**Algorithme** : SHA-256 avec salt
**Implémentation** : Plugin Logstash fingerprint
**Avantages** :
- Déterministe (même entrée = même hash)
- Rapide
- Irréversible (si salt sécurisé)

**Inconvénients** :
- Salt doit être parfaitement sécurisé
- Possible attaque par rainbow table si salt faible
- Ne permet pas d'agrégations statistiques

**Conformité RGPD** :
✓ Irréversible si bien implémenté
✗ Risque de ré-identification si salt compromis

## MÉTHODE 2 : TOKENIZATION
**Principe** : Remplacement par un token aléatoire
**Stockage** : Table de correspondance sécurisée
**Avantages** :
- Réversible pour besoins légitimes (avec accès sécurisé)
- Meilleur pour l'analyse de données

**Inconvénients** :
- Complexité accrue
- Table de correspondance = point de défaillance unique
- Nécessite un système de gestion des clés

**Conformité RGPD** :
✓ Flexible pour différents cas d'usage
✗ Risque si token store compromis

## MÉTHODE 3 : CHIFFREMENT
**Algorithme** : AES-256-GCM
**Implémentation** : Chiffrement champ par champ
**Avantages** :
- Norme industrielle
- Réversible avec la clé
- Bonnes performances

**Inconvénients** :
- Gestion des clés complexe
- Rotation des clés nécessaire
- Logs chiffrés inutilisables pour debug sans déchiffrement

**Conformité RGPD** :
✓ Très sécurisé si bonne gestion des clés
✗ Non adapté si besoin d'analyse des logs

## MÉTHODE 4 : DIFFÉRENTIAL PRIVACY
**Principe** : Ajout de bruit statistique
**Utilisation** : Pour l'analyse, pas pour les logs opérationnels
**Conformité RGPD** : ✓ Excellent pour la recherche

## RECOMMANDATIONS :
- **Logs de production** : Hachage avec salt sécurisé
- **Logs de debug** : Tokenization avec accès restreint
- **Données de recherche** : Differential privacy
- **Archivage long terme** : Chiffrement

## VALIDATION REQUISE :
Pour chaque méthode, prouver :
1. Irréversibilité sans autorisation spécifique
2. Absence de collisions problématiques
3. Performance acceptable en production
4. Conformité avec les standards du secteur santé