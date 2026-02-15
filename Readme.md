<h1 align="center">السيرة العَطِرَة (Sira Aterah) 🕌</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white" alt="Flutter Badge"/>
  <img src="https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white" alt="Dart Badge"/>
  <img src="https://img.shields.io/badge/Base%20de%20donn%C3%A9es-SQLite-003B57?style=for-the-badge" alt="SQLite Badge"/>
  <img src="https://img.shields.io/badge/Donn%C3%A9es-100%25%20Hors--Ligne-success?style=for-the-badge" alt="Privacy Badge"/>
</p>

<p align="center">
  <strong>Une application mobile éducative premium dédiée à l'apprentissage de la biographie du Prophète Muhammad (ﷺ).</strong>
</p>

---

## 📖 À propos du projet

**السيرة العَطِرَة (Sira Aterah)** est une application interactive conçue pour rendre l'apprentissage de la Sira accessible, agréable et immersif. Développée avec passion, elle offre une interface utilisateur élégante (UI/UX) et un système d'apprentissage gamifié pour les utilisateurs de tous âges.

L'application a été pensée avec une priorité absolue donnée à la **confidentialité** : elle fonctionne entièrement hors-ligne, ne contient aucune publicité et ne collecte aucune donnée personnelle.

## ✨ Fonctionnalités Principales

* 🌍 **Multilingue :** Contenu intégralement traduit et disponible en **Arabe, Français et Anglais**.
* 📚 **Contenu Riche (21 Chapitres) :** Un parcours chronologique complet, allant de "La Lignée Pure" jusqu'au "Sermon d'Adieu".
* 🏆 **Quiz Interactifs (Parcours Sira) :** Testez vos connaissances après chaque chapitre avec un système de progression par niveaux verrouillés/déverrouillés.
* 👤 **Profil Utilisateur :** Suivi en temps réel de votre progression (Nombre de chapitres lus / 21) et de votre score total aux quiz.
* 🎨 **7 Thèmes Visuels Personnalisés :** Adaptez l'application à vos goûts : 
  * 🟢 Dôme Vert
  * 🟤 Sahara
  * 🔵 Andalousie
  * 🔴 Grenade
  * 🌑 Moderne (Mode Sombre)
  * 🌿 Olivier
  * 🟣 Royal (Violet & Or)

## 📱 Aperçu de l'Application

*(Remplacez ces images par les liens réels de vos captures d'écran dans votre dossier GitHub `assets/img/`)*

<p align="center">
  <img src="img1.jpg" width="200" alt="Profil et Thèmes"/>
  <img src="img5.jpg" width="200" alt="Liste des Chapitres"/>
  <img src="img3.jpeg" width="200" alt="Parcours Sira"/>
  <img src="img2.jpg" width="200" alt="Quiz Interactif"/>
</p>

## 🛠️ Stack Technique

* **Framework :** [Flutter](https://flutter.dev/)
* **Langage :** Dart
* **Base de données :** `sqflite` (Pour la persistance des scores, des chapitres lus et du thème choisi).
* **Gestion d'état :** `provider` (SiraProvider, QuizProvider, ThemeProvider).
* **Ressources :** Fichier source centralisé au format `.json` pour faciliter la mise à jour des 3 langues.

## 🚀 Installation & Exécution locale

Si vous souhaitez cloner et exécuter ce projet localement :

1. **Cloner le dépôt :**
   ```bash
   git clone [https://github.com/votre-nom-utilisateur/sira-aterah.git](https://github.com/votre-nom-utilisateur/sira-aterah.git)