# Учебный компилятор

Минимальный компилятор и интерпретатор на C#. Проект показывает полный путь обработки кода: лексер, парсер, проверки типов, оптимизации, LLMR и выполнение.

## Что умеет

- Лексический анализ исходного текста
- Построение AST
- Проверка типов и базовые семантические проверки
- Оптимизация AST:
  - свертка констант
  - удаление мертвого кода
- Генерация LLMR
- Интерпретация AST

## Основные файлы

- `Lexer.cs`, `Token.cs`, `TokenType.cs` — токенизация
- `Parser.cs`, `Statement.cs`, `Expression.cs` — AST
- `TypeChecker.cs`, `UnusedVariableChecker.cs`, `UninitializedVariableChecker.cs` — семантика
- `ConstantFolder.cs`, `DeadCodeEliminator.cs` — оптимизации
- `LlmrTranslator.cs`, `LlmrInstruction.cs` — LLMR
- `Interpreter.cs`, `RuntimeEnvironment.cs` — выполнение
- `Program.cs` — сборка всего пайплайна

## Запуск

Откройте решение `compilers.sln` и запустите проект `Lexer`.
