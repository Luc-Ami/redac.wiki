## Sommaire ##
- Présentation générale : cette page

**Opérations de base**

- [Prise de notes](https://github.com/Luc-Ami/redac/wiki/22-Prise-de-notes) 
- [Module référence-PDF](https://github.com/Luc-Ami/redac/wiki/23-Module-r%C3%A9f%C3%A9rence-PDF)
- [Croquis](https://github.com/Luc-Ami/redac/wiki/24-Module-croquis)
- [Lecteur audio](https://github.com/Luc-Ami/redac/wiki/25-Lecteur-audio)

**Opérations avancées**

- [Du PDF au croquis et retour à la note](https://github.com/Luc-Ami/redac/wiki/26-Mode-avanc%C3%A9-:-du-PDF-au-croquis-et-retour-%C3%A0-la-Note)
- [Des applications standard vers Redac](https://github.com/Luc-Ami/redac/wiki/27-Mode-avanc%C3%A9-:-des-applications-standard-vers-Redac)

**Annexes**

- [Menu principal et préférences](https://github.com/Luc-Ami/redac/wiki/Annexe-1-:-menu-principal-et-pr%C3%A9f%C3%A9rences)
- [Fichiers](https://github.com/Luc-Ami/redac/wiki/Annexe-2-:-fichiers)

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

**Version 0.1**

![IHM](https://nsa40.casimages.com/img/2019/05/07/19050702315712784.png)

**Version 0.2**

![Redac c0.2 vue ensemble](https://nsa40.casimages.com/img/2021/05/01/210501112917762557.png)

L’interface s’adapte au thème : quand ce dernier est clair, les icônes des boutons sont noirs ou gris foncés, et quand le thème est sombre, elles passent au blanc ou gris-clair. 

Description en partant du haut, à gauche :

![image2](https://nsa40.casimages.com/img/2019/05/07/190507023749132223.png)

Tout d’abord, le bouton du  menu **sandwich**, dont on a pris l’habitude : un clic permet d’appeler un _menu déroulant _consacré aux fichiers.
A côté, le bouton du menu **préférences**.
Puis **3 onglets**, pour passer soit dans le module de _prise de notes_, soit sur le _document de référence en PDF_, soit pour passer au module de _dessin/croquis_.
Enfin, à droite, le **chemin d’accès d’accès complet** au fichier actuellement utilisé, et tout à droite, un **indicateur** rouge/vert signalant si le fichier a été sauvegardé (en vert) ou s’il a été modifié depuis la dernière sauvegarde (en rouge).


Passons maintenant à la barre d’outils principale, non détachable :
![image3](https://nsa40.casimages.com/img/2019/05/07/190507024638213793.png)

Les trois premiers boutons ne sont actifs _que_ dans le module de prise de notes : ils permettent, respectivement, de passer le texte en **gras**, en _italiques_ ou de le souligner. Les deux boutons qui suivent, ayant l’aspect de la lettre « O » permettent de passer le texte en exposant ou en indices.

Le bouton suivant permet de barrer le texte. Et celui sur fond jaune va nous permettre de `surligner` le texte.

Les 6 boutons suivants n’agissent plus sur des caractères ou des mots, mais sur le _paragraphe en cours_. Ils permettent de réaliser, respectivement, l’alignement à _gauche_, le _centrage_, l’alignement à _droite_, la _double justification_.

L’icône « balai » permet d’effacer **tous** les enrichissements du texte _sélectionné_.

Et enfin, l’icône suivante permet d’annuler jusqu’à **32** opérations (et cela aussi bien dans le module notes, PDF que dans le module croquis). 

> Les boutons suivants s’appliquent au document PDF et/ou au croquis ; c’est pourquoi, ils sont, au besoin, inactifs pour bien faire comprendre ce fait à l’utilisateur.

![image4](https://nsa40.casimages.com/img/2019/05/07/190507025256130600.png)  Ce bouton permet de sélectionner dans le document `PDF` chargé en mémoire un **bloc rectangulaire** de texte, comme le fait Qpdf. On ne peut **pas** faire, pour le moment, de sélection au caractère près. Une fois sélectionné, le texte est _stocké dans le presse-papier de Linux, et disponible pour être collé_.

Le bouton en forme d’**appareil photo** permet de prendre une copie d’écran, rectangulaire, d’une zone dans le fichier _PDF_ ou dans un _croquis_ ; le dessin est _stocké dans le presse-papiers du système, prêt à être collé_. Par exemple, le croquis des lunettes a été griffonné dans le module de dessin, sélectionné après appui sur le bouton appareil photo, et ensuite _collé_ dans le texte.

Le bouton **étoile** permet de surligner une zone rectangulaire de texte dans le fichier PDF, en utilisant la couleur qui apparaît 3 icônes plus loin. _Si vous sauvegardez votre fichier PDF, le surlignement est incrusté_. `NB : il s’agit d’un véritable surlignement PDF, et le fichier reste toujours éditable et lisible !`

L’icône suivante, qui ressemble à une **bulle** de BD, fonctionne sur le document PDF _et_ dans le module de dessin. Dans les deux cas, il permet de poser une **annotation**. Pour les documents PDF, c’est une annotation « non ouverte », qu’il faut survoler pour révéler son contenu ; en revanche, dans le module de dessin, il s’agit d’une zone de texte (non éditable).

On trouve ensuite le bouton « **crayon** » qui ne fonctionne _que_ dans le module dessin, et permet de dessiner à main levée, dans la couleur sélectionnée, avec la largeur de trait définie dans le menu préférences.

Enfin, le dernier bouton permet de choisir, à l’aide du **sélecteur de palettes de Gtk3**, la couleur pour surligner, pour écrire le texte des annotations et bien évidemment pour le crayon qui sert à dessiner.

**Les boutons et affichages qui suivent ne concernent que le module « audio » :**
![image5](https://nsa40.casimages.com/img/2019/05/07/190507030136607441.png)
De gauche à droite : vitesse de lecture audio, bouton lecture/pause, compteur indiquant la position courante/la durée du média, bouton de saut arrière, bouton de saut avant, et enfin, bouton d’accès direct à une zone du média.

La disposition a été très légèrement **modifiée pour la version 0.2**, car le bouton d'appel du menu prinicpal et celui pour appeller le dialogue des préférences sont passés à droite, tandis que le titre du document et les touches de bascule entre les modes édition/document/Croquis ont migré dans la barre de titre de la fenêtre du programme. L'icône représentant un saut direct à une plage audio a été modifiée. Nouvelle présentation

![Barre supérieur v0.2](https://nsa40.casimages.com/img/2021/05/01/210501115717842522.png)


**Et pour finir, la barre d’état, tout en bas :**


![image6](https://nsa40.casimages.com/img/2021/05/02/210502120447604914.png)

On indique le paragraphe courant, le _nombre de caractères_ que contient le fichier de notes et le _nombre de mots_. Dans la zone juste après, on dispose d’un **outil de recherche**, qui fonctionne (mais de manière un peu différente) dans le document « notes » et dans les fichiers PDF. Enfin, on peut, et _seulement_ dans la partie « notes », remplacer par un texte que l'on saisit dans la zone suivante. D'autres icônes peuvent apparaître pour indiquer que le mode de sauvegarde automatique a été activé, ou que le document PDF est modifié, ou que le mode « repeat » audio a été activé.

[Suite : prise de notes](https://github.com/Luc-Ami/redac/wiki/22-Prise-de-notes)