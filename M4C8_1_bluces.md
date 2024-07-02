# ¿Qué tipo de bucles hay en JS?

JavaScript tiene muchas formas de ejecutar bucles sobre estructuras de datos, dependiendo de lo que se necesite hacer con los datos que contiene, el tamaño de una estructura de datos, así como el tipo de estructura de datos. Su lógica básica se puede observar en el diagrama de abajo. 

![JS_loops](loops_diagram.png)

A continuación, se explicarán las distintas formas de ejecutar bucles en JS.

+ Sentencia for: Contadores explícitos, iteraciones, tamaños de paso y consideraciones de rendimiento
+ Sentencias `break` y `continue`: Salida prematura de bucles `for` e iteraciones
  y las sentencias `label` en bucles: Ir a un punto específico en el flujo de trabajo de un bucle.
+ Sentencias `while` y `do while`: Bucles que se ejecutan con una expresión.
+ Sentencia `for in`: Un bucle para estructuras de datos de valor clave.
+ Sentencia `for of`: Protocolos iterable e iterador, además de qué son y cómo hacer objetos iterables.
+ Generadores y expresiones yield: Funciones que operan con objetos iterables.
+ Ciertos tipos de datos JS tienen métodos incorporados que producen el mismo resultado que los bucles con sentencias for, while, do while e inclusive for in, pero con una sintaxis más simple:
    Métodos de bucle de matriz: `every(), filter(), forEach(), map(), reduce() & reduceRight()`.

A continuación, se explicarán estas formas de ejecutar bucles.

## Sentencias `for`

El primer bucle for de JavaScript que es más probable encontrar hasta el día de hoy es uno con una sentencia for. La razón por la que la sentencia for se sigue utilizando hoy en día es porque es la más flexible, con la capacidad de terminar prematuramente un bucle cuando una condición es verdadera, definir el número de veces que se ejecuta un bucle por algo que no sea el tamaño de una estructura de datos, así como ajustar los incrementos en los que se realizan las iteraciones (también conocido como tamaño de paso).

**Sintaxis**: 

```
for (statement 1 ; statement 2 ; statement 3){
    code here...
}
```

La sintaxis de la sentencia for consiste en tres expresiones separadas por:
envueltas en () y prefijadas con for, con el bloque de código a ejecutar en cada iteración envuelto en una sentencia de bloque por llaves {}.

El propósito de las tres expresiones que siguen a la sentencia for es el siguiente:

Expresión de inicialización para el bucle. Generalmente se utiliza para declarar una variable de control del bucle (ej.let i = 0;).
Expresión evaluada al inicio de cada iteración del bucle, para determinar la ejecución de la sentencia de bloque cuando es verdadera o la finalización del bucle cuando es falsa. Generalmente se utiliza con la variable de control y el límite para determinar la cantidad de iteraciones (por ejemplo, i < 10;).

Debido a la flexibilidad de la sentencia for, estrictamente hablando las tres expresiones que acompañan a una sentencia for son parámetros opcionales. Sin embargo, aunque es válido declarar un bucle for de la forma for(;;) { } -- que es un bucle sin fin -- y confiar en una sentencia dentro de la sentencia de bloque para terminarlo, este tipo de sintaxis for sin expresiones puede ser poco obvia y confusa, por no mencionar que hay otras alternativas más obvias de sintaxis de bucle for en JavaScript para declarar bucles sin fin, como las sentencias while y do while.

Aunque las expresiones para controlar una sentencia for pueden parecer a prueba de fallos, la forma en que se declaran estas expresiones puede tener un impacto en el rendimiento. Este impacto varía cuando se declara la variable de control con la palabra clave var o con la palabra clave let -- porque influye en la visibilidad del ámbito del bloque y en la elevación -- así como si el número de iteraciones se especifica como una constante o se calcula en cada iteración.

Ejemplo: 

Este ejemplo ilustra cuatro variaciones de esta clásica sintaxis de bucle `for` de JavaScript con métricas de rendimiento utilizando los métodos `console.time() & console.timeEnd()` del objeto console.

```
let primeNumbers = [2,3,5,7,11];

// Opción 1
// La menos eficiente
// var como contador y tamaño en la definición del bucle

console.time("loopOption1");
for (var i = 0; i < primeNumbers.length; i++) {
  console.log(primeNumbers[i]);
}
console.timeEnd("loopOption1");
```

