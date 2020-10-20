# State Management

The state of your GUI is usually dependant on the state and values of your variables. When your code grows, it can become hard to manage all your different variables and keep your GUI in sync with the values of your variables. For example, if you have a score variable that receives its value from the server every few minutes and you want to show that on the screen with a label, you would need to have some code like:

```javascript
    if (scoreWasReceivedFromServer){
        //save the value you received from the server in the client as you might need it to perform some client side validations
        score = scoreFromServer;
        //get the label that shows the score on the screen
       UI.Label("scoreLabel").Text = score;
    }
```
The code above is perfectly valid, but if you have alot of client side variables that are tied to GUI Elements, then every time you update the value of a variable you need to update their corresponding GUI Element aswell. You need to constantly keep your variable in sync with the GUI. This is error prone and time consuming.

DecUI provides utilities to manage state for you. The concept is simple:

You create 1 variable, and during the GUIElement creation you bind it to the element. From there on, every time you change the value of your variable, the GUIElement will change too, automatically, to the new value inside your variable. So here's how we do this,

### 1. Create your data store

```javascript
UI.Data({
   score = 0
   anotherVar = "hello"
   aTableVar =  { data = 54 }
   anArrayvar =  [ "a", "b", "c" ]
})
```
You should create all your variables inside the data store. DecUI will provide you with methods to mutate this data and even subscribe to various change events.

### 2. Bind your variable to your GUIElement
You can only do this when you are creating your GUIElement and you do it by specifying a "bindTo" property
```javascript
UI.Label({
   id = "scoreLabel"
   bindTo = "score" //here you can specify the name of any variable inside your data store (if your variable is inside a table you use dotted notation like "aTableVar.data")
})
```

### 3. Updating the value of your variable
```javascript
UI.setData("score", 1);
```
When you change the value of a variable using an update operador (like UI.setData...) DecUI will check if this "score" variable is binded to any GUIElement, and if it is, it will change that GUIElement too. In the example above, the .Text property of the "scoreLabel" we created will be changed to "1" too because we binded the label to the "score" variable.