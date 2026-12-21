# Planning Famille

Application web progressive (PWA) de planification familiale : événements partagés, tâches, pense-bêtes et assistant IA. Sans serveur ni dépendance : toutes les données restent sur votre appareil.

**Accès à l'application : [ikkiamonrah.github.io/gestion-familliale](https://ikkiamonrah.github.io/gestion-familliale/)**

## Fonctionnalités

- Vues Jour, Semaine et Mois : navigation précédent, suivant et aujourd'hui, jour actuel surligné, ouverture sur la vue du jour, filtre par membre sur toutes les vues, tâches à réaliser du jour affichées sous les événements de chaque colonne de la vue Semaine, vue Mois avec initiales de membres sur les tuiles et, sur smartphone en portrait, cellules compactes affichant le jour, la date avec son mois abrégé et une pastille ronde du nombre d'événements, zéro inclus
- Événements : titre, date de début, date de fin (événements sur plusieurs jours), heure, plusieurs membres par événement, catégorie, lieu et notes, avec mise en forme (gras, italique, souligné, listes, texte barré)
- Récurrences : aucune, chaque semaine, toutes les deux semaines, chaque mois, chaque année (anniversaires et rendez-vous fixes), la carte d'un anniversaire étant accentuée dans la vue Jour (dégradé et liseré d'accent, halo lumineux, badge Anniversaire, police agrandie), avec possibilité de modifier ou de supprimer une occurrence isolée sans toucher au reste de la série
- Recherche globale depuis le champ visible en en-tête : événements, tâches et pense-bêtes retrouvés par titre, lieu, notes ou catégorie, résultats cliquables
- Modèles d'événements : enregistrez un événement comme modèle depuis sa fenêtre, puis appliquez-le en un appui à la création (titre, heures, membres, catégorie, récurrence, lieu et notes, sans les dates)
- Détection de chevauchement : si un membre sélectionné a déjà un événement sur le créneau demandé, une confirmation permet d'enregistrer quand même ou d'annuler
- Membres avec pastille de couleur : ajout, renommage et suppression depuis les Réglages
- Tâches (titre, membre, priorité, échéance, notes) cochables en un appui, et pense-bêtes (texte, date, membre), avec statistiques
- Archive des tâches soldées et des pense-bêtes pris en compte, restauration en un appui
- Listes de courses partagées : plusieurs listes nommées avec sélecteur, création, renommage et suppression, articles avec quantité facultative, marqués récurrents ou ponctuels et regroupés en deux sections triées à acheter d'abord, article coché en un geste une fois pris, ajout d'un article en haut de la vue à droite du décompte, catalogue d'articles enregistrés réutilisables avec recherche, cases à cocher pour une sélection multiple et un ajout groupé, bouton tout décocher, suppression des articles pris en un bouton, liste active jointe au contexte de l'assistant IA, listes jointes à l'export JSON, à l'import et à la synchronisation GitHub
- Photos et pièces jointes sur les événements, les tâches et les pense-bêtes : photo compressée ou fichier (300 Ko maximum), vignette de prévisualisation sur les cartes, visionneuse plein écran ouverte d'un appui sur la photo
- Assistant IA (Mistral AI ou Google Gemini) : questions sur le planning et les tâches, contexte des deux semaines à venir joint à chaque question, clé API stockée uniquement sur l'appareil
- Réglages : thème sombre, clair ou système (sombre par défaut au premier lancement), gestion des membres, rappels par notification locale la veille et le jour même, export JSON, CSV et calendrier (.ics), import JSON, synchronisation GitHub, réinitialisation
- Application installable, fonctionne hors connexion, interface adaptative smartphone, tablette et ordinateur, template graphique Notion avec barre supérieure, recherche globale visible sur mobile, thème rapide, profil, en-tête de vue avec bouton d'ajout contextuel, rail latéral sur grand écran et cartes modernisées, fenêtres modales et visionneuse au-dessus du bandeau supérieur, notifications et confirmations internes, carte de mise à jour avec bouton Recharger, fermeture des fenêtres par la touche Échap

## Historique des mises à jour

Seules les deux dernières mises à jour sont conservées ici pour simplifier la lecture.

- 1.1.14 : partie haute alignée sur Notion : recherche globale visible sur mobile, profil, en-tête de vue avec titre et bouton d'ajout contextuel
- 1.1.13 : Listes de courses nommées multiples, cases à cocher pour sélectionner plusieurs articles enregistrés et les ajouter groupément, avec création, renommage et suppression des listes

## Installation

1. Ouvrez l'adresse de l'application dans votre navigateur.
2. Ajoutez-la à votre écran d'accueil : elle s'installe comme une application et fonctionne hors connexion.

## Sauvegarde des données

- Les données sont enregistrées dans le stockage local du navigateur, par appareil ; l'application fonctionne intégralement hors ligne.
- Export de la sauvegarde en JSON, en CSV et en calendrier (.ics), import JSON après confirmation, depuis les Réglages.
- Synchronisation GitHub : envoi et récupération manuels, récupération automatique à l'ouverture, sauvegarde automatique toutes les 5 minutes, jeton stocké uniquement sur l'appareil.
- Pensez à exporter régulièrement une sauvegarde JSON depuis les Réglages.

## Structure du dépôt

- `index.html` : l'application complète (HTML, CSS et JavaScript dans un seul fichier)
- `sw.js` : service worker assurant le cache et le fonctionnement hors connexion
- `manifest.webmanifest`, `icon.svg`, `icon-192.png`, `icon-512.png` : manifeste et icônes PWA
- `scripts/icones.js` et `.github/workflows/icones.yml` : génération et publication automatiques des icônes PNG

## Confidentialité

- Vos données (événements, tâches, pense-bêtes, réglages) sont enregistrées dans le stockage local de votre navigateur et ne quittent jamais votre appareil.
- Aucune donnée n'est envoyée à un serveur tiers, sauf aux services que vous configurez : API Mistral AI ou Gemini (assistant), et GitHub (synchronisation des sauvegardes).

## Avertissement

Les réponses de l'assistant IA sont générées automatiquement : vérifiez-les avant de vous en servir.
