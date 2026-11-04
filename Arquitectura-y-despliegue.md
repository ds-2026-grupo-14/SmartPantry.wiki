## Arquitectura Adoptada: Monolito en Capas (ABP Application Layered)

El sistema adopta una arquitectura de monolito en capas basada en la plantilla ABP Application (Layered):

* **Backend Unificado:** El sistema se mantiene bajo un único repositorio de código, un solo pipeline de integración continua (CI) y se compila como un único backend desplegable (`HttpApi.Host`).
* **Separación de Responsabilidades:**
  * **Presentación (Angular):** Implementa la interfaz de usuario en el navegador y consume la API vía HTTPS.
  * **HttpApi / Host:** Expone los endpoints REST y gestiona la configuración de Swagger y autenticación.
  * **Application:** Coordina casos de uso, valida DTOs de entrada y orquesta el flujo sin lógica de negocio propia.
  * **Domain:** Contiene las entidades, objetos de valor, agregados, reglas de negocio e invariantes.
  * **EntityFrameworkCore:** Resuelve el mapeo objeto-relacional (ORM) y la persistencia hacia SQL Server.
* **Alcance:** No se implementan microservicios ni módulos distribuidos de despliegue independiente.
* **Ventaja Principal:** Reduce la sobrecarga técnica y operativa, simplificando las pruebas, la compilación y la entrega durante la cursada.
* **Riesgo y Mitigación:** El acoplamiento interno. Se mitiga respetando los límites de capas mediante interfaces, evitando que la presentación o la aplicación accedan directamente a la base de datos sin pasar por el dominio.

---

## Diagrama UML de Componentes

```mermaid
flowchart TD
    subgraph Frontend ["Frontend (Cliente SPA)"]
        UI["Angular UI"]
    end

    subgraph Backend ["Backend (Monolito ASP.NET Core & ABP)"]
        API["HttpApi / Host"]
        APP["Application Layer"]
        WORKER["Background Workers"]
        DOM["Domain Layer"]
        EF["EntityFrameworkCore Layer"]
    end

    OFF(("Open Food Facts API"))
    DB[("SQL Server Database")]

    UI -->|HTTPS / REST| API
    API -->|Ejecuta Casos de Uso| APP
    APP -->|Consulta Catálogo| OFF
    APP -->|Aplica Reglas de Negocio| DOM
    WORKER -->|Ejecuta Procesos Periódicos| DOM
    APP -->|Usa Repositorios| EF
    WORKER -->|Crea Unidad de Trabajo| EF
    EF -->|Lectura / Escritura SQL| DB
```
# Diagrama de Despliegue Conceptual - Despensa Inteligente

```mermaid
flowchart TD
    Navegador["Dispositivo / Navegador del Usuario\n(Cliente Web)"]
    ServidorApp["Servidor de Aplicación\n(ASP.NET Core & ABP Host)"]
    ServidorBD[("Servidor de Base de Datos\n(SQL Server)")]
    OpenFoodFacts["Ecosistema Open Food Facts\n(API Externa v3)"]

    Navegador -- "HTTPS" --> ServidorApp
    ServidorApp -- "TCP / Cadena Local" --> ServidorBD
    ServidorApp -- "HTTPS / REST" --> OpenFoodFacts
```