La primera opción y la sintaxis menos eficiente presentada en el ejemplo consiste en declarar la variable de control con la palabra clave `var` y declarar el número de veces que se ejecuta el bucle directamente con la propiedad `.length` de la estructura de datos. El problema de esta primera opción es que, debido al ámbito de bloque y a la elevación, conduce al cálculo repetido de un valor constante. En este caso, la variable de control del bucle i for se declara inline, lo que obliga al motor de JavaScript a elevar (hoist) la variable. Además, se realiza una evaluación contra `primeNumbers.length` en cada iteración para determinar cuándo terminar el bucle, algo que es ineficiente para un valor que no cambia en el transcurso de un bucle.

```
// Opción 2
// Más eficiente
// `var` predefinido con contador y tamaño

var primeLength = primeNumbers.length;

console.time("loopOption2");
for (var j = 0; j < primeLength; j++) {
  console.log(primeNumbers[j]);
}
console.timeEnd("loopOption2");
```

La segunda opción produce un bucle `for` ligeramente más eficiente al declarar el número de iteraciones en una variable predefinida `primeLength` en lugar de llamar a la propiedad `.length` de la estructura de datos en cada iteración.

```
// Opción 3
// Más eficiente
// `let` como contador y tamaño en la definición del bucle

console.time("loopOption3");
for (let k = 0; k < primeNumbers.length; k++) {
  console.log(primeNumbers[k]);
}
console.timeEnd("loopOption3");
```

 En la tercera opción, el bucle se ejecuta aún más eficientemente declarando la variable contador con la palabra clave let (para evitar el hoisting) aunque sigue utilizando la propiedad `.length` de la estructura de datos en cada iteración.

```
// Opción 4
// La más eficiente
// `let` como contador y tamaño en una `const` predeterminado

const primeLengthConst = primeNumbers.length;

console.time("loopOption4");
for (let l = 0; l < primeLengthConst; l++) {
  console.log(primeNumbers[l]);
}
console.timeEnd("loopOption4");
```

La cuarta opción, que produce el bucle `for` más eficiente, utiliza la palabra clave let para declarar la variable de control y declara el número de veces que se ejecuta el bucle en una variable predefinida `primeLengthConst` como una variable `const` frente a llamar a la propiedad `.length` de la estructura de datos en cada iteración.

Como se puede ver en estos ejemplos, el mayor impacto en el rendimiento en este tipo de bucle `for` está en la variable de control que ofrece más rendimiento con la palabra clave `let` frente a `var`, seguido de declarar el número de iteraciones en una variable predefinida con `const` frente a calcular el número de iteraciones cada vez con la propiedad `.length` de una estructura de datos.

## Sentencias `break` y `continue`

A menudo, un bucle se ejecuta hasta que una determinada condición se evalúa como verdadera, saliendo prematuramente de su carga de trabajo. En JavaScript, la sentencia `continue` se utiliza para salir de una iteración de un bucle `for` antes de que concluya, mientras que la sentencia `break` se utiliza para salir completamente de un bucle for antes de que concluya. Vale la pena señalar que las sentencias `break` y `continue` son aplicables a cualquier tipo de bucle de JavaScript y no sólo a los bucles creados con la sentencia `for` presentada anteriormente.

Ejemplo 1:

```
let primeNumbers = [2,3,5,7,11];

const primeLength = primeNumbers.length;

for (let i = 0; i < primeLength; i++) {
  // Continue to next iteration when primeNumber > 4 & < 10
  if (primeNumbers[i] > 4 && primeNumbers[i] < 10) {
     continue;
  }
  console.log(primeNumbers[i]);
}
```

El primer ejemplo realiza un bucle sobre la matriz `primeNumbers` y dentro del bloque de código comprueba si el valor de la iteración en `primeNumbers` es mayor que 4 o menor que 10 para invocar una sentencia `continue`. En este caso, cuando el valor de `primeNumbers` está entre 4 y 10 la sentencia continue hace que el bucle pase inmediatamente a la siguiente iteración, saltándose la sentencia `log` cuando el valor de iteración de `primeNumbers` es 5 y 7.

Ejemplo 2: 
```
let vowels = ["a","e","i","o","u"];

const vowelsLength = vowels.length;
console.log("vowels ",vowelsLength);

for (let j = vowelsLength-1; j >= 0; j--) {
  // Break loop when vowel == "i"
  if (vowels[j] == "i") {
     break;
  }
  console.log(vowels[j]);
}
```

