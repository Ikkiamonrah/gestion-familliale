# Planning Famille

Application web progressive (PWA) de planification familiale : événements partagés, tâches, pense-bêtes et assistant IA. Fonctionne sur mobile et ordinateur, entièrement dans le navigateur. Toutes les données restent sur votre appareil.

**Accès à l'application : [ikkiamonrah.github.io/gestion-familliale](https://ikkiamonrah.github.io/gestion-familliale/)**

## Fonctionnalités

### Vues
- Vue Jour : événements du jour, tâches à réaliser et pense-bêtes du jour, sur une même page
- Vue Semaine : sept colonnes, jour actuel surligné, toutes les tuiles d'une ligne de même hauteur
- Vue Mois : événements en pastilles compactes, clic sur un jour pour ouvrir la vue Jour de cette date
- Navigation précédent, suivant et aujourd'hui ; ouverture sur la vue du jour
- Filtre par membre sur toutes les vues

### Événements
- Fiche complète : titre, date de début, date de fin (événements sur plusieurs jours), heure, membres (plusieurs membres par événement), catégorie (École, Travail, Sport, Santé, Loisirs, Courses, Autre), lieu et notes
- Mise en forme du titre et des notes (gras, italique, souligné, listes, texte barré)
- Récurrences : aucune, chaque semaine, toutes les deux semaines, chaque mois
- Membres avec pastille de couleur, ajout, renommage et suppression depuis les Réglages

### Tâches et pense-bêtes
- Tâches : titre, membre, priorité (basse, normale, haute), échéance et notes, cochables en un appui
- Pense-bêtes : texte, date et membre (ou tous)
- Archive : tâches soldées et pense-bêtes pris en compte, restauration en un appui
- Vue Tâches et vue Remarques avec statistiques (à faire, membres, pense-bêtes)

### Photos et pièces jointes
- Photo ou fichier joint (300 Ko maximum) sur les événements, tâches et pense-bêtes ; la photo est compressée automatiquement
- Vignette de prévisualisation sur les cartes et dans la fiche de saisie ; un appui sur la photo ouvre une visionneuse plein écran, fermeture au toucher ou avec la touche Échap

### Assistant IA
- Onglet dédié : posez des questions sur le planning et les tâches (fournisseur au choix, Mistral AI ou Google Gemini)
- Le contexte (date, membres, événements des deux semaines à venir, tâches et pense-bêtes actifs) accompagne chaque question
- La clé API est saisie dans les Réglages et reste stockée uniquement sur l'appareil

### Réglages
- Thème sombre, clair ou selon le système
- Gestion des membres : ajout, renommage, suppression
- Export de la sauvegarde en JSON, en CSV et en calendrier (.ics, avec récurrences), import JSON après confirmation
- Synchronisation GitHub : envoi et récupération manuels, récupération automatique à l'ouverture, jeton stocké uniquement sur l'appareil
- Réinitialisation : bouton rouge « Effacer toutes les données » après confirmation

### Interface
- Application installable, fonctionne hors connexion
- Interface adaptative : smartphone, tablette ou ordinateur, en portrait comme en paysage
- Notifications et confirmations internes (aucune boîte de dialogue native)
- Bandeau « Une nouvelle version est disponible » avec bouton Recharger

## Installation

1. Ouvrez l'adresse de l'application dans votre navigateur.
2. Ajoutez-la à votre écran d'accueil : elle s'installe comme une application et fonctionne hors connexion.

## Confidentialité

- Vos données (événements, tâches, pense-bêtes, réglages) sont enregistrées dans le stockage local de votre navigateur et ne quittent jamais votre appareil.
- Aucune donnée n'est envoyée à un serveur tiers, sauf aux services que vous configurez : API Mistral AI ou Gemini (assistant), et GitHub (synchronisation des sauvegardes).
- Pensez à exporter régulièrement une sauvegarde JSON depuis les Réglages.

## Structure du dépôt

- `index.html` : l'application complète (HTML, CSS et JavaScript dans un seul fichier)
- `sw.js` : service worker assurant le cache et le fonctionnement hors connexion
- `manifest.webmanifest`, `icon.svg`, `favicon.svg` : manifeste et icônes PWA
- `preview.html` : copie de contrôle utilisée pour la publication en deux temps

## Historique des mises à jour

- 1.0.86 : prévisualisation des photos, vignettes cliquables sur les cartes des tâches, pense-bêtes et événements, visionneuse plein écran
- 1.0.85 : service worker unifié et manifestes alignés (même code et même structure dans les trois applications)
- 1.0.84 : boutons Envoyer et Récupérer de la synchronisation GitHub en pleine largeur
- 1.0.83 : réglages GitHub harmonisés (icônes des boutons Envoyer et Récupérer, aide commune)
- 1.0.82 : harmonisation visuelle des Réglages (libellés, cases à cocher, champs GitHub, listes)
- 1.0.81 : raccourcis d'application (manifeste) et indicateur hors ligne dans le pied de page
- 1.0.80 : icône iOS (apple-touch-icon) et couleur de barre système suivant le thème
- 1.0.79 : icônes PWA en PNG 192/512 (maskable), manifeste basculé, cache enrichi
- 1.0.78 : carte de mise à jour « Mise à jour effectuée », saut de version et nouveautés mis en avant
- 1.0.77 : carte d'information de mise à jour enrichie (titre, notes de version, boutons)
- 1.0.76 : fenêtre interne d'ajout de membre, sans boîte de dialogue native

## Version

Version actuelle : 1.0.86

Le numéro de version et le nom du cache du service worker sont alignés (version 1.0.86, cache planning-famille-1.0.86) et s'incrémentent de concert à chaque publication.

Publiée sur GitHub Pages depuis la branche `main`.
