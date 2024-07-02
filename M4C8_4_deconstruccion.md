# ¿Qué es la deconstrucción de variables?

En Javascript, la sintaxis de asignación de desestructuración es una expresión que nos permite desempaquetar los valores de los arrays u objetos y almacenarlos en variables individuales. Permite reducir el tamaño del código sin perder la intención. Antes, los desarrolladores desempaquetaban las propiedades de los objetos manualmente.

## Deconstrucción de matrices

En la sintaxis de abajo se presenta la sintaxis básica de deconstrucción de matrices. En ella, 'arr' es una matriz. var1, var2 y var3 son variables para almacenar los elementos de la matriz.

**Sintaxis**:

```js
const [var1, var2, var3] = arr;
```

Se explicará mediante el uso de un ejemplo, ya que es más fácil su comprensión así:

++Desempaquetar matrices sin deconstrucción++

En el ejemplo siguiente, la matriz `arr` contiene los nombres de las frutas. Se han creado diferentes variables y se les han asignado elementos de la matriz a las variables.

```html

<html>
<body>
   <p id = "output"> </p>
   <script>
      const arr = ["Manzana", "Plátano", "Sandía"];

      const fruit1 = arr[0];
      const fruit2 = arr[1];
      const fruit3 = arr[2];

      document.getElementById("output").innerHTML = 
      "fruta1: " + fruta1 + "<br>" +
      "fruta2: " + fruta2 + "<br>" +
      "fruta3: " + fruta3;
   </script>
</body>
</html>

// Este códio devolverá:

fruta1: Manzana
fruta2: Plátano
fruta3: Sandía

```

El código anterior funcionará si la matriz no contiene el número dinámico de elementos. Pero si contiene muchos elementos (matrices en este caso), habría que repetir la misma operación para cada uno y el código se extendería demasiado. Aquí entra en escena el concepto de asignación desestructurante.

++Desempaquetar matrices usando la deconstrucción++

El siguiente ejemplo implementa la misma lógica que el ejemplo anterior. En este caso, hemos utilizado la asignación de desestructuración para descomprimir los elementos del array. El código devolverá lo mismo que en el ejemplo anterior:

```html

<html>
<body>
   <p id = "output"> </p>
   <script>
      const arr = ["Manzana", "Plátano", "Sandía"];

      const [fruit1, fruit2, fruit3] = arr;

      document.getElementById("output").innerHTML = 
      "fruta1: " + fruta1 + "<br>" +
      "fruta2: " + fruta2 + "<br>" +
      "fruta3: " + fruta3;
   </script>
</body>
</html>

// Devolverá:

fruit1: Manzana
fruit2: Plátano
fruit3: Sandía
```

Otra cosa que se puede hacer con las matrices, es deconstruirlas de forma anidada.

En el siguiente ejemplo, se ha creado una matriz anidada. Para acceder a estos elementos, se usa la asignación de desestructuración de matrices anidadas:

```html
<html>
<body>
   <p id = "output"> </p>
   <script>
      const arr = ["Manzana", ["Plátano", "Sandía"]];
      const [x, [y, z]] = arr;
      document.getElementById("output").innerHTML = 
      x + "<br>" +
      y + "<br>" +
      z ;
   </script>
</body>
</html>

// Devolverá:

Manzana
Plátano
Sandía
```

## Deconstrucción de objetos

Las asignaciones de deconstrucción de objetos son expresiones de JavaScript que permiten descomprimir y asignar propiedades de objetos a variables individuales. El nombre de las variables individuales puede ser el mismo que el de las propiedades del objeto o diferente.

La desestructuración de objetos es una función muy útil cuando tienes un objeto con muchas propiedades y sólo necesitas unas pocas. A continuación, se presenta la la asignación de desestructuración para desempaquetar elementos del objeto en diferentes condiciones.

**Sintaxis** en función del caso:

```js
// Forma básica aplicada a un objeto

const { prop1, popr2 } = obj;


// Deconstrucción renombrando variables

const { prop1: p1, prop12: p2 } = obj;


// Con valores 'default'

const { prop1 = default_vaule } = obj;


// Con el parámetro 'rest'

const { prop1, ...prop2 } = obj;
```

En la sintaxis anterior, 'obj' es un objeto. prop1, prop2 y prop3 son variables para almacenar las propiedades del objeto.  Cubre los diferentes casos de uso de la desestructuración de objetos.

En este caso también se explicarán los diferentes casos con ejemplos, ya que ello facilita la comprensión den concepto "deconstrucción"/"desestructuración".

### Forma básica aplicada a un objeto

El siguiente ejemplo implementa la misma lógica que en el ejemplo de asignación de desestructuración de matrices. En este caso, hemos utilizado la asignación de desestructuración para descomprimir los elementos del objeto.

En el siguiente ejemplo, el objeto reloj contiene las propiedades marca y precio:

```html
<html>
<body>
   <p id = "output"> </p>
   <script>
      const reloj = {
         marca: "Titan",
         precio: 6000,
      }
      const {marca, precio} = reloj;
      document.getElementById("output").innerHTML += 
      "La marca de este reloj es " + marca + " y el precio es " + precio;
   </script>
</body>
</html>

// Devolverá:

La marca de este reloj es Titan y el precio es 6000
```

Se almacenan los valores de las propiedades de los objetos en las variables individuales utilizando la desestructuración de objetos. Se puede ver el valor de la marca y la variable de precio en la salida, que es lo mismo que los valores de las propiedades de los objetos.

#### Desestructuración con menos propiedades

El siguiente código demuestra que puede descomprimir sólo las propiedades necesarias del objeto y mantener las demás tal como están. Aquí, el objeto contiene un total de 4 propiedades. Pero sólo hemos descomprimido las propiedades de marca y precio:

