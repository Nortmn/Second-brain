Для получения обратного результата в сочетании с операторами [[IN]] и [[BETWEEN]] можно использовать оператор `NOT`:

SELECT column_1, column_2 FROM table WHERE column_1 NOT IN ('product_1', 'product_2', 'product_3') SELECT column_1, column_2 FROM table WHERE column_2 NOT BETWEEN 5 AND 10