`WindowHelper.py` sert à faciliter la création de fenêtre graphique et utilise le module `pygame` de python.
Etant une instance singleton, on définit l'objet __win__ de la manière suivante :

```python
win = WindowHelper.Instance()
```

Pour ouvrir une nouvelle fenêtre, utiliser la méthode `open_window(width=None, height=None, resizable=None)` :

```python
win.open_window(900, 600)
```

Par défaut, _width_ et _height_ valent 500px et _resizable_ vaut `True`.

La méthode ``open_window`` est appelée automatiquement lors de la création de votre première page si elle n'a pas été appelée.

## Les pages
Vous pouvez créer une page sans avoir à l'afficher. Pour créer une page, appeler la méthode `new_page(title, width=None, height=None, label=None, bg=None)`
* _title_ est le titre de la page (ce qui sera affiché sur le haut de la fenêtre)
* _width_ et _height_ sont les dimensions de la page (par défaut celle de la fenêtre ouverte)
* _label_ est le label de la page (voir section __[Les labels](https://github.com/totorigolo/WiiQuizz/wiki/WindowHelper#les-labels)__)
* _bg_ est la couleur de font de la page (noir par défaut)

```python
win.new_page('Page 1', label='page_1', 'white')
```
la méthode `new_page` accepte comme paramètre de couleur différentes possibilités : 
* le nom d'une couleur supportée par `ColorHelper` (un objet `ColorHelper` sera automatiquement créé)
* le label d'une couleur ajoutée précédement avec la méthode `new_color` (voir la section __[Ajouter des couleurs](https://github.com/totorigolo/WiiQuizz/wiki/WindowHelper#ajouter-des-couleurs)__)
* le code rgb sous forme d'un tuple
* un objet ColorHelper.

Pour changer de page, utiliser la méthode `go_to(label)` qui prend le label de la page en paramètre : 
```python
win.go_to('page_1')
```

Pour rafraîchir la page, utiliser la méthode `refresh()`.

## Les labels
Les labels sont utilisés pour identifier les éléments que ce soit une couleur, une page, une police de caractère, un texte, ...

Lorsque l'on créé un élément (méthodes commençant par `new_`) l'élément est identifié par un label. Chacune de ces méthodes possède un paramètre `label` que vous pouvez renseigner. 

Si aucun label n'est renseigné, WindowHelper en assignera automatiquement un. De plus, chacune des méthodes d'ajout d'éléments (celles qui commencent par `new_`) renvoient le label utilisé en fin d'exécution.

## Ajouter des couleurs
Pour ajouter une couleur, utiliser la méthode `new_color(color, label=None)`. Le paramètre _color_ accepte : 
* le nom d'une couleur supportée par `ColorHelper` (un objet `ColorHelper` sera automatiquement créé)
* le code rgb sous forme d'un tuple
* un objet ColorHelper.

## Ajouter une police de caractère
Pour ajouter une police, utiliser la méthode `new_font(family, size, label=None, opt=None)`.
* _family_ est la police choisie
* _size_ est la taille (en pt)
* _label_ est l'identifiant de la police choisie
* _opt_ (facultatif) est un dictionnaire de paramètre

### le paramètre opt
Par défaut le dictionnaire utilisé est celui-ci : 
```python
opt = {
    'anti_aliasing': True,
    'bold':False,
    'italic': False,
    'underline':False
}
```
Précisez donc le dictionnaire 
```python
opt = {
    'bold': True
}
```
Pour avoir une police en gras avec l'anti-aliasing d'activé.

***
Pour ajouter une police Arial de taille 30 souligné (en gardant l'anti-aliasing activé par défaut) le code est donc : 
```python
opt = {
    'underline': True
}

win.new_font('Arial', 30, 'police_de_test', opt)
```

## Les ressources
Les ressources que l'on peut ajouter sont : 
#### Les textes
`new_text(text, font, color, label=None, add_to_page=False)`

#### Les images
`new_img(url, alpha=False, label=None, add_to_page=False)`

#### Les rectangles
`new_rect(color, border, label=None, add_to_page=False)`

#### Les cercles
`new_circle(color, radius, border, label=None, add_to_page=False)`

#### Le remplissage d'une page
`new_fill(color, label=None, add_to_page=False)`

#### Un son ou musique
`new_sound(url, label=None, add_to_page=False)`

#### Un menu
`new_menu(choices, label=None, add_to_page=False)`

Les ressources ajoutés à l'aide des méthodes affichées ne sont pas encrés à une page données mais juste ajoutés en tant que ressources générale. Pour ajouter un élément à une page, utiliser la méthode `add` que l'on verra dans la section **[Ajouter des éléments à une page](https://github.com/totorigolo/WiiQuizz/wiki/WindowHelper#ajouter-des-%C3%A9l%C3%A9ments-%C3%A0-une-page)**.

### Le paramètre _color_
Le paramètre _color_ doit systématiquement être le label d'une couleur déjà créée avec la méthode `new_color` (voir la section **[Ajouter des couleurs](https://github.com/totorigolo/WiiQuizz/wiki/WindowHelper#ajouter-des-couleurs)** pour plus de précision sur le sujet).

### Le paramètre _font_
Le paramètre _font_ doit également être le label d'une police de caractère précédemment ajoutée avec la méthode `new_font` (voir la méthode **[Ajouter une police de caractère](https://github.com/totorigolo/WiiQuizz/wiki/WindowHelper#ajouter-une-police-de-caract%C3%A8re)** pour plus de précision sur le sujet).

### Le paramètre _alpha_ (`new_img`)
Si l'image utilise la transparence, passer le paramètre à `True`.

### Ajouter un menu
`WindowHelper` permet d'ajouter des menus (voir la section **[Les menus](https://github.com/totorigolo/WiiQuizz/wiki/WindowHelper#les-menus)** pour plus d'information). Le paramètre _choices_ est un tableau des différentes options demandées.

Exemple de tableau : 
```python
choices = ['Option 1', 'Option 2', 'Option 3']
```
Les choix seront numérotés de 0 à 2 dans ce cas là (voit la section **[Les menus](https://github.com/totorigolo/WiiQuizz/wiki/WindowHelper#les-menus)** pour plus de détails).

On peut cependant ajouter une fonction de callback pour certains choix, ou même utiliser une fonction de WindowHelper comme callback. Pour cela, au lieu de donner `'Option 3'` pour la troisième option, donner un tableau : 

`['Option 3', callback_function, param1, param2, ...]` 

pour renseigner un callback. Si callback_function est une chaîne de caractère, elle fera appelle à une méthode de WindowHelper.

Voilà comment ajouter un bouton pour fermer la fenêtre dans les choix : 
```python
choices = ['Option 1', 'Option 2', ['Quitter', 'close']]
```

### Ajouter un élément éphémère
On peut déterminer le nombre de fois qu'un élément pourra être affiché sur une page avant de s'auto-détruire (dans un nuage de fumé) avec la méthode `nb_use(label, num=1)` (par défaut, l'utilisation de cette méthode définira le nombre d'utilisation possible à 1) : 
```python
win.nb_use(win.new_rect('blue', 0), 1)
```
Créera un rectangle qui ne pourra s'afficher qu'une fois.
Cette méthode renvoie le label de l'élément qu'elle vient de modifier.

***

## Ajouter des éléments à une page
Pour ajouter un élément à une page (sauf les menus), simplement appeler la méthode `add(label, x='centered', y='centered', page=None)`.
* _label_ est l'identifiant de l'élément à ajouter
* _x_ et _y_ sont les coordonnées de l'élément à ajouter
* _page_ est l'identifiant de la page sur lequel on ajoute l'élément (par défaut la page active)

### Les coordonnées de l'élément à ajouter
Les coordonnées peuvent être de simples valeurs numériques ((0, 0) étant le coin haut-gauche) mais aussi une chaîne de caractère contenant les raccourcis suivants pouvant être combinés par des symboles mathématiques : 
* `top` : haut de la page
* `left` : côté gauche de la page
* `right` : largeur de la page
* `bottom` : hauteur de la page
* `x_center` : milieu de la largeur
* `y_center` : milieu de la hauteur
* `self_width` : largeur de l'élément courant
* `self_height` : hauteur de l'élément courant.

Exemple : 
```python
win.add('label_of_a_text', 'x_center - self_width/2', 'y_center - self_height/2')
```
Centrera l'élément au milieu de la page. Bien sur, vous pouvez plus simplement faire : 
```python
win.add('label_of_a_text', 'centered', 'centered')
```
Ce qui donnera le même résultat.

### Les rectangles
Les rectangles ayant besoin de plus d'information pour les placer sur une page (coordonnée du coin haut gauche, la largeur et la hauteur) s'ajoutent comme cela : 
```python
win.add('id_rectangle', [x, width], [y, height])
```

### Supprimer un/des éléments
Pour supprimer un élément, appeler la méthode `delete(label, page=None)` qui supprimera la première apparition d'un élément ayant le label `label` sur la page donnée (par défaut la page est la page courante).

Pour supprimer tous les éléments présents sur la page appeler la méthode `dump_elements(page=None)` et votre page sera de nouveau vierge ! (Après avoir appelé la méthode `refresh` bien sur !)

## Les menus
Pour ajouter un menu, ajouter la méthode `add_menu(label, x='centered', y='centered', before_fun=None, after_fun=None, opt=None, vars=None, page=None)`.

* _label_ est le label du menu
* _x_ et _y_ sont les coordonnées du menu
* _before_fun_ est une fonction appelée avant la boucle d'événement, elle prend quatre paramètres _pg_ l'objet pygame, _win_ l'objet `WindowHelper`, _vars_ les variables passées à la méthode `add_menu` et _menu_ les choix données par la méthode `new_menu` : `before_fun(pg, win, vars, menu)`
* _after_fun_ est une fonction appelée après la boucle d'événement (elle prend les mêmes paramètres que la fonction _before_fun_).
* _opt_ des options d'affichages que l'on verra en détail ci-dessous
* _vars_ des variables quelconques à faire passer aux fonctions _before_fun_ et _after_fun_.

### Les options
Le dictionnaire d'option vaut par défaut : 
```python
options = {
    "font": "default",
    "color": "white",
    "border": None,
    "font_active": "default",
    "color_active": "white",
    "border_active": None,
    "margin": 20
}
```

* _font_, _color_ et _border_ sont consécutivement, la police du texte du menu, la couleur et la couleur du surlignage du texte
* _font_active_, _color_active_ et _border_active_ sont ceux lorsque l'option du menu est sélectionné
* _margin_ est l'espace ajouté entre chaque option.

## Les fichiers *template*
Pour simplifier (encore !) la création de page, WindowHelper possède une méthode `import_template(filename, opt=None)` qui permet d'importer un fichier servant de modèle. 

### Créer un fichier *template*
Les fichiers *template* possèdent l'extension `.skt` pour _skeleton_ (le fichier représente le squelette de la page).

Voici un fichier skeleton typique : 
```ini
#def
text: id_text("Ceci est un message", police_de_test, blue)
rect: id_rect(blue, 0)
img: id_img(IMG_FOLDER/image.png)
img: id_img_2(IMG_FOLDER/image_transparent.png, True)

#placing
id_text(centered, centered)
id_rect(left, top, right, bottom)
id_img(x_center, (y_center - 10)/2)
id_img_2(50, 50)
```
Lorsque l'on place un rectangle, l'ordre des paramètres est x, y, width, height différemment de la méthode add (voir la section [Les rectangles](https://github.com/totorigolo/WiiQuizz/wiki/WindowHelper#les-rectangles-1)).

Il est important de voir que seuls les longs textes de `text` prennent des guillemets ! De plus, les raccourcis "top", "left", "right", "bottom", "x_center", "y_center", "self_width" et "self_height" (voir la section **[Ajouter des éléments à une page](https://github.com/totorigolo/WiiQuizz/wiki/WindowHelper#ajouter-des-%C3%A9l%C3%A9ments-%C3%A0-une-page)** pour plus de détails) sont disponibles lors du placement des ressources sur la page, on peut même faire un peu de maths !

Remarquez deux mots-clés principaux (il en existe en fait cinq que l'on verra plus loin) précédés d'un `#`. Ils servent à délimiter les deux modes principaux de WindowHelper : ajouter une ressource (mot-clé `#def`) ou placer une ressource sur la page (mot-clé `#placing`). 

Voici les autres mots-clé disponibles : 
* `#page: id_page` permet de définir la page à modifier en question (si non renseigné, la page courante sera modifiée). On peut également préciser les dimensions de la page : `#page: id_page(500x800)`.
* `#bg: white` définit la couleur de fond comme blanche.
* `#title: Ceci est un titre` définit le titre de la fenêtre.

Pour donner le lien des images, on a utilisé les raccourcis IMG_FOLDER. Ce raccourci peut-être modifié par le paramètre _opt_ donné en option à la fonction `import_template`.

Par défaut, voici ce que _opt_ vaut : 
```python
opt = {
    'IMG_FOLDER': os.path.abspath('./res'),
    'SKT_FOLDER': os.path.abspath('./templates')
}
```

On peut d'ailler voir que le dossier dans lequel chercher les templates est défini par l'index 'SKT_FOLDER'.
Pour importer le fichier `template.skt` dans le dossier `templates` du projet : 
```python
win.import_template('template')
```

### #def
Vous pouvez définir les mêmes éléments graphiques qu'avec les méthodes (texte, image, rectangle, cercle) ainsi que les polices de caractères et les couleurs.
```ini
#def
color: id_color_red(255, 0, 0)
font: id_font(Arial, 30)
```
