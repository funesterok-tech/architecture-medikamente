# Task 1 — Анализ безопасности системы (As-Is)

Кейс: «Медикаменте». Ниже — набор артефактов анализа безопасности данных в состоянии As-Is.

## Содержание

| Файл | Кратко |
|------|--------|
| [01_analysis_company.md](01_analysis_company.md) | Анализ информации о компании |
| [02_sensitive_data_unaccounted.md](02_sensitive_data_unaccounted.md) | Конфиденциальные данные вне/слабо учтённые в ИС |
| [03_audit_security_measures.md](03_audit_security_measures.md) | Аудит мер по безопасности данных |
| [04_process_security_mapping.md](04_process_security_mapping.md) | Процессы ↔ требования и архитектурные практики |
| [05_problem_areas.md](05_problem_areas.md) | Проблемные зоны и улучшения (отдельный документ) |
| [06_data_protection_matrix.md](06_data_protection_matrix.md) | Данные для защиты: шифрование / обфускация / обезличивание |
| [07_data_tagging_mechanism.md](07_data_tagging_mechanism.md) | Механизм тегирования и инструменты |
| [08_confidentiality_measures_by_flow.md](08_confidentiality_measures_by_flow.md) | Инструменты и меры конфиденциальности по потокам |
| [diagrams/](diagrams/) | DFD: отдельная диаграмма на процесс (As-Is и To-Be с мерами) |

## Диаграммы потоков данных (DFD)

Условные обозначения в файлах `diagrams/*.md`: внешняя сущность, процесс, хранилище данных, поток с подписью операции.

## Принципы, использованные в анализе

- Privacy by Design  
- Data Minimization  
- Data Lineage (как направление развития для As-Is зафиксированы «слепые» зоны)
