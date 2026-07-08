# ORM

Un ORM (Object Relational Mapping o Mapeo Objeto-Relacional) es una técnica y herramienta de programación que actúa como puente entre tu código y la base de datos. Permite manipular tablas y registros como si fueran objetos o clases, evitando escribir directamente código SQL.

Por ejemplo, para guardar un nuevo usuario, en lugar de escribir la consulta SQL INSERT INTO..., simplemente llamas a un método (como usuario.save()) y el ORM se encarga de traducirlo por ti.

## Ventajas principales 

* Rapidez: Escribes menos líneas de código y automatizas operaciones repetitivas de tipo CRUD (Crear, Leer, Actualizar y Eliminar).

* Independencia: Al no escribir SQL puro, puedes cambiar de motor de base de datos (por ejemplo, de MySQL a PostgreSQL) sin tener que reescribir tus consultas.

* Mantenimiento: La estructura de los datos está mejor organizada y sincronizada.

## Herramientas populares por lenguaje
Dependiendo del lenguaje de programación que utilices, existen diferentes frameworks 
ORM:
* JavaScript/TypeScript: Prisma, Sequelize, TypeORM.
* Python: SQLAlchemy, Django ORM.
* Java: Hibernate].
* .NET (C#): Entity Framework Core.

# Entity Framework

Entity Framework (EF) es un Mapeador Objeto-Relacional (ORM) de código abierto desarrollado por Microsoft para aplicaciones .NET. Abstrae la capa de acceso a datos, lo que permite a los desarrolladores interactuar con bases de datos relacionales utilizando clases de C# y consultas LINQ en lugar de escribir comandos SQL nativos.

```csharp

// 1. Define tu Entidad (Esquema de la tabla)
public class Product
{
    public int Id { get; set; }
    public string Name { get; set; }
}

// 2. Configura el Contexto de la Base de Datos (DbContext)
public class ApplicationDbContext : DbContext
{
    public DbSet<Product> Products { get; set; }
    
    protected override void OnConfiguring(DbContextOptionsBuilder options)
        => options.UseSqlServer("TuCadenaDeConexionAqui");
}

// 3. Consultar y Guardar Datos
using (var context = new ApplicationDbContext())
{
    // Insertar
    context.Products.Add(new Product { Name = "Laptop" });
    context.SaveChanges();

    // Consultar usando LINQ
    var product = context.Products.FirstOrDefault(p => p.Name == "Laptop");
}


```

# LINQ

LINQ (Language Integrated Query) es una tecnología de Microsoft que integra consultas directamente en lenguajes de programación .NET como C# y Visual Basic. Te permite escribir consultas sobre diferentes fuentes de datos (colecciones de objetos, bases de datos, archivos XML, etc.) utilizando una sintaxis unificada y tipada, sin importar el origen de la información

```csharp

var productosBaratos = from p in productos
                       where p.Precio < 50
                       select p;
```

# Métodos Síncronos (Synchronous)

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

# Métodos Asíncronos (Asynchronous)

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

# Task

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

# Iqueryble

En C#, IQueryable (e IQueryable<T>) es una interfaz diseñada específicamente para realizar consultas eficientes sobre fuentes de datos externas, como bases de datos relacionales a través de Entity Framework (EF) o EF Core.

Su propósito principal es construir y acumular los filtros de tu consulta en memoria para luego traducirlos todos juntos en una única sentencia SQL nativa que se ejecutará directamente en el servidor de la base de datos 

```csharp

using (var context = new ApplicationDbContext())
{
    // LÍNEA 1: No va a la base de datos. Solo prepara el plano de la consulta.
    IQueryable<Product> consulta = context.Products.Where(p => p.Price > 100);

    // LÍNEA 2: No va a la base de datos. Modifica el plano agregando un filtro de texto.
    consulta = consulta.Where(p => p.Name.StartsWith("Laptop"));

    // LÍNEA 3: ¡AQUÍ SÍ EJECUTA! EF traduce todo a SQL y trae solo los productos filtrados.
    List<Product> resultado = consulta.ToList(); 
}

```