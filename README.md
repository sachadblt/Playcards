<div align="center">

# 🃏 Playcards

**Des jeux de cartes et de casino multijoueurs en temps réel, entre amis ou en classé.**
Ouvre une table en deux secondes, partage le code, et joue sur ton téléphone ou ton PC.

[![Jouer maintenant](https://img.shields.io/badge/▶_Jouer_maintenant-table--de--cartes.vercel.app-1f8a4c?style=for-the-badge)](https://table-de-cartes.vercel.app)

![Temps réel](https://img.shields.io/badge/temps_réel-Supabase_Realtime-3ECF8E?style=flat-square&logo=supabase&logoColor=white)
![Hébergement](https://img.shields.io/badge/hébergé_sur-Vercel-000?style=flat-square&logo=vercel)
![Mobile](https://img.shields.io/badge/mobile_&_PC-PWA-5A0FC8?style=flat-square&logo=pwa&logoColor=white)
![Langue](https://img.shields.io/badge/langue-français-0055A4?style=flat-square)

<!-- Remplace par une vraie capture ou un GIF de partie -->
<img src="docs/hero.gif" alt="Une partie de Texas Hold'em sur Playcards" width="820">

</div>

---

## ✨ En bref

- **Zéro installation** : un lien, un code de table à 4 lettres, et tout le monde est assis.
- **Temps réel** : chaque carte jouée apparaît instantanément chez tous les joueurs.
- **Pensé pour le mobile** : glisser-déposer, gestes tactiles, animations fluides à 60 images/s.
- **Anti-triche par conception** : le serveur fait autorité, personne ne voit les cartes des autres ni l'ordre de la pioche.
- **Gratuit** : on progresse en jouant. Les achats ne concernent que des cosmétiques.

---

## 🎮 Les jeux

### Parties privées (non classé)
Crée une table, invite tes amis, choisis un jeu. Les règles sont appliquées automatiquement, ou bien passe en **mode libre** et joue comme avec un vrai paquet.

| Cartes | Ambiance | Casino |
|---|---|---|
| ♠️ Texas Hold'em | 🎴 **The One** (cartes de couleurs, +2, +4, inversion…) | 🎰 Blackjack |
| 🎴 Belote | 🕵️ **Agents Doubles** (jeu d'espions et de mots en équipes) | 🎡 Roulette européenne |
| 👑 Président | 🤥 Menteur | 🎯 Roue de la fortune |
| 🐒 Pouilleux | 👋 Bataille corse | 🐎 Courses hippiques |
| 🎱 Huit américain | ⚔️ Bataille | |

Tous les jeux ont un **résumé des règles** consultable en partie, des **confettis** pour les gagnants… et un petit effet de défaite pour les autres.

### 🏆 Mode classé
Des parties **publiques** contre de vrais joueurs, avec de l'argent virtuel classé.

- Un **capital de départ fixe**, une **mise à chaque partie** : tout perdre, c'est attendre les prochains coffres.
- **Recherche d'adversaires selon ton niveau sur chaque jeu** (cote par jeu, % de victoires, parties jouées).
- Pas d'adversaire disponible ? Des **bots** prennent le relais, avec une difficulté adaptée à ton niveau.
- **Chat en partie**, avec un filtre anti-grossièretés activable.

---

## 📅 Défis du jour

Chaque jour, **3 nouveaux défis** générés automatiquement, toujours différents :

> 🎡 roue à tourner · 🫙 combien de billes dans le bocal ? · 📐 devine l'angle · ♟️ problème d'échecs · ⛳ parcours de minigolf · 🎱 coup de billard · 🏎️ course contre un fantôme · 🌍 où a été prise cette photo ? · et bien d'autres…

- Toujours aux mêmes adresses : **`/defi1`**, **`/defi2`**, **`/defi3`**.
- **Partage ton score** à tes amis avec un lien : « Fais mieux que moi ! »
- Les défis des **jours passés** restent jouables, pour le plaisir.
- Réussis un défi **à la perfection** pour décrocher des 💎 gemmes.

---

## 🎁 Progression et récompenses

| | |
|---|---|
| 📦 **Coffres** | Un nouveau coffre toutes les quelques heures : coins, cosmétiques, et parfois des gemmes. |
| ⭐ **Niveaux** | De l'XP à chaque partie, et une récompense à chaque palier. |
| 🏅 **Succès** | Plus de 100 succès à débloquer, dont certains secrets. |
| 📊 **Classements** | Global, par jeu, entre amis, par club et par saison. |
| 📈 **Statistiques** | Parties jouées, % de victoires, meilleures séries, gains… sur chaque jeu. |

## 🎨 Cosmétiques et boutique

Montre ton style à toute la table :

**dos de cartes · tapis · jetons · sons · effets de victoire · pseudo en couleur ou en dégradé animé · avatars, cadres et accessoires · titres · emotes · thèmes de table**

Des raretés de *commun* à *légendaire*, à gagner en jouant ou à acheter dans la **boutique** en 💎 gemmes, avec une vitrine renouvelée chaque jour.

## 👥 Social

- **Profil** personnalisable, visible par les autres joueurs.
- **Amis** et **chat privé**.
- **Clubs** pour jouer en groupe (les défis de club arrivent bientôt).
- Connexion **Google** ou email, avec un **pseudo unique**.

---

## 📸 Aperçu

<!-- Ajoute tes captures dans docs/ et remplace les noms de fichiers -->
<div align="center">
<img src="docs/screen-table.png" alt="Table de jeu" width="270">
<img src="docs/screen-defis.png" alt="Défis du jour" width="270">
<img src="docs/screen-profil.png" alt="Profil et cosmétiques" width="270">
</div>

---

## 🛠️ Sous le capot

| Couche | Technologie |
|---|---|
| Interface | JavaScript natif (sans framework), rendu des cartes en CSS 3D, animations FLIP sur le GPU |
| Temps réel | Supabase Realtime (diffusion d'une vue personnalisée par joueur) |
| Logique de jeu | Moteur de règles pur et partagé, exécuté côté serveur dans les Edge Functions Supabase |
| Données et comptes | PostgreSQL (Supabase) avec Row Level Security, Supabase Auth (Google + email) |
| Hébergement | Vercel, déploiement continu depuis GitHub |

**Quelques choix techniques :**
- **Le serveur fait autorité** : chaque joueur reçoit une vue filtrée de la table. Les mains adverses et l'ordre de la pioche ne quittent jamais le serveur.
- **Cartes impossibles à pister** : leurs identifiants sont régénérés à chaque mélange.
- **Défis générés à partir de la date** : tout le monde a les mêmes défis le même jour, sans intervention humaine, et les scores sont vérifiés côté serveur.
- **Zéro image, zéro fichier son** pour les cartes : tout est dessiné en CSS et synthétisé à la volée, pour un chargement quasi instantané.

---

<div align="center">

**[▶ Jouer sur Playcards](https://table-de-cartes.vercel.app)**

<sub>Le code source de Playcards est privé. Ce dépôt est une vitrine du projet.<br>
Les noms et illustrations des jeux sont originaux et ne sont affiliés à aucune marque existante.</sub>

</div>
