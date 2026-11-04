# Modelo de Dominio - Despensa Inteligente

## Operaciones Principales

1. **Registrar usuario y preferencias:** Permite dar de alta la cuenta de un usuario y configurar sus alérgenos e ingredientes a vigilar.
   * *Operaciones asociadas:* `registerUser`, `configurePreferences`

2. **Consultar producto en catálogo:** Realiza la búsqueda de productos en el catálogo externo (Open Food Facts) mediante código de barras o texto libre para conocer su información nutricional.
   * *Operación asociada:* Búsqueda e integración de catálogo externo (RF-05 / RF-06)

3. **Agregar ítem a la despensa:** Incorpora un producto al inventario personal del usuario indicando cantidad, unidad y fecha de vencimiento.
   * *Operación asociada:* `addPantryItem`

4. **Gestionar inventario de despensa:** Modifica las cantidades disponibles de los ítems existentes o actualiza su estado cuando son consumidos o descartados.
   * *Operaciones asociadas:* `updateItemQuantity`, `deletePantryItem`

5. **Verificar advertencias nutricionales:** Evalúa y contrasta los ingredientes y alérgenos declarados en el producto contra el perfil de preferencias configurado por el usuario.
   * *Operación asociada:* `verifyNutritionalWarnings`

6. **Monitorear vencimientos próximos:** Evalúa de forma periódica las fechas de caducidad de los ítems activos y genera las alertas preventivas correspondientes de manera idempotente.
   * *Operación asociada:* `evaluateAndGenerateExpirationWarnings`
---

## Diagrama Conceptual de Clases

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
            <<Entity>>
            +Guid UserId
            +Guid ProductId
            +PantryItemState State
            +DateTime ExpirationDate
        }
        class PantryItemWarning {
            <<Entity>>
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
            <<ApplicationService>>
        }
    }

    namespace Domain_Services {
        class NutritionalWarningService {
            <<DomainService>>
        }
        class PantryExpirationManager {
            <<DomainService>>
        }
    }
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