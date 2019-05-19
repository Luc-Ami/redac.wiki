# Module de prise de note #

Celui-ci est l’élément maître : il est en effet interfacé avec le module « référence/PDF » et le module « croquis ».

## Principes
Il fonctionne comme un traitement de texte basique : frappe au kilomètre, enrichissements, contrôle de l’orthographe en temps réel, possibilité d’inclure des images.

Rappelons que le document est **automatiquement** exporté au format **ms-RTF** (_Microsoft Rich Text Format_) afin de pouvoir facilement être relu par la quasi-totalité des traitements de textes du marché. 

> Attention : Redac n’est pas WYSIWYG. Il propose simplement une approximation du formatage du texte.

L’éditeur de notes fonctionne comme les autres programmes du même type (Gedit, Mousepad, avec le « plus » des enrichissements typographiques), la description sera donc rapide.
- raccourcis claviers habituels :` CTRL`+`C` = copier la sélection dans le presse-papiers, `CTRL`+`INS` ou `CTRL`+`V` = coller contenu du presse-papier (texte ou image), `CTRL`+`X` = couper/supprimer sélection, `CTRL`+`Z` annuler dernière opération. On peut également cliquer sur l’icône « annuler » pour ce faire.

## Fonctions avancées
- sélection de blocs de texte : soit à la souris, soit au clavier en appuyant sur `[maj]/[shift]` en même temps. Ce sont des sélections _libres_, au caractère près, contrairement au module Référence/PDF.
- touches `[retour arrière]` et `[suppr]` fonctionnelles.
- déplacements avec la souris ou les touches fléchées.
- clic-droit actif pour certaines options.
- `CTRL`+`F` pour rechercher un texte (un mot par exemple) dans le document ; le mot doit être saisi dans la zone d’état.
`Astuce : on peut également sélectionner un mot dans le texte, puis appuyer sur CTRL+F ; dans ce cas le mot sélectionné est copié dans la zone de recherche.` 
Exemple :

![notes : recherche](https://nsa40.casimages.com/img/2019/05/14/190514113631410170.png)

J’ai sélectionné le mot voyons, puis appuyé sur `CTRL`+`F`, voici la zone de recherche :

![zone_recherche_notes](https://nsa40.casimages.com/img/2019/05/14/190514113850292185.png)

Dès lors qu’un mot a été trouvé au moins une fois, la zone de saisie du texte de remplacement se débloque. On peut alors, en cliquant sur l’icône de remplacement, changer le texte. Exemple : j’ai recherché le mot **je**  que je vais remplacer par **il** :

![zone_remplacer](https://nsa40.casimages.com/img/2019/05/14/190514114137763014.png)

Le remplacement n’est **pas** de remplacement automatique : **chaque** demande doit être validée par un clic sur l’icône `[remplacer]`.
Ces opérations de remplacement _peuvent être annulées_.

## Format de paragraphe « citation »

Redac étant orienté vers le travail de recherche en SHS, il était logique d’y implémenter un format de paragraphe spécifique pour la mise en valeur d’un extrait de texte, provenant par exemple par copié/collé du PDF actuellement chargé. 

![citation étape 1](https://nsa40.casimages.com/img/2019/05/14/190514114627795394.png)

Exemple : le document ci-dessous provient du Ministère (français) de la Justice, c’est un rapport sur l’OpenData.
1. Je fais une sélection rectangulaire de texte dans le PDF. Dès que je relâche le bouton de la souris, le texte est copié dans le presse-papiers.

![citation étape 2](https://nsa40.casimages.com/img/2019/05/14/190514114815757929.png)

2. Je colle le texte dans le module de prise de notes :
> NB : dans certains cas, le copié/collé peut donner des résultats erronés ; ce n’est pas un bug de Redac, mais une difficulté de la bibliothèque Poppler avec des fichiers PDF mal construits.

![citation étape 3](https://nsa40.casimages.com/img/2019/05/14/190514115131225976.png)

3. J’arrange sa mise en page (suppression des retours à la ligne inutiles).
4. Je lui donne le style « citation » en cliquant sur le bouton `[‘’]`

![citation étape 4](https://nsa40.casimages.com/img/2019/05/14/190514115318499484.png)
>NB : lors de l’exportation sous le format ms-RTF, la style est intégré, et vous retrouverez ce paragraphe en caractères non-proportionnels (style courrier), sur fond gris. Comme il s’agit d’un « style », il peut être modifié dans le traitement de texte afin de correspondre à vos habitudes. Le logiciel de traitement de texte affichera **redac-Quotation** comme style de paragraphe. Dès lors, vous pourrez arranger, « à votre sauce » ce style de paragraphe si vous n’aimez pas les fonds gris, par exemple.

Résultat final : note importée dans LibreOffice !

![citation étape 5](https://nsa40.casimages.com/img/2019/05/14/190514115614667024.png)
[Suite : module PDF](https://github.com/Luc-Ami/redac/wiki/13-Module-r%C3%A9f%C3%A9rence-PDF)

[Accueil](https://github.com/Luc-Ami/redac/wiki/21-Page-d'accueil)