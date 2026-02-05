# NOTES D'ANALYSE PII - 15 mars 2024, 10:45

## POINTS À VÉRIFIER :

### 1. VOLUME DES DONNÉES :
- Échantillon 1 (5%): ~210k entrées avec PII
- Échantillon 2 (logs d'erreurs): taux PII différent
- **Problème**: besoin d'analyse complète pour confirmation

### 2. PÉRIODE D'EXPOSITION :
- Premier email en clair: 15 juillet 2023
- Mais: premiers logs avec diagnosis: 12 juillet 2023
- **Question**: l'anonymisation était-elle partielle avant le 15?

### 3. SYSTÈMES CONCERNÉS :
- Patient-API: confirmation à 100%
- Autres services: analyse en cours
- Mobile SDK: impact à quantifier

## HYPOTHÈSES À TESTER :
1. Anonymisation désactivée le 14 juillet → vérifier commit Git
2. Changement de format des logs → vérifier parsing errors
3. Nouveaux champs ajoutés (medical_record_id) → vérifier dates
4. Mobile SDK v3.7.2 → vérifier volume logs décembre