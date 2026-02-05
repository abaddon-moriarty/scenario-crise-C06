# INCIDENT SÉCURITÉ - KIBANA ACCESS

## DATE : 5 septembre 2023, 14:00-16:00 UTC

## DESCRIPTION :
Configuration Kubernetes erronée a exposé Kibana sur 0.0.0.0/0 pendant 2 heures.

## CONFIGURATION DÉFAILLANTE :
```yaml
# kibana-ingress.yaml (version erronée)
spec:
  rules:
  - host: kibana.healthtrack.com
    http:
      paths:
      - path: /
        backend:
          serviceName: kibana
          servicePort: 5601
  # Manquait : ingressClassName et annotations de sécurité
```
## ACTIVITÉ DÉTECTÉE :
1,452 requêtes depuis IPs externes

89% des IPs : scanners automatiques (Shodan, etc.)

11% : trafic suspect (recherches sur /app/kibana)

## MESURES :
Correction après 2h (retour à l'IP restriction)

Rotation des certificats

Audit des logs d'accès

## RISQUE RGPD :
Si un scanner a indexé les pages Kibana, des métadonnées de logs ont pu fuiter.
Investigation en cours pour déterminer si des données PII étaient accessibles.