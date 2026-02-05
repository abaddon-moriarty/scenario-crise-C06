# POLITIQUE DE CONSERVATION DES DONNÉES - HEALTHTRACK

## VERSION : 3.1 (approuvée le 10 mai 2023)

### 1. PRINCIPE GÉNÉRAL
Les données à caractère personnel ne doivent être conservées que pendant la durée nécessaire à la réalisation des finalités pour lesquelles elles sont collectées.

### 2. DURÉES SPÉCIFIQUES

#### DONNÉES DE SANTÉ :
- Dossiers médicaux actifs : 20 ans après dernier accès
- Dossiers médicaux inactifs : 30 ans après création
- Données de monitoring : 5 ans
- Données de recherche : 10 ans (anonymisées)

#### DONNÉES PERSONNELLES :
- Profil patient : 5 ans après dernier accès
- Comptes utilisateurs : 3 ans après désactivation
- Logs d'activité : 90 jours
- Logs contenant des PII : 7 jours (après anonymisation)

#### DONNÉES DE FACTURATION :
- Factures : 10 ans (obligation légale)
- Données de paiement : 13 mois (norme PCI-DSS)

### 3. PROCÉDURES D'EFFACEMENT
- Effacement automatique selon calendrier
- Vérification mensuelle par l'équipe Data
- Rapport trimestriel au DPO

### 4. PROCÉDURES D'ANONYMISATION
#### POUR LES LOGS :
- Hachage SHA-256 avec salt pour les emails
- Remplacement des noms par des identifiants uniques
- Masquage des 3 derniers octets des IPs
- Chiffrement des données santé sensibles

#### POUR LA RECHERCHE :
- Pseudonymisation irréversible
- Aggrégation des données
- Suppression des identifiants directs

### 5. RESPONSABILITÉS
- **DPO** : Supervision et conformité
- **CTO** : Implémentation technique
- **Équipe DevOps** : Configuration des outils
- **Équipe Data** : Vérification des processus

### 6. CONTRÔLES
- Audit trimestriel des logs
- Test d'anonymisation mensuel
- Formation annuelle des équipes
- Revue annuelle de la politique

### ÉCART ACTUEL (CONSTAT AUDIT) :
Cette politique n'est pas appliquée depuis 8 mois.
Les procédures d'anonymisation sont désactivées.
Aucun contrôle n'a été effectué depuis juillet 2023.