ici tout ce qui est userstrories et comportements observables

### userStory 1 :
**us :**
En tant que pâtissier amateur connecté, je veux créer des recettes afin de les partager avec les autres.

**Gherkin**
```gherkin
GIVEN un pâtissier amateur est connecté à l'application
WHEN il publie une nouvelle recette
THEN cette recette devient visible aux autres utilisateurs
```


### userStory 2 :
**us :**
En tant que pâtissier amateur connecté, je veux modifier mes recettes afin de corriger des erreurs dans ces dernières.

**Gherkin**
```gherkin
GIVEN un pâtissier amateur est connecté à l'application
WHEN il modifie une de ses recettes
THEN cette recette corrigée devient visible aux autres utilisateurs
```

### userStory 3 :
**us :**
En tant que pâtissier amateur connecté Je veux supprimer mes recettes afin d’enlever celles dont je ne veux plus partager.

**Gherkin**
```gherkin
GIVEN un pâtissier amateur est connecté à l'application
WHEN il supprime une de ses recettes
THEN cette recette disparaît de l'application
```

### userStory 4 :
**us :**
En tant que n’importe quel pâtissier amateur, je veux rechercher une certaine recette afin de ne pas perdre de temps à scroller.

**Gherkin**
```gherkin
GIVEN un pâtissier amateur cherche une recette
WHEN il lance une recherche
THEN il voit uniquement des recettes correspondant à sa recherche
```

### userStory 5 :
**us :**
En tant que n’importe quel pâtissier amateur, je veux visualiser les recettes afin de choisir la bonne à reproduire.

**Gherkin**
```gherkin
GIVEN plusieurs recettes sont disponibles sur l'application'
WHEN un pâtissier amateur consulte les recettes
THEN il peut visualiser leurs détails afin de choisir celle qu’il souhaite reproduire
```
