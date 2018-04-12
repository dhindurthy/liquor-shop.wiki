## Welcome to the liquor-shop wiki!

It is an application based on EmberJS and uses Ember Data very extensively. The persistence layer is ember-firebase.

### The _models_ in the app are:

1. Liquor
2. Comment
3. Tag

### The _relationships_ in the app are:
* _liquor_ `hasMany` comments AND _comment_ `belongsTo` liquor
* _liquor_ `hasMany` tags AND _tag_ `hasMany` liquors

### Details
Each of the How-To pages have the guidelines to do a specific action on the website once its built.
Also, those pages have the code that deals with Ember Data to perform those actions and persist the data entered.