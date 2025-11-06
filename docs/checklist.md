# Checklist - Mini-Projet Big Data Frameworks (SOC)

## Partie I — Infrastructure
- [x] 3 VM créées (Serveur ELK, Victime, Kali)
- [x] Configuration réseau interne LAN segment + NAT
- [x] Installation Docker & Docker Compose sur Serveur
- [x] Stack ELK déployée
- [x] Logstash reçoit les logs UDP depuis la victime
- [ ] Kibana configuré avec index pattern
- [ ] Dashboard Kibana créé et exporté
- [ ] GeoIP & filtrage d’attaques ajoutés
- [ ] Interface web Flask connectée à Elasticsearch

## Partie II — Tests
- [x] Test d’envoi de log réussi depuis victime
- [ ] Test d’attaque réelle depuis Kali (scan Nmap)
- [ ] Visualisation et alertes fonctionnelles
