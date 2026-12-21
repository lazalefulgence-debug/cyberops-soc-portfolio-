# Wazuh – Détection des tentatives de force brute SSH et investigation des journaux

## 1. Présentation du projet

Ce laboratoire pratique consiste à utiliser Wazuh pour découvrir les possibilités de surveillance et d'analyse des événements de sécurité d'un système Linux.

L'objectif est de comprendre comment un analyste SOC peut examiner les tentatives d'authentification SSH, identifier des comportements suspects et rechercher des indices d'une éventuelle attaque par force brute.

## 2. Environnement technique

- **SIEM :** Wazuh
- **Système d'exploitation :** Ubuntu 24.04
- **Environnement de virtualisation :** VMware Workstation Pro
- **Source des journaux :** `/var/log/auth.log`
- **Service étudié :** OpenSSH (SSH)

## 3. Objectifs du laboratoire

- Découvrir l'interface de surveillance de Wazuh.
- Examiner les événements de sécurité d'un agent Linux.
- Analyser les journaux d'authentification SSH.
- Identifier les connexions réussies et les tentatives échouées.
- Comprendre les indicateurs possibles d'une attaque par force brute.
- Apprendre à interpréter les alertes sans tirer de conclusions hâtives.

## 4. Analyse des journaux Linux

Le fichier `/var/log/auth.log` permet de consulter les événements liés à l'authentification.

### Commandes utilisées

Afficher les authentifications réussies :

```bash
sudo grep "Accepted" /var/log/auth.log
```

Afficher les échecs d'authentification :

```bash
sudo grep "Failed password" /var/log/auth.log
```

Afficher les utilisateurs inexistants ciblés :

```bash
sudo grep "Invalid user" /var/log/auth.log
```

Compter les adresses IP associées aux échecs SSH :

```bash
sudo grep -E 'sshd\[[0-9]+\]: Failed password' /var/log/auth.log | awk '{for(i=1;i<=NF;i++) if($i=="from") print $(i+1)}' | sort | uniq -c
```

## 5. Simulation contrôlée

Des tentatives de connexion SSH échouées ont été générées depuis la machine locale vers elle-même.

L'objectif était d'observer les traces laissées par ces tentatives dans les journaux Linux.

Les événements examinés comprenaient notamment :

- Des tentatives de connexion avec un utilisateur inexistant.
- Des échecs d'authentification SSH.
- Des informations sur l'adresse IP source.

**Observation :** les tentatives provenaient de `127.0.0.1`, l'adresse de bouclage local (localhost). Il s'agissait donc d'une simulation locale et non d'une attaque provenant d'une machine externe.

## 6. Investigation avec Wazuh

L'interface Wazuh a été utilisée pour :

- Consulter les événements remontés par l'agent Ubuntu.
- Examiner les événements système.
- Rechercher des événements liés aux activités SSH et aux authentifications.
- Observer les informations disponibles dans les détails des événements.

Un événement concernant la création du compte système `sshd` a également été examiné. Il était associé à la technique MITRE ATT&CK **T1136 – Create Account**.

Ce compte est utilisé par le service OpenSSH. Sa présence ne constitue pas, à elle seule, une preuve d'activité malveillante.

**Point à approfondir :** la remontée des événements SSH échoués dans Wazuh doit encore être vérifiée spécifiquement.

## 7. Analyse de sécurité

Plusieurs échecs d'authentification provenant d'une même adresse IP peuvent constituer un indicateur d'une possible attaque par force brute.

Cependant, il est important de corréler plusieurs éléments avant de conclure :

- Le nombre de tentatives échouées.
- La fréquence des tentatives.
- L'adresse IP source.
- Le compte utilisateur ciblé.
- L'existence éventuelle d'une connexion réussie après les échecs.
- Les activités observées après une connexion réussie.

Une connexion réussie après plusieurs échecs peut justifier une investigation plus approfondie.

## 8. Mesures de sécurité recommandées

- Utiliser des mots de passe robustes.
- Privilégier l'authentification SSH par clé.
- Limiter les accès SSH aux utilisateurs autorisés.
- Surveiller régulièrement les journaux d'authentification.
- Mettre en place des alertes adaptées dans le SIEM.
- Examiner rapidement les activités inhabituelles.

## 8. Captures d'écran du laboratoire

### 8.1 Journaux d'authentification SSH

Cette capture présente les événements d'authentification SSH enregistrés dans les journaux Linux.

![Journaux d'authentification SSH](screenshots/01-journal-authentification-ssh.png)

### 8.2 Analyse des échecs SSH par adresse IP

Cette capture présente l'identification et le comptage des tentatives de connexion SSH échouées par adresse IP.

![Analyse des échecs SSH](screenshots/02-analyse-echecs-ssh-par-ip.png)

### 8.3 Analyse de la création du compte système sshd

Cette capture présente un événement de création du compte système `sshd` observé dans Wazuh.

![Création du compte sshd](screenshots/03-analyse-creation-compte-sshd.png)

### 8.4 Supervision des événements dans Wazuh

Cette capture présente les événements remontés par l'agent Ubuntu dans l'interface Wazuh.

![Supervision Wazuh](screenshots/04-supervision-evenements-wazuh.png)


## 9. Compétences développées

- Utilisation de Wazuh.
- Surveillance des événements de sécurité.
- Analyse des journaux Linux.
- Investigation des authentifications SSH.
- Identification des indicateurs d'une possible force brute.
- Initiation à l'analyse SOC.
- Sensibilisation à MITRE ATT&CK.

## 10. Conclusion

Ce laboratoire m'a permis de découvrir une démarche d'investigation utilisée dans un environnement SOC.

J'ai appris à examiner les journaux d'authentification Linux, à identifier des tentatives de connexion échouées et à comprendre comment un SIEM comme Wazuh peut contribuer à la surveillance de la sécurité d'un système.

Ce projet constitue une première étape dans le développement de mes compétences pratiques en cybersécurité et en analyse SOC.


## 11. Captures d'écran du laboratoire

### 1. Journaux d'authentification SSH
![Journaux SSH](captures%20d%E2%80%99%C3%A9cran/01-journal-authentification-ssh.png)

### 2. Analyse des échecs SSH par adresse IP
![Analyse des échecs SSH](captures%20d%E2%80%99%C3%A9cran/02-analyse-echecs-ssh-par-ip.png)

### 3. Analyse de la création du compte SSHD
![Création du compte SSHD](captures%20d%E2%80%99%C3%A9cran/03-analyse-creation-compte-sshd.png)

### 4. Supervision des événements dans Wazuh
![Supervision Wazuh](captures%20d%E2%80%99%C3%A9cran/04-supervision-evenements-wazuh.png)
