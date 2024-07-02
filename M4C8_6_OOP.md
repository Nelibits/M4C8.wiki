# ¿Qué es la programación orientada a objetos?

En su forma más simple, la Programación Orientada a Objetos (POO) puede definirse como un paradigma de programación que modela entidades del mundo real y sus interacciones mediante la creación y manipulación de objetos. Estos objetos son instancias de clases, las cuales actúan como planos o plantillas para crear objetos. La programación orientada a objetos promueve la idea de dividir los problemas complejos en componentes modulares manejables, lo que facilita el diseño, la implementación y el mantenimiento del software. Existen numerosos lenguajes de programación orientados a objetos, como Java, C++, Python y JavaScript.

### Desde la perspectiva de diseño
  
Desde el punto de vista del diseño, la programación orientada a objetos es una de las múltiples técnicas que se usan para modela sistemas complejos describiendo una colección de objetos que iteran entre sí, a través de los datos que contienen y de su comportamiento.

En el desarrollo de software, existen tres etapas: analisis, diseño y programación. Llamarlas "orientadas a objetos" simplemente especifica qué tipo de desarrollo software se busca.

El **análisis orientado a objetos (OOA)** es el proceso de examinar un problema, sistema o tarea (que alguien quiere convertir en una aplicación) e identificar los objetos y las interacciones entre esos objetos. La fase de análisis se centra en lo que hay que hacer.
El resultado de la fase de análisis es un conjunto de requisitos. Si se completase la etapa de análisis en un solo paso, se habría convertido una tarea, como "Necesito un sitio web", en un conjunto de requisitos. A modo de ejemplo, he aquí algunos requisitos sobre lo que podría tener que hacer un visitante de un sitio web (la cursiva representa acciones, la negrita objetos):

+ Revisar nuestra historia
+ Solicitar trabajo
+ Buscar, comparar y pedir productos

En cierto modo, el análisis es un término equivocado. Por ejemplo, si un bebé necesita explorar unas piezas para hacer un puzzle, no analiza los bloques y las piezas del puzzle. Lo que hace es explorar su entorno, manipular las formas y ver dónde encajan. Una expresión más adecuada sería exploración orientada a objetos. En el desarrollo de software, las fases iniciales del análisis incluyen entrevistar a los clientes, estudiar sus procesos y eliminar posibilidades.

El **diseño orientado a objetos (DPO)** es el proceso de convertir esos requisitos en una especificación de implementación. El diseñador debe nombrar los objetos, definir los comportamientos y especificar formalmente qué objetos pueden activar comportamientos específicos en otros objetos. La etapa de diseño trata de cómo deben hacerse las cosas.
El resultado de la etapa de diseño es una especificación de implementación. Si pudiéramos completar la etapa de diseño en un solo paso, habríamos convertido los requisitos definidos durante el análisis orientado a objetos en un conjunto de clases e interfaces que podrían implementarse en (idealmente) cualquier lenguaje de programación orientado a objetos.

La **programación orientada a objetos (POO)** es el proceso de convertir este diseño perfectamente definido en un programa de trabajo que haga exactamente lo que el director general pidió en un principio.
Sí, claro. Sería estupendo que el mundo cumpliera este ideal y pudiéramos seguir estas etapas una a una, en perfecto orden, como nos decían todos los viejos libros de texto. Como de costumbre, el mundo real es mucho más turbio. Por mucho que nos esforcemos en separar estas etapas, siempre encontraremos cosas que requieren un análisis más profundo mientras estamos diseñando. Cuando estamos programando, encontramos características que necesitan aclaración en el diseño.

Idealmente estas etapas se darían en el orden descrito, aunque en la realidad se dan a la vez en muchas ocasiones.

### Programación Procedimental vs. Programación Orientada a Objetos

