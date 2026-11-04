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

    namespace ABP_Domain_Base {
        class BasicAggregateRoot_Guid {
            <<abstract>>
            +Id : Guid
        }

        class CreationAuditedAggregateRoot_Guid {
            <<abstract>>
            +Id : Guid
            +CreationTime : DateTime
            +CreatorId : Nullable~Guid~
            +ConcurrencyStamp : String
        }

        class AuditedAggregateRoot_Guid {
            <<abstract>>
            +LastModificationTime : Nullable~DateTime~
            +LastModifierId : Nullable~Guid~
        }

        class DomainService {
            <<abstract>>
        }

        class IdentityUser {
            -userName : String
            -email : String
            -name : Nullable~String~
            -surname : Nullable~String~
            -isActive : Boolean
            -isDeleted : Boolean
        }
    }

    namespace SmartPantry_Domain_Shared {
        class ItemCategory {
            <<enumeration>>
            Undefined
            Dairy
            Bakery
            Beverages
            CannedGoods
            DryGoods
            FruitsAndVegetables
            MeatAndFish
            Snacks
            Condiments
            Frozen
            Cleaning
            Other
        }

        class PantryItemState {
            <<enumeration>>
            Active
            Consumed
            Discarded
        }

        class DietaryVerificationStatus {
            <<enumeration>>
            Compatible
            Warning
            Unverifiable
            NotConfigured
        }
    }

    namespace SmartPantry_Domain {
        class Product {
            -barcode : String
            -name : String
            -category : ItemCategory
            -brand : Nullable~String~
            -quantity : Nullable~String~
            -ingredients : Nullable~String~
            -allergens : Nullable~String~
            -externalCategories : Nullable~String~
            -imageUrl : Nullable~String~
            -nutriScore : Nullable~String~
            -novaGroup : Nullable~Int32~
            #Product()
            +Product(id : Guid, barcode : String, name : String, category : ItemCategory, brand : Nullable~String~, quantity : Nullable~String~, ingredients : Nullable~String~, allergens : Nullable~String~)
            +Update(name : String, category : ItemCategory, brand : Nullable~String~, quantity : Nullable~String~, ingredients : Nullable~String~, allergens : Nullable~String~) void
            +SetBarcode(barcode : String) void
            +SetName(name : String) void
            +SetCategory(category : ItemCategory) void
            +SetBrand(brand : Nullable~String~) void
            +SetQuantity(quantity : Nullable~String~) void
            +SetIngredients(ingredients : Nullable~String~) void
            +SetAllergens(allergens : Nullable~String~) void
            +SetNutritionalMetadata(imageUrl : Nullable~String~, nutriScore : Nullable~String~, novaGroup : Nullable~Int32~, externalCategories : Nullable~String~) void
        }

        class PantryItem {
            -userId : Guid
            -productId : Guid
            -state : PantryItemState
            -expirationDate : Nullable~DateTime~
            -quantity : Nullable~Decimal~
            -unit : Nullable~String~
            -privateNotes : Nullable~String~
            #PantryItem()
            +PantryItem(id : Guid, userId : Guid, productId : Guid, expirationDate : Nullable~DateTime~, state : PantryItemState, quantity : Nullable~Decimal~, unit : Nullable~String~, privateNotes : Nullable~String~)
            +SetExpirationDate(expirationDate : Nullable~DateTime~) void
            +SetQuantity(quantity : Nullable~Decimal~) void
            +SetUnit(unit : Nullable~String~) void
            +SetPrivateNotes(notes : Nullable~String~) void
            +Consume() void
            +Discard() void
            +SetActive() void
        }

        class PantryItemWarning {
            -pantryItemId : Guid
            -warningType : String
            -message : String
            -isActive : Boolean
            #PantryItemWarning()
            +PantryItemWarning(id : Guid, pantryItemId : Guid, warningType : String, message : String, isActive : Boolean)
            +UpdateMessage(message : String) void
            +Deactivate() void
            +Reactivate(message : String) void
        }

        class UserDietaryPreference {
            -userId : Guid
            -watchedTerms : String
            -showAlertsOnScreen : Boolean
            #UserDietaryPreference()
            +UserDietaryPreference(id : Guid, userId : Guid, watchedTerms : IEnumerable~String~, showAlertsOnScreen : Boolean)
            +GetWatchedTermsList() IReadOnlyList~String~
            +SetWatchedTerms(terms : IEnumerable~String~) void
            +SetShowAlertsOnScreen(show : Boolean) void
        }

        class ExternalApiCallLog {
            -operationType : String
            -outcomeStatus : String
            -httpStatusCode : Nullable~Int32~
            -durationMs : Int32
            -queryTermLength : Int32
            #ExternalApiCallLog()
            +ExternalApiCallLog(id : Guid, operationType : String, outcomeStatus : String, httpStatusCode : Nullable~Int32~, durationMs : Int32, queryTermLength : Int32)
        }

        class DietaryEvaluationResult {
            +Status : DietaryVerificationStatus
            +MatchedTerms : IReadOnlyList~String~
        }

        class PantryExpirationManager {
            -_pantryItemRepository : IRepository~PantryItem~
            -_productRepository : IRepository~Product~
            -_warningRepository : IRepository~PantryItemWarning~
            -_guidGenerator : IGuidGenerator
            +GetArgentinaLocalDate() DateTime
            +GetThresholdDays(category : ItemCategory) Int32
            +ProcessExpirationsAsync(referenceLocalDate : Nullable~DateTime~, cancellationToken : CancellationToken) Task~Int32~
            -UpsertWarningAsync(pantryItemId : Guid, existingWarning : Nullable~PantryItemWarning~, message : String, cancellationToken : CancellationToken) Task
        }

        class DietaryWarningManager {
            -_warningRepository : IRepository~PantryItemWarning~
            -_guidGenerator : IGuidGenerator
            +Evaluate(ingredients : Nullable~String~, allergens : Nullable~String~, preference : Nullable~UserDietaryPreference~) DietaryEvaluationResult
            +SyncItemDietaryWarningAsync(item : PantryItem, product : Product, preference : Nullable~UserDietaryPreference~) Task
            +NormalizeForComparison(value : Nullable~String~) String
        }
    }

    CreationAuditedAggregateRoot_Guid <|-- AuditedAggregateRoot_Guid
    BasicAggregateRoot_Guid <|-- Product
    AuditedAggregateRoot_Guid <|-- PantryItem
    AuditedAggregateRoot_Guid <|-- PantryItemWarning
    AuditedAggregateRoot_Guid <|-- UserDietaryPreference
    CreationAuditedAggregateRoot_Guid <|-- ExternalApiCallLog
    DomainService <|-- PantryExpirationManager
    DomainService <|-- DietaryWarningManager

    IdentityUser "1" *-- "0..1" UserDietaryPreference : dietaryPreference
    IdentityUser "1" --> "0..*" PantryItem : ownedItems
    IdentityUser "0..1" --> "0..*" ExternalApiCallLog : triggeredLogs

    PantryItem "0..*" --> "1" Product : referencedProduct
    PantryItem "1" *-- "0..2" PantryItemWarning : warnings

    Product --> "1" ItemCategory : category
    PantryItem --> "1" PantryItemState : state
    DietaryEvaluationResult --> "1" DietaryVerificationStatus : status

    PantryExpirationManager ..> PantryItem : evaluates
    PantryExpirationManager ..> Product : readsCategory
    PantryExpirationManager ..> PantryItemWarning : upsertsExpirationWarning

    DietaryWarningManager ..> UserDietaryPreference : contrastsWatchedTerms
    DietaryWarningManager ..> Product : inspectsIngredientsAndAllergens
    DietaryWarningManager ..> PantryItemWarning : syncsDietaryWarning
    DietaryWarningManager ..> DietaryEvaluationResult : produces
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