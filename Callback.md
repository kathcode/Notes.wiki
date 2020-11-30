**Definición:**

Se le llama callback a una función B pasada como parámetro a la función A. La función B se invoca en la función A.

_A: enviarMiSaludo()_ | _B: saludar()_

Ejemplo 1:
```Javascript
function saludar(nombre) {
  console.log('Hola, soy ' + nombre + ', este es un callback');
}

function enviarMiSaludo(callback) {
  const miNombre = 'Catalina';
  callback(miNombre)
}

enviarMiSaludo(saludar);
```