# OPTIONS DE NETTOYAGE RÉTROACTIF

## DONNÉES À TRAITER :
- **Volume** : 4.2 millions d'entrées de logs
- **Période** : 8 mois (juillet 2023 - mars 2024)
- **Stockage** : ElasticSearch + S3 + Glacier
- **Sensibilité** : Données santé + identifiants personnels

## OPTION 1 : ANONYMISATION SUR PLACE
**Processus** :
1. Identifier tous les systèmes de stockage
2. Appliquer des scripts d'anonymisation
3. Valider l'irréversibilité
4. Documenter le processus

**Avantages** :
- Conservation des logs pour analyse
- Respect du principe de minimisation
- Possible à automatiser

**Inconvénients** :
- Risque d'erreur lors du traitement
- Temps de traitement long (estimé 2-3 semaines)
- Coût computationnel élevé

**Outils possibles** :
- Scripts Python avec pandas
- Jobs Spark pour volume important
- Outils spécialisés (Apache Nifi)

## OPTION 2 : SUPPRESSION COMPLÈTE
**Processus** :
1. Supprimer tous les logs contenant des PII
2. Garder seulement les logs systèmes
3. Vérifier la suppression complète
4. Obtenir certificat de destruction

**Avantages** :
- Simple et rapide (1-2 jours)
- Élimination complète du risque
- Démonstration de sérieux auprès de la CNIL

**Inconvénients** :
- Perte de données pour le debug
- Impossible d'investiguer des incidents passés
- Peut être vu comme une destruction de preuves

## OPTION 3 : CHIFFREMENT STRICT
**Processus** :
1. Chiffrer tous les logs avec une clé forte
2. Stocker la clé dans un HSM (Hardware Security Module)
3. Limiter l'accès au déchiffrement
4. Détruire la clé après délai légal

**Avantages** :
- Conservation pour besoins légaux
- Sécurité renforcée
- Flexible pour besoins futurs

**Inconvénients** :
- Complexité technique
- Coût des HSM
- Gestion des clés critique

## OPTION 4 : HYBRIDE
**Recommandation probable** :
1. Supprimer les logs de debug contenant PII
2. Anonymiser les logs opérationnels nécessaires
3. Chiffrer les archives à long terme
4. Documenter chaque décision

## DÉLAIS ESTIMÉS :
- Analyse complète : 1 semaine
- Développement scripts : 1 semaine
- Exécution : 1-2 semaines
- Validation : 1 semaine
- **Total** : 3-4 semaines

## RESSOURCES NÉCESSAIRES :
- 2 ingénieurs données à plein temps
- 1 expert sécurité
- 1 juriste pour validation
- Budget : 50,000-100,000€