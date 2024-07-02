# ¿Qué hace el operador de extensión en JS?

El operador spread simplifica las operaciones complejas y permite un código más expresivo y eficiente. Permite distribuir los elementos de un iterable (como matrices, cadenas u objetos) en otro iterable o llamada a una función.

Se indica mediante tres puntos "..." seguidos de una expresión o un iterable. El operador de dispersión es una potente herramienta que proporciona una forma concisa y flexible de trabajar con datos en JavaScript.

Puede utilizarse para la concatenación concisa y limpia de matrices, la creación de copias superficiales de matrices, la conversión de cadenas en matrices de caracteres, la unión o clonación de objetos y el paso dinámico de valores a funciones o constructores, entre otros. Debido a su flexibilidad, el operador spread desempeña un papel importante en el futuro del desarrollo de JavaScript, ya que permite a los desarrolladores escribir código más eficiente.

A continuación, se muestran diferentes usos del operador `spread`.

## Concatenar matrices

Distribuir los elementos de una matriz en otra matriz. Esto resulta especialmente útil para concatenar matrices o crear una copia superficial de una matriz.

Ejemplo:

```
// Nota: en inglés matriz se dice 'array'.

const arr1 = [1, 2, 3];
const arr2 = [4, 5, 6];

// Concatenar matrices mediante el operador spread

const concatenatedArr = [...arr1, ...arr2];

console.log(concatenatedArr);
// Devuelve [1, 2, 3, 4, 5, 6]
```

## Spreading strings

Distribuir los caracteres de una cadena en una matriz. Esto resulta útil para convertir una cadena en una matriz de caracteres, que puede manipularse o combinarse con otras matrices utilizando métodos de matrices.

Ejemplo:

```
const str = "Perro";

// Distribuir los caracteres de una cadena en una matriz
const charArray = [...str];

console.log(charArray);

// Devuelve ['H', 'e', 'l', 'l', 'o']
```

## Unión y clonación de objetos

Propagar las propiedades de un objeto en otro objeto. Esto resulta útil para fusionar o clonar objetos, crear un nuevo objeto con algunas propiedades anuladas o extraer propiedades específicas de un objeto.

Ejemplo:

```
const obj1 = { x: 2, y: 17 };
const obj2 = { z: 21, w: 4 };

// Unir objetos usando el operador spread

const mergedObj = { ...obj1, ...obj2 };

console.log(mergedObj);
// Devolverá { x: 2, y: 17, z: 21, w: 4 }

// Clonar un objeto usando el operador spread

const clonedObj = { ...obj1 };

console.log(clonedObj);
// Devolverá { x: 2, y: 17 }
```

## Uniendo argumentos de funciones 

El operador spread también se puede utilizar en otros contextos, como argumentos de función, para pasar valores dinámicamente a una función o constructor.

Ejemplo:

```
// Pasar elementos de una matriz como argumentos a una función utilizando el operador spread

const numeros = [2, 17, 21];

const sum = (x, y, z) => x + y + z;

console.log(sum(...numeros));

// Devolverá 40
```

## Combinación del operador `Spread` con el parámetro `rest`.

El operador spread puede utilizarse junto con otras funciones modernas de JavaScript, como la desestructuración de matrices y objetos, para habilitar potentes técnicas de programación funcional. Permite extraer y manipular elementos de matrices o propiedades de objetos con una sintaxis concisa y expresiva.

Ejemplo:

```
const numeros = [2, 17, 21, 4, 18];
const [primero, segundo, ...rest] = numeros;

console.log(primero);
console.log(segundo);
console.log(rest);

//Devolverá 2
            17
            [21, 4, 18]
```

________ 

Es importante tener en cuenta que el operador spread crea copias superficiales de matrices y objetos, y puede tener implicaciones de rendimiento cuando se utiliza con matrices u objetos grandes.

Ejemplo:

```
const originalArray = [[2, 17, 21, 4], 18];
const copiedArray = [...originalArray];

copiedArray[0].push(33);

console.log(originalArray);

// Devolverá [[2, 17, 21, 4, 33], 18]

console.log(copiedArray);

// Devolverá [[2, 17, 21, 4, 33], 18]
```

En este código, originalArray es una matriz con cuatro elementos. Usando el operador spread, se crea una nueva matriz copiedArray y se reparten los elementos de originalArray en ella. A continuación, modifica el primer elemento de copiedArray añadiendo 33 con el método push.

Al generar la matriz copiada, la salida mostrará que se ha añadido 99 a la matriz del primer elemento, pero hay un problema con la copia superficial que hace el operador spread. El cambio en copiedArray afecta al originalArray.

Esto se debe a que el operador spread no crea copias completamente nuevas de los elementos o propiedades, sino que comparte referencias a los elementos o propiedades originales. Esto puede tener implicaciones de rendimiento cuando se trabaja con matrices u objetos grandes.

Por lo tanto, si se trabaja con matrices u objetos grandes, o si se necesitan hacer grandes modificaciones en la matriz u objeto copiado sin afectar al original, puede que se necesiten considerar otros enfoques, como el 'deep copying' (copia profunda) o el uso de librerías específicamente diseñadas para manejar estructuras de datos complejas.
_______

## Notas finales

* Evitar extender matrices u objetos de gran tamaño, especialmente en rutas de código en las que el rendimiento sea fundamental.
* Tener en cuenta los posibles efectos secundarios al extender objetos anidados y considerar la posibilidad de utilizar técnicas de clonación profunda si es necesario.
* Utilizar el operador spread con criterio y considerar enfoques alternativos si el rendimiento es motivo de preocupación.
