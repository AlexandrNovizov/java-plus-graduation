# Explore with me

Приложение для работы с мероприятиями. Можно создавать подборки, оставлять комментарии и запросы на участие. Есть возможность получать персонализированные рекомендации на основе предпочтений пользователя.

## Используемые технологии

* Java 21
* Spring Boot 3.3.2
* Maven 3.9.9
* PostgreSQL 16.1
* Apache Kafka

## Архитектура приложения

Приложение содержит 3 модуля:

* [core](/core) - Основная часть приложения. Здесь вся работа с мероприятиями, подборками и т.д.
* [stat](/stat) - Модуль расчета персонализированных рекомендаций.
* [infra](/infra) - Инфраструктурные компоненты (config, discovery, gateway сервисы)

## Сборка приложения

Для сборки jar файлов выполните команду `mvn clean package`

## Запуск приложения

Приложение использует Docker для запуска его частей в отдельных контейнерах.

Приложение запускается командой: `docker compose up -d`

В [docker-compose](/docker-compose.yml) прописано открытие следующих портов:

* 8761 - discovery
* 8888 - config
* 9091 - user-service
* 9089 - request-service
* 9093 - event-service
* 9094 - compilation-service
* 9095 - comment-service
* 9096 - category-service
* 8080 - gateway
* 9092, 9101 - kafka
* 9098 - collector (gRPC)
* 9099 - aggregator (gRPC)
* 9100 - analyzer (gRPC)
* 7542 - postgres
