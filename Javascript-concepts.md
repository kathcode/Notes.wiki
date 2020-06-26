# Closure

Los Closure usan el _lexical scope_, es decir que nos permite acceder desde una función interna al scope de otras funciones externas.

Example:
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