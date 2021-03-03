# Context
Context wordt gebruikt om te verwijzen naar de waarde van `this` in een bepaald deel van de code. Scope verwijst naar de zichtbaarheid van variabelen en Context verwijst naar de waarde van `this` in hetzelfde Scope. Je kunt de Context veranderen door Function Methods te gebruiken.

## "This'
This refereert naar het object wat de huidige functie uitoefent.

    var objectA = {
      name : 'objectA',
      sayName : function(){
        alert(this.name);
      }
    }


objectA.sayName();

Als je de naam objectA wil laten zien kun je dit doen door `objectA.sayName();` je hoeft niet `alert(object.name);` neer te zetten omdat `this` refereert naar objectA. `sayName` runt in de context van objectA en daarom refereert het naar het object. De context verteld de method wat `this` betekent


Als een functie onderdeel is van een Object is het een Method. De Method refereert naar het Object zelf. Als het een losse functie is refereert het naar het global object in browsers is dit Window, in Node is dit Global.


## Bronnen

- What is the difference between scope and context in javascript. (2014, 22 oktober). [Video]. YouTube. https://www.youtube.com/watch?v=hDT3IbvH-9I

- Ahmed, H. (2019b, juli 8). Understanding Scope in JavaScript. Scotch. https://scotch.io/tutorials/understanding-scope-in-javascript#toc-context

