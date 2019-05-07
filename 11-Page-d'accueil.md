# 11 Page d'accueil ##

Ceci est la page d'accueil de la version française du Wiki. Sachez que vous trouverez un **tutoriel** au format LibreOffice .ODT dans le paquet source de Redac.
Cependant, les pages en français seront assez différentes des versions en anglais.

> Les thèmes, icônes, polices correspondent à ma distribution : Lubuntu 14.04. Le thème OpenBox des fenêtres, le style des boutons ne sont pas disponibles dans les dépôts standard. Par conséquent, l'aspect peut-être différent chez vous.

Ce logiciel est parti de ma pratique de recherche : j’avais besoin d’un outil de prise de notes « tout en un » : traitement de texte simplifié, carnet de croquis, gestion-manipulation de fichiers PDF. Le tout devait être léger, fondé sur la boîte à outils Gtk. Il fallait en outre que le logiciel dispose d’un minimum de sécurité : sauvegarde automatique, ré-ouverture automatique sur le travail en cours. Par ailleurs, un travail sur entretiens m’a permis d’utiliser avec profit **Parlatype**, et m’a incité à doter **Redac** de capacités audio.

## Flux de travail #
On peut distinguer :
- le travail à partir d’un article en PDF : celui-ci a besoin d’être annoté, on surligne certains passages, on doit pouvoir sélectionner du texte ou des images qui seront collés dans le traitement de texte. Et bien entendu, le PDF modifié doit pouvoir être sauvegardé.
- le travail de prise de note : ces dernières s’accompagnent de griffonnages réalisés dans le module de dessin, ces croquis pouvant être copiés/collés dans le traitement de texte.
- la transcription audio : elle requiert un module audio adapté (lecture à vitesse variable, raccourcis, auto-rewind, pause-rewind … )

## Principe général : le logiciel essaye au maximum de s’occuper de tout :
- si vous ne choisissez pas de nom de fichier, il le fait pour vous (il prend toute simplement la date et l’heure courante)
- le fichier de notes en cours d’utilisation est systématiquement enregistré lorsque vous quittez le logiciel, sauf plantage. On peut en outre activer une sauvegarde automatique toutes les 5 minutes.
- vous n’avez pas à demander l’exportation en format ms-RTF : elle est faite automatiquement à chaque fois que vous quittez le logiciel.
- quand vous relancez le logiciel, il recharge automatiquement le dernier fichier de prises de notes ; on peut en outre activer une option pour qu’il recharge également le dernier fichier PDF utilisé.

## Description de l’interface
Deux objectifs ont été fixés: tout d’abord, avoir l’ensemble des fonctions disponibles et repérables en visuel ; ensuite, essayer de ne pas trop _surcharger_ l’interface tout en disposant du maximum de fonctions utiles. Par ailleurs, une partie des opérations peut se faire à l’aide de raccourcis claviers.
Pour appeler l’aide : combinaison de touche style _Gnome_, c’est-à-dire touches `[CTRL]+[F1]` ou `[F1]`
> Astuce : tous les éléments de l’interface disposent de bulles d’aide pour vous indiquer leur usage. Il suffit de laisser le pointeur de la souris au-dessus de l’élément pour obtenir cette aide contextuelle.

![IHM](https://nsa40.casimages.com/img/2019/05/07/19050702315712784.png)

L’interface s’adapte au thème : quand ce dernier est clair, les icônes des boutons sont noirs ou gris foncés, et quand le thème est sombre, elles passent au blanc ou gris-clair. 

Description en partant du haut :

![image2](https://nsa40.casimages.com/img/2019/05/07/190507023749132223.png)
