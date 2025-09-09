# Data Flow Diagram - Будущее 2.0 (Целевая архитектура)

## Обзор целевой архитектуры

Данные диаграммы отражают **запланированные изменения в архитектуре** - целевое состояние (TO-BE) после решения критических проблем, выявленных в Task 1.

**Ключевые архитектурные изменения:**
- Замена устаревшего MS SQL Server 2008 на современную data-платформу
- Переход от монолитной к event-driven архитектуре 
- Разделение системы на 9 независимых доменов
- Создание Integration Platform для простого подключения новых бизнесов

**КРИТИЧЕСКОЕ ТРЕБОВАНИЕ**: Business Analytics Portal НЕ содержит медицинские карты, истории болезней и результаты медицинских исследований.

## Context Diagram - Системные границы

![Context Diagram](dfd/Context_Diagram.png)

## Domain Architecture - Структура доменов

![Domain Architecture](dfd/Domain_Architecture.png)

## Data Flow Architecture - Потоки данных

![Detailed Data Flows](dfd/Detailed_Data_Flows.png)

## Integration Architecture - Подключение новых бизнесов

![New Business Integration](dfd/New_Business_Integration.png)

## Типы данных и их потоки

### 1. Медицинские данные (ИЗОЛИРОВАНЫ)

![Medical Data Isolation](dfd/Medical_Data_Isolation.png)

### 2. Бизнес-аналитика (ОБЕЗЛИЧЕНА)

![Business Analytics Flow](dfd/Business_Analytics_Flow.png)

## Подробное обоснование архитектурных решений

Детальное обоснование разделения на домены, принципов архитектуры и преимуществ представлено в документе [domain_separation_rationale.md](domain_separation_rationale.md).