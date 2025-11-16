```mermaid
classDiagram
    %% Plugin Layer
    class SkyblockPlugin {
        +onEnable()
        +onDisable()
        +registerShutdownHook(hook)
        -MutableList shutdownHooks
    }

    %% Manager Layer
    class SkyblockManager {
        +MutableMap~String,SkyblockPlayer~ players
        +JsonPlayerDataService playerDataService
        +getSkyblockPlayer(String name)
        +saveAllPlayers()
        +onPlayerJoin(PlayerJoinEvent)
        +onPlayerQuit(PlayerQuitEvent)
    }

    class MenuManager {
        +openMenu(Player, Menu)
        +onInventoryClick(InventoryClickEvent)
        +onInventoryClose(InventoryCloseEvent)
    }

    class ActionBarManager {
        +showActionBar(Player, String)
        +updateHealthBar(SkyblockPlayer)
    }

    class DamageIndicatorManager {
        +showDamage(Player, Double, Location)
        +spawnDamageHologram(Double, Location)
    }

    %% Service Layer
    class JsonPlayerDataService {
        +savePlayerData(SkyblockPlayer)
        +loadPlayerData(SkyblockPlayer)
        +savePlayerDataAsync(SkyblockPlayer)
        +loadPlayerDataAsync(SkyblockPlayer)
        +shutdown()
        -ExecutorService asyncExecutor
        -Gson gson
    }

    %% Registry Layer
    class SkyblockItemRegistry {
        <<singleton>>
        -MutableMap items
        +register(KClass)
        +autoRegisterItems()
        +getItem(KClass)
    }

    class CraftingRecipeRegistry {
        <<singleton>>
        -MutableMap recipes
        +register(SkyblockRecipe)
        +getRecipe(footprint)
        +findMatchingRecipe(grid)
    }

    %% Relationships
    SkyblockPlugin "1" --> "1" SkyblockManager : manages
    SkyblockPlugin "1" --> "1" MenuManager : manages
    SkyblockPlugin "1" --> "1" ActionBarManager : manages
    SkyblockPlugin "1" --> "1" DamageIndicatorManager : manages

    SkyblockManager "1" --> "1" JsonPlayerDataService : uses
    SkyblockManager ..> SkyblockItemRegistry : uses
    SkyblockManager ..> CraftingRecipeRegistry : uses

    %% Lifecycle Management
    JsonPlayerDataService ..> SkyblockPlugin : registers shutdown hook
```

## Architectural Patterns

### 1. **Layered Architecture**
```
Plugin Layer → Manager Layer → Service Layer → Registry Layer
```

### 2. **Hook Pattern for Lifecycle Management**
- `SkyblockPlugin` provides `registerShutdownHook()` method
- Services register cleanup logic without tight coupling
- Ensures graceful shutdown and resource cleanup

### 3. **Repository Pattern**
- `JsonPlayerDataService` abstracts data persistence
- Async operations with thread safety
- Clean separation of business logic and data access

### 4. **Registry Pattern with Auto-Discovery**
- `SkyblockItemRegistry` uses reflection for auto-registration
- Zero-configuration approach
- Singleton pattern ensures global access

### 5. **Event-Driven Architecture**
- Managers respond to Bukkit events
- Clean separation of event handling and business logic
- Observer pattern implementation