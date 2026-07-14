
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

## IQueryble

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