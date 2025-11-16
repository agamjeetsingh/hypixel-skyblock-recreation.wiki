```mermaid
classDiagram
    %% Core Entity Hierarchy
    class CombatEntity {
        <<abstract>>
        +Boolean attributesInitialized
        +List~Attribute~ attributes
        +Double sbHealth
        +Double sbMaxHealth
        +Double defense
        +takeDamage(Double damage)
        +Boolean isAlive()
    }

    class SkyblockPlayer {
        +ServerPlayer serverPlayer
        +Double money
        +MutableMap~String,Skill~ skills
        +MutableList~Minion~ minions
        +MutableMap~SkyblockItem,Int~ collections
        +Int craftingLevel
    }

    %% Interfaces
    class ItemHolder {
        <<interface>>
        +giveItem(SkyblockItem item)
        +removeItem(SkyblockItem item)
        +Boolean hasItem(SkyblockItem item)
    }

    class MoneyHolder {
        <<interface>>
        +Double money
        +addMoney(Double amount)
        +removeMoney(Double amount)
        +Boolean hasMoney(Double amount)
    }

    class SkillHolder {
        <<interface>>
        +MutableMap~String,Skill~ skills
        +getSkill(String skillName)
        +addExperience(String skill, Double exp)
    }

    class MinionHolder {
        <<interface>>
        +MutableList~Minion~ minions
        +addMinion(Minion minion)
        +removeMinion(Minion minion)
    }

    class Crafter {
        <<interface>>
        +Int craftingLevel
        +Boolean craft(SkyblockRecipe recipe)
    }

    %% Delegate Classes (Composition Pattern)
    class MinionHolderDelegate {
        +MutableList~Minion~ minions
        +addMinion(Minion minion)
        +removeMinion(Minion minion)
    }

    class CrafterDelegate {
        +Int craftingLevel
        +Boolean craft(SkyblockRecipe recipe)
    }

    %% Items
    class SkyblockItem {
        <<abstract>>
        +Material material
        +String name
        +List~String~ lore
        +Rarity rarity
        +List~Attribute~ attributes
        +ItemStack getItemStack()
        +List~String~ getLore()
    }

    %% Relationships
    SkyblockPlayer --|> CombatEntity : extends
    SkyblockPlayer ..|> ItemHolder : implements
    SkyblockPlayer ..|> MoneyHolder : implements
    SkyblockPlayer ..|> SkillHolder : implements
    SkyblockPlayer ..|> MinionHolder : delegates
    SkyblockPlayer ..|> Crafter : delegates
    
    %% Composition (Delegation Pattern)
    SkyblockPlayer ..> MinionHolderDelegate : uses
    SkyblockPlayer ..> CrafterDelegate : uses
    MinionHolderDelegate ..|> MinionHolder : implements
    CrafterDelegate ..|> Crafter : implements

    %% Aggregation
    SkyblockPlayer "1" --* "*" SkyblockItem : owns
    CombatEntity "1" --* "*" Attribute : has
```

## Key Patterns Demonstrated

### 1. **Composition over Inheritance**
- `SkyblockPlayer` uses delegation (`MinionHolderDelegate`, `CrafterDelegate`) instead of multiple inheritance
- Kotlin's `by` keyword enables clean delegation pattern

### 2. **Interface Segregation Principle (ISP)**
- Multiple focused interfaces: `ItemHolder`, `MoneyHolder`, `SkillHolder`, etc.
- Each interface has a single responsibility

### 3. **Delegation Pattern** 
- Separates concerns into dedicated delegate classes
- Enables multiple "inheritance" without diamond problem