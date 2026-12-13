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
- Исходный код AUDIO развивается в основном monorepo.
- [PR AUDIO A7](https://github.com/goldlexx/goldlexx-tools/pull/30) открыт и ещё не влит в `main`.
- Наличие deployment workflow не означает, что последняя ветка A7 уже принята или опубликована.

## Важные ограничения

- Не размещайте исходники аудиоинструментов в этом репозитории.
- Изменения логики, интерфейса и тестов выполняйте в основном monorepo.
- Для production-публикации используйте только проверенный commit SHA.
- Не меняйте домен и base path без проверки GitHub Pages и DNS.
- Не публикуйте ветку разработки до завершения приёмки.

## Связанные материалы

- [Основной исходный код](https://github.com/goldlexx/goldlexx-tools).
- [Ветка AUDIO A7](https://github.com/goldlexx/goldlexx-tools/tree/audio/a7).
- [PR AUDIO A7](https://github.com/goldlexx/goldlexx-tools/pull/30).
- [Архитектура репозиториев и направлений](https://github.com/goldlexx/goldlexx-tools/blob/main/REPOSITORY_STRUCTURE.md).

