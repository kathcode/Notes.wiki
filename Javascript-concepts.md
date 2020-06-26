# Closure

Los Closure usan el _lexical scope_, es decir que nos permite acceder desde una función interna al scope de otras funciones externas.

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
En esta bloque de codigo, podemos ver que la funcion `_displayName()_` usa una variable del scope de la función externa `_makeFunc()_`. Note que la función `_displayName()_` no tiene variables propias, sino que usa las variables creadas por otra función.

**Lexical scoping:**
