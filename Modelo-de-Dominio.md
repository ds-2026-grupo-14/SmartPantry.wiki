```mermaid
classDiagram
    %% ==========================================
    %% Aggregate: Perfil de Usuario
    %% ==========================================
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
    
    Usuario "1" *-- "*" Preferencia
    Preferencia "1" *-- "*" AlergenoVigilado
    Preferencia "1" *-- "*" IngredienteVigilado

    %% ==========================================
    %% Aggregate: Despensa
    %% ==========================================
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
    
    Despensa "1" *-- "*" ItemDespensa
    ItemDespensa "1" *-- "1" Cantidad
    ItemDespensa "1" *-- "1" Unidad
    ItemDespensa "1" *-- "0..1" FechaVencimiento
    ItemDespensa "1" *-- "*" NotaPrivada

    %% ==========================================
    %% Aggregate: Producto Interno
    %% ==========================================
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
    
    Producto "1" *-- "1" CodigoBarras
    Producto "1" *-- "*" Categoria
    Producto "1" *-- "*" Ingrediente
    Producto "1" *-- "*" Alergeno
    Producto "1" *-- "0..1" NutriScore

    %% ==========================================
    %% Relaciones entre Aggregates
    %% ==========================================
    Usuario "1" <-- "1" Despensa : pertenece a
    ItemDespensa "*" --> "1" Producto : referencia a

    %% ==========================================
    %% --- Nuevos elementos para el Punto 6 ---
    %% ==========================================
    
    %% Repositorios
    class UsuarioRepository {
        <<Repository>>
    }
    class DespensaRepository {
        <<Repository>>
    }
    class ProductoRepository {
        <<Repository>>
    }

    %% Servicios de Aplicacion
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

    %% Servicios de Dominio
    class ServicioDeAdvertenciasNutricionales {
        <<DomainService>>
    }
```