# student-to-genius-project## Архитектура системы

```mermaid
classDiagram
    class Student {
        +str имя
        +int возраст
        +int уровень
        +int опыт
        +dict характеристики
        +list достижения
        +Inventory инвентарь
        +add_xp(amount)
        +check_achievements()
    }
    class Inventory {
        +int rows
        +int cols
        +list items
        +add_item(tool)
        +remove_item(tool_name)
        +use_item(tool_name)
    }
    class Tool {
        +str name
        +str bonus_stat
        +int bonus_value
        +int width
        +int height
        +int durability
        +use()
    }
    Student "1" *-- "1" Inventory : владеет
    Inventory "1" o-- "*" Tool : содержит
```