El segundo ejemplo hace un bucle sobre la matriz `vowels` con un contador decreciente para facilitar un bucle de orden inverso. Dentro del bloque de código, se hace una comprobación para cuando el valor de la iteración sobre `vowels` es igual a "i" para invocar una sentencia break. En este caso, cuando un valor de `vowels` es igual a "i", la condición se evalúa como verdadera y la sentencia `break` hace que el bucle termine inmediatamente, saltándose la sentencia `log` cuando el valor de la iteración de `vowels` es igual a "i", así como cualquier iteración restante (es decir, cuando un valor de `vowels` es "e" y "a").

## GoTo en el flujo de trabajo de un bucle 

Las etiquetas JavaScript admiten la construcción de programación GoTo. Aunque los GoTo suelen ser controvertidos en muchos lenguajes de programación, ya que pueden reducir la legibilidad y dar lugar a flujos de trabajo "espagueti", los GoTo sirven para cambiar el flujo de trabajo de ejecución de un programa a una línea de código predeterminada.

En el contexto de los bucles `for`, las etiquetas pueden ser particularmente útiles para cambiar el flujo de trabajo de ejecución en bucles anidados. Mientras que las sentencias `break` y `continue` se utilizan para salir completamente de un bucle o salir prematuramente de una iteración de bucle, lo hacen en el contexto de un único bucle. Para salir de iteraciones de bucle de cualquier forma cuando hay más de un bucle involucrado, las sentencias label se utilizan junto con las sentencias `break` y `continue` para indicar a qué línea de código romper o continuar un flujo de trabajo.

Los nombres de etiquetas en JavaScript se declaran como palabras seguidas de dos puntos : para indicar una ubicación potencial a la que se puede enviar el control del flujo de trabajo, lo que significa que normalmente se declaran justo antes del inicio de un bucle `for`. Para enviar el control del flujo de trabajo a una etiqueta determinada, las sentencias `break` y `continue` se utilizan junto con el nombre de una etiqueta, donde una sentencia `break` o `continue` va seguida del nombre de una etiqueta. Vale la pena señalar que las sentencias `label` son aplicables a cualquier tipo de bucle y no sólo a los bucles creados con la sentencia for presentada anteriormente.

Los siguientes ejemplo ilustra el uso de etiquetas en bucles `for`.

Ejemplo 1:

```
let primeNumbers = [2,3,5,7,11];

const primeLength = primeNumbers.length;

// Outer label
xPlane:
for (let x = 0; x < primeLength; x++) {
  // Inner label
  yPlane:
  for (let y = 0; y < primeLength; y++) {
     console.log("Processing ", primeNumbers[x], primeNumbers[y]);
     if (primeNumbers[x] == primeNumbers[y]) { 
      console.log("Symmetrical coordinate ", primeNumbers[x], primeNumbers[y]);
      // Continuar con la etiqueta exterior después de la coincidencia simétrica
      continue xPlane;
     }
  }
}
```

Ejemplo 2:

```
let vowels = ["a","e","i","o","u"];

const vowelsLength = vowels.length;

// Matriz de marcador de posición para utilizar dentro del bucle

let diphthongs = [];

// Bucle exterior

outerLoop:
for (let i = 0; i < vowelsLength; i++) {
  // Bucle interior
  innerLoop:
  for (let j = 0; j < vowelsLength; j++) {
    // Continúa en el bucle interno si las vocales (vowels) son iguales
    if (vowels[i] == vowels[j]) { 
      continue innerLoop;
    }
    // Añadir hasta diez diptongos a la matriz diphthongs
    if (diphthongs.length < 10) { 
      diphthongs.push(`${vowels[i]}${vowels[j]}`);
    // Break to outer label after ten diphthongs
    } else { 
      break outerLoop;
    }
  }
}
// Devolver todos los diptongos añadidos a la matriz de diphthongs

console.log("First ten diphthongs ", diphthongs);
``` 

El primer ejemplo crea un par de bucles para iterar sobre la matriz `primeNumbers` y obtener coordenadas. Observa que precediendo a cada sentencia for están las etiquetas `xPlane:` y `yPlane:`. Cuando los valores para cada iteración en `primeNumbers` son los mismos, la coordenada simétrica se registra y la sentencia continue xPlane; se utiliza para enviar el flujo de trabajo de vuelta al inicio del bucle exterior y evitar hacer iteraciones innecesarias sobre valores que no son simétricos. La sentencia `log console.log("Procesando ", primeNumbers[x], primeNumbers[y]);` confirma que la sentencia continue `xPlane;` funciona, ya que las coordenadas en las que los valores del bucle exterior son mayores que los del bucle interior nunca se procesan.

