De: Pierre Martin <pierre.martin@healthtrack.com>
À: Équipe DevOps <devops@healthtrack.com>
Date: 14 juillet 2023, 15:42
Objet: URGENT: Latence critique en production

L'équipe de support signale des timeouts sur l'API patient. 
Les métriques montrent un pic à 2.3s de latence (95e percentile) 
alors que notre SLA est à 800ms.

Le dashboard Logstash indique une file d'attente grandissante 
dans le pipeline de logs. Peut-on désactiver temporairement 
certains filtres non critiques ?

---

De: Sophie Chen <sophie.chen@healthtrack.com>
À: Pierre Martin, Équipe DevOps
Date: 14 juillet 2023, 15:58
Objet: Re: URGENT: Latence critique en production

J'ai identifié le goulot : le plugin fingerprint qui calcule 
les hashs SHA256 consomme 40ms par entrée. Avec 1000 logs/seconde, 
ça sature le worker.

Je propose de :
1. Désactiver le plugin en commentant la config
2. Monitoring étroit des performances
3. Réactiver une fois l'incident résolu

J'ai créé un ticket JIRA : LOGS-487

---

De: Thomas Dubois <thomas.dubois@healthtrack.com>
À: Sophie Chen, Pierre Martin
Date: 14 juillet 2023, 16:15
Objet: Re: Re: URGENT: Latence critique en production

Approuvé. Désactivez le plugin mais documentez la décision. 
Il faut absolument réactiver avant vendredi prochain car 
l'audit de sécurité interne est programmé.

Avez-vous vérifié si le fournisseur de logging (CloudLogs) 
a une alternative moins gourmande ?

---

De: Sophie Chen <sophie.chen@healthtrack.com>
À: Thomas Dubois, Pierre Martin
Date: 17 juillet 2023, 09:30
Objet: Mise à jour performance

La latence est revenue à 750ms après désactivation. 
J'ai ouvert un ticket avec CloudLogs pour leur plugin 
alternatif (LOG-ANON-2.0). 

En attendant, on garde la version commentée. Je mettrai 
un rappel calendrier pour la réactivation.

---

[Note : Aucun email ultérieur sur la réactivation trouvé dans la boîte]