```
<html>
<body>
   <p id = "output"> </p>
   <script>
      const reloj = {
         marca: "Titan",
         precio: 6000,
         color: "Rosa",
         dial: "Redondo",
      }
      const { marca, precio } = reloj;
      document.getElementById("output").innerHTML = 
      "La marca de este reloj es " + marca + " y el precio es " + precio;
   </script>
</body>
</html>

// Devolverá

La marca de este reloj es Titan y el precio es 6000
```

### Deconstrucción renombrando variables

La deconstrucción no tiene por qué consistir en almacenar los valores de las propiedades de los objetos en variables con el mismo nombre que las propiedades de los objetos. Se puede escribir un nuevo nombre de variable seguido de dos puntos seguidos de un nombre de propiedad de objeto. De este modo, se puede cambiar el nombre de las propiedades del objeto mientras desestructura el objeto.

Ejemplo:

En el ejemplo siguiente, hemos almacenado el valor de la propiedad marca en la variable `bd`, la propiedad color en la variable `cr`, y la propiedad dial en la variable `dl`. Los valores de las nuevas variables son los mismos que los de las propiedades de los objetos.

```
<html>
<body>
   <p id = "output1">marca: </p>
   <p id = "output2">color:  </p>
   <p id = "output3">dial: </p>
   <script>
      const watch = {
         marca: "Titan",
         color: "Rosa",
         dial: "Redondo",
      }
      const { marca: bd, color: cr, dial: dl } = reloj;
       
      document.getElementById("output1").innerHTML += bd;
      document.getElementById("output2").innerHTML += cr;
      document.getElementById("output3").innerHTML += dl;
   </script>
</body>
</html>

// Devolverá:

marca: Titan

color: Pink

dial: Round
```

### Con valores 'default'

En muchas situaciones, una propiedad de un objeto puede contener un valor indefinido, o una propiedad concreta no existe en el objeto. Si la propiedad no está definida, la asignación de desestructuración de JavaScript permite inicializar las variables con valores por defecto.

Ejemplo:

En el siguiente código, el objeto animal contiene las propiedades nombre y edad.

```
<html>
<body>
   <p id = "output1">Animal Name: </p>
   <p id = "output2">Animal Color: </p>
   <script>
      const animal = {
         name: "Lion",
         age: 10,
      }
      const { name = "Tiger", color = "Yellow" } = animal;
      document.getElementById("output1").innerHTML += name;
      document.getElementById("output2").innerHTML += color;
   </script>
</body>
</html>

// Devolverá

Animal Name: Lion

Animal Color: Yellow
```

Desestructuramos el objeto e intentamos obtener los valores de las propiedades nombre y color del objeto. Aquí, la propiedad color no existe en el objeto, pero la hemos inicializado con el valor por defecto.

La salida muestra `amarillo` como valor de la variable color, que es el valor por defecto.

En el siguiente código, hemos renombrado las variables y asignado los valores por defecto a las variables. Hemos utilizado los dos puntos para cambiar el nombre de la variable y el operador de asignación para asignar los valores por defecto:

```
<html>
<body>
   <p id = "output1">Nombre de animal: </p>
   <p id = "output2">Color del animal: </p>
   <script>
      const animal = {
         nombre: "Leon",
         age: 10,
      }
      const { name: nombreAnimal = "Tigre", color: colorAnimal = "Amarillo" } = animal;
      document.getElementById("output1").innerHTML += nombreAnimal;
      document.getElementById("output2").innerHTML += colorAnimal;
   </script>
</body>
</html>

// Devolverá:

Nombre de animal: Leon

Color del animal: Amarillo
```

### Con el parámetro 'rest'

La sintaxis del parámetro Rest de JavaScript es de tres puntos (...). Permite reunir el resto de propiedades del objeto en una única variable con formato de objeto.

**Ejemplo**:

En el código siguiente, el objeto `nums` contiene las 4 propiedades. Al desestructurar, el valor del objeto de la propiedad num1 se almacena en la variable num1. El resto de propiedades se almacenan en la variable 'numbers' utilizando el operador rest.

```
<html>
<body>
   <p id = "output"> </p>
   <script>
      let output = document.getElementById("output");
      const nums = {
         num1: 10,
         num2: 20,
         num3: 30,
         num4: 40,
      }
      const {num1, ...numeros} = nums;
      output.innerHTML += "num1: " + num1 + "<br>";
      output.innerHTML += "numbers: " + JSON.stringify(numeros);
   </script>
</body>
</html>

// Devolverá

num1: 10
numeros: {"num2":20,"num3":30,"num4":40}
```

En la salida, se puede ver que 'numbers' contiene el objeto que contiene las propiedades restantes del objeto nums.

### Deconstrucción de objetos y parámetros de función

Puede pasar el objeto JavaScript como argumento de la función. Después, puede desestructurar el objeto en el parámetro de la definición de la función.

Ejemplo:

```
<html>
<body>
   <p id = "output"> </p>
   <script>
      function sum({ num1, num2, num3, num4 }) {
         return num1 + num2 + num3 + num4;
      }
      const nums = {
         num1: 5,
         num2: 7,
         num3: 10,
         num4: 12,
      }
      const res = sum(nums);
      document.getElementById("output").innerHTML += "La suma de los números es: " + res;

   </script>
</body>
</html>

// Devolverá

La suma de los números es: 34
```

En el código anterior, el objeto nums contiene múltiples propiedades, y lo hemos pasado como argumento de la función `sum()`.

En el parámetro de la función, desestructuramos el objeto y utilizamos esa variable dentro del cuerpo de la función. El cuerpo de la función devuelve la suma de las propiedades del objeto.