El segundo ejemplo crea un par de bucles para iterar sobre la matriz `vowels` y colocar los diptongos en una matriz separada (`diphthongs`). Observe que precediendo a cada sentencia for están las etiquetas `outerLoop:` e `innerLoop:`. Cuando los valores para cada iteración en `vowels` son los mismos, se utiliza la sentencia `continue innerLoop;` que tiene el efecto de una sentencia `continue` simple porque se aplica al bucle más interno. Si los valores de cada iteración en `vowels` son iguales, se crea un diptongo con los valores y se añade a la matriz `diphthongs`. Una vez que el décimo diptongo se añade a la matriz `diphthongs`, el bucle entra en la sentencia `break outerLoop` que se utiliza para enviar el flujo de trabajo al bucle externo y terminar el bucle. Finalmente, puede ver que la matriz `diphthongs` se registra con diez elementos de diptongos en ella.

## Sentencias `while` y `do while`

Una alternativa a los bucles con sentencias `for` son los bucles con sentencias `while` o `do while`. A diferencia de las sentencias `for`, que suelen utilizar hasta tres expresiones para definir la lógica de un bucle, los bucles con sentencias `while` y `do while` sólo requieren una expresión para definir cuándo termina un bucle. Esto hace que sean mucho más simples de declarar, pero al mismo tiempo puede hacerlas menos flexibles ya que cualquier variable de control y/o ajuste de tamaño de paso debe hacerse directamente en el cuerpo de un bucle.Por lo tanto, los bucles con sentencias `while` o `do while` son más adecuados cuando no hay necesidad de una variable de control o ajuste de tamaño de paso.

**Sintaxis**:

```
while (condition) {
    Code block to be executed
}
```

La sintaxis de las sentencias `while` y `do while` consiste en una expresión para finalizar un bucle cuando se evalúa a `false`, así como una sentencia de bloque entre llaves {} que contiene la lógica a ejecutar en cada iteración en la que la expresión del bucle se evalúa a `true`. La única diferencia entre un bucle for con una sentencia `while` y `do while`, es que la sentencia while evalúa su expresión antes de realizar una iteración y la sentencia do while evalúa su expresión después de realizar una iteración. Esto garantiza que un bucle `do while for` ejecuta su sentencia de bloque al menos una vez y siempre antes de que se determine si el bucle ha finalizado, mientras que una iteración de bucle `while for` sólo ejecuta su sentencia de bloque después de que se determine si el trabajo de un bucle ha finalizado.

Los bucles con las sentencias `while` y `do while` también pueden utilizar sentencias break y continue para salir prematuramente de bucles o iteraciones, así como sentencias label para alterar el flujo de trabajo de un bucle y enviarlo a una línea de código predeterminada. Además, también es posible crear un bucle sin fin más limpio con una sentencia `while` o `do while` utilizando la sintaxis `while(true) { }`` o `do { } while(true)` y confiando en una sentencia `break` dentro del bucle para terminarlo.

El siguiente ejemplo ilustra cómo crear bucles con las sentencias `while` y `do while`:

```

let primeNumbers = [2,3,5,7,11];

while (primeNumbers.length) { 
  console.log(primeNumbers.pop());
}

let vowels = ["a","e","i","o","u"];

