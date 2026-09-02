# Diagrama de Dominio - Despensa Inteligente

A continuación se presenta la traducción del diagrama UML solicitado a formato Mermaid, incluyendo los repositorios, servicios de aplicación y servicios de dominio correspondientes al punto 6 del TP.

```mermaid
classDiagram

namespace Perfil_de_Usuario {
    class Usuario {
        <<AggregateRoot>>
    }
    class Preferencia {
        <<Entity>>
    }
    class AlergenoVigilado {
        <<ValueObject>>
    }
    class IngredienteVigilado {
        <<ValueObject>>
    }
}

Usuario "1" *-- "*" Preferencia
Preferencia *-- "*" AlergenoVigilado
Preferencia *-- "*" IngredienteVigilado

namespace Despensa_Aggregate {
    class Despensa {
        <<AggregateRoot>>
    }
    class ItemDespensa {
        <<Entity>>
    }
    class NotaPrivada {
        <<Entity>>
    }
    class Cantidad {
        <<ValueObject>>
    }
    class Unidad {
        <<ValueObject>>
    }
    class FechaVencimiento {
        <<ValueObject>>
    }
}

Despensa "1" *-- "*" ItemDespensa
ItemDespensa *-- "1" Cantidad
ItemDespensa *-- "1" Unidad
ItemDespensa *-- "0..1" FechaVencimiento
ItemDespensa "1" *-- "*" NotaPrivada

namespace Producto_Interno {
    class Producto {
        <<AggregateRoot>>
    }
    class CodigoBarras {
        <<ValueObject>>
    }
    class Categoria {
        <<ValueObject>>
    }
    class Ingrediente {
        <<ValueObject>>
    }
    class Alergeno {
        <<ValueObject>>
    }
    class NutriScore {
        <<ValueObject>>
    }
}

Producto *-- "1" CodigoBarras
Producto *-- "*" Categoria
Producto *-- "*" Ingrediente
Producto *-- "*" Alergeno
Producto *-- "0..1" NutriScore

Despensa "1" --> "1" Usuario : pertenece a
ItemDespensa "*" --> "1" Producto : referencia a

namespace Repositorios {
    class UsuarioRepository {
        <<Repository>>
    }
    class DespensaRepository {
        <<Repository>>
    }
    class ProductoRepository {
        <<Repository>>
    }
}

namespace Servicios_de_Aplicacion {
    class AutenticacionAppService {
        <<ApplicationService>>
    }
    class PerfilAppService {
        <<ApplicationService>>
    }
    class ProductoAppService {
        <<ApplicationService>>
    }
    class DespensaAppService {
        <<ApplicationService>>
    }
}

namespace Servicios_de_Dominio {
    class ServicioDeAdvertenciasNutricionales {
        <<DomainService>>
    }
}
```
# Invariantes del Modelo de Dominio - Despensa Inteligente

* La cantidad de un ítem no puede ser negativa.
* Solo el propietario puede modificar su despensa.
* Un ítem activo no se duplica dentro de la misma despensa.
* Cada ítem de despensa pertenece a un único usuario.
* Un producto interno se identifica de manera única por su código de barras externo cuando dicho código existe.
* Una advertencia se genera sólo con información disponible en el producto.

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