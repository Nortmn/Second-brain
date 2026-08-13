Оператор `IN` проверяет, соответствует ли значение в колонке одному из значений из заданного списка. Иными словами, он проверяет, входит ли значение в этот список:

SELECT column_1, column_2 FROM table WHERE column_1 IN ('product_1', 'product_2', 'product_3')

---

В свою очередь оператор `BETWEEN` позволяет отобрать данные, относящиеся к некоторому интервалу. При этом границы интервала включаются:

SELECT column_1, column_2 FROM table WHERE column_2 BETWEEN 5 AND 10

---

Запрос выше равносилен следующему запросу:

SELECT column_1, column_2 FROM table WHERE column_2 >= 5 AND column_2 <= 10

[[Полезные ссылки]]