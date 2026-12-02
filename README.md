# 🩺 Projet 5 : Supervision et Alertes (Zabbix)

Mise en place d'un serveur de supervision **Zabbix 7.0** sur Ubuntu Server. Ce serveur surveille un **Windows Server 2022** (contrôleur de domaine) grâce à un agent Zabbix. Un déclencheur (trigger) est configuré pour générer une alerte lorsque l'utilisation du CPU dépasse 80 %.

## 🎯 Objectifs du projet
* Installer Zabbix Server, MySQL, Apache et PHP sur Ubuntu Server.
* Superviser un Windows Server avec l'agent Zabbix.
* Créer un déclencheur (trigger) sur l'utilisation du CPU.
* Simuler une panne et vérifier que l'alerte apparaît dans le tableau de bord.

## 🛠️ Environnement technique
* **Hyperviseur :** Oracle VirtualBox
* **Serveur Zabbix :** Ubuntu Server 26.04 (IP : `192.168.2.40`)
* **Client supervisé :** Windows Server 2022 + Agent Zabbix (IP : `192.168.2.10`)
* **Réseau :** Interne `labo-ad` + NAT pour l'accès Internet
* **Accès Web :** Redirection NAT sur le port `8080` (`localhost:8080`)
* **Outils d'administration :** MobaXterm (SSH) / PowerShell

## 🔧 Résolution de problèmes (Dépannage)
*(Les vrais défis rencontrés lors de ce labo)*
* **Erreur de dépendances :** dépôt Zabbix prévu pour Ubuntu 24.04 alors que la VM est en 26.04. Résolu en retirant ce dépôt et en utilisant des paquets compatibles avec 26.04.
* **Horloge désynchronisée :** erreur `Release file is not valid yet`. Résolu en resynchronisant l'heure (`timedatectl`).
* **Fichier SQL manquant :** sur Ubuntu, le schéma est découpé. Importation des 3 fichiers (`schema`, `images`, `data`) dans l'ordre.
* **Page inaccessible depuis le PC (`ERR_CONNECTION_TIMED_OUT`) :** le réseau interne VirtualBox est isolé de l'hôte. Résolu par une redirection de port NAT `8080 → 80`.
* **Erreur 404 sur Zabbix :** modules proxy Apache absents. Résolu avec `a2enmod proxy proxy_fcgi setenvif`.
* **Agent Zabbix qui ne démarrait pas :** dossier `/etc/zabbix/zabbix_agentd.conf.d` manquant. Résolu avec `mkdir -p` puis `dpkg --configure -a`.
* **Simulation de panne inefficace :** la commande ne saturait qu'un seul cœur. Résolu en lançant autant de tâches que de cœurs disponibles.

## 🧪 Tests et Validations (Preuves)

**1. Configuration IP du serveur Ubuntu Zabbix**

![IP Ubuntu Zabbix](./screenshots/01-ubuntu-zabbix-ip.png)

**2. Statut du serveur Zabbix (service actif)**

![Zabbix Server Running](./screenshots/02-zabbix-server-running.png)

**3. Interface Web Zabbix (Dashboard)**

![Dashboard Zabbix](./screenshots/03-zabbix-dashboard.png)

**4. Ajout de l'hôte Windows Server dans Zabbix**

![Ajout Hôte](./screenshots/04-zabbix-add-host.png)

**5. Remontée des données (Latest data)**

![Latest Data](./screenshots/05-zabbix-latest-data.png)

**6. Configuration du déclencheur (Trigger CPU > 80 %)**

![Trigger CPU](./screenshots/06-zabbix-trigger.png)

Expression utilisée : `avg(/Windows-Server-AD/system.cpu.util,1m)>80`

**7. Simulation de panne : CPU du Windows Server à 100 %**

![CPU Windows Server](./screenshots/07a-windows-cpu-100.png)

**7 bis. Alerte de problème générée dans Zabbix**

![Alerte CPU](./screenshots/07-zabbix-problem-alert.png)

## 🏁 Récapatulation des competences que j'ai acquise
* Déployer une stack de supervision complète (Zabbix + MySQL + Apache + PHP).
* Adapter une procédure aux versions réelles (Ubuntu 26.04) et diagnostiquer les erreurs de dépendances.
* Comprendre les modes réseau VirtualBox (réseau interne, NAT, redirection de ports).
* Superviser un hôte Windows avec un agent et un template.
* Créer un déclencheur et valider son fonctionnement par une simulation de panne.
