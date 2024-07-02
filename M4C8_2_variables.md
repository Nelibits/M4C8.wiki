# ¿Cuáles son las diferencias entre const, let y var?

The keywords var, let, and const in JavaScript define the variable scope and behavior. Their differences are related to their scope and mutability. The var keyword has function scope and is hoisted. The let and const keywords have block scope, with const requiring an initial value and preventing reassignment.
Las palabras clave var, let y const en JavaScript definen el ámbito y el comportamiento de las variables. Sus diferencias están precisamente relacionadas con el ámbito en el que actúan y con su mutabilidad. La palabra clave var tiene ámbito de función y es 'hoisted'. Las palabras clave let y const tienen ámbito de bloque, y const requiere un valor inicial e impide la reasignación.

¿Qué son las **variables de ámbito de bloque**?

Las variables y funciones de ámbito de bloque se definen dentro de un bloque en particular o dentro de llaves { } y sólo pueden ser accesibles dentro de ese bloque en particular o dentro de ese bloque.

A continuación se explican los tres tipos de variables.

## Variable `var`

`var` es la palabra clave más antigua para declarar una variable en JavaScript. Es más flexible comparada con let y const. Tiene alcance de función o alcance global, lo que significa que las variables definidas fuera de la función pueden ser accedidas globalmente, y las variables definidas dentro de una función particular pueden ser accedidas dentro de la función. Sin embargo, var no tiene ámbito de bloque, por lo que puede dar lugar a comportamientos inesperados cuando se utiliza dentro de bucles o sentencias condicionales.


Ejemplo:

```
var x = 58
function f() {
    var y = 11;
    console.log(x, y);
}
f();
console.log(x);

//Devolverá 58 11
            58
```

En este otro ejemplo, se explica el comportamiento de las variables `var` cuando se declaran dentro de una función y se acceden desde fuera:

```
function f() {
var x = 58;
console.log(x);
}

f();

// Devolverá 58, ya que se puede acceder a la variable dentro de la función.

// Sin embargo, si se intenta acceder a ella desde fuera:

console.log(x);

// Devolverá ReferenceError: a is not defined
```

En este último ejemplo, se observa el concepto de hoisting en estas variables. Al definirla después de llamarla, el resultado es indefinido:

```
console.log(x);
var x = 58;

// Devolverá 'undefined'
// Como se observa, no devuelve ningún error, lo cual puede causar problemas.
```

## Variable `let`

`let` se introdujo como sustituto de var. Tiene ámbito de bloque, es decir, una variable declarada con let sólo es accesible dentro del bloque `({block})` en el que está definida. Tampoco se puede volver a declarar la misma variable dentro de un mismo bloque. En caso de intentarlo, se producirá el error `SyntaxError: Identifier has already been declared`.Esto puede prevenir el hoisting inesperado de variables y hace el código más predecible.

Ejemplo:

```
let x = 58;
function f() {
    let y = 11;
    console.log(y);
    console.log(x);
}
f();

// Devolverá 9
             58
```

A continuación, un ejemplo de qué ocurre si se intenta redefinir una variable en el mismo ámbito:

```
let x = 58

let x = 11 // Declaramos de nuevo la variable x

// Devolverá `Uncaught SyntaxError: Identifier 'x' has already been declared`
```

Si se redefine en diferentes ámbitos, no habría problema:

```
let x = 58
if (true) {
    let x = 11;
    console.log(x);
}
console.log(x);

// El console.log dentro del condicional if devolverá 11.
// El segundo console.log, en ámbito global, devolverá 58.

```
Este último ejemplo explica el concepto de hoisiting en las variables let:

```
console.log(x);
let x = 58;

// No devolverá ningún valor, devolverá un error avisando de que no se ha hecho bien.
   `Uncaught ReferenceError: Cannot access 'x' before initialization`
```

## JavaScript const

La palabra clave `const` tiene todas las propiedades que la palabra clave `let`, pero es una variable constante que no puede ser reasignada después de ser definida. Estas variables también tienen el ámbito de bloque. Sin embargo, es importante tener en cuenta que const no hace que los objetos o arrays sean inmutables. Aunque no puedes reasignar el objeto o array completo, puedes modificar sus propiedades o elementos.

Ejemplo de volver a declaran una variable `const`:

```
const x = 58;
function f() {
    x = 11
    console.log(x)
}
f();

// Devolverá 'TypeError:Assignment to constant variable.', ya que,
aunque estén en diferentes ámbitos, no se le puede reasignar un valor a una variable const. 
```

## Notas finals

+ A veces, los usuarios se enfrentan a problemas mientras trabajan con la variable `var`, ya que cambiar su valor de la misma en un bloque en particular. Es recomendable usar las palabras clave `let` y `const` para declarar una variable en JavaScript.

+ Aunque algunos programadores prefieren reservar el uso de const solo para variables que no se deban cambiar, como por ejemplo, el tamaño máximo de un archivo, otro prefieren usarla en todos los caso.
