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
        UI["Angular"]
    end

    subgraph Backend
        API["HttpApi / Host"]
        APP["Application"]
        DOM["Domain"]
        EF["EntityFrameworkCore"]
    end

    OFF(("Open Food Facts"))
    DB[("Base de Datos")]

    UI -->|Peticiones HTTP| API
    API -->|Coordina casos de uso| APP
    
    APP ---->|Contiene modelo y reglas| DOM
    APP ---->|Consultas REST| OFF
    
    EF -.->|Resuelve persistencia| DOM
    EF ---->|Lectura / Escritura| DB
```