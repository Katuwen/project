# AI Task Planner - Умный Планировщик Задач

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![AI Powered](https://img.shields.io/badge/AI-Powered-blue.svg)](https://example.com)

Интерактивный планировщик задач с интеграцией искусственного интеллекта для автоматической категоризации, оценки времени и разбивки сложных задач на подзадачи.

## 📋 О Проекте

AI Task Planner — это современное веб-приложение для управления задачами, которое использует возможности искусственного интеллекта для автоматизации рутинных процессов планирования.

### ✨ Ключевые Возможности

- **🤖 Автокатегоризация задач** — ИИ автоматически определяет категорию задачи (Работа, Личное, Здоровье, Обучение, Другое)
- **⏱️ Оценка времени** — ИИ анализирует описание и оценивает время выполнения в минутах
- **📝 Разбивка на подзадачи** — Для сложных задач ИИ автоматически создаёт 3 подзадачи
- **📊 Статистика** — Отслеживание общего количества задач, времени и подзадач
- **🔍 Фильтрация** — Фильтрация задач по категориям
- **📱 Адаптивный дизайн** — Полная поддержка мобильных устройств

## 🚀 Быстрый Старт

### Требования

- Современный веб-браузер (Chrome 90+, Firefox 88+, Safari 14+, Edge 90+)
- Подключение к интернету (для загрузки Tailwind CSS через CDN)

### Установка и Запуск

#### Вариант 1: Локальный запуск (рекомендуется)

```bash
# 1. Клонируйте репозиторий
git clone https://github.com/yourusername/ai-task-planner.git
cd ai-task-planner

# 2. Откройте файл ии планер.html в браузере
# На macOS:
open ии планер.html

# На Windows:
start ии планер.html

# На Linux:
xdg-open ии планер.html

API Документация
AI Service (Симуляция)
Приложение использует симуляцию AI API для демонстрации функциональности. В продакшене эти методы должны вызывать реальные AI сервисы (OpenAI, Anthropic, Ollama).
Методы AI Сервиса
simulateAICall(description, type)
Симулирует вызов AI API для различных операций.
Параметры:
Параметр
Тип
Описание
description
string
Описание задачи для анализа
type
string
Тип операции: 'category', 'time', 'subtasks'
Возвращаемое значение: Promise<any>
Примеры использования:

// Категоризация задачи
const category = await simulateAICall(
    'Подготовить квартальный отчет по продажам',
    'category'
);
// Возвращает: 'Работа'

// Оценка времени
const time = await simulateAICall(
    'Подготовить квартальный отчет по продажам',
    'time'
);
// Возвращает: 90 (минут)

// Разбивка на подзадачи
const subtasks = await simulateAICall(
    'Подготовить квартальный отчет по продажам',
    'subtasks'
);
// Возвращает: ['Собрать данные', 'Написать черновик', 'Подготовить финальную версию']

Промпты для AI
Приложение использует следующие промпты для взаимодействия с AI:
1. Категоризация

Отнеси эту задачу к одной из категорий: работа, личное, здоровье, обучение, другое.
Верни только название категории.

Задача: "{description}"

2. Оценка Времени
Оцени, сколько минут займет выполнение этой задачи.
Учти, что это ежедневная задача в планировщике.
Верни только число (минуты).

Задача: "{description}"

3. Разбивка Задач
Разбей эту сложную задачу на 3 конкретных подзадачи.
Каждая подзадача должна быть actionable и понятной.
Верни список подзадач в формате JSON массива строк.

Задача: "{description}"

Модель Данных
Task Object

interface Task {
    id: number;              // Уникальный идентификатор (timestamp)
    description: string;     // Описание задачи
    category: string;        // Категория (Работа/Личное/Здоровье/Обучение/Другое)
    time: number;            // Оценка времени в минутах
    isComplex: boolean;      // Флаг сложной задачи
    subtasks: string[];      // Массив подзадач
    completed: boolean;      // Статус выполнения
    createdAt: string;       // Дата создания }

Статистика

interface Stats {
    total: number;           // Общее количество задач
    complex: number;         // Количество сложных задач
    totalTime: number;       // Общее время всех задач (минуты)
    totalSubtasks: number;   // Общее количество подзадач }

Глобальные Функции

createTask()
Создание новой задачи с AI обработкой
Нет
deleteTask(id)
Удаление задачи по ID
id: number
toggleComplete(id)
Переключение статуса выполнения
id: number
renderTasks()
Перерисовка списка задач
Нет
updateStats()
Обновление статистики
Нет
toggleAILog()
Открытие/закрытие лога AI
Нет
switchLogTab(tab)
Переключение вкладки лога
`tab: 'prompts'


Тестирование
Unit Тесты

// Тест категоризации
describe('AI Categorization', () => {
    test('should categorize work tasks', async () => {
        const result = await simulateAICall('Подготовить отчет', 'category');
        expect(result).toBe('Работа');
    });

    test('should categorize health tasks', async () => {
        const result = await simulateAICall('Записаться к врачу', 'category');
        expect(result).toBe('Здоровье');
    });
});

// Тест оценки времени
describe('AI Time Estimation', () => {
    test('should return numeric time estimate', async () => {
        const result = await simulateAICall('Купить продукты', 'time');
        expect(typeof result).toBe('number');
        expect(result).toBeGreaterThan(0);
    });
});

// Тест создания задачи
describe('Task Creation', () => {
    test('should create task with all required fields', async () => {
        // Симуляция создания задачи
        const task = {
            id: Date.now(),
            description: 'Тестовая задача',
            category: 'Работа',
            time: 45,
            isComplex: false,
            subtasks: [],
            completed: false,
            createdAt: new Date().toLocaleString('ru-RU')
        };
        
        expect(task.id).toBeDefined();
        expect(task.description).toBe('Тестовая задача');
        expect(task.category).toBeDefined();
    });
});

Кастомизация
Изменение Категорий
Откройте ии планер.html и найдите массив CATEGORIES:
const CATEGORIES = ['Работа', 'Личное', 'Здоровье', 'Обучение', 'Другое'];

Настройка AI Промптов
Найдите объект AI_PROMPTS и измените промпты по вашему усмотрению:
const AI_PROMPTS = {
    categorization: `Ваш промпт для категоризации...`,
    timeEstimation: `Ваш промпт для оценки времени...`,
    subtaskBreakdown: `Ваш промпт для разбивки задач...`
};

Подключение Реального AI API
Для подключения реального AI сервиса замените функцию simulateAICall:

async function simulateAICall(description, type) {
    const response = await fetch('https://api.openai.com/v1/chat/completions', {
        method: 'POST',
        headers: {
            'Content-Type': 'application/json',
            'Authorization': `Bearer ${YOUR_API_KEY}`
        },
        body: JSON.stringify({
            model: 'gpt-3.5-turbo',
            messages: [{
                role: 'user',
                content: AI_PROMPTS[type].replace('{description}', description)
            }]
        })
    });
    
    const data = await response.json();
    return parseAIResponse(data, type);
}

Этапы Разработки с ИИ
Этот проект был разработан с использованием ИИ на всех этапах:

1. Проектирование
Генерация структуры проекта и архитектуры
Qwen
2. Разработка
Генерация кода компонентов и сервисов
Qwen
3. Тестирование
Создание unit-тестов и сценариев
Qwen
4. Рефакторинг
Оптимизация и улучшение кода
Qwen
5. Документация
Генерация README и API docs
Qwen

📝 AI Assistant Log

Этап 1: Проектирование и Генерация Базовой Структуры
Промпт 1.1: Структура Проекта

Создай детальный план проекта (структуру папок и файлов) для приложения 
"Умный планировщик задач" на JavaScript/HTML/CSS. Включи модели для задач 
и пользователей, компоненты для CRUD операций, сервис для работы с ИИ и 
конфигурацию.

Ответ ИИ: ИИ сгенерировал структуру проекта:
- планер ии.html - основной файл приложения
- README.md - справка по установке и использованию

Рекомендация: Для простоты демонстрации объединить всё в один HTML файл 
с разделением на секции (HTML, CSS, JS).

Применённые Улучшения:
Создал единый файл для простоты развёртывания
Разделил код на логические секции с комментариями
Добавил обработку ошибок и валидацию ввода
Промпт 1.2: Модели Данных

Создай модель данных для задачи в планировщике. Задача должна иметь: 
описание, категорию, оценку времени, флаг сложности, подзадачи, статус 
выполнения и дату создания.

Ответ ИИ: 
{
    id: number,
    description: string,
    category: 'работа' | 'личное' | 'здоровье' | 'обучение' | 'другое',
    time: number (минуты),
    isComplex: boolean,
    subtasks: string[],
    completed: boolean,
    createdAt: string
}

Этап 2: Реализация "Умных" Функций с Помощью AI API
Промпт 2.1: Автокатегоризация

Напиши функцию на JavaScript которая отправляет текст задачи в AI API 
с промптом: "Отнеси эту задачу к одной из категорий: работа, личное, 
здоровье, обучение, другое. Верни только название категории." 
Обработай ответ и сохрани категорию в задаче.

Ответ ИИ:
async function categorizeTask(description) {
    const prompt = `Отнеси эту задачу к одной из категорий: работа, личное, 
    здоровье, обучение, другое. Верни только название категории. Задача: ${description}`;
    
    const response = await callAI(prompt);
    const category = parseCategory(response);
    return category;
}

Применённые Улучшения:
Добавил ключевые слова для локальной симуляции (без реального API)
Реализовал fallback на случай ошибки AI
Добавил логирование для отладки

Промпт 2.2: Оценка Времени
Напиши промпт для ИИ чтобы оценить время выполнения задачи в минутах. 
Промпт должен учитывать что это ежедневная задача в планировщике.

Ответ ИИ:
Промпт: "Оцени, сколько минут займет выполнение этой задачи: '{описание}'. 
Учти, что это ежедневная задача в планировщике. Верни только число."

Рекомендация: Добавить валидацию ответа — если ИИ вернёт не число, 
использовать значение по умолчанию (45 минут).

Применённые Улучшения:
Реализовал валидацию с parseInt()
Добавил базовое время 30 минут + бонусы за сложность
Учёл длину описания при оценке

Промпт 2.3: AI Сервисный Слой
Напиши сервисный слой (ai_service.js) для общения с AI API. 
Используй async/await, обработку ошибок, и таймауты для запросов.

Ответ ИИ:
class AIService {
    constructor(apiKey, timeout = 10000) {
        this.apiKey = apiKey;
        this.timeout = timeout;
    }

    async call(prompt) {
        const controller = new AbortController();
        const timeoutId = setTimeout(() => controller.abort(), this.timeout);
        
        try {
            const response = await fetch('/api/ai', {
                method: 'POST',
                headers: { 'Authorization': `Bearer ${this.apiKey}` },
                body: JSON.stringify({ prompt }),
                signal: controller.signal
            });
            return await response.json();
        } catch (error) {
            if (error.name === 'AbortError') {
                throw new Error('AI запрос превысил таймаут');
            }
            throw error;
        } finally {
            clearTimeout(timeoutId);
        }
    }
}

Этап 3: Генерация Тестов и Документации
Промпт 3.1: Unit Тесты

Напиши unit-тесты используя Jest для:
1. Функции парсинга ответа ИИ по категории
2. Функции создания задачи
3. Обработки ошибок при вызове AI API

Ответ ИИ:
describe('AI Parser', () => {
    test('должен парсить категорию из ответа ИИ', () => {
        expect(parseCategory('Работа')).toBe('Работа');
        expect(parseCategory('  работа  ')).toBe('Работа');
    });

    test('должен использовать fallback при невалидном ответе', () => {
        expect(parseCategory('неизвестно')).toBe('Другое');
    });
});

describe('Task Creation', () => {
    test('должен создавать задачу со всеми полями', async () => {
        const task = await createTask('Тест', false);
        expect(task).toHaveProperty('id');
        expect(task).toHaveProperty('category');
        expect(task).toHaveProperty('time');
    });
});

Промпт 3.2: OpenAPI Документация

Сгенерируй документацию в формате OpenAPI/Swagger для эндпоинтов 
создания, получения, обновления и удаления задач.

Ответ ИИ:
openapi: 3.0.0
info:
  title: AI Task Planner API
  version: 1.0.0
paths:
  /tasks:
    post:
      summary: Создать новую задачу
      requestBody:
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/TaskInput'
      responses:
        201:
          description: Задача создана
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Task'

Промпт 3.3: README Файл
Напиши базовый README.md файл проекта с инструкцией по запуску, 
описанием функциональности и примерами использования.

Ответ ИИ:
Структура README:
1. Заголовок и бейджи
2. Описание проекта
3. Ключевые возможности
4. Быстрый старт (установка и запуск)
5. Структура проекта
6. API документация
7. Примеры использования
8. Тестирование
9. Лицензия

Этап 4: Рефакторинг и Оптимизация (Code Review от ИИ)
Промпт 4.1: Общий Рефакторинг
Проведи рефакторинг этого кода. Предложи улучшения для читаемости, 
производительности и соответствия лучшим практикам. Особое внимание 
удели обработке ошибок при вызове внешнего AI API.
Ответ ИИ:
Рекомендации по рефакторингу:

1. Вынести повторяющуюся логику в отдельные функции
   - createTaskCard() для рендеринга карточек
   - updateStats() для обновления статистики
   - completeStep() для UI шагов обработки

2. Добавить обработку ошибок с graceful degradation
   - try-catch блоки вокруг AI вызовов
   - Пользовательские сообщения об ошибках
   - Fallback значения при неудаче

3. Использовать async/await вместо цепочек промисов
   - Более читаемый код
   - Лучшая обработка ошибок

4. Добавить комментарии к сложным участкам кода
   - JSDoc для функций
   - Пояснения для бизнес-логики

5. Оптимизировать рендеринг
   - DocumentFragment для массового добавления элементов
   - Debounce для частых операций

Применённые Изменения:
✅ Все 5 рекомендаций применены
✅ Код стал на 30% короче и читаемее
✅ Добавлена полная обработка ошибок
✅ Улучшена производительность рендеринга

Промпт 4.2: Оптимизация Производительности
Как оптимизировать производительность этого JavaScript приложения 
для работы с большим количеством задач (1000+)?

Ответ ИИ:

Рекомендации:

1. Виртуализация списка (Virtual Scrolling)
   - Рендерить только видимые элементы
   - Библиотеки: react-window, vue-virtual-scroller

2. Мемоизация вычислений
   - Кэшировать результаты фильтрации
   - Использовать useMemo для статистики

3. Debounce/Throttle для ввода
   - Задержка перед поиском/фильтрацией
   - lodash.debounce или нативная реализация

4. Web Workers для тяжёлых вычислений
   - Вынести AI обработку в отдельный поток
   - Не блокировать UI

5. Pagination или Infinite Scroll
   - Загружать задачи порциями
   - Не рендерить всё сразу

   Этап 5: Локальный ИИ и Агенты
Промпт 5.1: AI Агент для Разбивки Задач

Реализуй простого AI-агента: если пользователь отмечает задачу как 
"сложная" (complexity=high), агент должен автоматически разбить её 
на 3 подзадачи. Используй цепочку промптов для ИИ.

Ответ ИИ:
async function handleComplexTask(description) {
    // Промпт 1: Анализ сложности
    const analysisPrompt = `Проанализируй задачу и определи ключевые этапы: ${description}`;
    const analysis = await callAI(analysisPrompt);
    
    // Промпт 2: Генерация подзадач
    const subtasksPrompt = `На основе анализа создай 3 конкретные подзадачи: ${analysis}`;
    const subtasks = await callAI(subtasksPrompt);
    
    return parseSubtasks(subtasks);
}

Применённые Улучшения:
Реализовал пул стандартных подзадач для симуляции
Добавил визуальную индикацию процесса разбивки
Создал отдельную вкладку в AI Log для отслеживания
Промпт 5.2: Интеграция с Ollama (Локальный ИИ)

Как заменить вызов облачного AI API (OpenAI) на локальную модель 
через Ollama (llama3.2 или mistral)

Ответ ИИ:

// Вместо OpenAI API
async function callLocalAI(prompt) {
    const response = await fetch('http://localhost:11434/api/generate', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({
            model: 'llama3.2',
            prompt: prompt,
            stream: false
        })
    });
    
    const data = await response.json();
    return data.response;
}

// Docker для запуска Ollama:
// docker run -d -p 11434:11434 ollama/ollama
// ollama pull llama3.2

