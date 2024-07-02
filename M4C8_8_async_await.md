# ¿Qué hacen async y await por nosotros? 

En JavaScript, algunas operaciones son asíncronas. Esto significa que el resultado o valor que producen no está disponible inmediatamente. Aunque las promesas son potentes por sí solas, la sintaxis async/await proporciona una forma más directa de trabajar con este tipo de operaciones, haciendo que el código sea más limpio y fácil de entender. Async/await facilita la lectura (y por tanto la comprensión) del código asíncrono. Hace que parezca síncrono, pero es asíncrono y no bloqueante entre bastidores.

Async/await para ser usado, la función necesita ser declarada como async. Esto significa que la función devolverá una Promise. Si la función devuelve un valor, la Promise se resolverá con el valor, pero si la función lanza una excepción, la Promise será rechazada con ese valor. Puedes usar await para esperar a que la Promise sea resuelta o rechazada.

La función async permite escribir código basado en promesas como si fuera síncrono. Esto garantiza que el hilo de ejecución no se bloquee.

**Sintaxis** de una función async:

```
async function name(parameter1, parameter2, ...paramaterN) {
    // statements
}
```

Ejemplo:

```
async function f() {
    console.log('Async function.');
    return Promise.resolve(1);
}

f(); 

// Devolverá 'Async function.'
```

En el programa anterior, la palabra clave async se utiliza antes de la función para representar que la función es asíncrona.

Dado que esta función devuelve una promesa, puede utilizar el método de encadenamiento `then()` así:

```
async function f() {
    console.log('Async function.');
    return Promise.resolve(1);
}

f().then(function(result) {
    console.log(result)
});

// Devolverá 'Async function'
```

En el programa anterior, la función `f()` se resuelve y el método `then()` se ejecuta.

La palabra clave `await`  se utiliza dentro de la función `async` para esperar la operación asíncrona. Pausa la función `async` hasta que la promesa devuelve un valor de resultado (resolver o rechazar). Sólo se puede utilizar `` await` dentro de funciones asíncronas. 

**Sintaxis** de await:

```
let result = await promise;
```

Se entiende que se puede usar const para definir la variable también. 

Ejemplo:

```
// Promesa

const promise = new Promise(function (resolve, reject) {
    setTimeout(function () {
    resolve('Promise resolved')}, 4000); 
});

// Función async

async function asyncFunc() {

    // wait until the promise resolves 
    const result = await promise; 

    console.log(result);
    console.log('hello');
}

// calling the async function
asyncFunc();

// Devolverá:

Promise resolved
hello
```

En el programa anterior, se crea un objeto `Promise` que se resuelve después de 4000 milisegundos. Aquí, la función `asyncFunc()` está escrita usando la función `async`.

La palabra clave await espera a que la promesa se complete (resuelva o rechace).

```
let result = await promise;
```

Por lo tanto, "hello" se muestra sólo después de que el valor de la promesa está disponible para la variable de resultado.

En el programa anterior, si no se utiliza `await`, "hello" se muestra antes de que se resuelva la promesa.

La función `async` permite que el método asíncrono se ejecute de forma aparentemente síncrona. Aunque la operación es asíncrona, parece que la operación se ejecuta de forma síncrona. Esto puede ser útil si hay múltiples promesas en el programa.

Ejemplo:

```
let promise1;
let promise2;
let promise3;

async function asyncFunc() {
    let result1 = await promise1;
    let result2 = await promise2;
    let result3 = await promise3;

    console.log(result1);
    console.log(result1);
    console.log(result1);
}
```

En el programa anterior, await espera a que se complete cada promesa antes de mostrar el resultado del código.

En el siguiente ejemplo se explica el uso de async/await en una forma más desarrollada:

* Considerar el siguiente ejemplo
```
function fetchDataFromApi() {
  // Data fetching logic here
  console.log(data);
}

fetchDataFromApi();
console.log('Finished fetching data');
```

El intérprete de JavaScript no esperará a que la función asíncrona `fetchDataFromApi` finalice antes de pasar a la siguiente sentencia. En consecuencia, registra los datos de obtención finalizados antes de registrar los datos reales devueltos desde la API. En muchos casos, éste no es el comportamiento deseado. Se puede utilizar las palabras clave async y await para que nuestro programa espere a que se complete la operación asíncrona antes de continuar.

Usando la API Fetch, podríamos hacer algo como esto para obtener datos en el a función  `fetchDataFromApi`:

```
function fetchDataFromApi() {
  fetch('https://v2.jokeapi.dev/joke/Programming?type=single')
    .then(res => res.json())
    .then(json => console.log(json.joke));
}

