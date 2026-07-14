# Tipos de datos primitivos de C#

|Tipo en C# | .NET Tipo subyacente | Tamaño (bits) | Rango de valores | Ejemplo|
|-- | -- | -- | -- | --|
|bool | System.Boolean | 8* | true o false | bool activo = true;|
|byte | System.Byte | 8 | 0 a 255 | byte edad = 25;|
|sbyte | System.SByte | 8 | -128 a 127 | sbyte temp = -5;|
|short | System.Int16 | 16 | -32,768 a 32,767 | short año = 2024;|
|ushort | System.UInt16 | 16 | 0 a 65,535 | ushort puerto = 8080;|
|int | System.Int32 | 32 | -2,147,483,648 a 2,147,483,647 | int contador = 100;|
|uint | System.UInt32 | 32 | 0 a 4,294,967,295 | uint stock = 5000;|
|long | System.Int64 | 64 | -9,223,372,036,854,775,808 a 9,223,372,036,854,775,807 | long poblacion = 8000000000;|
|ulong | System.UInt64 | 64 | 0 a 18,446,744,073,709,551,615 | ulong distancia = 123456789;|
|char | System.Char | 16 | Carácter Unicode (U+0000 a U+FFFF) | char letra = 'A';|
|float | System.Single | 32 | ±1.5e−45 a ±3.4e38 (7 dígitos de precisión) | float precio = 19.99f;|
|double | System.Double | 64 | ±5.0e−324 a ±1.7e308 (15-16 dígitos) | double pi = 3.14159265359;|
|decimal | System.Decimal | 128 | ±1.0e−28 a ±7.9e28 (28-29 dígitos) | decimal saldo = 1000.50m;|
|string** | System.String | Variable | Secuencia de caracteres Unicode | string nombre = "Juan";|
|object** | System.Object | Variable | Base de todos los tipos | object dato = 42;|


# Generics 
En C# permiten crear clases, métodos, interfaces y estructuras que funcionan con cualquier tipo de dato manteniendo seguridad de tipos y evitando conversiones innecesarias.

Son muy usados en colecciones como List<T>, Dictionary<TKey, TValue> y en métodos reutilizables.

## Ventajas de usar genéricos
* Seguridad de tipos: El compilador detecta errores en tiempo de compilación.
* Reutilización de código: Un solo código funciona para múltiples tipos.
* Mejor rendimiento: Evita boxing/unboxing y conversiones.
* Legibilidad y mantenimiento: Código más claro y fácil de mantener.
## Ejemplo básico: Clase genérica

```Csharp

using System;

// Clase genérica que almacena un valor de cualquier tipo
public class Caja<T>
{
    private T contenido;

    public void Guardar(T valor)
    {
        contenido = valor;
    }

    public T Obtener()
    {
        return contenido;
    }
}

class Program
{
    static void Main()
    {
        // Caja para enteros
        Caja<int> cajaEnteros = new Caja<int>();
        cajaEnteros.Guardar(123);
        Console.WriteLine($"Entero: {cajaEnteros.Obtener()}");

        // Caja para cadenas
        Caja<string> cajaCadenas = new Caja<string>();
        cajaCadenas.Guardar("Hola Genéricos");
        Console.WriteLine($"Cadena: {cajaCadenas.Obtener()}");
    }
}
```
### Salida 
```
Entero: 123
Cadena: Hola Genéricos
```

Tipos de restricciones:

where T : struct → Solo tipos valor.
where T : class → Solo tipos referencia.
where T : new() → Debe tener constructor público sin parámetros.
where T : BaseClass → Debe heredar de BaseClass.
where T : IInterfaz → Debe implementar la interfaz.

```Csharp
public class Repositorio<T> where T : class
{
    public void Agregar(T entidad)
    {
        Console.WriteLine($"Agregando {entidad}");
    }
}

```

# Atributos en C#

Los atributos en C# son etiquetas declarativas que se aplican mediante corchetes ([]) para adjuntar metadatos a entidades de código como clases, métodos, propiedades o ensamblados.  Estas etiquetas no alteran la lógica principal del programa, pero proporcionan información adicional que es utilizada por el compilador, el entorno de ejecución o herramientas externas (como marcos de serialización o pruebas unitarias). 

## Características principales
* Sintaxis: Se escriben entre corchetes antes del elemento al que se aplican. Por ejemplo: [Serializable] public class MiClase { }. 

* Herencia: Para crear un atributo personalizado, se debe definir una clase que herede de System.Attribute. 

* Parámetros: Pueden tener parámetros posicionales (obligatorios, definidos en el constructor) y parámetros con nombre (opcionales, definidos como propiedades). 

* Uso: Se emplean para indicar comportamientos especiales, como [Obsolete] para marcar código en desuso, [Serializable] para permitir la conversión de objetos a flujo de datos, o [TestMethod] para identificar pruebas unitarias. 

## Diferencia con Propiedades
Es común confundir atributos con propiedades de clase, pero son conceptos distintos:

* Un atributo es metadato estático aplicado a la definición de un elemento (clase, método, etc.). 
* Una propiedad es un miembro de una clase que expone un valor o campo mediante los accesores get y set, representando el estado dinámico de una instancia. 

