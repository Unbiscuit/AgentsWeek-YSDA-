# Homework: AI Agents (YSDA)

Домашнее задание по интенсиву Agents Week — реализация AI-агентов на базе LangChain + Yandex Cloud LLM.

## Задачи

### Task 1 — Tool-Calling Agent (ReAct)
Агент-помощник по покупкам, работающий в цикле ReAct:
- `search_products` — поиск товаров по ключевым словам, категории, бренду, цене
- `add_to_cart` — добавление товара в корзину

### Task 2 — Memory Agent
Расширение Task 1 с двумя видами памяти:
- **Долгосрочная** — профиль пользователя (бренд, бюджет, цвет, категория) хранится в `user_profile.json`
- **Краткосрочная** — история диалога передаётся между сессиями

### Task 3 — Multi-Agent System
Система из 4 агентов + оркестратор:
- `RetrieverAgent` — ищет до 5 релевантных товаров через LLM + tools
- `ProsAgent` — формулирует плюсы каждого товара через LLM
- `ConsAgent` — формулирует минусы каждого товара через LLM
- `RankerAgent` — выбирает лучший товар (по рейтингу, при равном — по цене)
- `CoordinatorAgent` — оркестрирует цепочку, при необходимости добавляет товар в корзину

## Стек

- Python 3.11+
- `langchain-openai`, `langchain-core`
- `python-dotenv`
- Yandex Cloud (совместимый с OpenAI API)

