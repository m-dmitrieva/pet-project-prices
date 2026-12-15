# pet-project-prices
# Price Tracker

Сервис отслеживания цен на маркетплейсах.

**Статус:** в разработке, вертикальный срез (один товар → одна цена → одно уведомление).

## Стек

- Java, Spring Boot
- Maven
- PostgreSQL (план)
- Kafka / RabbitMQ (план, после вертикального среза)
- Thymeleaf (план)
- OpenAPI (Design-First)

## Архитектура

Проект строится по принципу **Design-First**: рукописный OpenAPI YAML — единственный источник контракта. Код — производная от контракта.

Модульная структура (целевая):
- :api-parser — интерфейс PriceFetcher, DTO,PriceSnapshot
- :lib-wb-parser — WbPriceFetcher (реализация)
- :service-parser — Spring Boot приложение


На текущем этапе — один Maven-модуль, структура будет разбита по мере роста.

## Roadmap

- [ ] Вертикальный срез: `WbPriceFetcher` получает цену товара Wildberries по артикулу
- [ ] `:api-parser` + `:lib-wb-parser` + `:service-parser`
- [ ] Kafka / RabbitMQ: событие с ценой
- [ ] Сервис-аналитик: запись в PostgreSQL
- [ ] Сервис-уведомлений: порог цены → уведомление
- [ ] Фронтенд: Thymeleaf, графики цен

## Разработка

Требования: JDK 17+, Maven (или Maven Wrapper).

```bash
./mvnw spring-boot:run

## Задачи и баги

Отслеживаются через GitHub Issues.

