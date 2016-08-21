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
* _label_ est le label de la page (voir section __Les labels__)
* _bg_ est la couleur de font de la page (noir par défaut)

```python
win.new_page('Page 1', label='page_1', 'white')
```
la méthode `new_page` accepte comme paramètre de couleur différentes possibilités : 
* le nom d'une couleur supportée par `ColorHelper` (un objet `ColorHelper` sera automatiquement créé)
* le label d'une couleur ajoutée précédement avec la méthode `new_color` (voir la section __Ajouter des couleurs__)
* le code rgb sous forme d'un tuple
* un objet ColorHelper.

Pour changer de page, utiliser la méthode `go_to(label)` qui prend le label de la page en paramètre : 
```python
win.go_to('page_1')
```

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

Les ressources ajoutés à l'aide des méthodes affichées ne sont pas encrés à une page données mais juste ajoutés en tant que ressources générale. Pour ajouter un élément à une page, utiliser la méthode `add` que l'on verra dans la section **Ajouter des éléments à une page**.

### Le paramètre _color_
Le paramètre _color_ doit systématiquement être le label d'une couleur déjà créée avec la méthode `new_color` (voir la section **Ajouter des couleurs** pour plus de précision sur le sujet).

### Le paramètre _font_
Le paramètre _font_ doit également être le label d'une police de caractère précédemment ajoutée avec la méthode `new_font` (voir la méthode **Ajouter une police de caractère** pour plus de précision sur le sujet).

### Le paramètre _alpha_ (`new_img`)
Si l'image utilise la transparence, passer le paramètre à `True`.

### Ajouter un menu
`WindowHelper` permet d'ajouter des menus (voir la section **Ajouter un menu** pour plus d'information). Le paramètre _choices_ est un tableau des différentes options demandées.

Exemple de tableau : 
```python
choices = ['Option 1', 'Option 2', 'Option 3']
```
Les choix seront numérotés de 0 à 2 dans ce cas là (voit la section **Ajouter un menu** pour plus de détails).

On peut cependant ajouter une fonction de callback pour certains choix, ou même utiliser une fonction de WindowHelper comme callback. Pour cela, au lieu de donner `'Option 3'` pour la troisième option, donner un tableau : 

`['Option 3', callback_function, param1, param2, ...]` 

pour renseigner un callback. Si callback_function est une chaîne de caractère, elle fera appelle à une méthode de WindowHelper.

Voilà comment ajouter un bouton pour fermer la fenêtre dans les choix : 
```python
choices = ['Option 1', 'Option 2', ['Quitter', 'close']]
```

***

## Ajouter des éléments à une page
_à venir_

## Ajouter un menu
_à venir_

## Les fichiers template
_à venir_