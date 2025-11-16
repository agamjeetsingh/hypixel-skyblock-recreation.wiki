# Attribute System Architecture

```mermaid
classDiagram
    %% Core Attribute Classes
    class Attribute {
        <<abstract>>
        +Double baseValue
        +Attributable attributeHolder
        +MutableList constantModifiers
        +MutableList additiveModifiers
        +MutableList multiplicativeModifiers
        +Double getValue()
        +addEffect(AttributeEffect)
        +removeEffect(AttributeEffect)
        +syncWithBukkit()
    }

    %% Concrete Attribute Types
    class Health {
        +Double maxHealth
        +syncWithBukkit()
    }

    class Defense {
        +Double damageReduction
        +syncWithBukkit()
    }

    class Strength {
        +Double damageBonus
        +syncWithBukkit()
    }

    class Speed {
        +Float walkSpeed
        +syncWithBukkit()
    }

    class Intelligence {
        +Double manaPool
        +syncWithBukkit()
    }

    %% Strategy Pattern for Effects
    class AttributeEffect {
        <<interface>>
        +Double effect
    }

    class ConstantAttributeEffect {
        -AttributeEffect attributeEffect
        +Double effect
    }

    class AdditiveAttributeEffect {
        -AttributeEffect attributeEffect
        +Double effect
    }

    class MultiplicativeAttributeEffect {
        -AttributeEffect attributeEffect
        +Double effect
    }

    %% Attributable Interface
    class Attributable {
        <<interface>>
        +List~Attribute~ attributes
        +getAttribute(KClass)
        +addAttribute(Attribute)
    }

    %% Factory Pattern
    class AttributeFactory {
        <<utility>>
        +setupDefaultPlayerAttributes(Attributable)
        +discoverAndCreateAttributes(Attributable)
        +allAttributeClasses()
    }

    %% Relationships
    Health --|> Attribute : extends
    Defense --|> Attribute : extends
    Strength --|> Attribute : extends
    Speed --|> Attribute : extends
    Intelligence --|> Attribute : extends

    ConstantAttributeEffect ..|> AttributeEffect : implements
    AdditiveAttributeEffect ..|> AttributeEffect : implements
    MultiplicativeAttributeEffect ..|> AttributeEffect : implements

    Attribute "1" --* "*" AttributeEffect : contains
    Attributable "1" --* "*" Attribute : owns
    
    AttributeFactory ..> Attribute : creates
    AttributeFactory ..> Attributable : configures

    %% Strategy Usage
    Attribute ..> ConstantAttributeEffect : uses
    Attribute ..> AdditiveAttributeEffect : uses
    Attribute ..> MultiplicativeAttributeEffect : uses
```

## Key Patterns & Calculations

### 1. **Strategy Pattern for Attribute Effects**
Different calculation strategies for RPG stat modifications:

```kotlin
// Calculation Formula:
val finalValue = (baseValue + constantEffects) * 
                 (1 + additiveEffects) * 
                 multiplicativeEffects
```

### 2. **Template Method Pattern**
- `Attribute` defines common structure
- Subclasses implement specific `syncWithBukkit()` behavior
- Consistent calculation algorithm with customization points

### 3. **Factory Pattern with Reflection**
- `AttributeFactory` uses reflection to discover all Attribute subclasses
- Automatically instantiates default attributes for players
- Zero-configuration approach for extensibility

### 4. **Composition for Effect Management**
- Attributes contain lists of different effect types
- Effects are applied polymorphically through strategy pattern
- Clean separation of calculation logic

## Mathematical Model

The attribute system accurately models RPG mechanics:
- **Constant Effects**: Flat bonuses (e.g., +50 Health from armor)
- **Additive Effects**: Percentage bonuses that stack additively (e.g., +10% + 15% = +25%)
- **Multiplicative Effects**: True multipliers applied last (e.g., 2x damage from critical hit)

This mathematical approach prevents common RPG balance issues and provides predictable scaling.