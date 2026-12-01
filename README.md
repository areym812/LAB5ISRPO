# Лабораторная работа №5 — GitHub Actions

Геометрический калькулятор на Python и 51 unit-тест из лабораторной №4.
Исходный проект: https://github.com/areym812/LAB4ISRPO

## Запуск тестов

```sh
python -m unittest discover -s tests -v
```

Требуется Python 3.10 или новее. Тесты используют стандартную библиотеку unittest.

## Непрерывная интеграция

Файл `.github/workflows/main.yml` запускает тесты после каждого push.
Матрица включает `ubuntu-latest` и `windows-latest`, версия Python — 3.12.
Результаты доступны на вкладке Actions.