do { 
  console.log(vowels.shift());
} while (vowels.length > 2);
```

El bucle `while` del ejemplo itera sobre la matriz `primeNumbers`. La expresión del bucle `while` comprueba `primeNumbers.length`, por lo que siempre realiza una iteración mientras la matriz `primeNumbers` no esté vacía. Dentro de la sentencia de bloque del bucle `while`, el método `pop()` del tipo de datos Array se utiliza para eliminar el último elemento de `primeNumbers` y mostrar dicho elemento en una sentencia `log`, de esta manera, la matriz se vacía eventualmente causando que la expresión del bucle `while` se evalúe a `false` y termine el bucle.

El bucle `do while` itera sobre la matriz `vowels`. La expresión del bucle `while` comprueba si `vocales.longitud > 2`, por lo tanto se realiza una iteración siempre que la matriz `vowels` tenga más de elementos. Dentro de la sentencia de bloque del bucle `do while`, se utiliza el método `shift()` del tipo de datos Array para eliminar el primer elemento de `vowels` y mostrar dicho elemento en una sentencia `log`, de esta manera, la matriz alcanza finalmente un tamaño de 2 provocando que la expresión del bucle `do while` devuelva falso (`falso`) y finalice el bucle.

## Sentencias `for in`

The for in loop syntax was the first construct designed to loop over JavaScript key-value data structures. Unlike the for, while and do while statements which don't necessarily peg loops to data structures, that is, they can run loops with 'n' iterations using counters and conditionals irrespective of a data structure, the for in statement requires loops to be made against a data structure.

**Sintaxis**:

```
for (let i in obj1) {
    // Prints all the keys in
    // obj1 on the console
    console.log(i);
}
```

Al igual que otros bucles de JavaScript, la sentencia de bloque de una sentencia `for in` también puede hacer uso de sentencias break y continue (incluyendo sentencias label) para salir prematuramente de un bucle o iteración.

El bucle `for in` está diseñado para iterar sobre estructuras de datos clave-valor siguiendo las siguientes reglas:

+ Todos los elementos clave-valor son procesados por un bucle `for in`, excepto aquellos elementos que tienen una clave como tipo de dato símbolo.
+ Todos los elementos clave-valor son procesados por un bucle `for in`, siempre que el valor de un elemento sea enumerable.
+ Para comprender plenamente lo que significan estas dos últimas reglas para un bucle `for in`, es inevitable echar un vistazo más de cerca a los tipos de datos de JavaScript que tienen estructuras de datos clave-valor.

La estructura de datos clave-valor más versátil es el tipo de datos Objeto y es precisamente esta estructura de datos para la que el bucle `for in` es más adecuado, así como la estructura de datos donde potencialmente puedes enfrentarte a estas dos reglas asociadas con los bucles `for in`. Ahora bien, esto no significa que el tipo de datos Objecto sea la única estructura de datos clave-valor, otros tipos de datos como Array (matriz) y Cadena también funcionan como estructuras de datos clave-valor, por lo que también pueden ejecutarse a través de un bucle `for in`.

Sin embargo, debido a que las cadenas y matrices siempre tienen elementos con valores enteros de clave simple y carecen del concepto de que los valores de los elementos sean enumerables (por no mencionar que estos tipos de datos tienen otros mecanismos de bucle incorporados) la sentencia `for in` casi siempre se utiliza con objetos.

Cuando se trata del tipo de datos Objeto y de las reglas `for in` mencionadas en la lista anterior, hay que salirse del camino típico para realizarlas. La mayoría de las claves añadidas a los tipos de datos Objeto no son Símbolos y la mayoría de los valores añadidos a los tipos de datos Objeto son enumerables por defecto. Para hacer que la clave de un tipo de datos Object sea un Símbolo es necesario crear explícitamente un tipo de datos Symbol y para hacer que el valor de un tipo de datos Object no sea enumerable es necesario establecer explícitamente su descriptor de propiedad enumerable a falso, lo que sólo puede hacerse con los métodos `Object.defineProperty()` u `Object.defineProperties()`.

El siguiente ejemplo ilustra el uso de la sentencia for in en los tipos de datos Object y, para completar, también muestra cómo se puede utilizar la sentencia for in en los tipos de datos String y Array:

```
let language = "JavaScript";
let vowels = ["a","e","i","o","u"];
let languages = {JavaScript: {
                  creator:"Eleanor Eich"
                  }
                }

// Bucle para una cadena

for (const key in language) { 
  console.log(`langauge 
  key: ${key};
  value: ${language[key]}`);
}


// Bucle para una matriz

for (const key in vowels) { 
  console.log(`vowels
  key: ${key};
  value: ${vowels[key]}`);
}


// Bucle iterando por un objeto

for (const lang in languages) {
  console.log(`languages
  key: ${lang};
  value: ${JSON.stringify(languages[lang])}`);
}


// Bucle sobre la propiedad Objeto anidada

for (const version in languages.JavaScript) { 
  console.log(`languages.JavaScript
  key: ${version};
  value:${languages.JavaScript[version]}`);
}


// Añadir propiedades al objeto de varias formas
// Notación de puntos

languages.TypeScript = {creator:"Microsoft Corporation"};
// Object.defineProperty como no enumerable
Object.defineProperty(languages, "Ruby", {
  value: {creator:"Yukihiro Matsumoto"},
  enumerable: false
});
// Object.defineProperty como enumerable 
Object.defineProperty(languages, "Rust", {
  value: {creator:"Graydon Hoare"},
  enumerable: true
});
// Notación de corchetes
languages["WebAssembly"] = {creator:"World Wide Web Consortium (W3C)"};
// Notación entre corchetes, con la tecla Símbolo
languages[Symbol.for("Python")] = {creator:"Guido van Rossum"};

