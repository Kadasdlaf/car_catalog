# Car Catalog

Учебный проект по SQL и Git.

## Аналитические запросы

В файле `sql/queries.sql` реализованы следующие запросы:

1. Топ-3 самых дорогих автомобилей  
2. Средняя цена автомобилей по марке  
3. Автомобили новее 2020 года и дешевле 2 млн  
4. Количество автомобилей по цветам  
5. Классификация автомобилей (новый / старый)

## Запуск с Docker

1. Выполни:

```bash
docker compose up -d

SELECT color, AVG(price) FROM cars GROUP BY color;

color  |         avg
--------+----------------------
 Red    |  850000.000000000000
 Black  | 3933333.333333333333
 Silver | 1400000.000000000000
 Blue   | 2100000.000000000000
 White  |  933333.333333333333
(5 rows)

SELECT brand, COUNT(*) FROM cars GROUP BY brand;

   brand    | count 
------------+-------
 Ford       |     1
 Audi       |     1
 Mercedes   |     1
 Lada       |     1
 Kia        |     1
 Toyota     |     1
 Nissan     |     1
 Hyundai    |     1
 BMW        |     1
 Volkswagen |     1
(10 rows)