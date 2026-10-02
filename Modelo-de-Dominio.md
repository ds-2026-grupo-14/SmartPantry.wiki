# Modelo de Dominio - Despensa Inteligente

```mermaid
classDiagram
    namespace Aggregate_User_Profile {
        class User {
            <<AggregateRoot>>
        }
        class Preference {
            <<Entity>>
        }
        class MonitoredAllergen {
            <<ValueObject>>
        }
        class MonitoredIngredient {
            <<ValueObject>>
        }
    }
    
    User "1" *-- "*" Preference
    Preference *-- "*" MonitoredAllergen
    Preference *-- "*" MonitoredIngredient

    namespace Aggregate_Pantry {
        class Pantry {
            <<AggregateRoot>>
        }
        class PantryItem {
            <<AggregateRoot/Entity>>
            +Guid UserId
            +Guid ProductId
            +PantryItemState State
            +DateTime? ExpirationDate
        }
        class PantryItemWarning {
            <<AggregateRoot/Entity>>
            +Guid PantryItemId
            +string WarningType
            +string Message
            +bool IsActive
        }
        class PantryItemState {
            <<Enumeration>>
            Active
            Consumed
            Discarded
        }
        class PrivateNote {
            <<Entity>>
        }
        class Quantity {
            <<ValueObject>>
        }
        class Unit {
            <<ValueObject>>
        }
    }
    
    Pantry "1" *-- "*" PantryItem
    PantryItem *-- "1" Quantity
    PantryItem *-- "1" Unit
    PantryItem "1" *-- "*" PrivateNote
    PantryItem "1" *-- "*" PantryItemWarning : generates
    PantryItem *-- "1" PantryItemState

    namespace Aggregate_Internal_Product {
        class Product {
            <<AggregateRoot>>
        }
        class Barcode {
            <<ValueObject>>
        }
        class Category {
            <<ValueObject>>
        }
        class Ingredient {
            <<ValueObject>>
        }
        class Allergen {
            <<ValueObject>>
        }
        class NutriScore {
            <<ValueObject>>
        }
    }
    
    Product *-- "1" Barcode
    Product *-- "*" Category
    Product *-- "*" Ingredient
    Product *-- "*" Allergen
    Product *-- "0..1" NutriScore

    %% Relationships between Aggregates
    Pantry "1" --> "1" User : belongs to
    PantryItem "*" --> "1" Product : references

    namespace Repositories {
        class UserRepository {
            <<Repository>>
        }
        class PantryRepository {
            <<Repository>>
        }
        class ProductRepository {
            <<Repository>>
        }
    }

    namespace Application_Services {
        class AuthenticationAppService {
            <<ApplicationService>>
        }
        class ProfileAppService {
            <<ApplicationService>>
        }
        class ProductAppService {
            <<ApplicationService>>
        }
        class PantryAppService {
            <<ApplicationService>>
        }
        class ExpirationWarningWorker {
            <<AsyncPeriodicBackgroundWorkerBase>>
            +DoWorkAsync()
        }
    }

    namespace Domain_Services {
        class NutritionalWarningService {
            <<DomainService>>
        }
        class PantryExpirationManager {
            <<DomainService>>
            +ProcessExpirationsAsync()
        }
    }

    ExpirationWarningWorker --> PantryExpirationManager : executes periodically
```
# Invariantes del Modelo de Dominio

* La cantidad de un ítem no puede ser negativa.
* Solo el propietario puede modificar su despensa.
* Un ítem activo no se duplica dentro de la misma despensa.
* Cada ítem de despensa pertenece a un único usuario.
* Un producto interno se identifica de manera única por su código de barras externo cuando dicho código existe.
* Una advertencia se genera sólo con información disponible en el producto.
* Para cada combinación de PantryItemId y WarningType, solo puede existir una única alerta en la base de datos (garantizado por el índice único IX_PantryItemWarnings_PantryItemId_WarningType).
* Un ítem en estado Consumed o Discarded, o cuya fecha de vencimiento supere el umbral configurado, deshabilita la alerta asignando IsActive = false. Si el ítem vuelve a estar en umbral de riesgo, IsActive se reactiva a true.

# Operaciones Principales

* addPantryItem
* updateItemQuantity
* deletePantryItem
* registerUser
* configurePreferences
* verifyNutritionalWarnings
* evaluateAndGenerateExpirationWarnings