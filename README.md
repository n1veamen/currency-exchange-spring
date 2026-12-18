# Currency Exchange

REST-сервис для управления валютами и курсами обмена, а также расчёта конвертации. Проект реализован на Spring Boot в рамках учебного курса Java Backend Learning Course Сергея Жукова.

Приложение содержит REST API и встроенный веб-интерфейс для работы с валютами, курсами и конвертацией.

## Возможности

- просмотр и добавление валют;
- просмотр, добавление и изменение курсов обмена;
- конвертация суммы по прямому, обратному или кросс-курсу;
- встроенная веб-страница для работы с API;
- единый формат ответов об ошибках;
- логирование запросов и операций приложения;
- запуск в Docker-контейнере.

## Технологии

- Java 21
- Spring Boot 4
- Spring Web MVC
- Spring Data JPA
- PostgreSQL
- Bean Validation
- Maven
- Lombok
- MapStruct
- Docker

## Требования

- JDK 21;
- Maven или Maven Wrapper;
- PostgreSQL;
- Docker (необязательно, для контейнерного запуска).

## Конфигурация базы данных

Настройки подключения находятся в `src/main/resources/application.properties`.

По умолчанию приложение использует:

```text
URL: jdbc:postgresql://localhost:5432/myshop
Пользователь: postgres
Пароль: secret
Порт сервера: 8080
```

Их можно переопределить переменными окружения:

| Переменная | Назначение |
|---|---|
| `DB_URL` | JDBC URL PostgreSQL |
| `DB_USERNAME` | имя пользователя БД |
| `DB_PASSWORD` | пароль БД |
| `PORT` | порт приложения |

Перед запуском создайте базу данных `myshop` (или укажите другую через `DB_URL`).

Пример запуска PostgreSQL через Docker:

```bash
docker run --name currency-postgres \
  -e POSTGRES_DB=myshop \
  -e POSTGRES_PASSWORD=secret \
  -p 5432:5432 \
  -d postgres
```

## Локальный запуск

Linux/macOS:

```bash
./mvnw spring-boot:run
```

Windows:

```powershell
.\mvnw.cmd spring-boot:run
```

После запуска приложение доступно по адресу:

```text
http://localhost:8080
```

Корневой URL открывает встроенный веб-интерфейс из `src/main/resources/static`.

## Запуск через Docker

Dockerfile собирает приложение в multi-stage образе:

```bash
docker build -t currency-exchange-spring .
docker run --rm -p 8080:8080 \
  -e DB_URL='jdbc:postgresql://host.docker.internal:5432/myshop' \
  -e DB_USERNAME=postgres \
  -e DB_PASSWORD=secret \
  currency-exchange-spring
```

Для Linux вместо `host.docker.internal` может потребоваться адрес хоста в Docker-сети или отдельный контейнер PostgreSQL в общей Docker-сети.

## API

### Валюты

| Метод | Путь | Описание |
|---|---|---|
| `GET` | `/currencies` | Список валют |
| `GET` | `/currencies/{code}` | Валюта по трёхбуквенному коду |
| `POST` | `/currencies` | Добавить валюту |

Пример создания:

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

Пример изменения:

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

- `baseCode` — исходная валюта;
- `targetCode` — целевая валюта;
- `bridgeCode` — валюта для расчёта кросс-курса;
- `amount` — положительная сумма.

Сервис сначала ищет прямой или обратный курс для пары исходной и целевой валют. Если его нет, рассчитывает кросс-курс через указанную базовую валюту.

## Формат ошибок

Ошибки API возвращаются в виде JSON-объекта:

```json
{
  "message": "Описание ошибки"
}
```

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

src/main/resources/static/
└── встроенный веб-интерфейс (HTML/CSS/JavaScript)
```

## Тесты

Linux/macOS:

```bash
./mvnw test
```

Windows:

```powershell
.\mvnw.cmd test
```

## Полезные ссылки

- [Java Backend Learning Course — роадмап Сергея Жукова](https://zhukovsd.github.io/java-backend-learning-course/)
- [Проект «Обмен валют» из курса](https://zhukovsd.github.io/java-backend-learning-course/projects/currency-exchange/)