// Inspeccionar el objeto `lenguages` 
// Todas las propiedades están ahí y se muestran

console.log("languages: %o", languages);


// Bucle sobre el objeto `languages`
// Los valores no enumerables ("Ruby") y las claves de símbolo ("TypeScript") son ignorados por `for in`.

for (const lang in languages) { 
  console.log(`languages
  key: ${lang}; 
  value: ${JSON.stringify(languages[lang])}`);
}
```

El ejemplo anterior comienza declarando tres tipos de datos: una Cadena, una Matriz y un Objecto. A continuación, puede ver que se aplica el bucle `for in` a cada uno de ellos. En cada caso, la variable declarada entre las palabras clave `for` e `in` se utiliza dentro de la sentencia de bloque del bucle, para emitir un mensaje de registro con la clave y también utilizar la clave para acceder a su valor asociado.

La salida del bucle `for in` para la cadena `lenguage` y la matriz `vowels` confirma la afirmación anterior sobre las claves en este tipo de estructuras de datos, todas las claves son enteras. Además, los valores asociados para cada clave constituyen una cadena o una matriz. El objeto `languages` tiene entonces dos bucles `for in` aplicados a él, el primero hace un bucle sobre todo el objeto `language`, mientras que el segundo bucle utiliza la clave `JavaScript` para hacer un bucle sobre el objeto anidado `languages.JavaScript`.

El aspecto más interesante del ejemplo es la sección en la que se añaden varios elementos al objeto `lenguages`. En primer lugar, se utiliza una notación de puntos para añadir la clave `TypeScript` con un valor de `{creator: "Microsoft Corporation"};`. A continuación, se añaden dos elementos más a `lenguages` con el método `Object.defineProperty():`` la clave "Ruby" con un descriptor de propiedad `enumerable: false` y un valor de `{creator: "Yukihiro Matsumoto"};`` y la clave "Rust" con un descriptor de propiedad `enumerable: true` y un valor de `{creator: "Graydon Hoare"}``. Por último, se añaden dos elementos adicionales a `lenguages` con una notación entre corchetes: la clave "WebAssembly" con un valor de `{creator: "World Wide Web Consortium (W3C)"};`` y la clave Symbol `Symbol.for("Python")`` con un valor de `{creator: "Guido van Rossum"}``.

Una vez añadidos los nuevos elementos del objeto `lenguages`, se utiliza una sentencia `log` de objetos de consola para mostrar el contenido en `lenguages` y confirmar que todos los nuevos elementos están presentes. Sin embargo, la última sentencia  realiza un bucle `for in` sobre el objeto `languages` actualizado, donde puede ver que los elementos con la clave "Ruby" y `Symbol.for("Python")` no se muestran. La razón por la que estos elementos no se muestran, es porque el valor de la clave "Ruby" está marcado con un descriptor de propiedad `enumerable: false` y la clave `Symbol.for("Python")` es un símbolo, los cuales se omiten en los bucles `for in`.

## Sentencias `for of`

Los protocolos iterable e iterator están directamente relacionados con los bucles realizados con la sentencia `for of`. De hecho, la sentencia for of no funciona si no es con objetos JavaScript que soporten los protocolos `iterable` e `iterator`. Casi todos los tipos de datos de JavaScript pueden producir objetos que soporten los protocolos `iterable` e `iterator`, objetos que también se conocen como objetos iterables.

Es muy importante entender que las sentencias `for of` sólo funcionan con tipos de datos que generan objetos iterables. A continuación se puede observar la sintaxis de las sentencias `for of`.

**Sintaxis**:

```
for (let <reference> of <iterable_object>) {
    console.log(<reference>);
}
```

Como se puede ver, un bucle con la sentencia `for of` consiste en una expresión envuelta en () y prefijada con `for`. La expresión consiste en una referencia variable para mantener cada elemento de un objeto iterable en cada iteración. La sentencia de bloque entre llaves {} se declara para ejecutar lógica de negocio en cada iteración que tiene acceso a la referencia variable declarada entre las palabras clave for y of.

Un objeto iterable puede ser tan simple como una cadena (por ejemplo, para obtener cada letra de una cadena), una matriz (por ejemplo, para obtener cada elemento de una matriz), a algo tan elaborado como una estructura de datos que representa un archivo (por ejemplo, para obtener cada línea de un archivo). Todo lo que un objeto iterable necesita cumplir son los protocolos iterable e iterator, pero más detalles sobre esto en breve.

El siguiente ejemplo ilustra cómo crear bucles con la sentencia for of y varios tipos de datos que producen objetos iterables:

```
let language = "JavaScript";
let primeNumbers = [2,3,5,7,11];
let jsFramework =  new Map([["name","React"],["creator","Facebook"],["purpose","UIs"]])

