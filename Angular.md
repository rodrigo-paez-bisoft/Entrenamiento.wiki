# Componentes 
Los componentes son una parte muy esencial de una aplicación en Angular y en este articulo espero darte una introducción de ellos.

Existen muchos conceptos básicos de Angular que se pueden mirar individualmente, aunque también conviene conocerla desde sus entrañas. Desde allí, una aplicación en Angular está compuesta por un conjunto de componentes y servicios, pero en esta sección vamos a abordar a los primeros.

## ¿Qué es un Componente?

Si miramos un  componente desde una definición muy básica que es un elemento que compone a un todo y si lo llevamos a un punto de vista anatómico del ser humano, este puede ser un brazo, una pierna, etc.

Un componente es un elemento reutilizable. Puede ser desde un elemento HTML como un <button> hasta una lista `(<ul><li></li></ul>)`, un `<header>`, un `<section>`, o un conjunto de etiquetas o elementos `<div>` que tengan una funcionalidad en particular.

` Intenta en tus aplicaciones no usar tantos `<div>` utiliza correctamente la semántica del HTML, con esto quiero decir que es bueno usar elementos ``<section>`` o ``<article>`` donde los requieres en lugar de poner un ``<div>`` que haga las veces de los elementos anteriores.`
## ¿Qué es un componente en Angular?

