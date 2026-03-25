# Project Roadmap

Generated: 2026-03-25T18:09:20.864Z

```mermaid
flowchart TB
classDef open fill:#2da44e,color:#fff,stroke:#fff
classDef closed fill:#57606a,color:#fff,stroke:#fff

subgraph M6 ["v0.9.4 (2026-05-31)"]
  style M6 fill:#e1f5fe,stroke:#333,stroke-width:2px
direction TB
  I127["Ручное нагрузочное тестирование и оптимизация"]:::open
  I115["Добавлять обработку #40;из каждого `each`#41; в общий прогресс"]:::closed
  I112["Разрулить узкое место"]:::closed
  I110["Кэшировать разбиения в датасетах"]:::open
  I90["Покрыть тестами особый случай — трансляция проектов"]:::open
  I68["Расширить покрытие тестами и стабилизировать API"]:::open
end

subgraph M7 ["v0.9.6 (2026-08-31)"]
  style M7 fill:#e1f5fe,stroke:#333,stroke-width:2px
direction TB
  I105["Отрефакторить хелперы..."]:::open
  I103["Реализовать запросы по охранным статусам"]:::open
  I99["Четкая валидация параметров DSL-методов"]:::open
  I98["Реализовать метод url для моделей и датасетов"]:::open
  I94["Реализовать загрузку участников проектов через отдельный endpoint"]:::open
  I70["Реализовать этапы Refresh и Recache для оптимизации данных"]:::open
  I69["Реализовать полноценную поддержку запросов identifications"]:::open
end

subgraph M8 ["v0.9.8 (2026-10-31)"]
  style M8 fill:#e1f5fe,stroke:#333,stroke-width:2px
direction TB
  I93["Сделать функции словесного описания периодов"]:::open
  I75["Реализовать команду `--info` для диагностики состояния системы"]:::open
  I72["Создать подсистему технических отчетов"]:::open
  I71["Создать расширяемую систему отчётов с поддержкой разных форматов"]:::open
end

subgraph M11 ["v0.9.10 (2026-12-31)"]
  style M11 fill:#e1f5fe,stroke:#333,stroke-width:2px
direction TB
  I116["Сделать двойной прогресс — для получения и обработки данных отдельно"]:::open
  I114["Отображать статус обработки"]:::open
  I111["Реализовать перехват предупреждений"]:::open
  I100["Реализовать полноценную обработку ошибок"]:::open
  I92["Выделить логику логирования в is-loggers"]:::open
end

subgraph M12 ["v0.9.12 (2027-01-31)"]
  style M12 fill:#e1f5fe,stroke:#333,stroke-width:2px
direction TB
  I126["Рефакторинг условий"]:::open
  I125["Вынести логику merge из условий"]:::open
  I124["Подумать о реогранизации транзакций"]:::open
  I122["Перейти на хранение PID в busy"]:::open
  I109["Изолировать task-контекст"]:::open
  I104["Перейти на использование Enum"]:::open
  I91["Интегрировать с IS::DSL"]:::open
  I66["Создать пользовательскую документацию DSL с практическими примерами"]:::open
end

subgraph M13 ["v0.9.14 (2027-02-28)"]
  style M13 fill:#e1f5fe,stroke:#333,stroke-width:2px
direction TB
end

subgraph M9 ["v1.0 (2027-03-31)"]
  style M9 fill:#e1f5fe,stroke:#333,stroke-width:2px
direction TB
  I119["Дублирование на пустой базе"]:::open
  I118["Кэширование / мемоизация промежуточных вычислений"]:::open
  I101["Реализовать docker-контейнеризацию"]:::open
  I87["Добавить блочные sequel-условия"]:::open
  I77["Улучшить Graceful Shutdown — таймауты и обработка зависших процессов"]:::open
  I76["Рефакторинг загрузки моделей — автоматическая подгрузка всех моделей"]:::closed
  I73["Финальный рефакторинг, оптимизация и полная документация для v1.0"]:::open
end

subgraph M10 ["v1.2 (2027-08-31)"]
  style M10 fill:#e1f5fe,stroke:#333,stroke-width:2px
direction TB
  I121["Работа через прокси, включая SOCKS"]:::open
  I117["Подумать о кэшировании «с вычитанием»"]:::open
  I97["Реализовать таксономическую группировку по заданному уровню"]:::closed
  I88["Попробовать реализовать общие блочные условия"]:::open
  I86["Реализовать отрисовку графиков и карт"]:::open
end

I103 --> I98
I105 --> I98
I72 --> I75
I91 --> I66

I127 -->|sub-issue| I68
I125 -->|sub-issue| I126
I119 -->|sub-issue| I73
I118 -->|sub-issue| I73
I116 -->|sub-issue| I114
I111 -->|sub-issue| I100
I101 -->|sub-issue| I73
I93 -->|sub-issue| I71
I90 -->|sub-issue| I68
I77 -->|sub-issue| I73
I76 -->|sub-issue| I73

M6 ==> M7
M7 ==> M8
M8 ==> M11
M11 ==> M12
M12 ==> M13
M13 ==> M9
M9 ==> M10

linkStyle 0 stroke:#000000,stroke-width:1px
linkStyle 1 stroke:#000000,stroke-width:1px
linkStyle 2 stroke:#000000,stroke-width:1px
linkStyle 3 stroke:#000000,stroke-width:1px

linkStyle 4 stroke:#0366d6,stroke-width:2px
linkStyle 5 stroke:#0366d6,stroke-width:2px
linkStyle 6 stroke:#0366d6,stroke-width:2px
linkStyle 7 stroke:#0366d6,stroke-width:2px
linkStyle 8 stroke:#0366d6,stroke-width:2px
linkStyle 9 stroke:#0366d6,stroke-width:2px
linkStyle 10 stroke:#0366d6,stroke-width:2px
linkStyle 11 stroke:#0366d6,stroke-width:2px
linkStyle 12 stroke:#0366d6,stroke-width:2px
linkStyle 13 stroke:#0366d6,stroke-width:2px
linkStyle 14 stroke:#0366d6,stroke-width:2px

linkStyle 15 stroke:#666666,stroke-width:4px
linkStyle 16 stroke:#666666,stroke-width:4px
linkStyle 17 stroke:#666666,stroke-width:4px
linkStyle 18 stroke:#666666,stroke-width:4px
linkStyle 19 stroke:#666666,stroke-width:4px
linkStyle 20 stroke:#666666,stroke-width:4px
linkStyle 21 stroke:#666666,stroke-width:4px
```
