# Git-flow

![Texto descriptivo|10x10](https://softwareevolutivo.com.ec/wp-content/uploads/2024/07/github-flow.png)

Gitflow es una estrategia de ramificación (branching) para Git creada por Vincent Driessen. Define un conjunto estricto de ramas independientes que se asignan a funciones específicas, preparación de versiones y mantenimiento de correcciones de errores.

## Ramas principales


![](https://miro.medium.com/v2/resize:fit:875/1*S4VJPf8Mrg3Gn5cR7JK62w.png)


* El flujo se basa en dos ramas principales de ciclo de vida permanente:master (o main): Almacena el código oficial que está listo o en producción.
* develop: Sirve como rama de integración para las funciones en desarrollo.


# Ramas Auxiliares (Temporales)

Para gestionar el desarrollo en paralelo, se utilizan ramas de apoyo de vida finita:
* feature/*: Creadas a partir de develop para desarrollar nuevas funciones. Una vez terminadas, se fusionan de nuevo a develop.
* release/*: Creadas a partir de develop cuando se prepara una nueva versión. Permite hacer pruebas finales y correcciones menores antes de fusionarse a develop y a master.
* hotfix/*: Creadas directamente desde master para solucionar errores urgentes en producción. Se fusionan tanto en master como en develop.


# Buenas Practicas

Para mantener un repositorio de Git limpio, comprensible y profesional, se utilizan reglas estrictas de nomenclatura en **ramas (branches)** y **mensajes de commit**.

---

## 1. Nomenclatura de Ramas (Branches)

Las ramas deben usar **prefijos** en minúsculas, separados por una barra diagonal (`/`) y palabras separadas por guiones medios (`-`).

### Prefijos más comunes
*   **`feature/`**: Para desarrollar nuevas características o funcionalidades.
    *   *Ejemplo:* `feature/login-page` o `feature/user-auth`
*   **`bugfix/`**: Para solucionar errores en entornos de desarrollo o pruebas.
    *   *Ejemplo:* `bugfix/fix-button-styles`
*   **`hotfix/`**: Para arreglar fallos críticos directamente en producción (requiere solución inmediata).
    *   *Ejemplo:* `hotfix/payment-gateway-crash`
*   **`chore/`**: Para tareas de mantenimiento que no modifican el código de la app (actualizar librerías, configurar linters, documentación).
    *   *Ejemplo:* `chore/update-dependencies`
*   **`refactor/`**: Para reestructurar el código existente sin cambiar su comportamiento externo ni añadir funciones.
    *   *Ejemplo:* `refactor/clean-database-queries`
*   **`test/`**: Para añadir, modificar o arreglar pruebas unitarias o de integración.
    *   *Ejemplo:* `test/add-user-unit-tests`

### Buenas prácticas para ramas
*   **Usa ID de tickets:** Si usas Jira, Trello o GitHub Issues, incluye el número en la rama.
    *   *Ejemplo:* `feature/PROJ-123-dark-mode`
*   **Usa minúsculas:** Evita mayúsculas para prevenir problemas de compatibilidad entre sistemas operativos (Windows/Mac/Linux).
*   **Sé breve:** Evita nombres largos. Usa máximo 3 o 4 palabras después del prefijo.

---

## 2. Nomenclatura de Commits (Conventional Commits)

La convención más utilizada en el mundo profesional es **Conventional Commits**. Estructura cada mensaje de la siguiente manera:

`tipo(alcance_opcional): descripción corta en minúsculas`

### Prefijos (Tipos) más comunes
*   **`feat`**: Una nueva característica para el usuario.
*   **`fix`**: Corrección de un error.
*   **`docs`**: Cambios solo en la documentación (como el `README.md`).
*   **`style`**: Cambios que no afectan el significado del código (espacios en blanco, formateo, punto y coma faltantes).
*   **`refactor`**: Cambio en el código que ni corrige un error ni añade una función.
*   **`test`**: Añadir pruebas que faltaban o corregir pruebas existentes.
*   **`chore`**: Cambios en el proceso de construcción o herramientas auxiliares (como configuración de Webpack o npm).
