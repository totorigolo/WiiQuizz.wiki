`WindowHelper.py` sert à faciliter la création de fenêtre graphique et utilise le module `pygame` de python.
Etant une instance singleton, on définit l'objet __win__ de la manière suivante :

`win = WindowHelper.Instance()`

Pour ouvrir une nouvelle fenêtre, utiliser la méthode ``open_window(width=500, height=500, resizable=None)``:

`win.open_window(900, 600)`

La méthode ``open_window`` est appelée automatiquement lors de la création de votre première page si elle n'a pas été appelée.

## Ajouter une page ##
Vous pouvez créer une page sans avoir à l'afficher. Pour créer une page, appeler la méthode ``new_page(title, width=500, height=500, label=None, bg=None)``