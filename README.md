# Fiche de personnage D&D

Test de site simple vibecodé : une fiche de personnage Donjons & Dragons (5e) en une seule page HTML statique, pensée pour le téléphone et hébergée sur GitHub Pages.

**Démo : https://sebgamblin.github.io/dndsheet/**

## Fonctionnalités

**Fiche**
- Identité avec listes déroulantes (espèce, classe, niveau, historique, alignement) et option « Autre… » pour la saisie libre
- Caractéristiques, modificateurs, bonus de maîtrise, sauvegardes et 18 compétences (maîtrise / expertise)
- Classe d'armure calculée selon l'armure (légère, intermédiaire, lourde), le bouclier et les bonus
- Choisir une classe règle le dé de vie et la caractéristique d'incantation

**Dés**
- Lancer en touchant n'importe quel bonus : test, sauvegarde, compétence, initiative, attaque, dégâts
- Avantage / désavantage, dés d4 à d100, formule libre (`2d6+3`), historique des jets
- DD ou CA visé : chaque jet affiche « Réussi » ou « Raté » ; 20 naturel = coup critique (dés de dégâts doublés)
- Jet contre la mort automatisé (cases cochées, 1 et 20 naturels gérés)

**Combat et ressources**
- PV au compteur (boutons − / +, maintien pour répéter), PV temporaires affichés sur la barre
- Dés de vie, repos long, emplacements de sorts
- Attaques avec armes types pré-remplies
- Capacités et objets activables qui modifient la fiche (`ca+1, sauv+1`…)
- Bourse en pièces d'or et équipement

**Confort**
- Récapitulatif (PV, CA, or) qui reste visible en faisant défiler
- Affichage clair, sombre ou automatique, quatre thèmes illustrés (Royal, Forêt, Marin, Montagne) et avatar
- Plein écran (Android et ordinateur)
- Sauvegarde automatique dans le navigateur
- Export PDF A4 vectoriel, import / export JSON

## Technique

- Un seul fichier `index.html` : HTML, CSS et JavaScript sans framework ni étape de build
- [jsPDF](https://github.com/parallax/jsPDF) chargé depuis un CDN, seulement au moment de l'export PDF
- Polices Google Fonts (Cinzel, Alegreya Sans)
- Aucune donnée envoyée à un serveur : tout reste dans le `localStorage` du navigateur

Les règles reprennent les bases du SRD 5e (licence CC-BY 4.0).
