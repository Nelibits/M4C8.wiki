# ¿Qué es una promesa en JS?

El manejo de operaciones asíncronas en Javascript es una parte fundamental de la creación de aplicaciones web interactivas y con capacidad de respuesta. La programación asíncrona permite que tareas como las llamadas a la API, la lectura de archivos o los temporizadores se ejecuten en segundo plano, lo que garantiza que la aplicación siga teniendo capacidad de respuesta.

Las promesas de JavaScript son una herramienta robusta para el manejo de operaciones asíncronas, ofreciendo un enfoque más manejable a las devoluciones de llamada. Con ellas, se puede escribir código JavaScript más limpio y eficiente.

La “función ejecutora” de una promesa es llamada antes que el constructor de `Promise` retorne el objeto creado. Es decir, una promesa es un proxy para un valor que no se conoce en el momento en que se crea la promesa. El objetivo de resolve y reject es, como el nombre indica, resolver y rechazar la promesa, respectivamente. La idea es poder utilizar `Promise` en tareas asíncronas, y, cuando esta tarea se finalice, se llame a `resolve` si está todo correcto, o a `reject` si ha habido algún error.

Una promesa puede tener uno de los siguientes estados:

* Pending: estado inicial, ni cumplido (fulfilled), ni rechazado (rejected).
* Fulfilled: la operación se ha completado con éxito.
* Rejected: La operación ha fallado.
    
 Dependiendo del estado de la promesa, se ejecutarán unos métodos u otros, y volverá a la promesa, tratará el error o hará acciones de 'async'. Se observa el comportamiento de las promesas en el siguiente diagrama:

![Diagrama_promises](promises_foto.png)


**Sintaxis** básica de una promesa:

```
const myPromise = new Promise((resolve, reject) => {
  // Asynchronous operation here
  if (/* operation successful */) {
    resolve('Success');
  } else {
    reject('Error');
  }
});
```

Crear una promesa implica pasar una función ejecutora al constructor `Promise`, que contiene la operación asíncrona y dicta si la promesa debe resolverse o rechazarse. Una vez creada una promesa, se puede utilizar con los métodos `.then()`, `.catch()` y `.finally()` para manejar el estado cumplido o rechazado.

**Sintaxis** ejemplo de lo comentado:

```
myPromise
  .then((value) => {
    // Handle success
    console.log(value);
  })
  .catch((error) => {
    // Handle error
    console.error(error);
  })
  .finally(() => {
    // Execute cleanup or final operations
    console.log('Completed');
  });
```

`.then()` permite encadenar múltiples promesas, creando una secuencia de operaciones asíncronas que se ejecutan una tras otra. El método `.catch()` se utiliza para gestionar cualquier error que se produzca en la cadena de promesas. El manejo adecuado de errores es crucial en la programación asíncrona para asegurar la fiabilidad y robustez de las aplicaciones web. Las promesas proporcionan una forma limpia y directa de capturar y manejar errores.

Existe también un método llamado `fetch()` que se utiliza para recuperar recursos de un servidor. Devuelve una promesa, que resuelve el objeto `Response`, que encapsula la respuesta del servidor a la solicitud. `fetch()` facilita tanto las solicitudes GET, normalmente empleadas para obtener datos, como las solicitudes POST, utilizadas para enviar datos a los servidores.

Además, `fetch()` integra a la perfección funcionalidades HTTP avanzadas como Cross-Origin Resource Sharing (CORS) y otras extensiones, enriqueciendo la experiencia de desarrollo web con mayor seguridad e interoperabilidad.

Ejemplo de sintaxis del uso de fecth():
```
fetch('https://api.example.com/data')
  .then(response => response.json())
  .catch(error => console.error('Failed to fetch data:', error));
```

## Algunos métodos de promesas avanzados

Las promesas en JavaScript ofrecen algo más que una funcionalidad básica. Hay varias características avanzadas diseñadas para manejar patrones asíncronos complejos de manera eficiente.

### Promise.all()

Cuando necesitas ejecutar múltiples promesas en paralelo y esperar a que todas ellas se completen, `Promise.all()` es increíblemente útil.

**Sintaxis**:

```
Promise.all([promise1, promise2, promise3])
  .then((results) => {
    // results is an array of each promise's result
    console.log(results);
  })
  .catch((error) => {
    // If any promise is rejected, catch the error
    console.error("A promise failed to resolve", error);
  });
```

### Promise.race()

`Promise.race()` es similar a `Promise.all()``, pero resuelve o rechaza en cuanto una de las promesas del iterable resuelve o rechaza, con el valor o razón de esa promesa.

```
Promise.race([promise1, promise2, promise3])
  .then((value) => {
    // Value of the first resolved promise
    console.log(value);
  })
  .catch((error) => {
    // Error of the first rejected promise
    console.error(error);
  });
```

### Promise.allSettled()

Este método devuelve una promesa que se resuelve después de que todas las promesas dadas se hayan resuelto o rechazado, con una matriz de objetos que describen el resultado de cada promesa.

Promise.allSettled([promise1, promise2, promise3])
  .then((results) => {
    results.forEach((result) => console.log(result.status));
  });

### Promise.any()

`Promise.any()` toma un iterable de objetos Promise y, en cuanto una de las promesas del iterable se cumple, devuelve una única promesa que se resuelve con el valor de esa promesa.

Promise.any([promise1, promise2, promise3])
  .then((value) => {
    console.log(value);
  })
  .catch((error) => {
    console.error('All promises were rejected');
  });

## Casos reales

A continuación veremos algunos ejemplos del uso de promesas en casos prácticos que se pueden encontrar en el día a día de la programación. 


Fetching Data from an API

Ejemplo de su uso en la obtención de datos de una API remota:

```
fetch('https://api.example.com/data')
  .then(response => response.json())
  .then(data => console.log(data))
  .catch(error => console.error('Fetch error:', error));
```

Otro uso práctico es envolver funciones basadas en callbacks (como las de Node.js) en promesas para un uso más limpio y moderno de la API.

Ejemplo:

```
const fs = require('fs').promises;

fs.readFile('path/to/file.txt', 'utf8')
  .then(data => console.log(data))
  .catch(error => console.error('Read file error:', error));
```

_______ 

Algunas buenas prácticas en el uso de promesas en Javascript:

+ Utilizar `Promise.all()` o `async/await` para mantener tu código limpio y legible.
+ Evitar el infierno de las promesas: Al igual que el infierno de las devoluciones de llamada, las cadenas de promesas pueden anidarse y complicarse.
+ Utilizar `Promise.all()`, `Promise.spread()` y otros métodos para controlar el flujo.
+ Recoger (catch) siempre los errores: los rechazos de promesas no gestionados pueden causar errores difíciles de encontrar.
+ Utilizar `.catch()` o `try/catch` con `async/await`.
+ Utilizar un `catch()` adicional para controlar los errores. A veces se puede querer definir controladores de rechazo como segundo argumento para llamadas al método `then()`. Pero esto no es una buena práctica. 
+ Encadenar correctamente: es importante recordar devolver promesas de sus manejadores `.then()` para mantener la cadena en marcha.


