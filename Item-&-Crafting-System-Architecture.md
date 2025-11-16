```mermaid
classDiagram
    %% Item Hierarchy
    class SkyblockItem {
        <<abstract>>
        +Material material
        +String name
        +List~String~ lore
        +Rarity rarity
        +List~Attribute~ attributes
        +ItemStack getItemStack()
        +List~String~ getLore()
        +Boolean isStackable()
    }

    %% Specific Item Types
    class SkyblockTool {
        +Int durability
        +Double miningSpeed
        +Boolean canBreak(Material)
    }

    class SkyblockWeapon {
        +Double baseDamage
        +Double critChance
        +Double critDamage
    }

    class SkyblockArmor {
        +Double defense
        +ArmorType armorType
        +Map~Attribute,Double~ bonuses
    }

    class Coal {
        +FuelValue fuelValue
        +BurnTime burnTime
    }

    class Diamond {
        +Hardness hardness
        +Rarity rarity
    }

    %% Interfaces for Behavior
    class Craftable {
        <<interface>>
        +Boolean canCraft(Player)
        +List~SkyblockItem~ getRequirements()
    }

    class Tradable {
        <<interface>>
        +Double getBasePrice()
        +Boolean canTrade(Player)
    }

    class BazaarSellable {
        <<interface>>
        +Double getBazaarPrice()
        +Boolean isInstantSell()
    }

    %% Registry Pattern
    class SkyblockItemRegistry {
        <<singleton>>
        -MutableMap~KClass,SkyblockItem~ items
        +register(KClass)
        +autoRegisterItems()
        +getItem(KClass)
        +getAllItems()
    }

    %% Crafting System
    class SkyblockRecipe {
        +List~List~KClass~~ footprint
        +SkyblockItem result
        +Int resultCount
        +Boolean matches(grid)
    }

    class CraftingRecipeRegistry {
        <<singleton>>
        -MutableMap recipes
        +register(SkyblockRecipe)
        +getRecipe(footprint)
        +findMatchingRecipe(grid)
        +getAllRecipes()
    }

    %% Rarity System
    class Rarity {
        <<enum>>
        COMMON
        UNCOMMON  
        RARE
        EPIC
        LEGENDARY
        MYTHIC
        +Color getColor()
        +String getDisplayName()
        +Double getPriceMultiplier()
    }

    %% Relationships
    SkyblockTool --|> SkyblockItem : extends
    SkyblockWeapon --|> SkyblockItem : extends
    SkyblockArmor --|> SkyblockItem : extends
    Coal --|> SkyblockItem : extends
    Diamond --|> SkyblockItem : extends

    SkyblockItem ..|> Craftable : implements
    SkyblockItem ..|> Tradable : implements
    SkyblockItem ..|> BazaarSellable : implements

    SkyblockItem "1" --> "1" Rarity : has
    SkyblockRecipe "1" --> "1" SkyblockItem : produces

    SkyblockItemRegistry ..> SkyblockItem : manages
    CraftingRecipeRegistry ..> SkyblockRecipe : manages

    %% Extension Properties (Kotlin Feature)
    SkyblockItem ..> CraftingRecipeRegistry : recipe lookup
```

## Advanced Patterns Demonstrated

### 1. **Registry Pattern with Auto-Discovery**
```kotlin
// Automatic registration using reflection
fun autoRegisterItems() {
    val reflections = Reflections("firstplugin.skyblock")
    val skyblockItemClasses = reflections.getSubTypesOf(SkyblockItem::class.java)
    skyblockItemClasses.forEach { register(it.kotlin) }
}
```

### 2. **Strategy Pattern for Item Behavior**
- Different interfaces (`Craftable`, `Tradable`, `BazaarSellable`) define different behaviors
- Items can implement multiple strategies
- Clean separation of concerns

### 3. **Extension Properties (Kotlin-Specific)**
```kotlin
val <T : SkyblockItem> KClass<T>.recipe: SkyblockRecipe?
    get() = CraftingRecipeRegistry.getRecipe(this)

// Usage: Diamond::class.recipe
```

### 4. **Footprint-Based Pattern Matching**
The crafting system uses 2D grid pattern matching:
- Recipes defined as `List<List<KClass<out SkyblockItem>?>>`
- Smart matching algorithm handles recipe rotations
- Supports shaped and shapeless recipes

### 5. **Polymorphic Serialization**
Items with complex inheritance hierarchies are properly serialized:
- Custom Gson type adapters handle polymorphism
- Maintains type information across save/load cycles
- Supports hot-swapping item implementations

## Business Logic Benefits

### **Extensibility**
- Adding new items requires zero configuration
- Automatic registration via reflection
- Interface-based behaviors are composable

### **Type Safety**
- Kotlin's type system prevents runtime errors
- Generic-based registries ensure type correctness
- Null safety throughout

### **Performance**
- Singleton registries minimize object creation
- Efficient lookup mechanisms
- Lazy initialization where appropriate

### **Maintainability**  
- Clear separation between item data and behavior
- Easy to add new item types or behaviors
- Centralized recipe management