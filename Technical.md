# Technical

## Stack

 - HTML5/CSS3
 - JavaScript
 - Jasmine

## Architecture

MVC model :
 - Model : Gère les données et la logique métier
 - View : Gère la disposition et l'affichage
 - Controller : Achemine les commandes des parties `Model` et `View`

app.js :
____

Point de départ de l'application.

 - `function Todo(name)` : Configure une toute nouvelle liste de tâches
 - `function setView()` : Défini la vue, gère le chargement de la vue via le `controller`. La fonction est appelée pour gérer les différentes routes (#, #/active, #/completed).

controller.js :
___
 - `function Controller(model, view)` 
 - `Controller.prototype.setView`
 - `Controller.prototype.showAll`
 - `Controller.prototype.showActive`
 - `Controller.prototype.showCompleted`
 - `Controller.prototype.addItem`

helpers.js :
___

model.js :
___

store.js :
___

template.js :
___

view.js :
___
