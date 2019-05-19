# Menu principal

ce menu est le **seul** qui existe dans le logiciel, en dehors des menus contextuels obtenus par un `<clic-droit>` (présents dans les modules PDF croquis).
> il n’y a volontairement pas de menu « quitter » : en effet, le logiciel enregistre automatiquement le travail en cours, on quitte en cliquant sur la case de fermeture de la fenêtre (ou avec le raccourci clavier `CTRL`+`Q`).

Les menus disponibles sont :
- nouvelle note
- Enregistrer la note sous .. : lance le dialogue de sélection de fichiers de Gnome.
> bien noter que les fichiers de notes produits par Redac ont comme extension **.kw**
> Exemple : 

>`Notes-dim__21_avril_2019_20:22:23_CEST.kw`

Et chaque fichier natif Redac a un **double**, au format MS-RTF :

`Notes-dim__21_avril_2019_20:22:23_CEST.kw.rtf`
> il y a une **sécurité** avant d’écraser un fichier existant (cf.` bouton préférences`)

- Recharger une note : lance le dialogue de sélection de fichiers de Gnome.
> bien noter que les fichiers de notes produits par Redac ont comme extension **.kw**.
- dernières notes : vous présente un « tableau » des, au maximum, 10 dernières notes ainsi que les premières phrases de chaque note.
![Pavé](https://nsa40.casimages.com/img/2019/05/15/190515025725904924.png)
- insérer depuis un fichier : c’est un _héritage_ de ce que l’on trouvait (autrefois ?) dans Word ; on insère le contenu d’un fichier texte **à la position courante du curseur**, _sans écraser la note courante_. Si l’on choisit le format MS-RTF, l’insertion ne concerne que le texte, sans formatages ni images. En revanche, l’autre sous-menu permet de fusionner avec une note au format natif de Redac, et, dans ce cas, tout est importé.
- PDF : on peut charger un fichier PDF standard et enregistrer le fichier courant, après l’avoir modifié, tout en conservant le format PDF. Attention : _je parle bien du fichier PDF courant, pas de la note_.
- Audio : pour charger, par exemple, l’enregistrement d’un entretien. L’option pour décharger le fichier audio en mémoire peut ne _pas_ être utilisée.
- Croquis : pour enregistrer vos griffonnages,  ou tout effacer.
- Aide : permet d’avoir une fenêtre présentant les raccourcis clavier et d’accéder au Wiki en ligne sur GitHub.

# Préférences

Ce bouton fait apparaître une boîte de dialogue avec des onglets. 
![Préférences](https://nsa40.casimages.com/img/2019/05/15/19051503043262590.png)

Description des onglets :
- **gestion des fichiers** : permet d’activer/désactiver l’enregistrement automatique de la note courante toutes les 5 minutes (en plus de l’enregistrement systématique quand on quitte lr programme).
On peut, si l’on est lancé sur un travail long, activer le rechargement automatique, au prochain démarrage, du fichier PDF en cours d’utilisation.  > attention : il faut qu’il soit disponible, par exemple s’il est sur une clef USB est que celle-ci n’est pas branchée, cela posera problème !
Les deux autres options (demander confirmation avant de quitter/écraser) sont évidentes.
- **éditeur de notes** : on peut choisir la police d’écriture standard, la couleur d’écriture, la couleur de fond de page. > lors de l’exportation au format ms-RTF, la police est codée, ainsi vous retrouverez votre note avec la bonne police dans votre traitement de texte habituel.
- **document PDF** : choix de la couleur du papier. NB : ne fonctionne que si le PDF a un fond transparent, sinon c’est la couleur du « fond » de ce document qui s’impose et reste inchangée.
- **Croquis** : choix de la couleur de tracé, de la largeur du pinceau, et de la police des annotations.
> on peut également choisir la police avec le **menu contextuel**  « nouvelle annotation », tandis que les raccourcis clavier `CTRL+` et `CTRL-` permettent de changer la taille du pinceau en temps réel.
- **Audio** : réglages fins des sauts avant et arrière, et, plus important, du petit retour arrière activé par la touche pause/lecture. > En effet, quand on transcrit un entretien, il est pertinent de reprendre la lecture un peu avant le point d’arrêt pour ne pas perdre le fil des réponses.
On peut également activer le retour automatique au début du fichier audio (mais retour en mode « pause »).

[Accueil](https://github.com/Luc-Ami/redac/wiki/21-Page-d'accueil)