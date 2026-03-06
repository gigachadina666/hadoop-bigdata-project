# Big Data Project: Delivery Service

## Описание проекта
В рамках учебного задания был развернут локальный экземпляр HDFS (Hadoop 3.2.4) на ПК, придумана база данных для службы доставки еды, загружены тестовые данные и разработаны три модели данных: звезда, снежинка и Data Vault.

## Используемые технологии
- Hadoop 3.2.4 (HDFS)
- Java 1.8
- Windows 10/11

## Структура репозитория
- `data/` – исходные CSV-файлы (customers, restaurants, orders)
- `models/` – описание трёх моделей данных
- `screenshots/` – скриншоты работающего Hadoop

## Запуск HDFS и загрузка данных
1. Форматирование NameNode: `hdfs namenode -format`
2. Запуск HDFS: `start-dfs.cmd` (открываются окна NameNode, DataNode, SecondaryNameNode)
3. Создание папки в HDFS: `hdfs dfs -mkdir /bigdata`
4. Загрузка файлов
5. Проверка: `hdfs dfs -ls /bigdata`

## Модели данных
Подробное описание находится в файле [models/models.md](models/models.md). Кратко:
- **Star Schema** – одна таблица фактов и денормализованные измерения.
- **Snowflake Schema** – нормализованные измерения (город вынесен в отдельную таблицу).
- **Data Vault** – гибкая модель с HUB, LINK и SATELLITE таблицами.

## Скриншоты
### Работающий Hadoop (NameNode, DataNode)
![NameNode](screenshots/namenode.png)
![DataNode](screenshots/datenode.png)

### Содержимое HDFS после загрузки
![hdfs dfs -ls /bigdata](screenshots/hdfs_ls_bigdata.png)

### Отчёт DataNode
![hdfs dfsadmin -report](screenshots/dfsadmin_report.png)

## Выводы
- Локальный экземпляр HDFS успешно запущен.
- Данные загружены и доступны для дальнейшей обработки.
- Разработаны три модели данных, соответствующие разным подходам к организации хранилищ.

## Ссылки
- [Hadoop официальный сайт](https://hadoop.apache.org/)