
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

# Paginación

En programación y desarrollo web, la paginación es la técnica de dividir grandes conjuntos de datos o contenido en secciones manejables llamadas páginas, en lugar de cargar toda la información a la vez.  Esto mejora significativamente la experiencia del usuario y el rendimiento del sistema, ya que reduce los tiempos de carga, minimiza la saturación del navegador y facilita la navegación mediante controles como números de página o botones de siguiente/anterior. 

En el contexto de bases de datos y backend (como con Entity Framework Core), la paginación se implementa recuperando resultados en bloques limitados (por ejemplo, usando LIMIT y OFFSET), lo cual es crucial para evitar la sobrecarga del servidor y la base de datos. Es fundamental garantizar que la ordenación sea única (por ejemplo, por ID) para asegurar que los registros no se omitan o dupliquen al navegar entre páginas. 

Además, existen variantes modernas como el desplazamiento infinito (scroll infinito), común en redes sociales, que carga contenido automáticamente al llegar al final de la página, ofreciendo una navegación más fluida en dispositivos móviles, aunque requiere una gestión cuidadosa del rendimiento y la accesibilidad.

# Lazy Loading

El lazy loading (o carga diferida) en Entity Framework es una técnica que retrasa la carga de entidades relacionadas hasta el momento exacto en que se accede a sus propiedades de navegación por primera vez, en lugar de cargarlas junto con la entidad principal. 

* Funcionamiento: Inicialmente solo se recupera la entidad principal; al acceder a una propiedad de navegación (ej. cliente.Pedidos), Entity Framework genera automáticamente una consulta SQL adicional para obtener los datos relacionados. 
* Configuración: En Entity Framework 6, está habilitado por defecto mediante propiedades de navegación marcadas como virtual.  En Entity Framework Core (desde la versión 2.1), es una función opcional que requiere instalar el paquete Microsoft.EntityFrameworkCore.Proxies y configurar UseLazyLoadingProxies(). 
* Rendimiento: Aunque simplifica el código al evitar cargas innecesarias, puede causar el problema N+1 (múltiples consultas a la base de datos) si se itera sobre colecciones de entidades sin control, degradando el rendimiento en grandes conjuntos de datos. 

# Eager Loading

Eager Loading es una técnica en Entity Framework que permite cargar las entidades relacionadas junto con la entidad principal en una única consulta a la base de datos. 

Esta estrategia se implementa mediante el método Include() en las consultas LINQ, lo que genera una sentencia SQL con JOINs para recuperar todos los datos necesarios de golpe.  Se recomienda usarla cuando se sabe que se necesitarán los datos relacionados inmediatamente, ya que reduce el número de rondas (roundtrips) al servidor y mejora el rendimiento al evitar el problema de las consultas N+1 típico del Lazy Loading. 