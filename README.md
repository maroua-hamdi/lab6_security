#  LAB 6 : Analyse statique d’un APK avec MobSF (VM Mobexler)

##  Objectif du TP

L’objectif de ce TP est d’utiliser l’outil **MobSF (Mobile Security Framework)** afin de réaliser une **analyse statique d’une application Android (APK)**.
Cette analyse permet d’identifier les vulnérabilités potentielles sans exécuter l’application.

---

##  Environnement utilisé

* VMware Workstation
* VM Mobexler
* MobSF
* APK analysé : `app-debug.apk`

---

## 🚀 Étapes réalisées

### 1. Lancement de MobSF

* Démarrage de MobSF via terminal
* Accès via navigateur : `http://127.0.0.1:8000`
* Vérification de l’interface web

---

### 2. Import de l’APK

* Transfert du fichier APK vers la VM
* Upload via **Upload & Analyze**
* Lancement de l’analyse statique

---

### 3. Analyse du Manifest et des permissions

* Identification des informations :

  * Nom de l’application
  * Package
  * Version
* Analyse des permissions sensibles
* Vérification des composants exportés

---

### 4. Analyse de la configuration réseau

* Vérification de :

  * `usesCleartextTraffic`
  * Configuration réseau
* Identification des endpoints

---

### 5. Analyse du code et des ressources

* Détection des vulnérabilités :

  * Debug activé
  * Backup autorisé
* Analyse des secrets et URLs

---

### 6. Corrélation avec OWASP MASVS

* Association des vulnérabilités aux standards OWASP
* Identification des risques

---

### 7. Export du rapport

* Génération du rapport PDF
* Analyse des résultats

---

### 8. Rédaction du mini rapport

* Synthèse des vulnérabilités
* Évaluation du niveau de sécurité

---

##  Résultats obtenus

###  Score de sécurité

* Score global : **36/100**
   Niveau de sécurité faible

---

###  Vulnérabilités détectées

####  High

* Application installable sur une version Android vulnérable
* Mode debug activé (`android:debuggable=true`)

####  Warning

* Backup autorisé (`allowBackup=true`)
* Broadcast Receiver exposé

---

##  Captures de réalisation

###  1. Interface de connexion MobSF

![WhatsApp Image 2026-03-28 at 16 56 33](https://github.com/user-attachments/assets/bc8b5aa4-81a6-4998-90c9-ce31bea43700)


---

###  2. Résultat global de l’analyse

![WhatsApp Image 2026-03-28 at 21 28 58](https://github.com/user-attachments/assets/1c7aae69-a142-40b2-aa8e-bd890e253844)


---

###  3. Analyse du Manifest

![WhatsApp Image 2026-03-28 at 21 28 05](https://github.com/user-attachments/assets/084673f0-2bb6-4eb4-aedb-b16b12cb6d2a)


---

###  4. Analyse du code et vulnérabilités

![WhatsApp Image 2026-03-28 at 21 29 55](https://github.com/user-attachments/assets/2cf08ebb-551f-40bf-b8ec-905409ba84ec)


---

##  Analyse critique

L’application présente plusieurs vulnérabilités critiques :

* Activation du mode debug → risque d’ingénierie inverse
* Autorisation de backup → fuite de données possible
* Version Android faible → exposition à des failles connues
* Composants exportés → accès externe non contrôlé

---

##  Conclusion

Ce TP a permis de :

* Comprendre le fonctionnement de MobSF
* Identifier les vulnérabilités d’une application Android
* Appliquer les standards OWASP
* Générer un rapport de sécurité

 L’application analysée présente un **niveau de sécurité faible** et nécessite des corrections pour être utilisée en production.

---

