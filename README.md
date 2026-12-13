<div align="center">

# AUDIO · публикация направления Goldlexx Tools

**Репозиторий конфигурации GitHub Actions для сборки и публикации AUDIO из единой кодовой базы Goldlexx Tools.**

![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-Deployment-2088FF?logo=githubactions&logoColor=white)
![Source](https://img.shields.io/badge/Monorepo-goldlexx%2Fgoldlexx--tools-181717?logo=github)

[AUDIO](https://audio.goldlexx.ru/) · [Портал Goldlexx Tools](https://tools.goldlexx.ru/) · [Основной исходный код](https://github.com/goldlexx/goldlexx-tools)

</div>

## Назначение

Этот репозиторий — **deployment-репозиторий**, а не самостоятельная кодовая база аудиоприложения. Здесь хранится workflow GitHub Actions, который получает конкретный commit SHA основного monorepo, собирает направление AUDIO и публикует статический артефакт на домене [audio.goldlexx.ru](https://audio.goldlexx.ru/).

Исходный код, общая инфраструктура, интерфейс и тесты AUDIO находятся в [основном репозитории Goldlexx Tools](https://github.com/goldlexx/goldlexx-tools), в ветках `audio/*`.

## Как работает публикация

1. Запуск **Actions → Deploy GOLDLEXX AUDIO**.
2. Передача полного 40-символьного SHA принятого коммита исходного monorepo.
3. Проверка формата SHA и точного совпадения checkout-коммита.
4. Проверка домена `audio.goldlexx.ru` и корневого base path GitHub Pages.
5. Установка Node.js и зависимостей исходного проекта.
6. Production-сборка AUDIO.
7. Проверка SEO и офлайн-артефакта.
8. Публикация через GitHub Pages.

Workflow: [`.github/workflows/pages.yml`](.github/workflows/pages.yml).

## Текущее состояние

- В этом репозитории нет исходников приложения.
- Workflow публикации настроен для домена `audio.goldlexx.ru`.
- Production AUDIO опубликован из проверенного commit `5ff08751e4023b109fd5974e740e43120e56f0b1` ветки `audio/a7`.
- Специализированные проверки A1–A7 (unit, production build и browser) для опубликованного SHA прошли успешно.
- [PR AUDIO A7](https://github.com/goldlexx/goldlexx-tools/pull/30) остаётся открытым и не влит в `main`; публикация выполнена отдельно по точному SHA и не меняет историю monorepo.

## Состав опубликованной версии

**5 активных инструментов:**
- Конвертация аудио в WAV.
- Обрезка аудиофайлов.
- Объединение аудиофайлов.
- Регулировка громкости и нормализация.
- Изменение скорости воспроизведения.

**В разработке:** сжатие аудио — это отдельная запланированная функция, она не входит в число пяти активных инструментов.

В sitemap — **12 URL**, а не 12 инструментов: шесть маршрутов (каталог и пять рабочих инструментов) представлены на русском и английском языках.

## Важные ограничения

- Не размещайте исходники аудиоинструментов в этом репозитории.
- Изменения логики, интерфейса и тестов выполняйте в основном monorepo.
- Для production-публикации используйте только проверенный commit SHA.
- Не меняйте домен и base path без проверки GitHub Pages и DNS.
- Не публикуйте непроверенные commits. Текущий production-релиз собран из точного SHA после успешных проверок; открытый PR сам по себе не означает, что его изменения вошли в `main`.

## Связанные материалы

- [Основной исходный код](https://github.com/goldlexx/goldlexx-tools).
- [Ветка AUDIO A7](https://github.com/goldlexx/goldlexx-tools/tree/audio/a7).
- [PR AUDIO A7](https://github.com/goldlexx/goldlexx-tools/pull/30).
- [Архитектура репозиториев и направлений](https://github.com/goldlexx/goldlexx-tools/blob/main/REPOSITORY_STRUCTURE.md).