// Bucle sobre cadena

for (let value of language) {
    console.log(value);
}


// Cadena sobre una matriz

for (let value of primeNumbers) {
    console.log(value);
}


// Bucle sobre Map

for (let [key, value] of jsFramework){
     console.log(`langauge 
  key: ${key};
  value: ${value}`);
}
```

Notice the third example uses a Map data type and the syntax for (let [key, value] of jsFramework) with two references (one for key and another for values) vs. a single reference like the first two examples, this is due to the way Map data types use key-value elements.

In most cases, a for of statement is used to walk through all the elements in an iterable object, but it's possible to customize or terminate a for of statement prematurely just like it's done in other JS loop statements, using the break or continue statement.

Se observa que el tercer ejemplo utiliza un tipo de datos `Map` y la sintaxis `for` (`let [key, value]` de `jsFramework`) con dos referencias (una para `key` y otra para `values`) frente a una única referencia como en los dos primeros ejemplos, esto es debido a la forma en que los tipos de datos `Map` utilizan los elementos clave-valor.

En la mayoría de los casos, una sentencia `for of` se utiliza para recorrer todos los elementos de un objeto iterable, pero es posible personalizar o terminar prematuramente una sentencia for of al igual que se hace en otras sentencias de bucle de JS, utilizando la sentencia break o continue.

El siguiente ejemplo ilustra cómo finalizar prematuramente un bucle `for of`:

```
let language = "JavaScript";
let primeNumbers = [2,3,5,7,11];
let jsFramework =  new Map([["name","React"],["creator","Facebook"],["purpose","UIs"]])

// la sentencia break es válida en la sentencia for of

for (let value of language) {
     if (value == "S") { 
       break;
     }
    console.log(value);
}


// la sentencia continue es válida en la sentencia for of

for (let value of primeNumbers) {
     if (value > 4 && value < 10) {
     continue;
    }
    console.log(value);
}


// la sentencia break es válida en una sentencia for of

for (let [key, value] of jsFramework){
      if (key == "creator" && value == "Facebook") {
        break;
      }
     console.log(`langauge 
  key: ${key};
  value: ${value}`);
}
```

El ejemplo anterior ilustra cómo es posible utilizar las sentencias `break` y `continue` para salir prematuramente de bucles o iteraciones en un bucle con una sentencia `for of`.

Los dos últimos ejemplos funcionan con objetos iterables, sin embargo, es importante ilustrar que los bucles con la sentencia for of no funcionan con objetos no iterables. 

El siguiente ejemplo ilustra un ejemplo con un tipo de dato Objecto que no funciona con la sentencia `for of`:

```
let jsFramework =  {"name":"React","creator":"Facebook","purpose":"UIs"}

// Bucle sobre el objeto con `for in`

for (let [key, value] in jsFramework){
     console.log(`langauge 
  key: ${key};
  value: ${value}`);
}


// Iterar por el objeto con `for of`:  `error TypeError: jsFramework` no es iterable

for (let [key, value] of jsFramework){
     console.log(`langauge 
  key: ${key};
  value: ${value}`);
}
```

El ejemplo anterior comienza declarando la estructura de datos `jsFramework` como un objeto. El primer bucle hace uso de la sentencia `for in` que funciona correctamente en objetos, sin embargo, se puede observar que el segundo bucle que utiliza la sentencia `for of` lanza el `error TypeError: jsFramework` no es iterable. Este último error ocurre porque un objeto no produce objetos iterables.

# Generadores y expresiones `yield` (de rendimiento)

Un problema con los bucles realizados con grandes estructuras de datos (cientos o miles de elementos) es procesarlos eficientemente en memoria. Si se tiene en cuenta que los bucles sobre grandes estructuras de datos se asocian a menudo con operaciones secuenciales (por ejemplo, 1,2,3,4,5,6,7...) un tipo de datos Array u Objeto per se (incluso como iterable) representan una elección inadecuada para grandes estructuras de datos. La introducción de los protocolos `for of statement`, iterable e iterator, dio paso a los generadores y a la expresión `yield` que están diseñados para abordar este problema.

Los generadores son iteradores encarnados como funciones. En una función estándar se llama a la función y ésta se ejecuta ininterrumpidamente hasta que encuentra el retorno. En una función generadora (que se llaman simplemente generadores) puedes integrar pausas en una función para que cada vez que se llame sea una continuación de la llamada anterior. Además, los generadores tienen la capacidad de generar valores bajo demanda (de ahí su nombre) por lo que son mucho más eficientes a la hora de manejar grandes rangos de datos.

Para crear un generador se añade * a una declaración de función, como se ilustra en el siguiente ejemplo:

```
function* myGenerator() { 
  yield 2;
  yield 3;
  yield 5;
}