fetchDataFromApi();
console.log('Finished fetching data');
```

Aquí se obtiene un chiste de programación de la `JokeAPI`. La respuesta de la API está en formato JSON, así que hay que extraer esa respuesta una vez que la solicitud se completa (usando el método json()), y luego registrar el chiste en la consola. Si se ejecuta este código en un navegador, se verá que las cosas se siguen registrando en la consola en el orden incorrecto.

Para solucionar esto se puede usar await. 

Lo primero que se hace es etiquetar la función contenedora como asíncrona usando async:

```
async function fetchDataFromApi() {
  fetch('https://v2.jokeapi.dev/joke/Programming?type=single')
    .then(res => res.json())
    .then(json => console.log(json.joke));
}
```

Como devuelve una promesa, es posible obtener el orden de ejecución correcto encadenando un `then()` a la llamada a la función:

```
fetchDataFromApi()
  .then(() => {
    console.log('Finished fetching data');
  });
```

Si ejecutamos el código, quedará algo así:

```
"If Bill Gates had a dime for every time Windows crashed ... Oh wait, he does."
Finished fetching data
```

No es la intención y aquí es donde se introduce el conjunto async/await. Lo siguiente que hay que hacer es poner la palabra clave `await` delante de cualquier operación asíncrona dentro de la función. Esto forzará al intérprete de JavaScript a "pausar" la ejecución y esperar el resultado. Podemos asignar los resultados de estas operaciones a variables:

```
async function fetchDataFromApi() {
  const res = await fetch('https://v2.jokeapi.dev/joke/Programming?type=single');
  const json = await res.json();
  console.log(json.joke);
}
```

También se necesita esperar al resultado llamando a la función `fetchDataFromApi`:

```
await fetchDataFromApi();
console.log('Finished fetching data');
```
Sin embargo, si se quiere ejecutar este código, aparecerá el siguiente error:

```
Uncaught SyntaxError: await is only valid in async functions, async generators and modules
```

Esto se debe a que no se puede usar `await` fuera de una función async en un script que no sea un módulo, como se ha mencionado al principio. Se puede resolver el problema envolviendo el código de llamada en una función propia, que también se ha de marcar como `async`:

```
async function fetchDataFromApi() {
  const res = await fetch('https://v2.jokeapi.dev/joke/Programming?type=single');
  const json = await res.json();
  console.log(json.joke);
}

async function init() {
  await fetchDataFromApi();
  console.log('Finished fetching data');
}

init();
```

Si se ejecuta el código, el `output` aparecerá en el orden correcto:

```
UDP is better in the COVID era since it avoids unnecessary handshakes.
Finished fetching data
```

El ejemplo anterior utilizaba dos declaraciones de funciones con nombre (la palabra clave function seguida del nombre de la función), pero no se está limitadó a ellas. También se pueden marcar como asíncronas expresiones de función, funciones en flecha y funciones anónimas.

* Considerar el siguiente ejemplo de función anónima:

```
const fetchDataFromApi = async function() {
  const res = await fetch('https://v2.jokeapi.dev/joke/Programming?type=single');
  const json = await res.json();
  console.log(json.joke);
}
```

Esto debería devolver lo mismo que el código anterior.


* Ejemplo del uso de async en una función flecha:

Una alternativa a crear una función 'init' añadida en el código del ejemplo de arriba sería envolver el código existente en una IIFE, definida con `async`:


```
(async () => {
  async function fetchDataFromApi() {
    const res = await fetch('https://v2.jokeapi.dev/joke/Programming?type=single');
    const json = await res.json();
    console.log(json.joke);
  }
  await fetchDataFromApi();
  console.log('Finished fetching data');
})();
```

## Manejar errores


Si una promesa es rechazada y el rechazo no es manejado, resultará en un rechazo de promesa no manejado. Esto es similar a una excepción no capturada, y la mayoría de los entornos JavaScript informarán de ello como un error. Es importante manejar siempre los rechazos de promesas cuando se utiliza async/await.

### `catch()`

Ejemplo:

```
asyncFunc().catch(
    // catch error and do something
)
```

### try/catch

También puedes manejar errores en async/await usando bloques try/catch. El bloque `try` contiene el código que podría lanzar una excepción, y el bloque `catch` contiene el código para manejar el error. Este es un concepto similar a la gestión de errores en código síncrono.

Ejemplo:

```
// a promise
let promise = new Promise(function (resolve, reject) {
    setTimeout(function () {
    resolve('Promise resolved')}, 4000); 
});

// async function
async function asyncFunc() {
    try {
        // wait until the promise resolves 
        let result = await promise; 

        console.log(result);
    }   
    catch(error) {
        console.log(error);
    }
}

// calling the async function
asyncFunc(); // Promise resolved
```

En este caso, si el programa se ejecuta correctamente, irá al bloque try. Y si el programa lanza un error, irá al bloque catch.

_____________


## Notas

+ you can use async/await in a loop. However, be aware that if you’re using await in a loop, each iteration will wait for the Promise to resolve before moving on to the next one. This means that if you’re not careful, your async functions could end up running in series instead of in parallel.

+ you can use Promise methods like .then(), .catch(), and .finally() with async/await. These methods can be useful for handling the results of async functions, especially when dealing with multiple Promises.

+ you can use multiple await expressions in a single async function. Each await expression will pause the execution of the async function and wait for the Promise to resolve or reject, then resume the execution and return the resolved value.

