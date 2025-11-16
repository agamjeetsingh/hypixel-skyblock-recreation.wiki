```mermaid
graph TB
    %% External Systems
    MC[Minecraft Server<br/>Bukkit/Paper API] 
    FS[(File System<br/>JSON Storage)]

    %% Plugin Core
    subgraph "Plugin Layer"
        SP[SkyblockPlugin<br/>Lifecycle Management]
    end

    %% Manager Layer
    subgraph "Manager Layer"
        SM[SkyblockManager<br/>Player Management]
        MM[MenuManager<br/>GUI System]
        AM[ActionBarManager<br/>UI Updates]
        DM[DamageIndicatorManager<br/>Visual Effects]
    end

    %% Service Layer
    subgraph "Service Layer"
        JPS[JsonPlayerDataService<br/>Repository Pattern<br/>Async Operations]
    end

    %% Registry Layer
    subgraph "Registry Layer"
        SIR[SkyblockItemRegistry<br/>Auto-Registration]
        CRR[CraftingRecipeRegistry<br/>Pattern Matching]
    end

    %% Domain Entities
    subgraph "Entity Layer"
        SBP[SkyblockPlayer<br/>Composition Pattern]
        SBI[SkyblockItem<br/>Strategy Pattern]
        ATTR[Attribute System<br/>Template Method]
        MIN[Minion System<br/>Factory Pattern]
    end

    %% Connections
    MC -.->|Events| SP
    SP -->|Manages| SM
    SP -->|Manages| MM
    SP -->|Manages| AM
    SP -->|Manages| DM
    
    SM -->|Uses| JPS
    SM -.->|Queries| SIR
    SM -.->|Queries| CRR
    
    JPS -->|Persists| FS
    
    SM -->|Creates/Manages| SBP
    SBP -->|Owns| SBI
    SBP -->|Has| ATTR
    SBP -->|Manages| MIN
    
    SIR -->|Provides| SBI
    CRR -->|Uses| SBI

    %% Styling
    classDef pluginLayer fill:#ff6b6b,stroke:#333,stroke-width:2px
    classDef managerLayer fill:#4ecdc4,stroke:#333,stroke-width:2px
    classDef serviceLayer fill:#45b7d1,stroke:#333,stroke-width:2px
    classDef registryLayer fill:#96ceb4,stroke:#333,stroke-width:2px
    classDef entityLayer fill:#feca57,stroke:#333,stroke-width:2px
    classDef external fill:#ddd,stroke:#333,stroke-width:2px

    class SP pluginLayer
    class SM,MM,AM,DM managerLayer
    class JPS serviceLayer
    class SIR,CRR registryLayer
    class SBP,SBI,ATTR,MIN entityLayer
    class MC,FS external
```

## System Architecture Principles

### 🏗️ **Layered Architecture**
1. **Plugin Layer**: Lifecycle management, event registration
2. **Manager Layer**: Business logic coordination, event handling
3. **Service Layer**: Cross-cutting concerns (persistence, async operations)
4. **Registry Layer**: Global object management and lookup
5. **Entity Layer**: Core domain objects and business rules

### 🔄 **Data Flow Patterns**

#### **Event-Driven Flow**
```
Minecraft Events → Plugin → Managers → Services → Entities
```

#### **Data Persistence Flow**
```
Entities → Service Layer → Async Operations → File System
```

#### **Dependency Flow**
```
Higher layers depend on lower layers only
No circular dependencies
```

### 🎯 **Key Architectural Decisions**

#### **1. Composition Over Inheritance**
- `SkyblockPlayer` uses delegation instead of deep inheritance
- Flexible, maintainable, follows ISP

#### **2. Async Repository Pattern**
- Non-blocking I/O operations
- Thread-safe data access
- Clean separation of concerns

#### **3. Registry Pattern with Auto-Discovery**
- Zero-configuration extensibility
- Reflection-based class discovery
- Singleton global access

#### **4. Event-Driven Architecture**
- Loose coupling between components
- Bukkit event system integration
- Observer pattern implementation

#### **5. Strategy Pattern for Business Logic**
- Pluggable algorithms (attribute effects, item behaviors)
- Easy to extend and modify
- Clean abstraction boundaries

## 🚀 **Scalability & Maintainability Features**

### **Horizontal Scaling**
- Stateless service layer
- Async operations prevent blocking
- Thread-safe data access patterns

### **Vertical Scaling** 
- Registry patterns support large object catalogs
- Efficient lookup mechanisms
- Lazy loading where appropriate

### **Code Maintainability**
- Clear separation of concerns
- Single responsibility principle
- Interface-based design
- Comprehensive error handling

### **Extensibility**
- Plugin architecture supports feature modules
- Registry auto-discovery enables easy additions
- Strategy patterns allow behavior customization

## 🎤 **Interview Talking Points**

1. **"I implemented a layered architecture..."** - Shows understanding of separation of concerns
2. **"Used composition over inheritance..."** - Demonstrates advanced OOP knowledge
3. **"Built async repository pattern..."** - Shows performance and threading awareness  
4. **"Auto-discovery using reflection..."** - Advanced metaprogramming skills
5. **"Event-driven with observer pattern..."** - Understanding of decoupled architectures