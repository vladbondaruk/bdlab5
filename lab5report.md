# Звіт з лабораторної роботи №5

## Загальна інформація

- **ПІБ студента:** Бондарук Владислав Анатолійович
- **Група:** ІПЗ-31
- **Предметна область:** База даних кінотеатру (продовження лабораторної роботи 4)
- **Рівень виконання:** 1 (самооцінка: 3, «задовільно»)
- **Середовище:** PostgreSQL у Supabase, схема `cinema`, SQL Editor

## Підготовка даних

На таблицях із кількома десятками рядків оптимізатор завжди обирає послідовне сканування, тому перед аналізом базу наповнено великим обсягом тестових даних (скрипти `01_generate_customers_screenings.sql` і `02_generate_tickets.sql`). Після завантаження виконано `ANALYZE`.

| Таблиця | Кількість рядків |
|---------|------------------|
| `customers` | 100 012 |
| `screenings` | 20 014 |
| `tickets` | 200 020 |

![Генерація клієнтів і сеансів](https://github.com/user-attachments/assets/06060c58-8cf0-4c14-a690-b44e08fc7a07)

![Генерація квитків, кількість рядків](https://github.com/user-attachments/assets/679abe57-b3be-49e3-bcab-a70dbbfa4b01)

Індекси з лабораторної роботи 4 (на зовнішніх ключах `tickets.screening_id`, `tickets.customer_id`, `screenings.movie_id` та інші) залишено без змін. Нові індекси цієї роботи створено на інших стовпцях, щоб коректно порівняти результати.

## 1. Аналіз продуктивності запитів (EXPLAIN ANALYZE)

Для кожного запиту виконано `EXPLAIN (ANALYZE, BUFFERS)` до створення індексів. Кожен запит запускався двічі, для порівняння взято другий запуск (перший прогріває кеш).

### Запит 1. Продажі квитків по днях за тиждень

```sql
SELECT purchased_at::date AS day,
       COUNT(*) AS tickets_sold,
       SUM(price_paid) AS revenue
FROM tickets
WHERE purchased_at >= '2026-03-01' AND purchased_at < '2026-03-08'
GROUP BY purchased_at::date
ORDER BY day;
```

План до індексу: `Parallel Seq Scan on tickets` з фільтром за датою (частина рядків відкидається фільтром), далі `Sort`, `Partial GroupAggregate`, `Gather Merge`. **Execution Time: 19,985 мс**, Planning Time: 0,538 мс.

![Запит 1 до індексу](https://github.com/user-attachments/assets/2986d34d-3e52-4edb-9a90-2c3116581008)

### Запит 2. Пошук клієнтів за прізвищем із кількістю їхніх квитків

```sql
SELECT c.customer_id, c.first_name, c.last_name, COUNT(t.ticket_id) AS tickets
FROM customers c
LEFT JOIN tickets t ON t.customer_id = c.customer_id
WHERE c.last_name = 'Прізвище777'
GROUP BY c.customer_id, c.first_name, c.last_name;
```

План до індексу: `Seq Scan on customers` (фільтром відкинуто 100 002 рядки), далі `Nested Loop` з `Index Scan using idx_tickets_customer_id`. **Execution Time: 775,661 мс**, Planning Time: 10,537 мс.

![Запит 2 до індексу](https://github.com/user-attachments/assets/46c359bb-cc8b-4f52-9eaa-2b88d24888e1)

### Запит 3. 20 найдорожчих квитків із клієнтом і фільмом

```sql
SELECT t.ticket_id, t.price_paid, c.last_name, m.title
FROM tickets t
INNER JOIN customers c ON c.customer_id = t.customer_id
INNER JOIN screenings s ON s.screening_id = t.screening_id
INNER JOIN movies m ON m.movie_id = s.movie_id
ORDER BY t.price_paid DESC
LIMIT 20;
```

План до індексу: `Parallel Seq Scan on tickets` по всій таблиці, три `Hash Join` для всіх ~200 тисяч рядків і лише потім `top-N heapsort` для вибору 20 рядків. **Execution Time: 523,122 мс**, Planning Time: 14,656 мс.

![Запит 3 до індексу, початок плану](https://github.com/user-attachments/assets/e0132cd0-b3c0-4e72-8afa-dedf32a5d4f2)

![Запит 3 до індексу, кінець плану](https://github.com/user-attachments/assets/d557310b-98b3-4e9b-8b08-9ebf935fcc2a)

## 2. Індекси

Скрипт `06_create_indexes.sql`:

```sql
SET search_path TO cinema;

CREATE INDEX idx_tickets_purchased_at ON tickets(purchased_at);
CREATE INDEX idx_customers_last_name ON customers(last_name);
CREATE INDEX idx_tickets_price_paid ON tickets(price_paid DESC);

ANALYZE tickets;
ANALYZE customers;

SELECT indexname, indexdef
FROM pg_indexes
WHERE schemaname = 'cinema'
  AND indexname IN ('idx_tickets_purchased_at', 'idx_customers_last_name', 'idx_tickets_price_paid')
ORDER BY indexname;
```

![Створення індексів](https://github.com/user-attachments/assets/f67ce366-999d-4102-8051-02ae74d6ad44)

| Індекс | Запит | Обґрунтування |
|--------|-------|---------------|
| `idx_tickets_purchased_at` на `tickets(purchased_at)` | 1 | стовпець у умові `WHERE` по діапазону дат; B-tree добре підходить для діапазонів |
| `idx_customers_last_name` на `customers(last_name)` | 2 | пошук за точним збігом прізвища, висока вибірковість (≈10 рядків із 100 тисяч) |
| `idx_tickets_price_paid` на `tickets(price_paid DESC)` | 3 | відповідає `ORDER BY price_paid DESC LIMIT 20`: оптимізатор читає лише 20 перших записів індексу замість сортування 200 тисяч рядків |

### Результати після створення індексів

**Запит 1.** План змінився на `Bitmap Index Scan on idx_tickets_purchased_at` + `Bitmap Heap Scan on tickets`. Execution Time: **33,534 мс**.

![Запит 1 після індексу](https://github.com/user-attachments/assets/c6eb8b11-08ea-4e44-9d61-eba26a2dcd32)

**Запит 2.** План змінився на `Index Scan using idx_customers_last_name on customers`. Execution Time: **10,158 мс**.

![Запит 2 після індексу](https://github.com/user-attachments/assets/43433609-49c1-46e4-af7e-d85de358cc64)

**Запит 3.** План змінився на `Index Scan using idx_tickets_price_paid on tickets`: оптимізатор читає з індексу лише потрібні рядки й для кожного з 20 знаходить клієнта, сеанс і фільм через індекси первинних ключів (`Nested Loop` з `Memoize`). Execution Time: **55,056 мс**.

![Запит 3 після індексу](https://github.com/user-attachments/assets/2d1164c4-b57b-44bc-86e6-731323a93a23)

### Порівняння

| Запит | Тип сканування до → після | Час до, мс | Час після, мс | Зміна |
|-------|---------------------------|-----------:|--------------:|-------|
| 1. Продажі за тиждень | Parallel Seq Scan → Bitmap Index Scan | 19,985 | 33,534 | на 67,8% повільніше |
| 2. Пошук за прізвищем | Seq Scan → Index Scan | 775,661 | 10,158 | на 98,7% швидше (у ≈76 разів) |
| 3. Топ-20 квитків | Parallel Seq Scan → Index Scan | 523,122 | 55,056 | на 89,5% швидше (у ≈9,5 разів) |

Відсоток покращення обчислено як `(до − після) / до × 100%`.

**Пояснення результатів.** Для запитів 2 і 3 індекси дали різке прискорення, бо запит обирає дуже малу частину рядків (10 із 100 тисяч або 20 із 200 тисяч), і індекс дозволяє не читати решту таблиці. Для запиту 1 індекс використовується, але виграшу немає: вибірка за тиждень охоплює приблизно 2% таблиці (понад 4 тисячі рядків), які розкидані по багатьох сторінках, а послідовне паралельне сканування 200 тисяч рядків і так займає лише близько 20 мс. У плані «після» видно читання сторінок із диска (`read=14`), тобто запуск частково «холодний», і це збільшило час. Висновок: індекс на стовпці з низькою вибірковістю умови не завжди прискорює запит, і його користь слід перевіряти через `EXPLAIN ANALYZE`, а не припускати.

## 3. Представлення

### Представлення 1. Розклад сеансів

```sql
SET search_path TO cinema;

CREATE VIEW v_schedule AS
SELECT s.screening_id,
       m.title,
       m.age_rating,
       h.name AS hall,
       h.hall_type,
       s.start_time,
       s.ticket_price
FROM screenings s
INNER JOIN movies m ON s.movie_id = m.movie_id
INNER JOIN halls h ON s.hall_id = h.hall_id;

SELECT * FROM v_schedule ORDER BY start_time LIMIT 10;
```

![Представлення v_schedule](https://github.com/user-attachments/assets/cedb7d49-18a4-46b4-82ac-cc33a20fdaee)

### Представлення 2. Виручка за фільмами

```sql
SET search_path TO cinema;

CREATE VIEW v_movie_revenue AS
SELECT m.movie_id,
       m.title,
       COUNT(DISTINCT s.screening_id) AS screenings_count,
       COUNT(t.ticket_id) AS tickets_sold,
       COALESCE(SUM(t.price_paid), 0) AS revenue
FROM movies m
LEFT JOIN screenings s ON s.movie_id = m.movie_id
LEFT JOIN tickets t ON t.screening_id = s.screening_id
GROUP BY m.movie_id, m.title;

SELECT * FROM v_movie_revenue ORDER BY revenue DESC LIMIT 10;
```

![Представлення v_movie_revenue](https://github.com/user-attachments/assets/a648f01b-9906-4e09-bbd1-bbefefbb424d)

Перше представлення об'єднує три таблиці в зручний розклад, друге містить агрегацію (кількість сеансів, проданих квитків і виручка) і приховує складний запит із двома `LEFT JOIN`. Запит до такого представлення зводиться до простого `SELECT`.

## 4. Тригер логування

Створено таблицю `audit_log` і тригер, який записує кожну вставку та оновлення в таблиці `movies`: назву таблиці, тип операції, ідентифікатор запису, старі й нові значення у форматі JSONB, користувача й час.

```sql
SET search_path TO cinema;

CREATE TABLE audit_log (
    log_id SERIAL PRIMARY KEY,
    table_name VARCHAR(50) NOT NULL,
    operation VARCHAR(10) NOT NULL,
    record_id INTEGER,
    old_values JSONB,
    new_values JSONB,
    changed_by VARCHAR(100),
    changed_at TIMESTAMP DEFAULT NOW()
);

CREATE OR REPLACE FUNCTION log_movie_changes()
RETURNS TRIGGER AS $$
BEGIN
    IF TG_OP = 'INSERT' THEN
        INSERT INTO audit_log (table_name, operation, record_id, new_values, changed_by)
        VALUES (TG_TABLE_NAME, TG_OP, NEW.movie_id, to_jsonb(NEW), current_user);
    ELSIF TG_OP = 'UPDATE' THEN
        INSERT INTO audit_log (table_name, operation, record_id, old_values, new_values, changed_by)
        VALUES (TG_TABLE_NAME, TG_OP, NEW.movie_id, to_jsonb(OLD), to_jsonb(NEW), current_user);
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_movies_audit
AFTER INSERT OR UPDATE ON movies
FOR EACH ROW
EXECUTE FUNCTION log_movie_changes();

-- Перевірка тригера
INSERT INTO movies (title, release_year, duration_min, age_rating, country)
VALUES ('Тест тригера', 2025, 90, '12+', 'Україна');

UPDATE movies SET duration_min = 95 WHERE title = 'Тест тригера';

SELECT log_id, table_name, operation, record_id, changed_by,
       old_values->>'duration_min' AS old_duration,
       new_values->>'duration_min' AS new_duration,
       changed_at
FROM audit_log
ORDER BY log_id;
```

Після створення тригера виконано тестову вставку фільму «Тест тригера» та оновлення його тривалості з 90 до 95 хвилин. У журналі з'явилися два записи: `INSERT` (для нього старе значення порожнє) і `UPDATE` (старе значення 90, нове 95), користувач `postgres`. Однакова часова мітка в обох записів пояснюється тим, що `NOW()` повертає час початку транзакції, а всі команди скрипту виконано в одній транзакції.

![Перевірка тригера](https://github.com/user-attachments/assets/f4a4e308-537c-4892-99c9-8a1802350091)

## 5. Користувач з обмеженими правами

Створено користувача `report_viewer`, який може лише читати довідкові таблиці та два представлення. Доступу до таблиць `customers`, `tickets` та `audit_log` він не має.

```sql
CREATE USER report_viewer WITH PASSWORD 'Viewer2026Lab5';
GRANT report_viewer TO postgres;

GRANT CONNECT ON DATABASE postgres TO report_viewer;
GRANT USAGE ON SCHEMA cinema TO report_viewer;

-- Довідкові таблиці: лише читання
GRANT SELECT ON cinema.movies, cinema.genres, cinema.movie_genres,
                cinema.halls, cinema.screenings TO report_viewer;

-- Представлення: читання (клієнти, квитки та журнал аудиту недоступні)
GRANT SELECT ON cinema.v_schedule, cinema.v_movie_revenue TO report_viewer;

SELECT table_name, privilege_type
FROM information_schema.role_table_grants
WHERE grantee = 'report_viewer' AND table_schema = 'cinema'
ORDER BY table_name;
```

![Створення користувача і список прав](https://github.com/user-attachments/assets/1fb6c08d-3368-474d-92c0-32ac6a18a2f8)

### Документація прав доступу

| Об'єкт | `report_viewer` | `postgres` (власник) |
|--------|-----------------|----------------------|
| База даних `postgres` | CONNECT | повний доступ |
| Схема `cinema` | USAGE | повний доступ |
| `movies`, `genres`, `movie_genres`, `halls`, `screenings` | SELECT | повний доступ |
| `v_schedule`, `v_movie_revenue` | SELECT | повний доступ |
| `customers`, `tickets`, `audit_log` | немає доступу | повний доступ |
| INSERT, UPDATE, DELETE на будь-яку таблицю | заборонено | дозволено |

Представлення виконуються з правами власника, тому `report_viewer` бачить агреговану виручку з `v_movie_revenue`, не маючи доступу до самої таблиці `tickets` (персональні дані клієнтів та окремі квитки залишаються прихованими).

### Перевірка прав

Тестування виконано в SQL Editor перемиканням ролі командою `SET ROLE report_viewer` (окреме підключення під цим користувачем не створювалося).

**Читання представлення (дозволено):**

```sql
RESET ROLE;
SET ROLE report_viewer;

SELECT title, tickets_sold, revenue
FROM cinema.v_movie_revenue
ORDER BY revenue DESC
LIMIT 5;
```

![Читання представлення під report_viewer](https://github.com/user-attachments/assets/33a37c70-2e6b-4fe9-bf76-7e72de7dc3c5)

**Читання таблиці клієнтів (заборонено):**

```sql
RESET ROLE;
SET ROLE report_viewer;

SELECT * FROM cinema.customers LIMIT 5;
```

![Заборонене читання customers](https://github.com/user-attachments/assets/ce0f40ea-e9af-45c7-afb2-cfd4ead62275)

**Запис у таблицю (заборонено):**

```sql
RESET ROLE;
SET ROLE report_viewer;

INSERT INTO cinema.movies (title, release_year, duration_min)
VALUES ('Хакерський фільм', 2025, 90);
```

![Заборонений запис у movies](https://github.com/user-attachments/assets/bcc6aa53-4dc6-477e-a3df-68280ccf3d3a)

## Висновки та рекомендації

1. Виконано аналіз продуктивності трьох запитів за допомогою `EXPLAIN (ANALYZE, BUFFERS)` на таблицях зі 100–200 тисячами рядків. До створення індексів усі три запити використовували послідовне сканування.
2. Створено три індекси. Для запитів 2 та 3 час виконання зменшився на 98,7% (з 775,7 до 10,2 мс) і 89,5% (з 523,1 до 55,1 мс) відповідно. Для запиту 1 індекс використовується, але приросту продуктивності не дав (33,5 мс проти 20,0 мс), бо діапазон дат охоплює приблизно 2% таблиці, а паралельне послідовне сканування і так швидке. Це показує, що ефективність індексу залежить від вибірковості умови.
3. Створено два представлення (розклад сеансів і виручка за фільмами), що спрощують складні запити та обмежують доступ до вихідних таблиць.
4. Реалізовано тригер, який автоматично логує вставку й оновлення таблиці `movies` у `audit_log` разом зі старими та новими значеннями й користувачем.
5. Створено користувача `report_viewer` із мінімально потрібними правами. Перевірка показала, що читання представлення дозволене, а читання таблиці клієнтів і запис у таблицю відхиляються помилкою `permission denied`.

Рекомендації:

- створювати індекси лише для запитів із високовибірковими умовами та перевіряти їх ефективність через `EXPLAIN ANALYZE`, а не покладатися на припущення;
- пам'ятати, що кожен індекс уповільнює `INSERT`, `UPDATE` і `DELETE` та займає місце, тому надлишкові індекси варто видаляти;
- для запитів по вузьких діапазонах дат (один день) індекс на `purchased_at` буде ефективнішим, а для часто повторюваних вибірок можна розглянути частковий індекс;
- видавати користувачам мінімально потрібні права й надавати доступ до агрегованих даних через представлення.

Труднощі: перший вимір запиту 1 після створення індексу показав аномально великий час через «холодний» кеш, тому всі запити виконувалися двічі, а для порівняння брався другий запуск; також довелося видаляти й створювати індекси заново, щоб отримати коректні виміри «до».
