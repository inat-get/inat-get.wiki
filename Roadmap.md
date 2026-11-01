
```mermaid
flowchart TB
classDef open fill:#2da44e,color:#fff,stroke:#fff
classDef closed fill:#57606a,color:#fff,stroke:#fff

subgraph M6 ["v0.9.4 (2026-05-31)"]
  style M6 fill:#e1f5fe,stroke:#333,stroke-width:2px
direction TB
  I130("Проблема с отсутствующими таксонами"):::closed
  I128("Пофиксить работу с логами"):::open
  I127("Ручное нагрузочное тестирование и оптимизация"):::open
  I112("Разрулить узкое место"):::closed
  I110("Кэшировать разбиения в датасетах"):::open
  I90("Покрыть тестами особый случай — трансляция проектов"):::open
  I68("Расширить покрытие тестами и стабилизировать API"):::open
end

subgraph M7 ["v0.9.6 (2026-08-31)"]
  style M7 fill:#e1f5fe,stroke:#333,stroke-width:2px
direction TB
  I129("Запретить пустые значения фильтров"):::open
  I105("Отрефакторить хелперы..."):::open
  I103("Реализовать запросы по охранным статусам"):::open
  I99("Четкая валидация параметров DSL-методов"):::open
  I98("Реализовать метод url для моделей и датасетов"):::open
  I94("Реализовать загрузку участников проектов через отдельный endpoint"):::open
  I70("Реализовать этапы Refresh и Recache для оптимизации данных"):::open
  I69("Реализовать полноценную поддержку запросов identifications"):::open
end

subgraph M8 ["v0.9.8 (2026-10-31)"]
  style M8 fill:#e1f5fe,stroke:#333,stroke-width:2px
direction TB
  I93("Сделать функции словесного описания периодов"):::open
  I75("Реализовать команду `--info` для диагностики состояния системы"):::open
  I72("Создать подсистему технических отчетов"):::open
  I71("Создать расширяемую систему отчётов с поддержкой разных форматов"):::open
end

subgraph M11 ["v0.9.10 (2026-12-31)"]
  style M11 fill:#e1f5fe,stroke:#333,stroke-width:2px
direction TB
  I116("Сделать двойной прогресс — для получения и обработки данных отдельно"):::open
  I115("Добавлять обработку #40;из каждого `each`#41; в общий прогресс"):::closed
  I114("Отображать статус обработки"):::open
  I111("Реализовать перехват предупреждений"):::open
  I100("Реализовать полноценную обработку ошибок"):::open
  I92("Выделить логику логирования в is-loggers"):::open
end

subgraph M12 ["v0.9.12 (2027-01-31)"]
  style M12 fill:#e1f5fe,stroke:#333,stroke-width:2px
direction TB
  I126("Рефакторинг условий"):::open
  I125("Вынести логику merge из условий"):::open
  I109("Изолировать task-контекст"):::open
  I104("Перейти на использование Enum"):::open
  I91("Интегрировать с IS::DSL"):::open
  I66("Создать пользовательскую документацию DSL с практическими примерами"):::open
end

subgraph M13 ["v0.9.14 (2027-02-28)"]
  style M13 fill:#e1f5fe,stroke:#333,stroke-width:2px
direction TB
  I124("Подумать о реогранизации транзакций"):::open
  I122("Перейти на хранение PID в busy"):::open
  I119("Дублирование на пустой базе"):::open
end

subgraph M9 ["v1.0 (2027-03-31)"]
  style M9 fill:#e1f5fe,stroke:#333,stroke-width:2px
direction TB
  I121("Работа через прокси, включая SOCKS"):::closed
  I118("Кэширование / мемоизация промежуточных вычислений"):::open
  I101("Реализовать docker-контейнеризацию"):::open
  I87("Добавить блочные sequel-условия"):::open
  I77("Улучшить Graceful Shutdown — таймауты и обработка зависших процессов"):::open
  I76("Рефакторинг загрузки моделей — автоматическая подгрузка всех моделей"):::closed
  I73("Финальный рефакторинг, оптимизация и полная документация для v1.0"):::open
end

subgraph M10 ["v1.2 (2027-08-31)"]
  style M10 fill:#e1f5fe,stroke:#333,stroke-width:2px
direction TB
  I138("Добавить работу с GeoJSON"):::open
  I117("Подумать о кэшировании «с вычитанием»"):::open
  I97("Реализовать таксономическую группировку по заданному уровню"):::closed
  I88("Попробовать реализовать общие блочные условия"):::open
  I86("Реализовать отрисовку графиков и карт"):::open
end

I128 --> I127
I115 --> I116
I105 --> I103
I105 --> I99
I69 --> I98
I103 --> I98
I72 --> I75
I105 --> I69
I91 --> I66

I138 --> I86
I129 --> I99
I127 --> I68
I125 --> I126
I118 --> I73
I116 --> I114
I115 --> I114
I111 --> I100
I101 --> I73
I93 --> I71
I90 --> I68
I77 --> I73
I76 --> I73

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
linkStyle 4 stroke:#000000,stroke-width:1px
linkStyle 5 stroke:#000000,stroke-width:1px
linkStyle 6 stroke:#000000,stroke-width:1px
linkStyle 7 stroke:#000000,stroke-width:1px
linkStyle 8 stroke:#000000,stroke-width:1px

linkStyle 9 stroke:#0366d6,stroke-width:2px
linkStyle 10 stroke:#0366d6,stroke-width:2px
linkStyle 11 stroke:#0366d6,stroke-width:2px
linkStyle 12 stroke:#0366d6,stroke-width:2px
linkStyle 13 stroke:#0366d6,stroke-width:2px
linkStyle 14 stroke:#0366d6,stroke-width:2px
linkStyle 15 stroke:#0366d6,stroke-width:2px
linkStyle 16 stroke:#0366d6,stroke-width:2px
linkStyle 17 stroke:#0366d6,stroke-width:2px
linkStyle 18 stroke:#0366d6,stroke-width:2px
linkStyle 19 stroke:#0366d6,stroke-width:2px
linkStyle 20 stroke:#0366d6,stroke-width:2px
linkStyle 21 stroke:#0366d6,stroke-width:2px

linkStyle 22 stroke:#666666,stroke-width:4px
linkStyle 23 stroke:#666666,stroke-width:4px
linkStyle 24 stroke:#666666,stroke-width:4px
linkStyle 25 stroke:#666666,stroke-width:4px
linkStyle 26 stroke:#666666,stroke-width:4px
linkStyle 27 stroke:#666666,stroke-width:4px
linkStyle 28 stroke:#666666,stroke-width:4px

%% Clickable links
click M6 href "https://github.com/inat-get/inat-get/milestone/6"
click I130 href "https://github.com/inat-get/inat-get/issues/130"
click I128 href "https://github.com/inat-get/inat-get/issues/128"
click I127 href "https://github.com/inat-get/inat-get/issues/127"
click I112 href "https://github.com/inat-get/inat-get/issues/112"
click I110 href "https://github.com/inat-get/inat-get/issues/110"
click I90 href "https://github.com/inat-get/inat-get/issues/90"
click I68 href "https://github.com/inat-get/inat-get/issues/68"
click M7 href "https://github.com/inat-get/inat-get/milestone/7"
click I129 href "https://github.com/inat-get/inat-get/issues/129"
click I105 href "https://github.com/inat-get/inat-get/issues/105"
click I103 href "https://github.com/inat-get/inat-get/issues/103"
click I99 href "https://github.com/inat-get/inat-get/issues/99"
click I98 href "https://github.com/inat-get/inat-get/issues/98"
click I94 href "https://github.com/inat-get/inat-get/issues/94"
click I70 href "https://github.com/inat-get/inat-get/issues/70"
click I69 href "https://github.com/inat-get/inat-get/issues/69"
click M8 href "https://github.com/inat-get/inat-get/milestone/8"
click I93 href "https://github.com/inat-get/inat-get/issues/93"
click I75 href "https://github.com/inat-get/inat-get/issues/75"
click I72 href "https://github.com/inat-get/inat-get/issues/72"
click I71 href "https://github.com/inat-get/inat-get/issues/71"
click M11 href "https://github.com/inat-get/inat-get/milestone/11"
click I116 href "https://github.com/inat-get/inat-get/issues/116"
click I115 href "https://github.com/inat-get/inat-get/issues/115"
click I114 href "https://github.com/inat-get/inat-get/issues/114"
click I111 href "https://github.com/inat-get/inat-get/issues/111"
click I100 href "https://github.com/inat-get/inat-get/issues/100"
click I92 href "https://github.com/inat-get/inat-get/issues/92"
click M12 href "https://github.com/inat-get/inat-get/milestone/12"
click I126 href "https://github.com/inat-get/inat-get/issues/126"
click I125 href "https://github.com/inat-get/inat-get/issues/125"
click I109 href "https://github.com/inat-get/inat-get/issues/109"
click I104 href "https://github.com/inat-get/inat-get/issues/104"
click I91 href "https://github.com/inat-get/inat-get/issues/91"
click I66 href "https://github.com/inat-get/inat-get/issues/66"
click M13 href "https://github.com/inat-get/inat-get/milestone/13"
click I124 href "https://github.com/inat-get/inat-get/issues/124"
click I122 href "https://github.com/inat-get/inat-get/issues/122"
click I119 href "https://github.com/inat-get/inat-get/issues/119"
click M9 href "https://github.com/inat-get/inat-get/milestone/9"
click I121 href "https://github.com/inat-get/inat-get/issues/121"
click I118 href "https://github.com/inat-get/inat-get/issues/118"
click I101 href "https://github.com/inat-get/inat-get/issues/101"
click I87 href "https://github.com/inat-get/inat-get/issues/87"
click I77 href "https://github.com/inat-get/inat-get/issues/77"
click I76 href "https://github.com/inat-get/inat-get/issues/76"
click I73 href "https://github.com/inat-get/inat-get/issues/73"
click M10 href "https://github.com/inat-get/inat-get/milestone/10"
click I138 href "https://github.com/inat-get/inat-get/issues/138"
click I117 href "https://github.com/inat-get/inat-get/issues/117"
click I97 href "https://github.com/inat-get/inat-get/issues/97"
click I88 href "https://github.com/inat-get/inat-get/issues/88"
click I86 href "https://github.com/inat-get/inat-get/issues/86"
```
