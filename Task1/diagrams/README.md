# Диаграммы потоков данных (DFD)

Для **каждого процесса** — отдельная пара файлов:

| № | Процесс | As-Is | To-Be (с мерами) |
|---|---------|-------|------------------|
| 1 | Ресепшен: запись и договор | [dfd_as_is_01_reception.md](dfd_as_is_01_reception.md) | [dfd_to_be_01_reception.md](dfd_to_be_01_reception.md) |
| 2 | Медприём и карты | [dfd_as_is_02_medical_records.md](dfd_as_is_02_medical_records.md) | [dfd_to_be_02_medical_records.md](dfd_to_be_02_medical_records.md) |
| 3 | Платежи, ККМ, 1С | [dfd_as_is_03_payments.md](dfd_as_is_03_payments.md) | [dfd_to_be_03_payments.md](dfd_to_be_03_payments.md) |
| 4 | Бухгалтерия и кадры | [dfd_as_is_04_accounting_hr.md](dfd_as_is_04_accounting_hr.md) | [dfd_to_be_04_accounting_hr.md](dfd_to_be_04_accounting_hr.md) |
| 5 | ТМЦ и склад | [dfd_as_is_05_inventory.md](dfd_as_is_05_inventory.md) | [dfd_to_be_05_inventory.md](dfd_to_be_05_inventory.md) |
| 6 | Exchange и файловый сервер | [dfd_as_is_06_file_email.md](dfd_as_is_06_file_email.md) | [dfd_to_be_06_file_email.md](dfd_to_be_06_file_email.md) |

## Условные обозначения (DFD)

- **Овал** — внешняя сущность (актор).  
- **Прямоугольник** — процесс (нумерация вида `N.M`).  
- **Открытый прямоугольник / цилиндр в круглых скобках** — хранилище данных.  
- **Стрелка** — поток данных; на To-Be подписаны **меры конфиденциальности**.

Диаграммы в формате **Mermaid** — отображаются в GitHub/GitLab и в VS Code с расширением Mermaid.
