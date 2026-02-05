# AUDIT ROTATION DES CLÉS - DÉCEMBRE 2023

## CLÉS IDENTIFIÉES :

### 1. Clé d'anonymisation Logstash
- **Localisation :** Vault path: secrets/logstash/anonymization_key
- **Dernière rotation :** 10 juin 2023
- **Politique :** Trimestrielle (non respectée)
- **Problème :** Même clé utilisée en staging et production
- **Risque :** Si staging compromis, production aussi

### 2. Certificats TLS
- **Rotation :** Correcte (automatique via cert-manager)

### 3. Accès AWS
- **Rotation :** Partielle (certaines clés manquantes)

## RECOMMANDATION URGENTE :
Rotation immédiate de ANONYMIZATION_KEY avec :
1. Clé unique par environnement
2. Stockage HSM ou équivalent
3. Audit des accès

**Note DPO :** Une clé statique rend le hachage réversible pour quiconque a la clé.
Ce n'est pas de l'anonymisation RGPD-compliant.