# Closure

Los Closure usan el _lexical scope_ de otra función externa, es decir que nos permite acceder desde una función interna al scope de otras funciones externas.

Ejemplo 1:
```javascript
function makeFunc() {
  var name = 'Mozilla';
  function displayName() { // The closure
    alert(name);
  }
  return displayName;
}

var myFunc = makeFunc();
myFunc();
```