`ColorHelper.py` est le helper de couleur utilisé par `WindowHelper.py` pour gérer les couleurs.

Pour créer une nouvelle couleur, vous pouvez donner le code rgb en paramètre : 
```python
color = ColorHelper((12, 45, 785))
```

ou par le nom d'une couleur (liste des couleurs disponibles plus bas)
```python
color = ColorHelper('blue')
```

Pour ajouter la transparence, vous pouvez ajouter un deuxième paramètre compris entre 0 et 1.

ColorHelper possède quelques méthodes utile comme : 
* `lighten(val)` qui éclaircit la couleur de la valeur donnée
* `darken(val)` qui assombrit la couleur.
 
Les couleurs disponibles sont : 
* black
* white
* red
* green
* blue
* yellow
* cyan
* magenta
* darkgrey
* grey
* dimgrey
* silver
* lightgrey
* gainsboro
* whitesmoke
* snow
* rosyborwn
* lightcoral
* indianred
* brown
* firebrick
* maroon
* darkred
* mistyrose
* salmon
* tomato
* darksalmon
* coral
* orangered
* lightsalmon
* sienna
* seashell
* chocolate
* saddlebrown
* sandybrown
* peachpuff
* peru
* lightskyblue
* skyblue
* darkblue
* linen
* bisque
* darkorange
* burlywood
* antiquewhite
* tan
* navajowhite
* blanchedalmond
* papayawhip
* moccasin
* orange
* wheat
* oldlace
* floralwhite
* darkgoldenrod
* goldenrod
* cornsilk
* gold
* lemonchiffon
* khaki
* palegoldenrod
* darkkhaki
* ivory
* beige
* lightyellow
* lightgoldenrodyellow
* olive
* olivedrab
* yellowgreen
* darkolivegreen
* greenyellow
* chartreuse
* lawngreen
*sage