# Journal des prompts : Hand Force Eaubonne

**Auteur :** [Ton prénom et ton nom], Master 2 MELS, Université Paris Nanterre
**LLM utilisé :** Claude (Anthropic), dans l'application Claude.

> Ce journal reprend les prompts réellement envoyés pendant le projet. Relis-le et complète les analyses avec ce que tu as toi-même constaté et corrigé : le TP demande que tu restes l'auteur des choix.

---

## Étape 1 : idée et premier code

**Prompt 1.** « Peut tu me coder un site internet comme celui du CSME Eaubonne Handball » (avec le lien du site du club).
*Analyse :* Claude a repris la structure du site de référence (menu, prochain match, résultats, actualités, équipes, partenaires) sans copier le logo, les photos ni les textes. Les noms, scores et textes étaient inventés. [Ce que j'ai corrigé : à compléter.]

**Prompt 2.** « Tu peux me faire le faire en jaune et noir et rajouter des images et si tu peux me donner le prompt du code du site »
*Analyse :* Palette jaune et noir appliquée. Les images sont des illustrations en SVG, car la page ne pouvait pas charger de photos externes. [À compléter.]

**Prompt 3.** « Tu peux me donner le codage du site stp [...] que je puisse copier coller sur Visual Studio Code »
*Analyse :* Code complet fourni dans un bloc à copier.

## Étape 2 : adaptation aux consignes du professeur

**Prompt 4.** « Je veux créer un petit site web, qui présente un événement sportif (une course), et je veux générer trois pages [...] 3 pages html et une page css »
*Analyse :* Trois pages HTML et un fichier style.css partagé. Le contenu était inventé et à adapter.

**Prompt 5.** Consignes détaillées : page de présentation (étudiant, parcours, université), CSS séparé, trois images libres de droit, pages programme, informations pratiques et inscriptions.
*Analyse :* Passage à cinq pages. Claude a signalé qu'il ne pouvait pas télécharger de photos : les images étaient provisoires. [À compléter.]

**Prompt 6.** « La DA du site est blanche sans image moche c'est normal ? »
*Analyse :* Claude a vérifié le rendu et expliqué la cause probable : index.html ouvert depuis le zip sans l'avoir extrait, donc sans CSS ni images. Il a aussi refait des images mal cadrées. [Ce que j'ai constaté chez moi : à compléter.]

## Étape 3 : contenus personnels

**Prompt 7.** « Tu peux modifier les phrases à trou avec les infos que je te donne et la photo que je t'envoie » (avec mon parcours, mes deux stages et mon objectif professionnel).
*Analyse :* Texte et photo intégrés. Corrections : mon nom n'avait pas été donné, l'intitulé est devenu « Master 2 MELS », les cartes sur l'université sont restées générales et à vérifier.

## Étape 4 : sujet du TP « site vitrine »

**Prompt 8.** Envoi du PDF du sujet « TP – Création d'un site vitrine (M2 STAPS, Communication digitale) ».
*Analyse :* Restructuration en site multipage avec une feuille de style unique, des images avec texte alternatif, une page Informations en huit rubriques et une page Formulaire reliée à un Google Forms. Les chiffres sont des hypothèses pour un projet fictif.

## Étape 5 : changement de thème (salle de préparation physique handball)

**Prompt 9.** « Il faudrait que tu me fasses une modification sur le thème du site. Ce serait plus une salle de sport qui ferait des séances spécifiques handball. Est-ce que tu peux me faire des offres pour des séances ? »
*Analyse :* Claude a demandé le nom et la ville, puis proposé des types de séances et des offres. [Ce que j'ai choisi ou refusé : à compléter.]

**Prompt 10.** « La salle tu peux l'appeler comme tu veux. À Aubonne [Eaubonne], toutes les types de prépa physique, un peu liés au handball. Tu me fais des offres et tu peux me rajouter des photos de personnes qui font des exercices. »
*Analyse :* Claude a confirmé Eaubonne, proposé le nom « Hand Force Eaubonne » et dessiné des illustrations de personnes qui s'entraînent, faute de pouvoir télécharger des photos. J'enverrai mes propres photos pour les remplacer.

**Prompt 11.** « Ouais, vas-y » puis « Lance ».
*Analyse :* Claude a reconstruit les 8 pages (accueil, séances, offres, planning, infos pratiques, à propos, informations, formulaire) et l'ensemble des offres. Les tarifs sont fictifs, fixés après une recherche web de repères de prix de salles et de coaching dans la région. [Liens consultés et ajustements : à compléter.]

**Prompt 12.** « Rajoute-moi ces photos stp » (trois photos de salle de sport envoyées).
*Analyse :* Claude a converti les photos en JPEG et les a placées sur l'accueil (galerie) et sur la page Séances, avec un texte alternatif. Il a signalé que les photos sont petites (environ 400 pixels de large) et que leur source et leur licence sont à vérifier. [Source et licence que j'ai trouvées : à compléter.]

**Prompt 13.** « Remplace l'image que tu as créée Hand Force par celle-là et remplace les images des exos que tu as créées par les 3 autres images » (quatre photos envoyées).
*Analyse :* Claude a remplacé l'illustration d'accueil par la photo Pexels (tapis de course) et les trois illustrations de la page Séances par mes photos, avec un texte alternatif et un recadrage adapté. Il a supprimé les anciens fichiers inutilisés. [Source et licence des trois photos de séances : à compléter.]

---

## Sources des images

| Fichier | Source | Licence |
|---|---|---|
| images/hero-salle.jpg | Pexels, photographe « willpicturethis » (d'après le nom du fichier téléchargé) | Licence Pexels, usage libre |
| images/seance-cardio.jpg, seance-force.jpg, seance-handball.jpg | Photos fournies par l'étudiant. Source d'origine : [à indiquer] | [À vérifier avant le rendu] |
| images/photo-etudiant.jpg | Photographie personnelle de l'étudiant, recadrée | Droits de l'auteur |
| images/salle-musculation.jpg, groupe-gainage.jpg, salle-cardio.jpg | Photos fournies par l'étudiant. Source d'origine : [à indiquer] | [À vérifier avant le rendu] |

## Esprit critique

Claude peut inventer des informations. Éléments à vérifier avant le rendu : lien Google Forms, adresse de la salle et accès, noms des concurrents, tarifs, budget, objectifs chiffrés, mentions RGPD. [Ce que j'ai vérifié : à compléter.]
