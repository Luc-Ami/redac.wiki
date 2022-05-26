# Principes

On peut dénommer ce module « référence » ; rien n’empêche d’imaginer que dans le futur on puisse, à côté des fichiers PDF, utiliser également des E-PUB. Le PDF sert de _référence_ à la prise de note. En effet, dans un travail académique, on peut soit, s’appuyer sur le PDF fourni par le professeur, soit analyser un article, qui sera lui-même fourni en PDF.

Les possibilités d’édition sont limitées à :
- **surligner** du texte dans la couleur de son choix (nécessite la bibliothèque Poppler dans la version 0.26 minimum, ce qui interdit cette fonction à Ubuntu 14.04, sauf si vous compilez et installez vous-même une version récente, ce que j’ai fait, Redac étant initialement développé sous 14.04).
> les bords de la partie soulignée sont arrondis, c’est normal.
> on peut également surligner un graphique, un élément de tableau … 
- mettre une **annotation** dans le PDF (c’est une annotation, et _non_ un bloc de texte – une annotation est **compatible** avec toutes les versions de la bibliothèque Poppler – cette bibliothèque étant en retard sur son équivalent Qt utilisé par Okular, les chanceux pouvant utiliser Okular pour insérer des blocs de texte dans le PDF).
- **sélection** libre de **texte** à l’aide de la souris, et uniquement de la souris. La sélection est copiée comme texte-brut dans le presse-papiers et ensuite, par exemple, collée dans la note en cours d’édition. C’est très utile pour insérer dans des citations, comme cela a été montré précédemment. 
- **sélection** d’un bloc _rectangulaire_ comme **image** : c’est le moyen privilégié pour, par exemple, récupérer un graphique provenant du document PDF, et le coller dans la note.

Voici un exemple de texte en cours de sélection (Mai 2022)

![Sélection libre de texte sur une page PDF](https://sm3.photorapide.com/membres/5117/photos/hd/trw6sr.png)


- **clic-droit** fonctionnel : faire un clic droit sur une annotation ou un élément surligné permet d’en changer la couleur, et, dans le cas de l’annotation, d’un modifier le contenu. Les annotations sont donc éditables.

## Fonctions avancées

- possibilité de rechercher du texte dans le PDF, avec la combinaison de touche `CTRL`+`F`, ou, bien, en tapant directement le mot désiré dans la zone de recherche de la barre d’état. C'est le même principe de fonctionnement, et la même interface que dans le module de prise de notes.

**Exemple :** j’ai repris le document précédent, provenant du Ministère de la justice. J’ai saisi le mot **data** dans la _zone de recherche_. Je constate que ce terme est employé **359** fois (voir la _ligne d’état_) dans un document de **206** pages. La première occurrence se trouve en page 1, elle est d’ailleurs surlignée (avec la couleur orange car je travaille sous Ubuntu).

![pdf_recherche](https://nsa40.casimages.com/img/2019/05/14/190514035327272104.png)

> NB : la recherche se fait page par page ; Redac affiche en _simultanément_ toutes les occurrences du texte sur la page courante. On ne peut **pas** naviguer de mot à mot, mais de page à page, à la différence de ce qui est possible dans le module de prise de notes.

> NB : une occurrence du texte cherchée _peut_ ne pas apparaître si vous avez fait défiler la page, mais elle est bien là … **il suffit de faire défiler (scroller) la page**.

- possibilité d’annuler les dernières modifications en cliquant sur l’icône `annuler` ou en utilisant la combinaison de touches `CTRL`+`Z`.


- à l’aide du bouton « `sandwich` », possibilité de **sauvegarder** le PDF avec **toutes ses modifications**, qui sera alors lisible dans Evince, Qpdf, Okular, etc. Dès lors que le PDF a été modifié, une petite icône d’avertissement s’affiche dans la barre d’état.
- avec le bouton « `préférences` », possibilité de configurer le logiciel pour que le dernier PDF utilisé soit **automatiquement rechargé** en début de session.

## Exemple de travail sur un PDF

![PDF_modifie](https://nsa40.casimages.com/img/2019/05/14/190514042455122935.png)

Ce document PDF (le nom du document PDF se lit_ en bas à gauche de la barre d’état_.), est en cours de **modification** : j’ai **surligné** en vert fluo une section de texte ; Vous noterez un _point d’exclamation_ sur fond rouge, près du nom du fichier PDF, qui vous _avertit_ que le document a été _modifié_, et que vous pourriez, si vous le souhaitez, le sauvegarder. Dans le cas contraire, le document d’origine reste inchangé, et vos modifications sont _perdues_ lorsque vous quittez Redac. 
>L’icône « PDF » à droite est un second rappel du fait que le document a été modifié.

La petite « **bulle** » orange près de la fin du 1er paragraphe est une **annotation** standard. Son contenu peut-être _modifié_ en faisant un `clic-droit`.

Vous devinez que le **choix des couleurs** des annotations et des surlignages est **libre**, et peut en outre être modifié ultérieurement (clic-droit sur l’annotation ou la partie surlignée).

Si vous choisissez d'enregistrer le PDF modifié, tous ces ajouts seront affichés (note, surlignage), dans tout visualiseur de PDF, comme Evince, Qpdf, Okular … 
Exemple, document modifié par Redac et affiché par Evince (« visionneur de documents » de Gnome) :
![Evince](https://nsa40.casimages.com/img/2019/05/14/190514043100118403.png)


Exemple, document modifié par Redac et affiché par Evince (« visionneur de documents » de Gnome) :

[Accueil](https://github.com/Luc-Ami/redac/wiki/21-Page-d'accueil)