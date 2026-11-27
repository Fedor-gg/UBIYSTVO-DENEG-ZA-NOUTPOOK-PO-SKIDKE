v_price — прайс-лист инструментов (название, цена за день).
v_open — невозвращённые выдачи (фильтр по условию return_date IS NULL).
v_rentals_full — карточка выдачи с именами клиента и инструмента (соединение трёх таблиц).
v_client_deposits — сводка по клиентам: количество выдач и общая сумма залогов (агрегат с GROUP BY).
v_open_full — открытые выдачи сразу с именами (вид поверх вида v_rentals_full).

Уточняющие запросы поверх видов:

Дорогой прайс: SELECT * FROM v_price WHERE price_per_day > 200;
Открытые выдачи по сумме залога: SELECT * FROM v_open ORDER BY deposit DESC;
Активные клиенты: SELECT * FROM v_client_deposits WHERE rentals_cnt > 1;

Изменение вида (SQLite): Родной способ изменения — удалить и создать заново. Проверка:

sql
Копировать
DROP VIEW IF EXISTS v_price;
CREATE VIEW v_price AS SELECT name, price_per_day, category FROM tools;
SELECT * FROM v_price;

Попытки использовать ALTER VIEW или CREATE OR REPLACE VIEW вызывают ошибку синтаксиса near "VIEW" / near "OR".

Удаление вспомогательного вида:

sql
Копировать
DROP VIEW IF EXISTS v_open_full;
-- Остальные виды остаются рабочими.
