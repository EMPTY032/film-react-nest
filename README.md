# Film · API бронирования билетов

[Афиша](backend/src/films/films.service.ts) · [Бронирование](backend/src/order/order.service.ts) · [Сущности](backend/src/repository/entity) · [Коллекция Postman](film.postman.json)

Учебное веб-приложение для кинотеатра. Зритель выбирает фильм, сеанс и места в зале. Сервер возвращает расписание и проверяет, свободны ли выбранные места.

**Моя часть** — сервер на NestJS и TypeScript. Перенёс хранение фильмов и расписания на PostgreSQL, описал связь между фильмом и сеансами в TypeORM и реализовал проверку мест при оформлении заказа. Ниже описан запуск API независимо от клиента React.

Связь фильма с сеансами позволяет получить расписание вместе с данными фильма. Занятые места хранятся у сеанса, поэтому один и тот же ряд и место могут быть доступны на другом показе.

## Запуск API

Для локальной разработки подойдут Node.js 22, npm, Git и Docker с Compose. Нужны свободные порты 5432 и 3000. Команды рассчитаны на Bash или Zsh и новую локальную базу.

### 1. Поднять PostgreSQL 15

```bash
git clone https://github.com/EMPTY032/film-react-nest.git
cd film-react-nest
docker compose up -d db
docker compose exec -T db pg_isready -U exampleuser -d exampledb
```

Дождитесь сообщения `accepting connections`. При необходимости повторите последнюю команду.

### 2. Загрузить данные

Из корня проекта **один раз на пустой базе** выполните следующие команды до запуска NestJS. Если база уже заполнена, пропустите этот шаг.

```bash
docker compose exec -T db psql -v ON_ERROR_STOP=1 -U exampleuser -d exampledb < backend/test/prac.init.sql &&
docker compose exec -T db psql -v ON_ERROR_STOP=1 -U exampleuser -d exampledb < backend/test/prac.films.sql &&
docker compose exec -T db psql -v ON_ERROR_STOP=1 -U exampleuser -d exampledb < backend/test/prac.shedules.sql
```

Сначала создаются таблицы, затем загружаются фильмы и связанные с ними сеансы. Написание `prac.shedules.sql` совпадает с именем файла в репозитории.

### 3. Настроить сервер

Создайте `backend/.env`. Эти значения подходят только для локального [Docker Compose](docker-compose.yml).

```dotenv
DATABASE_DRIVER=postgres
DATABASE_USERNAME=exampleuser
DATABASE_PASSWORD=examplepass
DATABASE_NAME=exampledb
DATABASE_PORT=5432
```

```bash
cd backend
npm ci
npm run start:dev
```

В [конфигурации TypeORM](backend/src/app.module.ts) включена синхронизация схемы. Для экспериментов используйте отдельную учебную базу.

## Проверка

Из второго терминала запросите афишу и расписание фильма из тестовой базы.

```bash
curl -i http://localhost:3000/api/afisha/films
curl -i http://localhost:3000/api/afisha/films/0e33c7f6-27a7-4aa0-8e61-65d7e5effecf/shedule
```

Путь `shedule` соответствует [текущему контроллеру](backend/src/films/films.controller.ts). В расписании найдите сеанс и список занятых мест `taken`.

Для проверки записи **только в локальной тестовой базе** отправьте массив билетов. Пример использует сеанс из начальных данных.

```bash
curl -i -X POST http://localhost:3000/api/afisha/order \
  -H 'Content-Type: application/json' \
  -d '[{"film":"0e33c7f6-27a7-4aa0-8e61-65d7e5effecf","session":"f2e429b0-685d-41f8-a8cd-1d8cb63b99ce","row":1,"seat":1,"price":350}]'
```

Если место свободно, ожидается `{"success":true}`. Повторный последовательный запрос на то же место должен вернуть `409 Conflict`. Запрос изменяет данные.

## Ограничения и дальнейшая работа

Сейчас сервис сохраняет билеты по очереди. Если второй билет в заказе отклонён, первый может остаться в базе. Следующий шаг — сохранять заказ в одной транзакции и проверять, что при ошибке ни одно место не занято.

Для одновременных запросов нужна отдельная проверка. Два клиента могут прочитать один и тот же список свободных мест. Вариант решения — хранить брони отдельно с уникальным ограничением по сеансу, ряду и месту и проверить результат двумя параллельными запросами.