![](https://ngchallenges.gitbook.io/project/~gitbook/image?url=https%3A%2F%2F2661087327-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-legacy-files%2Fo%2Fassets%252F-LbFy569GFu09bPpzMDJ%252F-LohnhqdNnTTn0E2cbaM%252F-LohnuU0Lxpfjv8oRCmr%252Faplicaicon.png%3Falt%3Dmedia%26token%3D9c03512f-810e-46c6-9d1e-7ea96c1a12b6&width=768&dpr=1&quality=100&sign=94db9586&sv=2)
`Una aplicación en Angular esta compuesta de varios componentes`
* Un archivo que será nuestro Template (app.component.html), el cual es nuestro HTML, que es el que se va a visualizar en la interfaz de usuario, la vista o en términos más simples lo que vas a ver en la página. 

* Un archivo de lógica, la cual es la que pondremos en un archivo .ts (como por ejemplo app.component.ts), ese archivo debe incluir una clase y esta es la que va a contener las propiedades que se van a usar en la vista (HTML) y los métodos que será las acciones que se ejecutarán en la vista. En este archivo de lógica también se incluye una metadata, que es definida con un decorador,  que identifica a Angular como un componente.

* Un archivo para el CSS (podemos usar un preprocesador como SASS o LESS), donde incluiremos los estilos, lo que nos ayuda a hacer bonita nuestra aplicación.

![](https://ngchallenges.gitbook.io/project/~gitbook/image?url=https%3A%2F%2F2661087327-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-legacy-files%2Fo%2Fassets%252F-LbFy569GFu09bPpzMDJ%252F-LohnhqdNnTTn0E2cbaM%252F-Loho4STfHppM5gvSYpc%252Fcomponente.png%3Falt%3Dmedia%26token%3D0200ce92-2830-49e4-936c-f45c5cab9683&width=768&dpr=3&quality=100&sign=4f77f50f&sv=2)


```markdown

***La extensión .ts hace alusión a Typescript, el cual es el lenguaje usado en Angular y es un superset de JavaScript.***


```

![des](https://ngchallenges.gitbook.io/project/~gitbook/image?url=https%3A%2F%2F2661087327-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-legacy-files%2Fo%2Fassets%252F-LbFy569GFu09bPpzMDJ%252F-Lohs9jSi7NrK5-ZV9Ze%252F-LohsJw6MCGr-ztRZg_l%252FScreen%2520Shot%25202019-09-13%2520at%252010.43.26%2520PM.png%3Falt%3Dmedia%26token%3Db9f2ea1f-a635-4db8-9be0-0bcbb13f9819&width=768&dpr=1&quality=100&sign=bef003c9&sv=2)


|¿Qué es un decorador?| 
|:_________________________________________________________________________:|
|Si vamos a un término muy técnico, un decorador es una implementación de un patrón de diseño de software que permite extender una función dentro de otra función, sin modificar la original de la que se está extendiendo. En términos simples un decorador nos permite decorar una función a la cual deseamos especificarle unos metadatos, en ellos se informa sobre la función y sus comportamientos. Las funciones decoradoras inician por una "@" y a continuación tienen un nombre.|

Adicional a los dos anteriores que son los principales en nuestro componente podemos ir añadiendo más archivos de acuerdo a la necesidad que tengamos en nuestro proyecto.

Como por ejemplo:
* Un archivo para el test, donde podemos incluir nuestras pruebas unitarias.

Y podemos incluir muchos archivos más.

Debemos pensar en una aplicación de Angular como un conjunto de componentes que trabajando conjuntamente van a permitir que nuestro usuario tenga la mejor experiencia posible.

Cuando iniciamos nuestra aplicación en Angular usando Stackblitz, la aplicación nos crea un componente ‘App’ que contiene 5 archivos, donde pondremos en ellos el HTML, la lógica de nuestro componente, los estilos, las pruebas unitarias, y el app module, como lo muestra la imagen adjunta:

![](https://ngchallenges.gitbook.io/project/~gitbook/image?url=https%3A%2F%2F2661087327-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-legacy-files%2Fo%2Fassets%252F-LbFy569GFu09bPpzMDJ%252F-LohnhqdNnTTn0E2cbaM%252F-LohogxU8bf6hVgEypD6%252FScreen%2520Shot%25202019-09-11%2520at%252011.32.07%2520PM.png%3Falt%3Dmedia%26token%3D85213cb9-29ea-423d-ab43-a90b5dfa3602&width=768&dpr=3&quality=100&sign=149b3503&sv=2)

En Stackblitz podemos crear más componentes solo con dar clic derecho sobre una de las carpetas, vamos a la opción ‘Angular Generator’

![](https://ngchallenges.gitbook.io/project/~gitbook/image?url=https%3A%2F%2F2661087327-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-legacy-files%2Fo%2Fassets%252F-LbFy569GFu09bPpzMDJ%252F-LohnhqdNnTTn0E2cbaM%252F-LohouNNk1oo6mEKHRu_%252FScreen%2520Shot%25202019-09-11%2520at%252011.32.50%2520PM.png%3Falt%3Dmedia%26token%3D9348e1a2-e7ab-4571-b23c-e8417a04f153&width=768&dpr=1&quality=100&sign=f0a39fb6&sv=2)

Seleccionamos componente y aparece un campo donde ingresamos el nombre de nuestro componente y daremos enter.

![](https://ngchallenges.gitbook.io/project/~gitbook/image?url=https%3A%2F%2F2661087327-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-legacy-files%2Fo%2Fassets%252F-LbFy569GFu09bPpzMDJ%252F-LohnhqdNnTTn0E2cbaM%252F-LohoyD8-VNoyvOrvsVr%252FScreen%2520Shot%25202019-09-11%2520at%252011.34.33%2520PM.png%3Falt%3Dmedia%26token%3Df0fd2a75-d68a-40d6-b035-75f438805e82&width=768&dpr=3&quality=100&sign=7747d81e&sv=2)
Una vez presionamos enter se nos ha creado un componente nuevo, con la misma estructura de archivos del componente ‘App’
![](https://ngchallenges.gitbook.io/project/~gitbook/image?url=https%3A%2F%2F2661087327-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-legacy-files%2Fo%2Fassets%252F-LbFy569GFu09bPpzMDJ%252F-LohnhqdNnTTn0E2cbaM%252F-Lohp-sgA8XpnvPHUoHJ%252FScreen%2520Shot%25202019-09-11%2520at%252011.34.42%2520PM.png%3Falt%3Dmedia%26token%3Df6d3af4d-8a9d-42cb-95c4-32034e150d5f&width=768&dpr=3&quality=100&sign=52200076&sv=2)

Cuando estamos creando un proyecto en Angular usando el CLI y ejecutando el siguiente comando:

```shell
ng new my-app
```

Creamos toda la estructura inicial de un proyecto en Angular que incluye el componente App.
Si deseamos crear más componentes solo debemos ejecutar el siguiente comando:
```shell
ng generate component <name> [options]
```

Se puede usar la forma abreviada:
```shell
ng g c <name> [options]
```


# Directivas

Las Directivas son una parte súper importante de Angular, ellas nos permiten extender nuestro HTML y darle un toque único que veremos a continuación.
Una directiva se puede considerar como una parte muy importante del núcleo de Angular.

Las Directivas extienden la funcionalidad del HTML usando para ello una nueva sintaxis. Con ella podemos usar lógica que será ejecutada en el DOM (Document Object Model).

Cada Directiva que usamos tiene un nombre, y determina donde puede ser usada, sea en un elemento, atributo, componente o clase.

Se dividen en tres tipos diferentes:
* Directivas de Atributo
* Directivas de estructurales
* Componentes

## Tipos
### Directivas de Atributo

Alteran la apariencia o comportamiento de un elemento del DOM y son usados como atributos de los elementos.

Entre la directivas de atributo, encontramos:

* ngModel: Implementa binding
* ngClass: permite añadir/eliminar varias clases
* ngStyle: permite asignar estilos inline

### Directivas Estructurales
Alteran la estructura del DOM, agregando, eliminando y manipulando los elementos host a los que están unidos.

Algunas directivas estructurales tienen un asterisco (*), que precede al nombre del atributo de la directiva.

En las directivas estructurales podemos encontrar las siguientes:
* *ngIf: Nos permite incluir condicionales de lógica en nuestro código, como por ejemplo evaluar sentencias, hacer comparaciones, mostrar u ocultar secciones de código, y entre las muchas condiciones que deseemos crear, para que se renderice nuestro HTML, cumpliendo la sentencia a evaluar. Con el *ngIf, podemos evaluar sentencias con un simple *If*, podemos evaluar el *else*, para que no cumpliéndose la primera condición que se evalúa nuestro código ejecute otra acción en el caso contrario y podemos además incluir el *then*, para que cumpliendose la condición afirmativa (if), podamos añadir más flexibilidad a nuestro código incluyéndole un camino afirmativo adicional.

![](https://miro.medium.com/v2/resize:fit:640/format:webp/1*w06oSFXmKdXT8WKWBheSsw.png)
`Ejemplo *ngIF`

* *ngFor: Permite ejecutar bucles, los bucles son los que conocemos en lógica de programación como: for, while, foreach, etc. Con esta directiva estructural podemos evaluar de acuerdo a nuestra condición n veces.

![](https://miro.medium.com/v2/resize:fit:640/format:webp/1*y4IG-EH1j3GV8wrl6SEX9A.png)

* *ngSwitch:* esta directiva es similar al *ngIf, y es como el switch en lógica de programación. En esta directiva se pueden crear los diferentes casos que deseamos evaluar y cuando se cumple la condición esperada, oculta/muestra el HTML. Nos permite mantener nuestro código más limpio, si necesitamos evaluar varias sentencias.

![](https://miro.medium.com/v2/resize:fit:640/format:webp/1*LUS2TAJifTAiWBCPPiDrAQ.png)

* ngPlural: es una directiva que permite agregar o remover elementos del DOM, basado en un valor númerico. Para usar esta directiva, se debe proporcionar un elemento contenedor que establezca el atributo [ngPlural] en una expresión de cambio. Los elementos internos con un [ngPluralCase] ​​se mostrarán en función de su expresión. Si [ngPluralCase] ​​se establece en una expresión (que comience con = o ‘>’ o ‘<’ etc.), el elemento se mostrará, si el valor es igual a la expresión.
Para mostrar valores por defecto se puede usar el string “other”.

![](https://miro.medium.com/v2/resize:fit:640/format:webp/1*j0NV_TwZLfsP1FfSbWTjGw.png)

* ngTemplate: esta directiva como su nombre lo indica es un template en Angular. El contenido de esta etiqueta puede reutilizarse en otros templates. Dentro de la etiqueta ng-template tenemos acceso a las mismas variables de contexto que son visibles en el template exterior, como por ejemplo la variable ‘noSuperHeroes’. Esto se debe a que las instancias de ng-template tienen acceso al mismo contexto en el cual están integradas. Además cada template también puede definir su set de variables.

![](https://miro.medium.com/v2/resize:fit:640/format:webp/1*xoH_RcLfygJoegQItCKUaQ.png)

* ngComponentOutlet: nos permite crear componentes dinámicos.

![](https://miro.medium.com/v2/resize:fit:640/format:webp/1*zGG3m8987_v4eNxFw5Z-2A.png)

### Directivas de Componente
Las Directivas de Componente son directivas con un Template. Los componentes tienen decoradores *“@Component”*, el componente es un decorador @Directive que es extendido con características propias de los templates.

### ¿Cómo generar una directiva?
Desde el Angular CLI podemos generar una directiva usando el siguiente comando:

ng generate directive <name> [options]

En su forma abreviada sería:

ng g d [name]

Si usamos un IDE online como Stackblitz con solo dar clic derecho sobre la carpeta src, nos aparecerá una opción llamada Angular Generator, si colocamos el mouse sobre esa opción, mostrará varias opciones, entre ellas Directive. Al seleccionarla y colocar un nombre, se genera la directiva.

![](https://miro.medium.com/v2/resize:fit:640/format:webp/1*URZjQTejgMJkSJBSz_LjfQ.png)
`Creación de directiva usando Stackblitz`

![](https://miro.medium.com/v2/resize:fit:640/format:webp/1*xyjntT2TrHeTgoIvv6HnrA.png)
`Ejemplo de la directiva generada en Stackblitz``

https://stackblitz.com/edit/angular-directives-examples-structures?file=README.md

# Pipes

Los pipes en Angular son herramientas que permiten transformar datos directamente en las plantillas, mejorando la legibilidad y la mantenibilidad del código. Imagine que tiene una fecha y quiere mostrarla en un formato específico; un pipe se encarga de esa transformación sin que tenga que escribir código adicional en el componente.

## Pipes Integrados
Angular viene con una serie de pipes preconstruidos para tareas comunes:

* Manipulación de texto: uppercase, lowercase.
* Formateado de números: currency, percent, number.
* Fechas: date.
* Otros: json, slice, async, keyvalue.

Este código mostrará el precio del producto en euros con el formato adecuado.
```html
<p>Precio: {{ precioProducto | currency:'EUR' }}</p>
```
## Creando Pipes Personalizados
Para transformaciones más específicas, puedes crear tus propios pipes:

```html
ng generate pipe miPipe
```

* Implementar la lógica de transformación: En el archivo generado, implemente la interfaz PipeTransform y defina la lógica de transformación en el método transform.
* Utilizar el pipe: Importe el pipe en el módulo o componente y utilícelo en la plantilla.

## Ejemplo: Pipe para ordenar productos por nombre
```html
// sort.pipe.ts
import { Pipe, PipeTransform } from '@angular/core';

@Pipe({ name: 'sort' })
export class SortPipe implements PipeTransform {
  transform(value:Product[]): Product[] {
    return value.sort((a, b) => a.name.localeCompare(b.name));
  }
}
```

```html
<ul>
  <li *ngFor="let product of products | sort">
    {{ product.name }}
  </li>
</ul>
```

## Mejores Prácticas
* Mantener las plantillas limpias: Utilice pipes para evitar lógica compleja en las plantillas.

En vez de hacer esto en el componente:

```ts
let fechaFormateada = new Date().toLocaleDateString();
```
Y luego mostrar fechaFormateada en la plantilla, puede usar el pipe date:

```ts
{{ new Date() | date:'fullDate' }}
```

* Reutilice pipes: Cree pipes genéricos que puedan ser utilizados en diferentes partes de la aplicación.

* Realice pruebas unitarias: Asegúrese de que los pipes funcionen correctamente en todas las situaciones.

* Considere la eficiencia: Evite operaciones costosas dentro de los pipes, especialmente si se ejecutan con frecuencia.

## Profundizando en los Pipes

* Argumentos de los pipes: Muchos pipes aceptan argumentos para personalizar su comportamiento.

Muchos pipes ofrecen opciones adicionales para personalizar su comportamiento. Estos argumentos se pasan dentro de los corchetes después del nombre del pipe.

Ejemplo: El pipe currency permite especificar la moneda a utilizar:

```ts
{{ precio | currency:'EUR' }}
```

* Composición de pipes: Puede combinar varios pipes en una misma expresión para aplicar múltiples transformaciones a un mismo valor. El resultado de un pipe se convierte en la entrada del siguiente.

Este código convierte el nombre a mayúsculas y luego toma las primeras 3 letras.

```ts
{{ nombre | uppercase | slice:0:3 }}
```

* Pureza de los pipes: Los pipes puros se ejecutan solo cuando cambian sus entradas, mientras que los impuros se ejecutan en cada ciclo de detección de cambios.

## Detección de Cambios con Pipes
En Angular, los pipes se clasifican en dos categorías: puros e impuros. Por defecto, todos los pipes se consideran puros a menos que se establezca explícitamente como false utilizando la propiedad pure en el decorador @Pipe:

```ts
@Pipe({
  name: 'sort',
  pure: false
})
```

### Pipes Puros
Los pipes puros son ideales para transformaciones simples que no dependen de estados externos. Por ejemplo, un pipe que convierte un valor a mayúsculas o un pipe que formatea una fecha.

### Pipes Impuros
Los pipes impuros son útiles cuando necesita realizar transformaciones que dependen de estados externos o que requieren actualizaciones frecuentes.

### Advertencia
Los pipes impuros llaman al método transform cada vez que se activa el ciclo de detección de cambios. Esto puede afectar el rendimiento.

### Optimización de Pipes Impuros
Para optimizar el rendimiento de los pipes impuros, considere las siguientes estrategias:

### Inmutabilidad
* Evite modificar directamente los valores de entrada. En su lugar, cree nuevas copias con los cambios necesarios. Esto ayuda a Angular a detectar cambios de referencia más eficientemente.

* Angular utiliza la detección de cambios por referencia. Si cambia un valor directamente, Angular no siempre puede detectar este cambio, ya que la referencia al objeto sigue siendo la misma.
* Al crear una nueva copia, estás cambiando la referencia, lo que provoca que Angular ejecute el pipe nuevamente.


En este ejemplo, el pipe addOne modifica directamente el valor de entrada, lo cual es una mala práctica. Si este pipe se usa en múltiples lugares, podría causar efectos secundarios no deseados.

```ts
// Pipe impuro (sin inmutabilidad)
@Pipe({ name: 'addOne' })
export class AddOnePipe implements PipeTransform {
  transform(value: number): number {
    value++; // Modifica directamente el valor de entrada
    return value;
  }
}
```

En esta segunda versión, el pipe crea un nuevo valor sumando 1 al valor de entrada, sin modificar el original. Esto garantiza que el valor original no se vea afectado y que Angular pueda detectar correctamente los cambios.

```ts
// Pipe inmutable
@Pipe({ name: 'addOne' })
export class AddOnePipe implements PipeTransform {
  transform(value: number): number {
    return value + 1; // Crea un nuevo valor sin modificar el original
  }
}
```

* value++: Modifica directamente el valor de value dentro de la función.

* value + 1: Crea un nuevo valor sin modificar value.

### Almacenamiento en Caché
Si un pipe realiza una operación compleja o itera sobre grandes conjuntos de datos, el proceso puede ser lento. Al almacenar en caché el resultado, se puede evitar repetir estos cálculos innecesariamente, mejorando el rendimiento de la aplicación.

```ts
// Pipe con almacenamiento en caché
@Pipe({ name: 'expensiveCalculation' })
export class ExpensiveCalculationPipe implements PipeTransform {
  private cache = new Map<any, any>();

  transform(value: any): any {
      if (this.cache.has(value)) {
        return this.cache.get(value);
      }

      // Realiza un cálculo costoso
      const result = /* ... */;
      this.cache.set(value, result);
      return result;
    }
}
```

En este ejemplo, el pipe expensiveCalculation almacena el resultado de la transformación en un mapa. Si el mismo valor de entrada se pasa nuevamente al pipe, se devuelve el resultado almacenado en caché en lugar de volver a realizar el cálculo.

### Consideraciones importantes:

* Tamaño del caché: Si el caché se vuelve demasiado grande, puede consumir mucha memoria. Es importante establecer una estrategia para limpiar el caché cuando sea necesario.

* Clave del caché: La clave utilizada para almacenar el resultado en caché debe ser única y representativa del valor de entrada.

* Validez del caché: Si los datos subyacentes pueden cambiar con el tiempo, es necesario invalidar el caché para garantizar que siempre se devuelva el resultado correcto.

### Utilidad práctica

Imagine que tiene una aplicación que muestra una lista de productos. Cada vez que un usuario carga la página, se realiza una solicitud al servidor para obtener todos los productos. Si esta lista es muy larga o si el proceso de obtención de los datos es lento, la aplicación puede tardar mucho en cargar.

### Uso Condicional
Si la transformación del pipe es opcional, puede utilizar una directiva estructural como *ngIf para evitar su ejecución innecesaria.

Imagine que tiene un pipe que formatea una fecha. Este pipe solo es necesario si tienes una fecha para mostrar. Si no hay fecha, aplicar el pipe sería innecesario y podría incluso generar errores.

El "uso condicional" se refiere a la capacidad de ejecutar el pipe solo cuando ciertas condiciones se cumplen. En este caso, la condición sería la existencia de una fecha.

```ts
<p *ngIf="miFecha">
  Fecha formateada: {{ miFecha | date:'fullDate' }}
</p>
```