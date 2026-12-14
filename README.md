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
9. Перед сборкой обязательны успешные CI и Fast feedback на точном исходном SHA.
10. После публикации проверяются RU/EN, основные маршруты, CSS загрузчика, Service Worker и точный SHA в build-info.

Workflow: [`.github/workflows/pages.yml`](.github/workflows/pages.yml).

## Текущее состояние

- В этом репозитории нет исходников приложения.
- Workflow публикации настроен для домена `audio.goldlexx.ru`.
- Production AUDIO публикуется из проверенного commit `1dc8dc68755d1ed5759ddeaae30b4bd0d2da9154` ветки `main` основного monorepo.
- В релизе доступны все 16 аудиоинструментов на русском и английском языках.
- Проверки A1–A7 (unit, production build и browser) прошли успешно; A22 проверяет 34 RU/EN маршрута, 4 ширины, темы, WCAG и единую доступную кнопку загрузки в Chromium.
- Публикация привязана к точному SHA исходного monorepo; этот репозиторий хранит только конфигурацию deployment.

## Состав опубликованной версии

**16 активных инструментов:**
- Конвертация аудио.
- Сжатие аудио.
- Извлечение аудио из видео.
- Обрезка аудио.
- Создание рингтонов.
- Разделение аудиофайлов.
- Удаление тишины.
- Шумоподавление RNNoise.
- Эквалайзер.
- Изменение тональности.
- Реверс аудио.
- Диктофон.
- Метаданные и обложки MP3.
- Объединение аудиофайлов.
- Изменение громкости.
- Изменение скорости воспроизведения.

В sitemap — **34 URL**: 17 маршрутов (каталог и 16 инструментов), каждый представлен на русском и английском языках.

## Важные ограничения

- Не размещайте исходники аудиоинструментов в этом репозитории.
- Изменения логики, интерфейса и тестов выполняйте в основном monorepo.
- Для production-публикации используйте только проверенный commit SHA.
- Не меняйте домен и base path без проверки GitHub Pages и DNS.
- Не публикуйте непроверенные commits. Текущий production-релиз собран из точного SHA после успешных проверок; открытый PR сам по себе не означает, что его изменения вошли в `main`.

## Связанные материалы

- [Основной исходный код](https://github.com/goldlexx/goldlexx-tools).
- [Опубликованный исходный commit](https://github.com/goldlexx/goldlexx-tools/commit/1dc8dc68755d1ed5759ddeaae30b4bd0d2da9154).
- [PR A22.2: каталог AUDIO и CI](https://github.com/goldlexx/goldlexx-tools/pull/37).
- [Архитектура репозиториев и направлений](https://github.com/goldlexx/goldlexx-tools/blob/main/REPOSITORY_STRUCTURE.md).

