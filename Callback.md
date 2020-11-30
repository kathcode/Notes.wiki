**Definición:**

Se le llama callback a una función B pasada como parámetro a la función A. La función B se invoca en la función A.

```Javascript
function saludar(nombre) {
  console.log('Hola, soy ' + nombre + ', este es un callback');
}

function enviarSaludoDeMiParte(callback) {
  const miNombre = 'Catalina';
  callback(miNombre)
}

enviarSaludoDeMiParte(saludar);
```