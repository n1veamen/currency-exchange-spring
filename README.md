# Currency Exchange

REST-сервис для управления валютами, курсами обмена и расчёта конвертации.
Проект выполнен в рамках учебного курса Java Backend Learning Course Сергея Жукова.

> В репозитории находится реализация Currency Exchange, а указанная в исходной формулировке ссылка ведёт на другой учебный проект — «Табло теннисного матча». README ниже описывает именно код этого репозитория.

## Возможности

- просмотр списка валют и одной валюты по коду;
- добавление валюты;
- просмотр списка курсов и курса по паре кодов;
- добавление и изменение курса обмена;
- конвертация суммы с использованием прямого, обратного или кросс-курса через указанную базовую валюту;
- обработка ошибок через единый JSON-ответ;
- логирование запросов и операций приложения.

## Технологии

- Java 21;
- Spring Boot 4;
- Spring Web MVC;
- Spring Data JPA;
- Bean Validation;
- H2 Database;
- Maven;
- Lombok;
- MapStruct;
- AOP / Spring AOP.

## Требования

- JDK 21;
- Maven (можно использовать входящий Maven Wrapper).

## Запуск

Из корня проекта:

```bash
./mvnw spring-boot:run
```

Для Windows:

```powershell
.\mvnw.cmd spring-boot:run
```

Приложение запускается на порту `8080` по умолчанию:

```text
http://localhost:8080
```

H2-консоль доступна по адресу:

```text
http://localhost:8080/h2-console
```

Параметры подключения к встроенной базе берутся из `src/main/resources/application.properties`:

```text
JDBC URL: jdbc:h2:mem:testdb
User: sa
Password:
```

При перезапуске приложения данные в H2 in-memory базе очищаются.

## API

### Валюты

| Метод | Путь | Описание |
|---|---|---|
| `GET` | `/currencies` | Список валют |
| `GET` | `/currencies/{code}` | Валюта по трёхбуквенному коду |
| `POST` | `/currencies` | Добавить валюту |

Пример создания валюты:

```json
POST /currencies
Content-Type: application/json

{
  "code": "USD",
  "fullName": "United States Dollar",
  "sign": "$"
}
```

Код должен состоять ровно из трёх заглавных латинских букв.

### Курсы обмена

| Метод | Путь | Описание |
|---|---|---|
| `GET` | `/exchange-rates` | Список курсов |
| `GET` | `/exchange-rates/{codePair}` | Курс по паре вида `USDRUB` |
| `POST` | `/exchange-rates` | Добавить курс |
| `PATCH` | `/exchange-rates/{codePair}` | Изменить курс |

Пример создания курса:

```json
POST /exchange-rates
Content-Type: application/json

{
  "baseCurrencyCode": "USD",
  "targetCurrencyCode": "EUR",
  "rate": 0.92
}
```

Пример изменения курса:

```json
PATCH /exchange-rates/USDEUR
Content-Type: application/json

{
  "rate": 0.93
}
```

### Конвертация

```text
GET /exchange?baseCode=USD&targetCode=EUR&bridgeCode=RUB&amount=100
```

Параметры:

- `baseCode` — исходная валюта;
- `targetCode` — целевая валюта;
- `bridgeCode` — базовая валюта для расчёта кросс-курса;
- `amount` — положительная сумма.

Сервис сначала ищет прямой или обратный курс для пары исходной и целевой валют.
Если его нет, пытается рассчитать кросс-курс через `bridgeCode`.

Пример ответа:

```json
{
  "baseCurrency": {
    "id": 1,
    "code": "USD",
    "fullName": "United States Dollar",
    "sign": "$"
  },
  "targetCurrency": {
    "id": 2,
    "code": "EUR",
    "fullName": "Euro",
    "sign": "€"
  },
  "rate": 0.92,
  "amount": 100,
  "convertedAmount": 92
}
```

## Формат ошибок

Ошибки API возвращаются в виде JSON-объекта:

```json
{
  "message": "Описание ошибки"
}
```

Точные HTTP-коды зависят от обработанного исключения и глобального обработчика ошибок.

## Структура проекта

```text
src/main/java/com/example/currency_exchange_spring/
├── aspect/       # сквозное логирование
├── controller/   # REST-контроллеры
├── dto/          # запросы и ответы API
├── entity/       # JPA-сущности
├── exception/    # исключения и обработка ошибок
├── mapper/       # преобразование entity и DTO
├── repository/   # репозитории Spring Data JPA
├── service/      # бизнес-логика
└── util/         # вспомогательные утилиты
```

## Тесты

Запуск тестов:

```bash
./mvnw test
```

Для Windows:

```powershell
.\mvnw.cmd test
```

## Полезные ссылки

- [Java Backend Learning Course — роадмап Сергея Жукова](https://zhukovsd.github.io/java-backend-learning-course/)
- [Указанный проект «Табло теннисного матча»](https://zhukovsd.github.io/java-backend-learning-course/projects/tennis-scoreboard/)
