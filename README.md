# 📘 Plateforme de gestion de présence universitaire

## 📌 Description
Ce projet consiste à développer une plateforme numérique de gestion de présence destinée aux établissements universitaires.  
L’application permet d’enregistrer la présence des étudiants lors des séances de cours et de consulter l’historique des présences via une interface graphique.

Le projet respecte une architecture en couches (Métier / DAO / Accès BD) et utilise une base de données relationnelle PostgreSQL.

---

## 🛠 Technologies utilisées
- Java 17
- JavaFX (interface graphique)
- PostgreSQL
- JDBC (PreparedStatement)
- Eclipse IDE
- GitHub

---

## 🧱 Architecture du projet
Le projet est structuré selon une architecture en couches :

- **model** : classes métier (Etudiant, Seance, Presence, etc.)
- **dao** : accès aux données (DAO)
- **service** : logique métier
- **ui** : interfaces JavaFX
- **db** : gestion de la connexion à la base (Singleton)

---

## 🗄 Base de données
SGBD : PostgreSQL  

Tables principales :
- etudiant
- cours
- seance
- presence
- enseignant
- salle

Les accès à la base sont sécurisés via des requêtes préparées (PreparedStatement).

---

## 🧩 Fonctionnalités
- Ajout manuel des données (étudiants, séances, cours)
- Pointage de présence d’un étudiant
- Prévention du double pointage
- Consultation de la liste des présences
- Interface graphique JavaFX

---

## ▶️ Exécution du projet
1. Ouvrir le projet dans Eclipse
2. Vérifier la configuration JavaFX
3. Lancer la classe :


---

## 🔒 Sécurité
- Utilisation de PreparedStatement
- Gestion des exceptions
- Séparation des responsabilités (DAO / Service / UI)

---

## 🎓 Contexte académique
- Université : LIU – Mauritanie
- Niveau : L3 – DABB
- Module : Programmation Java / J2EE
- Sujet : Plateforme de gestion de présence universitaire

---

## 👤 Auteur
- Nom : (Mohaned bouha khlil)
- Année universitaire : 2025–2026
- LIU
# PresenceUniversitaire
