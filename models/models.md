# Модели данных для проекта "Служба доставки еды"

## Исходные таблицы
- **customers** (customer_id, name, city)
- **restaurants** (restaurant_id, name, city)
- **orders** (order_id, customer_id, restaurant_id, price, date)

---

## 1. Star Schema (схема "Звезда")

**Таблица фактов:**
- `fact_orders` (order_id, customer_id, restaurant_id, price, date)

**Таблицы измерений:**
- `dim_customer` (customer_id, name, city)
- `dim_restaurant` (restaurant_id, name, city)
- `dim_date` (date_id, date, year, month, day)

*Пояснение:* Центральная таблица фактов содержит ключи измерений и числовой показатель (price). Измерения денормализованы для быстрых аналитических запросов.

---

## 2. Snowflake Schema (схема "Снежинка")

**Таблица фактов:**
- `fact_orders` (order_id, customer_id, restaurant_id, price, date_id)

**Нормализованные измерения:**
- `dim_customer` (customer_id, name, city_id)
- `dim_city` (city_id, city_name, region, country)
- `dim_restaurant` (restaurant_id, name, city_id)
- `dim_date` (date_id, date, year, month, day)

*Пояснение:* Измерения дополнительно нормализованы (город вынесен в отдельную таблицу), что уменьшает избыточность данных.

---

## 3. Data Vault (хранилище данных)

**Hub (ядра бизнес-ключей):**
- `hub_customer` (customer_hash, customer_id, load_date)
- `hub_restaurant` (restaurant_hash, restaurant_id, load_date)
- `hub_order` (order_hash, order_id, load_date)

**Link (связи):**
- `link_order` (order_hash, customer_hash, restaurant_hash, load_date)

**Satellite (описательные атрибуты):**
- `sat_customer` (customer_hash, load_date, name, city)
- `sat_restaurant` (customer_hash, load_date, name, city)
- `sat_order` (order_hash, load_date, price, date)