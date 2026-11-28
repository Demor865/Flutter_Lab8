# Фото дня

Приложение на Flutter, которое загружает случайные фото с имитацией сетевой задержки (асинхронность).

## Автор

Колесников Влад, группа ИСП-241, дата сдачи 28.11.2026.

## Стек

- Flutter
- Dart
- Платформа: Web (Chrome)
- Пакет: http

## Скриншот

![Скриншот](img/step2_kolesnikov.png)

## Структура проекта

- `lib/main.dart` — точка входа, MaterialApp.
- `lib/photo_page.dart` — главный экран с логикой загрузки фото (async/await).
- `assets/images/` — локальные изображения для демонстрации.

## Как запустить

```bash
git clone <https://github.com/Demor865/Flutter_Lab8>
cd photo_of_the_day_kolesnikov
flutter pub get
flutter run -d chrome
```

## Что изучили

- Понятие асинхронности, Future и async/await.

- Имитация сетевой задержки с помощью Future.delayed.

- Управление состояниями загрузки (loading, error, success) через setState.

- Работа с локальными ассетами (Image.asset).

- Оформление README и ведение Git-репозитория.
