# Modelo de Dominio - Despensa Inteligente

```mermaid
classDiagram
    namespace Aggregate_Perfil_Usuario {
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

    namespace Aggregate_Despensa {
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

    namespace Aggregate_Producto_Interno {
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

    %% Relaciones entre Aggregates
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

    namespace Servicios_Aplicacion {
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

    namespace Servicios_Dominio {
        class ServicioDeAdvertenciasNutricionales {
            <<DomainService>>
        }
    }
```