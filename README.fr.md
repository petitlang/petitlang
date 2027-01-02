# Mouzheng LI

Élève-ingénieur à l'ISEP (Paris), parcours génie logiciel. Je construis des produits de bout en bout, de la spécification à la mise en production.

**Je recherche un stage de fin d'études** d'au moins 6 mois autour des agents IA, du développement full-stack ou du produit IA (type AI Product Manager), début en février 2027, fin au plus tard fin août 2027.

[petitlang.fyi](https://petitlang.fyi/fr/) · [LinkedIn](https://www.linkedin.com/in/mouzheng-li) · [English version](README.md)

## Projets principaux

### <img src="assets/gogodgo.png" width="32" height="32" align="center" alt=""> GOGODGO · médaille connectée BLE pour chiens

*Cofondateur, responsable hardware, nov. 2025 – aujourd'hui. Site du produit : [gogodgo.fr](https://www.gogodgo.fr). Le code est privé (projet avec une marque partenaire) : l'[étude de cas](https://petitlang.fyi/fr/projects/gogodgo/) présente l'architecture et les résultats.*

- **Firmware :** nRF54L15 sous Zephyr (nRF Connect SDK), architecture en couches, gestion d'énergie, protocole BLE GATT et mises à jour OTA par BLE (MCUboot, MCUmgr). Tests unitaires sur hôte dans GitHub Actions.
- **IA embarquée :** réseau de 961 paramètres entraîné sous PyTorch sur des données IMU et GNSS de 15 chiens, puis porté en C (environ 5 Ko de flash). Erreur de distance réduite de 20 % à 9,5 % en validation leave-one-dog-out.
- **Industrialisation :** itérations de PCB (KiCad, LCEDA), firmware et poste de test de production en Python, spécification technique en 15 volumes rédigée par notre équipe et arrêtée avec la marque partenaire.

`C` `Zephyr` `nRF54L15` `ESP32-S3` `FreeRTOS` `BLE` `PyTorch` `KiCad` `pytest`

### <img src="assets/agendax.png" width="32" height="32" align="center" alt=""> AgendaX · planning et pointage pour la restauration

*Développeur full-stack et principal contributeur, mai 2026 – aujourd'hui. Le code est privé : l'[étude de cas](https://petitlang.fyi/fr/projects/agendax/) présente le produit.*

- Application web et mobile en phase pilote chez un client multi-établissements.
- Génère les plannings selon les postes, les disponibilités et les compétences, dans le respect du droit du travail français (forfait, 35 h).
- Environ 1 850 tests front-end, et des tests d'intégration sur PostgreSQL, Redis et Spring réels.
- Développée avec des agents de code IA (Codex, Claude Code), encadrés par des règles écrites, une mémoire projet et une recette en BDD.

`Vue 3` `uni-app` `Spring Boot` `PostgreSQL` `Redis` `Docker` `GitHub Actions`

### <img src="assets/petitlang-fyi.svg" width="32" height="32" align="center" alt=""> petitlang.fyi · mon site et mon serveur

*Conception, développement et exploitation, déc. 2026 – aujourd'hui. [Code](https://github.com/petitlang/portfolio) et [supervision en direct](https://petitlang.fyi/fr/ops/).*

- Site Next.js statique en trois langues sur Cloudflare, avec une API Spring Boot et PostgreSQL sur mon serveur personnel.
- La page de supervision affiche l'état de chaque service en direct, avec des métriques Prometheus.
- Déploiement avec retour arrière, sauvegardes chaque nuit et contrat d'API vérifié par les tests.

`Next.js` `TypeScript` `Spring Boot` `PostgreSQL` `Prometheus` `Cloudflare`

## Autres projets

| Projet | Description | Technologies |
| --- | --- | --- |
| [Système de type ZooKeeper](https://github.com/petitlang/zooKeeperLab) | Cluster de cinq nœuds : élection du leader, écritures validées à la majorité (3 sur 5), reprise après panne | Java 17, gRPC, Protobuf |
| [Journal d'audit de Merkle](https://github.com/petitlang/merkle-trees-distributed-audit-logs) | Journal en ajout seul, avec des preuves d'appartenance et de cohérence qui révèlent toute modification | Java 17, JUnit, Cucumber |
| [Inclusive Mobility](https://github.com/petitlang/inclusive-mobility-airflow) | Pipeline de données qui note les sorties selon l'accessibilité des lieux et la météo | Airflow, Spark, Kafka, Elasticsearch |
| [pixAnime](https://github.com/petitlang/pixAnime) | Éditeur d'animations pour matrices LED, avec export JSON pour le firmware | Python, PySide6 |
| [Reconnaissance d'écriture](https://github.com/petitlang/PaintEmulator) | Application de dessin qui détecte les lettres et chiffres manuscrits | Python, YOLOv5 |
| [Mesure de fréquence cardiaque](https://petitlang.fyi/fr/projects/heart-rate-monitor/) | Acquisition en temps réel, filtrage et transmission Bluetooth | TIVA C |
| [CampusMart](https://petitlang.fyi/fr/projects/campusmart/) | Boutique volontairement vulnérable pour s'exercer à la sécurité web | Node.js, Express, SQLite |

## Travaux de cours

<details>
<summary>Petits projets et TP de l'école, par thème</summary>

**Tests**
- [TestAutomation](https://github.com/petitlang/TestAutomation) : tests unitaires, d'interface et de charge avec JUnit, Playwright et JMeter
- [isep-lab4](https://github.com/petitlang/isep-lab4-mouzheng-yuefan) : exercices de TDD et BDD
- [battle-arena](https://github.com/petitlang/battle-arena) : application fournie pour le cours de test

**Java et algorithmique**
- [lab-equipment-audit](https://github.com/petitlang/lab-equipment-audit) : prêt de matériel avec journal d'audit de Merkle, en cours
- [gestionTachesCollaboratives](https://github.com/petitlang/gestionTachesCollaboratives) : gestion de tâches collaborative avec tableau Kanban
- miniprojet1 : modèle de réservation de vols avec tests unitaires
- [LAB_AdvancedALGO](https://github.com/petitlang/LAB_AdvancedALGO) : exercices d'algorithmique

**Web et IoT**
- [Home4Student](https://github.com/petitlang/Home4Student) : site de logement étudiant en PHP
- Collier LoRaWAN : collier Arduino qui envoie ses données par LoRaWAN et MQTT vers une page Flask

**Données et signal**
- [Projet_ACP](https://github.com/petitlang/Projet_ACP) : analyse en composantes principales et régression en Python
- [traitement_images_cerebrales](https://github.com/petitlang/traitement_images_cerebrales-) : traitement d'images cérébrales en MATLAB

</details>
