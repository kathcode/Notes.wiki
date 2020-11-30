**Definición:**

Se le llama callback a una función B pasada como parámetro a la función A. La función A se encargará de ejecutar a la función B, cuando sea necesario, para realizar una tarea específica en un tiempo específico.

**A:** enviarMiSaludo() - Higher-order function

**B:** saludar() - Callback

Ejemplo 1:
```Javascript
// Callback
function saludar(nombre) {
  console.log('Hola, soy ' + nombre + ', este es un callback');
}

// Higher-order function
function enviarMiSaludo(callback) {
  const miNombre = 'Catalina';
  callback(miNombre)
}

enviarMiSaludo(saludar);
```

Los callback también son usados para ejecutar una función luego de un proceso asincrono. Tomemos como ejemplo el callback en las promesas, cuando usamos _.then()_, este recibe una función callback _.then(callback)_ la cual se ejecuta luego de que el proceso asincrono esta terminado.


______________________________

Docs: 
* https://www.freecodecamp.org/news/what-is-a-callback-function-in-javascript/