# ¿Qué es una función de flecha?

Las funciones de flecha en JavaScript ofrecen una sintaxis más concisa y un ambito de uso de `this` más léxico, lo que las convierte en una potente herramienta para escribir código más limpio y legible. Ofrecen una forma más ágil de escribir expresiones de función, especialmente para funciones pequeñas y de un solo propósito

** Sintaxis**:

++Con un argumento++

```JS
const nombre_funcion = arg1 => expresión
```

++Con múltiples argumentos++

```JS
const nombre_funcion = (arg1, arg2 , ...) => expression
```

Si se conocen la sintaxis y las diferencias con las expresiones de función tradicionales, se podrán aprovechar las funciones de flecha para mejorar la experiencia de desarrollo en JavaScript.

## Diferencia entre las funciones flecha y las tradicionales

Su major diferencia con las funciones tradicionales es que el manejo de `this` es diferente. En resumen, con las funciones de flecha no hay vinculación de `this`. Sin embargo, en las funciones normales la palabra clave `this` representa el objeto que llama a la función, que puede ser la ventana, el documento, un botón o lo que sea.


Ejemplo sencillo (sin inlcuir `this`) que ilustra la diferencia al usar función flecha o la tradicional:


```JS
// Usando la forma tradicional

function saludoTradicional(nombre) {
    return "Hola, " + nombre + "!" ;
}

console.log(saludoTradicional("Juan"));

// Devolverá  'Hola, Juan!'
```

Con función flecha vemos que, además de cambiar la sintaxis, se reduce el código.

```JS
// Usando la función flecha

const saludoFlecha = (nombre) => `Hola, ${nombre}!`;

console.log(saludoFlecha( "Juan"));

// Devolverá lo mismo de antes: 'Hola, Juan!'
```

Ejemplo que ilustra la diferencia al usar función flecha o la tradicional con el uso de `this`:

```JS
// Expresión de función tradicional

function Persona() {
  this.edad = 0;
  
  setInterval(function Crecer() {
    this.edad++;
    console.log(this.edad);
  }, 1000);
}

const person = new Persona();
```     

En la expresión de función tradicional anterior, `this` dentro de la función `Crecer` se refiere al objeto global, no al objeto `Persona` como se pretendía. Para resolver este problema con las funciones tradicionales, los desarrolladores suelen utilizar soluciones como almacenar `this` en una variable separada (`self` o `_this`) o utilizar `bind`.

Con las funciones de flecha, la palabra clave `this` tiene un alcance léxico, lo que significa que se resuelve en la función que no es de flecha. Esto hace que sea más fácil acceder al contexto this correcto sin necesidad de recurrir a métodos alternativos:

```JS
// Función flecha

function Persona() {
  this.edad = 0;
  
  setInterval(() => {
    this.edadd++;
    console.log(this.edad);
  }, 1000);
}

const persona = new Persona();
```     

En la versión de la función de flecha, `this` se refiere correctamente al objeto `Persona`, permitiendo que la propiedad `edad` se incremente como se esperaba.