En la programación, se pueden utilizar dos métodos para hacer el diseño. la **programación procedimental** es un enfoque más antiguo que gira en torno a una serie de acciones o procedimientos para manipular datos. En los lenguajes procedimentales, organizamos el código en funciones o procedimientos, que luego se invocan para llevar a cabo tareas específicas. Aunque este método funciona bien para proyectos más pequeños, me di cuenta de que gestionar proyectos complejos y a gran escala podía llegar a ser todo un reto con este enfoque.

Por otro lado, la ** programación orientada a objetos** ofrece una perspectiva diferente de la organización del código. En la programación orientada a objetos, creamos clases que sirven como planos para construir objetos. Los objetos son instancias de estas clases, e interactúan entre sí mediante métodos que definen su comportamiento. Esta estructura hace hincapié en la modularidad, la reutilización y la facilidad de mantenimiento, lo que me resultó increíblemente útil a la hora de trabajar en proyectos más grandes e intrincados.


### Beneficios de la POO

La programación orientada a objetos ofrece varias ventajas sobre la programación procedimental, entre las que se incluyen:

+ *Modularidad*: La programación orientada a objetos fomenta la separación de intereses, lo que permite a los desarrolladores dividir un sistema de software en módulos más pequeños y manejables. Este enfoque facilita la comprensión y la contribución al proyecto por parte de todos los implicados.

+ *Reutilización*: La programación orientada a objetos nos permite crear componentes reutilizables, lo que simplifica el proceso de creación y mantenimiento de sistemas de software. Esto significa que podemos aprovechar eficazmente el trabajo existente y centrarnos en mejorar nuestros proyectos.

+ *Escalabilidad*: La naturaleza modular de la programación orientada a objetos facilita la escalabilidad de los proyectos a medida que crecen y evolucionan. Esta adaptabilidad tiene un valor incalculable, tanto si se trabaja en un proyecto personal como si se colabora con un equipo en una empresa a gran escala.

+ *Mantenimiento*: La encapsulación del código y los datos en objetos simplifica la comprensión, modificación y mantenimiento del código. Esto fomenta una base de código más limpia, ahorrando tiempo y esfuerzo a todos los implicados.

+ *Extensibilidad*: La programación orientada a objetos facilita la ampliación del código existente y la incorporación de nuevas características y funcionalidades. Esta flexibilidad es crucial para adaptarse a los requisitos y objetivos siempre cambiantes a los que todos nos enfrentamos en nuestros proyectos.

## Clases y objetos

Una clase sirve como plano de alto nivel para generar objetos más específicos y concretos. Las clases suelen representar categorías generales, que tienen atributos/propiedades comunes. Estas clases definen los atributos (variables) que poseerá un objeto de este tipo, pero no los valores específicos de esos atributos en un objeto determinado. Las clases también pueden implementar comportamientos que incluyen funciones conocidas como métodos, que son exclusivas de los objetos de ese tipo concreto. Estas funciones se definen dentro de la clase y ejecutan acciones que son útiles para el tipo de objeto específico.

