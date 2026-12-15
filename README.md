# LPIC-3A Security – Linux Server Hardening

## 1. Contexte et objectifs du projet

Ce projet consiste à sécuriser un serveur Linux en appliquant plusieurs mécanismes complémentaires de protection.

### Objectifs principaux

**01 – Contrôler les accès**
- Limiter les connexions non autorisées.
- Renforcer l'authentification SSH.

**02 – Réduire les attaques**
- Filtrer les connexions entrantes avec UFW.
- Ralentir les tentatives de connexion répétées sur SSH avec Fail2ban.

**03 – Tracer les événements**
- Surveiller les modifications des fichiers sensibles avec Auditd.
- Réaliser un audit de sécurité du système.

## 2. Démarche suivie

- Préparer et mettre à jour une machine virtuelle Ubuntu.
- Configurer UFW, Fail2ban et le service OpenSSH.
- Ajouter des règles Auditd pour surveiller les changements sensibles.
- Évaluer le niveau de sécurité avec Lynis.

## 3. Outils utilisés

| Outil | Rôle |
|---|---|
| Ubuntu | Système d'exploitation du serveur |
| UFW | Pare-feu |
| Fail2ban | Protection contre les tentatives répétées |
| OpenSSH | Sécurisation des connexions distantes |
| Auditd | Surveillance et traçabilité |
| Lynis | Audit de sécurité |

## 4. Résultat visé

Obtenir un serveur Linux dont les accès sont contrôlés, les événements surveillés et la configuration évaluée à l'aide d'outils de sécurité complémentaires.

## 5. Présentation du projet

La présentation complète du projet est disponible dans les deux formats :

- 📄 [Consulter la présentation (PDF)](projet_LPIC.pdf)
- 📊 [Télécharger la présentation (PowerPoint)](projet_LPIC.pptx)

- PDF : `Presentation-LPIC-Security.pdf`
- PowerPoint : `Presentation-LPIC-Security.pptx`

## Auteur

Étudiante en Ingénierie Réseaux et Systèmes.