let g = myGenerator();
console.log(g.next().value) // Devuelve 2
console.log(g.next().value) // Devuelve 3
console.log(g.next().value) // Devuelve 5
```

El generador `myGenerator()` es poco convencional y pretende ilustrar el uso básico de las expresiones `yield` con la palabra clave yield. La palabra clave yield funciona como una combinación de comportamiento return & stop. Observa que el generador se asigna a la referencia g, una vez hecho esto, puedes empezar a recorrer el generador con el método iterable `next()` (después de todo, un generador es un iterador).

## Array loop methods: every(), filter(), forEach(), map(), reduce() & reduceRight()  

Aunque hay muchas maneras de iterar sobre una estructura de datos `Array` (matrices), que incluyen `for, while, do while` e inclusive `for in` , el uso de variables de control y expresiones de terminación puede ser tedioso de escribir, especialmente si todo lo que se quiere hacer es iterar sobre cada elemento de la matriz y finalizarlo. Para ello, las matrices soportan una serie de métodos específicamente diseñados para simplificar la ejecución de un bucle sobre cada elemento de este tipo de estructura de datos.

La siguiente es una lista de métodos de iteración disponibles en las matrices:

+ `every()`: Devuelve `true` si cada elemento de la matriz satisface una función de comprobación proporcionada.
+ `filter()`: Recorre (o itera) los datos y filtra los que no coinciden con los criterios establecidos.
+ `forEach()`: Ejecuta una función para cada elemento de la matriz.
+ `map()`: Crea una nueva matriz con los resultados de cada elemento de la matriz después de pasar cada elemento por una función.
+ `reduce()`: Aplica una función contra un acumulador y cada elemento de la matriz (de izquierda a derecha) para reducirlo a un único valor.
+ `reduceRight()`: Aplica una función contra un acumulador y cada elemento de la matriz (de derecha a izquierda) para reducirlo a un único valor.
+ `some()`: Devuelve `true` si al menos un elemento de la matriz satisface una función proporcionada.

Estos métodos de matrices que simplifican los bucles `for` funcionan con funciones `callback`. Esto significa que cada uno de estos métodos acepta otra función como argumento (también conocida como función `callback`) que se ejecuta en cada uno de los elementos de una matriz. Es como colocar la lógica de una sentencia de bloque en una sentencia de `bucle for` (p.e. `for, while, do while`) dentro de una función, para que se ejecute en cada iteración, sin preocuparse de variables de control o expresiones de terminación.

Aunque estos métodos pueden producir el mismo resultado que las sentencias de bucle for descritas anteriormente, operan con las siguientes diferencias:

+ No es posible finalizar prematuramente un bucle en su totalidad. Una vez que se inicia la invocación de uno de estos métodos de matrices, todos los elementos de un Array deben pasar por su función callback.
+ Es posible finalizar prematuramente una única iteración. Como cualquier función JavaScript, se puede utilizar una sentencia `return` en una función callback para terminar su flujo de trabajo, actuando como una sentencia continue de un bucle for.
+ Es posible acceder al valor de iteración, índice/contador, así como a la matriz completa dentro de la función `callback`. Si la función `callback` tiene el elemento necesario de la lista de argumentos, el índice y la matriz, todos estos valores pueden ser aprovechados dentro de la función `callback` para realizar una lógica más elaborada.


De todos los métodos Array que simplifican los bucles for`, el que más se usa es el método `forEach()`. No hace suposiciones sobre qué lógica aplicar a los elementos, por lo tanto es el método de matrices más genérico para simplificar los bucles for y se asemeja a las sentencias del bucle for mostradas en los ejemplos anteriores.
