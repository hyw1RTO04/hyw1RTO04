![hyw1RTO · C# и Python](./profile.svg)

### [Анализатор текста](https://github.com/hyw1RTO04/Lab3) · C# / .NET

Написал парсер и на его основе построил алфавитный указатель слов. Для каждого слова считаю все вхождения, а номера предложений храню в `SortedSet<int>`, чтобы избежать повторов.

> «Код работает. Кто проверит код? Код есть код!»<br>**код** → 4 вхождения в предложениях 1, 2 и 3.

[Парсер](https://github.com/hyw1RTO04/Lab3/blob/main/TextParser.cs) · [Подсчёт вхождений](https://github.com/hyw1RTO04/Lab3/blob/main/Text.cs) · [Пример запуска](https://github.com/hyw1RTO04/Lab3#запуск-примера)

### [Инженерный калькулятор](https://github.com/hyw1RTO04/Calculator) · Python

Отделил консольный ввод от вычислений. Калькулятор хранит переменные в рамках сеанса и позволяет использовать предыдущий результат через `ans`. Например, после `sqrt(3**2 + 4**2)` выражение `ans * 2` вернёт `10.0`.

[Вычисления](https://github.com/hyw1RTO04/Calculator/blob/main/MyProject/Calculator.py) · [Тесты](https://github.com/hyw1RTO04/Calculator/blob/main/MyProject/test_calculator.py) · [Запуск](https://github.com/hyw1RTO04/Calculator#запуск)

### [Кошки-мышки на кольцевом поле](https://github.com/hyw1RTO04/Lab2) · C# / .NET

Смоделировал погоню по командам из файла. Позицию игрока вычисляю по модулю размера поля, а пройденный путь считаю отдельно. Например, на поле из 10 клеток кот за три шага проходит путь `8 → 9 → 0 → 1`.

[Правила игры](https://github.com/hyw1RTO04/Lab2/blob/main/Game.cs) · [Движение игрока](https://github.com/hyw1RTO04/Lab2/blob/main/Player.cs) · [Пример партии](https://github.com/hyw1RTO04/Lab2#пример-партии)
