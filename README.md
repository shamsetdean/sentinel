<div align="center">

<img src="assets/readme-banner.svg" alt="SENTINEL - Diagnostic système local" width="100%" />

<p>
  <a href="https://shamsetdean.github.io/sentinel/"><img src="https://img.shields.io/badge/Site-SENTINEL-2c5cc5?style=flat-square" alt="Site SENTINEL" /></a>
  <img src="https://img.shields.io/badge/macOS-Intel_%7C_Apple_Silicon-0f1c2e?style=flat-square&logo=apple&logoColor=white" alt="macOS" />
  <img src="https://img.shields.io/badge/Windows-10_%7C_11-0f1c2e?style=flat-square" alt="Windows" />
  <img src="https://img.shields.io/badge/Linux-Ubuntu_%7C_Debian_%7C_Fedora-0f1c2e?style=flat-square&logo=linux&logoColor=white" alt="Linux" />
  <img src="https://img.shields.io/badge/Donn%C3%A9es_transmises-aucune-b7791f?style=flat-square" alt="Aucune donnée transmise" />
</p>

**Analysez votre ordinateur en profondeur, sans qu'aucune donnée ne quitte votre machine.**

</div>

## Présentation

SENTINEL analyse votre ordinateur et génère un rapport HTML détaillé. Toute l'analyse se fait en local : aucune donnée n'est envoyée vers un serveur, le rapport reste sur votre machine et le mot de passe n'est jamais stocké.

## Ce que SENTINEL analyse

| Domaine | Contenu |
|:--|:--|
| **Sécurité** | Gatekeeper, SIP, FileVault, pare-feu, Secure Boot, permissions des applications. Score sur 100. |
| **Performance et chaleur** | CPU, GPU, RAM, températures, ventilateurs, consommation énergétique, processus actifs. |
| **Batterie** | Cycles, capacité restante, tension, autonomie estimée, état de l'adaptateur secteur. |
| **Stockage** | SMART, volumes, gros fichiers, fichiers en double. |
| **Réseau** | WiFi, IP, DNS, VPN, appareils connectés, connexions actives, réseaux voisins, score de sécurité. |
| **Applications et périphériques** | Applications installées et versions, droits d'accès, USB, Thunderbolt, Bluetooth, caméras. |

## Deux modes de lecture

- **Simple** : des verdicts vert, orange ou rouge, sections repliées. Pensé pour tout le monde.
- **Expert** : plus de 240 métriques, radar d'alertes, commandes Terminal et guide de correction.

On passe de l'un à l'autre en un clic, et la préférence est mémorisée.

## Systèmes compatibles

| Système | Lancement |
|:--|:--|
| macOS Intel (2017 à 2020) | Application .app et lanceur bash. macOS Ventura 13 ou plus récent recommandé. Python 3.9+ requis. |
| macOS Apple Silicon (M1 à M4) | Application .app et lanceur zsh. |
| Windows 10 / 11 (x64) | Double-clic sur `SENTINEL.bat`. Python 3.9+ requis. |
| Linux (Ubuntu 20.04+, Debian 11+, Fedora 36+) | Script `sentinel.sh` et lanceur .desktop. |

## Démarrer

1. Ouvrez la page [Versions](https://shamsetdean.github.io/sentinel/versions.html) et téléchargez l'archive correspondant à votre système.
2. Décompressez-la et lancez SENTINEL selon le tableau ci-dessus.
3. Le rapport s'ouvre dans votre navigateur. Il reste sur votre machine.

Documentation complète : [docs](https://shamsetdean.github.io/sentinel/docs.html).

## Confidentialité

Aucune collecte, aucun traceur, aucun envoi de données. Voir la [politique de confidentialité](https://shamsetdean.github.io/sentinel/privacy.html).

## Licence

© 2026 Anthropotech Lab — Tous droits réservés. Voir [LICENSE](LICENSE) et [DISCLAIMER.md](DISCLAIMER.md).

---

<p align="center"><sub>Un projet <a href="https://shamsetdean.github.io/anthropotechlab/">Anthropotech Lab</a> · Si SENTINEL vous est utile, une étoile sur ce dépôt aide à le faire connaître.</sub></p>
