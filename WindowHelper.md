`WindowHelper.py` sert à faciliter la création de fenêtre graphique et utilise le module `pygame` de python.
Etant une instance singleton, on définit l'objet __win__ de la manière suivante :****

```python
win = WindowHelper.Instance()
```

Pour ouvrir une nouvelle fenêtre, utiliser la méthode `open_window(width=None, height=None, resizable=None)` :

```python
win.open_window(900, 600)
```

Par défaut, _width_ et _height_ valent 500px.

La méthode ``open_window`` est appelée automatiquement lors de la création de votre première page si elle n'a pas été appelée.

## Ajouter une page ##
Vous pouvez créer une page sans avoir à l'afficher. Pour créer une page, appeler la méthode `new_page(title, width=None, height=None, label=None, bg=None)`
* _title_ est le titre de la page (ce qui sera affiché sur le haut de la fenêtre)
* _width_ et _height_ sont les dimensions de la page (par défaut celle de la fenêtre ouverte)
* label est le label de la page (voir section __A quoi servent les labels__)
* bg est la couleur de font de la page (noir par défaut)

```python
win.new_page('Page 1', label='page_1', 'white')
```
la méthode `new_page` accepte comme paramètre de couleur différentes possibilités : 
* le nom d'une couleur supportée par `ColorHelper`
* le label d'une couleur ajoutée précédement avec la méthode `new_color` (voir la section __Ajouter des couleurs__)
* le code rgb sous forme d'un tuple
* un objet ColorHelper.
