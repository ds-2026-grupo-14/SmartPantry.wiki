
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