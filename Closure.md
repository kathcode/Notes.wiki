Un closure es un combinación de una función más el entorno lexico dentro del cual se declaró esta función. _(function + lexical scope)_.

Los Closure usan el _lexical scope_ de otra función externa, es decir que nos permite acceder desde una función interna al scope de otras funciones externas.

Toda función en Javascript forma un closure.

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

En esta bloque de codigo, podemos ver que la funcion `displayName()` usa una variable del scope de la función externa `makeFunc()`. Note que la función `displayName()` no tiene variables propias, sino que usa las variables creadas por otra función.

Cada que se retorna `displayName()` se retorna junto con su **Lexical scoping**, a esto le podemos llamar como el backpack. También recuerda el dato que tenía anteriormente en su scope.

**Lexical scoping:**
Se refiere al alcance (scope) de variables o bloques de código al que tienes acceso.