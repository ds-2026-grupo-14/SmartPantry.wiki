# Arquitectura Adoptada: Monolito en Capas

- El sistema se maneja bajo un solo repositorio de código, utiliza un único pipeline de integración y se ejecuta como un único backend desplegable.

- Aunque físicamente es una sola unidad, el código se divide en cuatro capas: Presentación, Aplicación, Dominio e Infraestructura.

- Application: Controla la ejecución de los casos de uso.

- Domain: Es donde se guardan los modelos y reglas de negocios.

- EntityFrameworkCore: Resuelve el acceso a la base de datos y la persistencia.

- HttpApi/Host: Expone la API para la comunicación con el exterior.

- Angular: Se encarga de implementar la interfaz gráfica para el usuario final.

- No estamos utilizando una arquitectura distribuida basada en microservicios, ni dividimos el sistema en módulos que se desplieguen de forma independiente.

- Al mantener un enfoque monolítico, reducimos la complejidad técnica, lo que nos facilita las tareas de desarrollo, pruebas y despliegue durante la cursada.

- El mayor problema que presenta es el posible acoplamiento interno. Si no trabajamos coordinados, respetando los límites y las responsabilidades de cada capa, el código perderá su separación lógica y será difícil de mantener.

# Diagrama de Despliegue Conceptual - Despensa Inteligente

```mermaid
flowchart TD
    %% Nodos de despliegue
    Navegador["Dispositivo / Navegador del usuario"]
    
    ServidorApp["Servidor de Aplicación
(ASP.NET Core y ABP)"]
    
    ServidorBD[("Servidor de Base de Datos")]
    
    OpenFoodFacts["Open Food Facts
(Sistema Externo)"]

    %% Conexiones
    Navegador -- "HTTPS" --> ServidorApp
    ServidorApp --> ServidorBD
    ServidorApp -- "HTTPS" --> OpenFoodFacts
```
# Diagrama UML de componentes
```mermaid
flowchart TD
    subgraph Frontend
        UI["Angular UI"]
    end

    subgraph Backend ["Backend (Monolith ASP.NET Core & ABP)"]
        API["HttpApi / Host"]
        APP["Application"]
        WORKER["Workers: ExpirationWarningWorker"]
        DOM["Domain (PantryExpirationManager)"]
        EF["EntityFrameworkCore"]
    end

    OFF(("Open Food Facts API"))
    DB[("SQL Server Database")]

    UI -->|HTTP Requests| API
    API -->|Coordinates use cases| APP
    
    APP ---->|Contains domain rules| DOM
    APP ---->|REST Queries| OFF
    
    WORKER -->|Runs every 12h| DOM
    WORKER -.->|Creates UoW / Scope| EF
    
    EF -.->|Persistence mapper| DOM
    EF ---->|Read / Write| DB
```