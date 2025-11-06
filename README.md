# 🛡️ Mini-Projet Big Data Frameworks — SOC de Sécurité

**Auteur**: Asmi Hammouda  
**Encadrant**: Mr Mohamed Najeh Issaoui  
**Année**: 2025  
**Choix**: sujet (C)
**Sujet**: Détection et supervision des cyberattaques via ELK Stack sujet (C)

---

## 🎯 Objectif du projet
Construire un mini SOC (Security Operations Center) pour détecter en temps réel les attaques réseau entre une machine **Kali (attaquant)** et une **Victime (serveur cible)**.  
Les logs de la victime sont envoyés vers le **serveur ELK**, où ils sont analysés et visualisés.

---

## 🧩 Architecture du système
**KALI** → attaque → **VICTIME** → envoie des logs → **Serveur ELK (Logstash + Elasticsearch + Kibana)**

**Services utilisés :**
- **Logstash** : collecte et envoie les logs vers Elasticsearch  
- **Elasticsearch** : base de données et moteur de recherche  
- **Kibana** : interface de visualisation et d’alertes  

---

## ⚙️ Installation sur la VM Serveur

### 1️⃣ Installer Docker
```bash
sudo apt update
sudo apt install -y ca-certificates curl gnupg lsb-release
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] \
https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-compose-plugin
sudo usermod -aG docker $USER
sudo sysctl -w vm.max_map_count=262144