# LINQ

LINQ (Language Integrated Query) es una tecnología de Microsoft que integra consultas directamente en lenguajes de programación .NET como C# y Visual Basic. Te permite escribir consultas sobre diferentes fuentes de datos (colecciones de objetos, bases de datos, archivos XML, etc.) utilizando una sintaxis unificada y tipada, sin importar el origen de la información

```csharp

var productosBaratos = from p in productos
                       where p.Precio < 50
                       select p;
```
# Programación asíncrona 

## Task

En C#, un Task (o Task<T>) es un objeto que representa una operación asíncrona en curso. Es el equivalente a una "promesa" (Promise) en JavaScript o un Future en otros lenguajes.

Básicamente, un Task le dice al programa: "Estoy haciendo este trabajo en segundo plano; no sé cuánto va a tardar, pero te aviso cuando termine y te entregaré el resultado"

```csharp

// 1. Este método promete que en el futuro entregará un string
public async Task<string> DescargarContenidoAsync()
{
    using var cliente = new HttpClient();
    
    // cliente.GetStringAsync devuelve un Task<string>
    Task<string> tarea = cliente.GetStringAsync("https://ejemplo.com");
    
    // Aquí el código puede hacer otras cosas mientras se descarga...

    // 2. Con 'await' esperamos a que la tarea termine y extraemos el string puro
    string resultado = await tarea; 
    
    return resultado;
}
```

## Métodos Síncronos (Synchronous)

Bloquean el hilo de ejecución actual. El programa se detiene por completo en esa línea de código y no hace nada más hasta que la operación termina.

* Palabras clave: No utiliza modificadores especiales; los métodos de Entity Framework terminan en nombres normales (ej. ToList(), SaveChanges()).
* Problema: Si la base de datos tarda 5 segundos en responder, la aplicación (o la interfaz de usuario) se congela durante esos 5 segundos.

```csharp

// Ejemplo Síncrono con Entity Framework
public List<Product> ObtenerProductos()
{
    using (var context = new ApplicationDbContext())
    {
        // El hilo se bloquea aquí hasta que la base de datos responda
        return context.Products.ToList(); 
    }
}

```

## Métodos Asíncronos (Asynchronous)

Liberan el hilo de ejecución mientras se procesa la tarea en segundo plano. El hilo puede atender otras peticiones o mantener la interfaz de usuario fluida mientras espera la respuesta.


* Palabras clave: Requieren async en la firma del método, devuelven un Task o Task<T>, y usan await antes de la operación. Los métodos de EF Core terminan en Async (ej. ToListAsync(), SaveChangesAsync()).

* Beneficio: Permite que las aplicaciones web (como ASP.NET Core) manejen miles de peticiones simultáneas con muchos menos recursos del servidor.

```csharp

// Ejemplo Asíncrono con Entity Framework Core
public async Task<List<Product>> ObtenerProductosAsync()
{
    using (var context = new ApplicationDbContext())
    {
        // El hilo se libera aquí; regresa cuando la BD termine el trabajo
        return await context.Products.ToListAsync(); 
    }
}
```
# Objetos anónimos

Los objetos anónimos en C# son estructuras de datos generadas automáticamente por el compilador que permiten encapsular un conjunto de propiedades públicas de solo lectura en un único objeto sin necesidad de definir una clase formal.  Derivan directamente de System.Object y son clases selladas e inmutables, lo que los convierte en contenedores de datos ligeros ideales para almacenamiento temporal. 

Se utilizan principalmente en consultas LINQ para devolver subconjuntos de propiedades y optimizar el uso de memoria, o para transformar datos de manera breve.  Sus características clave incluyen:

* Creación implícita: Se instancian usando la palabra clave var junto con el operador new y un inicializador de objetos (ej. var obj = new { Propiedad1 = valor1 };). 
* Tipado fuerte: Aunque son anónimos, el compilador infiere sus tipos en tiempo de compilación, ofreciendo seguridad de tipos e IntelliSense. 
* Limitaciones: No pueden contener métodos, eventos ni propiedades modificables; tampoco se pueden declarar como tipos de retorno explícitos de métodos o parámetros de función. 
* Alcance: Su uso es más efectivo dentro del mismo ámbito o ensamblado donde se crean, ya que no tienen nombre accesible en el código fuente. 

# Materialización

En el contexto de C# y .NET, la materialización se refiere al proceso de ejecutar una consulta diferida (como las de LINQ) y almacenar sus resultados en una estructura de memoria en tiempo de ejecución, deteniendo la evaluación perezosa (lazy evaluation). 

* Mecanismo: Ocurre cuando se invocan métodos como .ToList(), .ToArray(), .ToDictionary() o .Count(). 

* Efecto: El sistema itera sobre la fuente de datos (base de datos, archivo, lista) inmediatamente, creando una colección concreta en la memoria con los objetos resultantes. 

* Impacto en el rendimiento: Permite acceder a los datos repetidamente sin volver a consultar la fuente, pero consume más memoria RAM y puede ralentizar el inicio si la colección es muy grande.  