![car_class](https://ds055uzetaobb.cloudfront.net/brioche/uploads/pJZt3mh3Ht-prettycars.png?width=1200)

La imagen anterior muestra cómo un objeto `Car` (coche en inglés) puede ser la plantilla para muchas otras instancias de `Car`. En la imagen, hay tres instancias: polo, mini y beetle. Aquí, crearemos una nueva clase llamada `Car` que estructurará un objeto `Car` para contener información sobre el modelo del coche, el color, cuántos pasajeros puede llevar, su velocidad, etc. Una clase puede definir tipos de operaciones, o métodos, que pueden realizarse sobre un objeto Coche. Por ejemplo, la clase Coche podría especificar un método acelerar, que actualizaría el atributo velocidad del objeto coche.

Una clase es una forma de organizar la información sobre un tipo de datos para que un programador pueda reutilizar elementos al crear múltiples instancias de ese tipo de datos; por ejemplo, si un programador quisiera crear tres instancias de `Car`, tal vez una instancia de BMW, otra de Ferrari y otra de Ford. La clase Coche permitiría al programador almacenar información similar que es única para cada coche (son modelos diferentes, y quizás colores diferentes, etc.) y asociar la información apropiada con cada coche.


## Atributos/Propiedades

En POO, un atributo se refiere a un miembro de datos o una propiedad asociada a clases y objetos. Un atributo define una propiedad particular de un objeto, elemento o archivo. También puede referirse a un valor específico para una instancia dada de esa propiedad. En la mayoría de los casos, un propietario será el dueño de estos atributos de propiedad. Todos los atributos están asociados a un conjunto de operaciones que determinan lo que es y no es posible hacer con ese atributo y el objeto, elemento o fichero que define.

Definen el estado de un objeto y pueden tener diferentes valores para diferentes instancias de la misma clase. Pueden ser de varios tipos de datos, como enteros, cadenas, booleanos o incluso otros objetos y tener diferentes derechos de acceso.

En el ejemplo del coche, se podría instanciar el objeto con un valor de datos "Ford". La imagen siguiente ofrece una representación visual de un objeto de esta clase instanciado con un valor de datos "Ford". Este tendría los atributos del objeto `Car`. Por ejemplo, atributos podrían ser el color, el tamaño, el fabricante, etc.

## Métodos

Una vez que se han creado los objetos, estos deben ser capaces de hacer algo. Aquí es donde entran en juego los métodos. Un método en la programación orientada a objetos es un procedimiento asociado a una clase. Define el comportamiento de los objetos que se crean a partir de la clase. Otra forma de decir esto es que un método es una acción que un objeto es capaz de realizar. La asociación entre método y clase se denomina vinculación. Considerando el ejemplo de un objeto `Car` creado a partir de la clase `Car` del que se ha estado hablando. Los métodos asociados a esta clase podrían consistir en cosas como moverse a velocidad, ponerse el aire acondicionado, etc.
<br></br>
___
<br></br>
Para rellacionar objetos entre sí, en OOP existen cuatro principios fundamentales:

![POO](https://miro.medium.com/v2/resize:fit:720/format:webp/1*GDZKZyaSfQGm8HL-CtYWtA.jpeg)

Se explicará a continuación qué significa cada uno de ellos.
<br></br>
## Encapsulación

Encapsulation involves bundling data (properties) and the functions (methods) that manipulate that data into a single unit known as a class. This unit enforces controlled access to the data, allowing external entities to interact with the object’s state only through designated methods.

Ejemplo:

Visualize a TV remote as an encapsulated object. The remote conceals its internal circuitry and buttons. Users can interact with the remote through its exposed buttons, but they don’t need to understand the complex electronics inside.

```JS
class BankAccount {
    constructor(accountNumber, balance) {
        this.accountNumber = accountNumber;
        this.balance = balance;
    }

    deposit(amount) {
        this.balance += amount;
    }

    withdraw(amount) {
        if (this.balance >= amount) {
            this.balance -= amount;
        } else {
            console.log("Insufficient funds");
        }
    }
}

// Creación de una instancia de BankAccount
const myAccount = new BankAccount("123456789", 1000);
myAccount.deposit(500);
myAccount.withdraw(200);
```

El código demuestra la encapsulación al encapsular los atributos y métodos relacionados con una cuenta bancaria dentro de la clase BankAccount. El mundo externo interactúa con el objeto cuenta bancaria (miCuenta) sólo a través de los métodos proporcionados (depositar y retirar), asegurando que el estado interno del objeto (saldo) está protegido y manipulado de forma controlada. Esta encapsulación promueve la integridad de los datos y evita su modificación involuntaria, un aspecto fundamental de la POO.

## Abstracción

Escribir código de forma que sea más genérico es la esencia de la abstracción.
Debido a lo difícil que puede resultar distinguir entre encapsulación y abstracción, estas ideas se malinterpretan con frecuencia. Ayuda pensar en ello en los siguientes términos: el objetivo de una abstracción es tratar con el concepto de lo que estás tratando de hacer en lugar de una presentación particular de ese concepto. La encapsulación es el proceso de evitar que veas o te preocupes por el funcionamiento interno de una implementación.

## Herencia

La herencia funciona de la siguiente manera: existe una clase base "cosa". Las características de la clase base son heredadas por una o más subclases de "cosas" (a veces también denominada "superclase") Pueden existir otras sub-subclases de "cosas" que hereden de esas clases. Hay que tener en cuenta que toda subclase deriva de su superclase. A su vez, una subclase también puede ser una superclase si otras clases descienden de ella.

Ejemplo:

```JS
class Animal { /* insertar código */ }
class Bird extends Animal { /* insertar código */ }
class Eagle extends Bird { /* insertar código */ }
```

Es posible implementar el polimorfismo utilizando clases en JavaScript, heredando de la clase base y anulando/sobreescribiendo el comportamiento heredado. Para heredar de una clase a una nueva subclase, JavaScript proporciona la palabra clave `extends`:

```JS
class HighSpeedTrain extends Train {
}
```
En el código que sigue, observará que se está codificando otra clase, que se llama `HighSpeedTrain` y hereda de la clase `Train`. Esto hace que la clase Tren sea una clase base, o la superclase de la clase `TrenDeAltaVelocidad`. Dicho de otro modo, la clase `HighSpeedTrain` se convierte en la subclase de la clase Train, porque hereda de ella:

```JS
class HighSpeedTrain extends Train {
    constructor(passengers, highSpeedOn, color, lightsOn) {
        super(color, lightsOn);
        this.passengers = passengers;
        this.highSpeedOn = highSpeedOn;
    }
    toggleHighSpeed() {
        this.highSpeedOn = !this.highSpeedOn;
        console.log('High speed status:', this.highSpeedOn);
    }
}
```
Existe una primera diferencia de sintaxis en el constructor de la clase `HighSpeedTrain`, a saber, el uso de la palabra clave `super`. En las clases de JavaScript, `super` se utiliza para especificar qué propiedad se hereda de la superclase en la subclase. En este caso, se ha elegido heredar ambas propiedades de la superclase `Train` en la subclase `HighSpeedTrain`. Observa que además de las propiedades heredadas, también heredas automáticamente todos los métodos que existen en el prototipo `Train`, es decir, los métodos `toggleLights(), lightsStatus()``.

Además, si se quiere cambiar el método `toggleLights()` de la superclase e implementarlo de forma un poco diferente en la subclase, éste puede ser añadido dentro de la clase `HighSpeedTrain`.

```JS
class HighSpeedTrain extends Train {
    constructor(passengers, highSpeedOn, color, lightsOn) {
        super(color, lightsOn);
        this.passengers = passengers;
        this.highSpeedOn = highSpeedOn;
    }
    toggleHighSpeed() {
        this.highSpeedOn = !this.highSpeedOn;
        console.log('High speed status:', this.highSpeedOn);
    }
    toggleLights() {
        super.toggleLigths();
        super.lightsStatus();
        console.log('Lights are 100% operational.');
    }
}
```
Entonces, ¿cómo se ha anulado el comportamiento del método toggleLights() original?

El método `HighSpeedTrain` debería reutilizar el comportamiento existente del método `toggleLights()`` original, por lo que se ha usado la sintaxis `super.toggleLights(`)` para heredar todo el método de la superclase. A continuación, también se ha heredado el comportamiento del método `lightsStatus()` de la superclase para tener el estado actualizado de la propiedad `lightsOn` registrado en la consola, siempre que se invoque el método `toggleLights()` en la subclase.

```JS
const trainOne = new Train('blue', false);
const highSpeedy = new HighSpeedTrain(200, false, 'green', false);
```

Por último, se ha construido el objeto `trainOne` de la clase `Train`, y se ha establecido su color a `blue` y su `lightsOn` a `false`. A continuación, se ha construido el objeto `highSpeed`y de la clase `HighSpeedTrain`, estableciendo pasajeros a `200`, `highSpeedOn` a `false`, color a ``green` y `lightsOn` a `false`.

## Polimorfismo

El termino polimorfismo deriva de las palabras griegas "poly" (muchos) y "morph" (forma). En el contexto de la programación, por tanto, polimorfismo significaría 'propiedad de tener muchas formas'. En términos más sencillos, el polimorfismo permite que distintos objetos compartan una interfaz o un comportamiento común mientras lo implementan a su manera única.

El lenguaje de POO procesa clases y objetos mediante una única interfaz. Implementa los conceptos de sobrecarga de funciones, sobrescritura y funciones virtuales. Además, se suele utilizar para instrumentar la herencia en la programación. Usando Polimorfismo, puedes tener varias o múltiples formas de objetos, variables o métodos. Puede haber varias implementaciones del mismo método según la necesidad de la clase usando Polimorfismo.

El concepto de polimorfismo ofrece una gran escalabilidad y aumenta la legibilidad del código. Puedes definir el polimorfismo para tener una implementación única para el mismo método dentro de la clase Padre. Generalmente, se puede obtener utilizando la herencia que implica que la clase debe pertenecer al mismo árbol jerárquico. Es necesario saber más sobre la implementación del Polimorfismo en el mundo de la programación y cómo se puede acceder a él utilizando el objeto clase.

Beneficios del polimorfismo:

+ *Reutilización del código*: Al definir una interfaz común, puede reutilizar el mismo código en diferentes objetos, lo que reduce la redundancia y favorece el mantenimiento.
+ *Flexibilidad*: El polimorfismo permite intercambiar objetos fácilmente, proporcionando una estructura de código flexible y dinámica que puede adaptarse a los requisitos cambiantes.
+ *Encapsulación*: El polimorfismo promueve la encapsulación, ya que los objetos ocultan sus detalles de implementación y exponen sólo los métodos o propiedades necesarios a través de una interfaz común.
+ *Extensibilidad*: Facilita la adición de nuevas funcionalidades sin modificar el código existente, lo que resulta especialmente crucial en proyectos a gran escala y en el desarrollo colaborativo.


En JavaScript, el polimorfismo se consigue principalmente a través de los conceptos de sobrecarga y anulación de métodos.

+ Sobrecarga de métodos:

La sobrecarga de métodos permite a un objeto o clase tener múltiples métodos con el mismo nombre pero diferentes tipos o cantidades de parámetros. JavaScript no soporta la sobrecarga de métodos explícitamente como lo hacen otros lenguajes, pero podemos lograr una funcionalidad similar a través de la bifurcación condicional dentro de la función.

Ejemplo:
   
```JS
class Calculator {
    add(x, y) {
        return x + y;
    } add(x, y, z) {
        return x + y + z;
    }
}

const calc = new Calculator();

console.log(calc.add(2, 3)); // Devuelve: NaN (Se anula el método add con dos parámetros) console.log(calc.add(2, 3, 4)); // Devuelve: 9
```

+ Sobreescritura de métodos:

La sobreescritura de métodos se produce cuando una subclase proporciona una implementación específica de un método que ya está definido en su superclase. Esto permite a la subclase proporcionar su propia funcionalidad sin dejar de adherirse a la interfaz común.

Ejemplo:

```JS
class Animal {
    makeSound() {
        return 'Generic animal sound';
    }
}

class Dog extends Animal {
    makeSound() {
        return 'Woof!';
    }
}

const genericAnimal = new Animal();
const dog = new Dog();

console.log(genericAnimal.makeSound()); // Devuelve: Generic animal sound
console.log(dog.makeSound()); // Devuelve: Woof!  
```

Entender e implementar el polimorfismo puede conducir a un código más flexible y mantenible, haciendo que tus proyectos JavaScript sean más escalables y adaptables. Adoptar el polimorfismo mejora la legibilidad del código y fomenta el uso de interfaces comunes, lo que puede contribuir significativamente a la calidad general de tus aplicaciones.