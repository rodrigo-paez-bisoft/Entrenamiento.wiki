# LOGGING

En C#, logging es el proceso de registrar información sobre la ejecución de una aplicación para diagnosticar problemas, monitorear su comportamiento y analizar su rendimiento.

Se basa en escribir mensajes (eventos, advertencias, errores, información de depuración, etc.) en un destino como:

* Consola
* Archivos de texto
* Bases de datos
* Sistemas de monitoreo (Ej. Application Insights, ELK, Seq, etc.)

### ¿Para qué sirve el logging?
Depuración → Encontrar la causa de errores.
Monitoreo → Saber qué está haciendo la aplicación en tiempo real.
Auditoría → Registrar acciones importantes para fines legales o de control.
Mantenimiento → Facilitar el soporte técnico.

### Niveles comunes de logging en .NET

| NIVEL | Uso principal |
|---|---------|
| Trace| Información muy detallada (diagnóstico profundo). |
| Debug| Información útil para desarrolladores. |
| Information | Eventos normales de la aplicación. |
| Warning | Situaciones inusuales, pero no críticas. |
| Error | Fallos que requieren atención. |
| Critical | Errores graves que pueden detener la aplicación. |

```Csharp
using System;
using Microsoft.Extensions.Logging;
using Microsoft.Extensions.DependencyInjection;

class Program
{
    static void Main()
    {
        // Configurar el contenedor de servicios con logging
        using var serviceProvider = new ServiceCollection()
            .AddLogging(config =>
            {
                config.AddConsole(); // Salida en consola
                config.SetMinimumLevel(LogLevel.Debug); // Nivel mínimo
            })
            .BuildServiceProvider();

        // Obtener el logger
        var logger = serviceProvider.GetService<ILogger<Program>>();

        // Ejemplos de logs
        logger.LogTrace("Mensaje de traza");
        logger.LogDebug("Mensaje de depuración");
        logger.LogInformation("Inicio de la aplicación");
        logger.LogWarning("Advertencia detectada");
        logger.LogError("Ocurrió un error");
        logger.LogCritical("Error crítico: la aplicación se detendrá");

        Console.WriteLine("Ejecución finalizada.");
    }
}

```

