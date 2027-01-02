# Mouzheng LI

Engineering student at ISEP (Paris), software engineering track. I build products end to end, from the specification to production.

**Looking for an end-of-studies internship** of at least 6 months in AI agents, full-stack development or AI product (AI product manager roles), starting in February 2027 and ending by late August 2027.

[petitlang.fyi](https://petitlang.fyi/en/) · [LinkedIn](https://www.linkedin.com/in/mouzheng-li) · [Version française](README.fr.md)

## Featured projects

### <img src="assets/gogodgo.png" width="32" height="32" align="center" alt=""> GOGODGO · smart BLE tag for dogs

*Co-founder and hardware lead, Nov 2025 – present. Product website: [gogodgo.fr](https://www.gogodgo.fr). The code is private (project with a partner brand), so the [case study](https://petitlang.fyi/en/projects/gogodgo/) covers the architecture and results.*

- **Firmware:** nRF54L15 on Zephyr (nRF Connect SDK) with layered architecture, power management, a BLE GATT protocol and OTA updates over BLE (MCUboot, MCUmgr). Host unit tests run in GitHub Actions.
- **Edge AI:** a 961-parameter network trained in PyTorch on IMU and GNSS data from 15 dogs, then ported to C (about 5 KB of flash). Distance error went from 20% to 9.5% in leave-one-dog-out validation.
- **Manufacturing:** PCB iterations in KiCad and LCEDA, production test firmware and a Python test station, and a 15-volume technical specification written by our team and agreed with the partner brand.

`C` `Zephyr` `nRF54L15` `ESP32-S3` `FreeRTOS` `BLE` `PyTorch` `KiCad` `pytest`

### <img src="assets/agendax.png" width="32" height="32" align="center" alt=""> AgendaX · scheduling and time tracking for restaurants

*Full-stack developer and lead contributor, May 2026 – present. The code is private, so the [case study](https://petitlang.fyi/en/projects/agendax/) presents the product.*

- Web and mobile app in pilot use with a multi-site client.
- Generates schedules from roles, availability and skills, and follows French labour rules (forfait, 35-hour week).
- About 1,850 front-end tests, plus integration tests against real PostgreSQL, Redis and Spring.
- Built with AI coding agents (Codex, Claude Code) working under written rules, project memory and BDD acceptance tests.

`Vue 3` `uni-app` `Spring Boot` `PostgreSQL` `Redis` `Docker` `GitHub Actions`

### <img src="assets/petitlang-fyi.svg" width="32" height="32" align="center" alt=""> petitlang.fyi · my website and home server

*Design, development and operations, Dec 2026 – present. [Code](https://github.com/petitlang/portfolio) and [live ops panel](https://petitlang.fyi/en/ops/).*

- Static Next.js site in three languages on Cloudflare, with a Spring Boot API and PostgreSQL on my home server.
- The ops panel shows the live status of every service, with metrics from Prometheus.
- Deploys with rollback, nightly backups and an API contract checked by tests.

`Next.js` `TypeScript` `Spring Boot` `PostgreSQL` `Prometheus` `Cloudflare`

## Selected projects

| Project | What it does | Stack |
| --- | --- | --- |
| [ZooKeeper-like system](https://github.com/petitlang/zooKeeperLab) | Five-node cluster with leader election, majority commits (3 of 5) and crash recovery | Java 17, gRPC, Protobuf |
| [Merkle audit log](https://github.com/petitlang/merkle-trees-distributed-audit-logs) | Append-only log with membership and consistency proofs that expose tampering | Java 17, JUnit, Cucumber |
| [Inclusive Mobility](https://github.com/petitlang/inclusive-mobility-airflow) | Data pipeline that scores outings from accessibility and weather data | Airflow, Spark, Kafka, Elasticsearch |
| [pixAnime](https://github.com/petitlang/pixAnime) | Desktop editor for LED matrix animations, exported as JSON for firmware | Python, PySide6 |
| [Handwriting recognition](https://github.com/petitlang/PaintEmulator) | Paint application that detects handwritten letters and digits | Python, YOLOv5 |
| [Heart-rate monitor](https://petitlang.fyi/en/projects/heart-rate-monitor/) | Real-time acquisition, filtering and Bluetooth transmission | TIVA C |
| [CampusMart](https://petitlang.fyi/en/projects/campusmart/) | Deliberately vulnerable shop for practising web security | Node.js, Express, SQLite |

## Coursework

<details>
<summary>Smaller school projects and labs, by topic</summary>

**Testing**
- [TestAutomation](https://github.com/petitlang/TestAutomation): unit, UI and load tests with JUnit, Playwright and JMeter
- [isep-lab4](https://github.com/petitlang/isep-lab4-mouzheng-yuefan): TDD and BDD exercises
- [battle-arena](https://github.com/petitlang/battle-arena): sample application provided for the testing course

**Java and algorithms**
- [lab-equipment-audit](https://github.com/petitlang/lab-equipment-audit): equipment loans with a Merkle audit log, in progress
- [gestionTachesCollaboratives](https://github.com/petitlang/gestionTachesCollaboratives): collaborative task manager with a Kanban board
- miniprojet1: airline booking model with unit tests
- [LAB_AdvancedALGO](https://github.com/petitlang/LAB_AdvancedALGO): algorithm exercises

**Web and IoT**
- [Home4Student](https://github.com/petitlang/Home4Student): student housing site in PHP
- LoRaWAN collar: Arduino collar sending data over LoRaWAN and MQTT to a Flask page

**Data and signal**
- [Projet_ACP](https://github.com/petitlang/Projet_ACP): principal component analysis and regression in Python
- [traitement_images_cerebrales](https://github.com/petitlang/traitement_images_cerebrales-): brain scan image processing in MATLAB

</details>
