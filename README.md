# HIRT Coach - Projet Full-Stack

Ce projet est une application full-stack comprenant :
- Backend : Spring Boot + Gradle
- Frontend : Vue 3 + Vite
- Base de données : MySQL (prévu pour plus tard)

## Structure du projet

hirt-coach/
├── backend/      # Code backend Spring Boot
├── frontend/     # Code frontend Vue 3
└── README.md     # Ce fichier

## Instructions générales

- Pour lancer le backend : voir backend/README.md
- Pour lancer le frontend : voir frontend/README.md
- La base de données MySQL sera configurée plus tard.

# HIRT Coach Ultimate

🎯 **Objectif**  
HIRT Coach Ultimate est une application interactive et sécurisée pour des séances HIRT (High-Intensity Resistance Training).  
Elle combine personnalisation, gamification, suivi des performances et intégration IA pour offrir une expérience complète de coaching.

---

## 📦 1️⃣ Architecture technique

### Backend – Java Spring Boot

**Entities**  

| Entity        | Description |
|---------------|------------|
| User          | id, username, email, passwordHash, createdAt, updatedAt, firstname, secondname, address, phone number |
| UserProfile   | age, poids, taille, sexe, niveauFitness, objectifs, allergies |
| SportProfile  | exercicesFavoris[], intensité, toursMax, repsMax, tempsRepos, rythmeMusicalFavori |
| SessionHIRT   | exos[], reps[], tempsExo[], tempsRepos[], musique[], caloriesEstimees |
| Stats         | totalExos, totalTours, totalTempsActif, totalTempsRepos, progression[], historiquesSessions[] |

**Controllers / Services**  

- `AuthController` : inscription, login, JWT auth  
- `ProfileController` : récupération / mise à jour des profils  
- `SessionController` : création, mise à jour, récupération des sessions HIRT  
- `StatsController` : calcul et affichage des statistiques et progression graphique  

**Sécurité**  

- Spring Security + JWT  
- Password hashing BCrypt  
- Routes protégées pour sessions et stats  
- RGPD compliant (gestion consentement, droit à l’oubli)  

**API Endpoints**  

| Endpoint             | Méthode | Description |
|---------------------|---------|-------------|
| /auth/register       | POST    | Inscription utilisateur |
| /auth/login          | POST    | Connexion + JWT |
| /profile             | GET/PUT | Récupération / mise à jour profil |
| /session             | POST    | Création séance HIRT |
| /stats               | GET     | Récupération statistiques |

---

### Frontend – Vue 3

**Pages principales**  

- Login / Register : création compte privé  
- Profil Utilisateur : saisie complète + profil sportif  
- HIRT Coach : full screen + animations + musique  
- Stats / Historique : graphique progression, calories, tours, exos  
- Paramètres Musique : MP3 locaux, shuffle, volume  

**Composants HIRT Coach**  

- `ExoCard.vue` : animation GIF + timer  
- `ProgressBar.vue` : barre de progression totale  
- `Timer.vue` : chrono exo/repos  
- `Motivation.vue` : messages dynamiques, sons gong/applaudissements  
- `MusicPlayer.vue` : contrôle lecture locale  

**Responsive** : PC, tablette, smartphone

---

## 📋 2️⃣ Création du profil utilisateur

Chaque utilisateur complète trois formulaires principaux + biométrique + profil sportif spécifique.  
Une aide humoristique est affichée pour chaque étape.

| Formulaire          | Champs                                               | Aide humoristique |
|--------------------|----------------------------------------------------|-----------------|
| Base               | Pseudo, email, mot de passe                        | "Choisis un pseudo badass 😎" |
| Info perso         | Nom, prénom (optionnel), âge, sexe                 | "Ton âge reste secret… mais utile pour calculer combien de burpees tu peux survivre 🏋️‍♂️" |
| Contact / sécurité | Email secondaire, téléphone, question de sécurité / captcha | "On ne spamm’ pas, sauf si tu veux un rappel quotidien pour transpirer 💦" |
| Biométrique        | Poids, taille, objectifs, allergies               | "Ne mens pas, ton coach n’aime pas les surprises 😏" |
| Sportif spécifique | Exercices favoris, intensité, tours/reps max, temps de repos, rythme musical | "Choisis si tu veux devenir Hulk ou transpirer comme un panda 🐼" |

---

## ⚡ 3️⃣ Fonctionnalités HIRT Coach

- Full screen coach : couleurs et animations selon phase (exercice, repos, fin tour)  
- Séance dynamique : sélection d’exos, tours, reps, repos  
- Musique locale : playlist avec pause, shuffle, volume  
- Messages motivants et sons fun : gong début exo/repos, applaudissements fin tour / séance  
- Statistiques détaillées : total exos, tours, temps actif/repos  
- Historique multi-sessions : backend + LocalStorage en backup  
- IA : suggestions de séances adaptées au profil et historique (COMET API)  
- Gamification : badges, niveaux, défis  
  - Exemples de badges : Rookie, Machine, HIRT Hero, Iron Beast  

---

## 🎮 4️⃣ UX / UI & Fun

- Avatar humoristique + messages contextuels  
- Commandes vocales : Pause, Next, Stop  
- GIFs et animations pour chaque étape de création et séance  
- Mode dark / light  
- Accessibilité : compatibilité lecteurs d’écran  
- Mode Challenge : finir la séance le plus vite possible  
- Mode Visual Fun : couleurs et animations selon rythme  

---

## 📊 5️⃣ Statistiques & Historique

- Total exos et tours effectués  
- Temps actif et temps de repos  
- Calories approximatives selon profil biométrique  
- Graphiques : progression par séance (barres, lignes)  
- Sauvegarde multi-sessions côté serveur + LocalStorage  

---

## 🏗 6️⃣ Roadmap projet

| Version | Fonctionnalités |
|---------|----------------|
| MVP     | Profil utilisateur complet, séances basiques, timer + messages motivants, sauvegarde locale + backend, avertissement santé |
| Beta    | IA proactive, gamification badges/niveaux, commandes vocales, graphiques de progression |
| Premium | Notifications smartphone, intégration Spotify/Youtube, classements sociaux, tarification/abonnement |

---

## 🛡 7️⃣ Sécurité & Prévention

- Avertissement santé obligatoire avant la première séance  
- Contrôle de l’intensité selon profil sportif  
- Boutons visibles : Pause / Stop / Next  
- Messages de rappel pour repos et échauffement  
- RGPD compliant (gestion consentement, suppression des données)  

---

## 💡 8️⃣ Évolutions futures

- Ajouter facilement de nouveaux matériels/exercices (corde à sauter, TRX, kettlebell…)  
- IA plus avancée : adaptation en temps réel selon performance et fatigue  
- Graphiques avancés et analyses supplémentaires  
- Notifications et rappels smartphone  
- Intégration Spotify / Youtube complète  

---

## ✅ Notes pour les développeurs

- Backend prêt pour multi-utilisateurs et JWT sécurisé  
- Frontend modulable et responsive  
- LocalStorage pour résilience offline  
- Facile à étendre pour nouveaux composants et exos  

---

HIRT Coach Ultimate est conçu pour être immersif, fun et sécurisé, tout en donnant à chaque utilisateur un suivi complet et une expérience de coaching personnalisée.

# hirtcoach
