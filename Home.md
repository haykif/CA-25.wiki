# Projet CA25 : Contrôle d’Accès 2025 📡🔐

## 🎓 Contexte du Projet

Le projet **Contrôle d’Accès 2025** a pour objectif d'améliorer la gestion des accès à un local technique en remplaçant la clé mécanique existante par un système informatisé utilisant des cartes NFC.

---

## 📌 Objectifs

- Faciliter la gestion des autorisations d'accès
- Sécuriser les entrées du local technique informatique
- Offrir un suivi et une supervision en temps réel des accès et tentatives d’accès au local

---

## 📚 Fonctionnalités Principales

Le système est composé de plusieurs fonctionnalités divisées en différents cas d'utilisation (CU) :

### CU1 : Demande d’autorisation d’accès 📝
- Formulaire en ligne avec vérification d'email.
- Notifications et suivi des demandes.

### CU2 : Accéder au local 🔑
- Lecture et vérification des cartes NFC.
- Déverrouillage électronique de la porte.
- Horodatage et mémorisation des accès.

### CU3 : Superviser les accès au local 📊
- Tableau de bord pour l'administrateur.
- Gestion des autorisations, suspension d’accès.
- Consultation et historique détaillé des accès.

### CU4 : Surveiller l’état du local 🔍
- Détection de présence et alertes en cas d'accès non autorisé.
- Indicateurs lumineux externes signalant l'état du local.

---

## ⚙️ Contraintes Techniques

- Budget : **130 €**
- Matériel imposé :
  - Raspberry Pi (RPI)
  - Lecteur de carte NFC compatible RPI
  - Détecteur de présence compatible RPI
  - Gâche électrique
- Logiciels :
  - Système d'exploitation libre sur RPI
  - Serveur Linux avec serveur web au choix
  - Base de données MySQL
  - Langages de programmation orientés objet (au choix)
- Communication via Ethernet uniquement
- Solution finale opérationnelle d'ici fin mai 2025

---

## 🧑‍💻 Équipe du Projet

Le projet est porté par une équipe de 4 étudiants, chacun avec des responsabilités spécifiques :

| Étudiant | Responsabilité                            | Fonctions principales |
|----------|-------------------------------------------|-----------------------|
| 1        | Configuration réseau et sécurisation      | Gestion des demandes d’accès |
| 2        | Serveur web et SGBDR                      | Gestion des accès au local |
| 3        | Raspberry Pi et périphériques             | Gestion physique d'accès (cartes NFC, porte) |
| 4        | Raspberry Pi et périphériques             | Surveillance du local |

---

## 📈 Livrables attendus

- Cahier des charges et de recettes validés
- Prototypes matériels et logiciels opérationnels
- Documentation technique détaillée
- Guide d'installation et d'utilisation clair pour l'utilisateur final
- Formation du client à l'utilisation du système

---

## 🗓️ Jalons Importants

- Validation du cahier des charges
- Développement des prototypes
- Tests et validations
- Déploiement du système complet pour mai 2025

---

## 🛡️ Sécurité et Conformité

Le projet respectera strictement les normes de sécurité et de confidentialité, garantissant une solution fiable et conforme aux meilleures pratiques en vigueur.