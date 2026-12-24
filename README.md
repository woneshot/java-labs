# Java Labs

**EN.** A collection of Java coursework: five laboratory assignments and a multi-module Bug Tracker course project using Java 21, Maven, JavaFX, Hibernate, MySQL and Log4j.

**RU.** Учебные и курсовые работы на Java: пять лабораторных и многомодульный проект Bug Tracker с клиент-серверной архитектурой.

## Состав репозитория

| Каталог | Содержание |
| --- | --- |
| `Lab1` | работа с массивами, Maven и Log4j |
| `Lab2` | объектная модель фермы, наследование и сервисный слой |
| `Lab3` | интерфейсы, перечисления и журнал вакцинации |
| `Lab4` | отдельные задачи по ООП и расширенная модель фермы |
| `Lab5` | клиент и сервер с Maven-сборкой |
| `курсовой проект (5-6-7 лаба)` | Bug Tracker: модули `common`, `server` и `client` |

## Технологии

**Java 21 · Maven · JavaFX · Hibernate · MySQL · Gson · Lombok · Log4j**

## Запуск

Каждый каталог открывается как отдельный проект в IDE. Для модулей с `pom.xml` используется Maven:

```bash
cd Lab1
mvn compile
```

Курсовой проект требует **Java 21**, **Maven** и настроенный сервер **MySQL**. Параметры подключения находятся в конфигурации модуля `server`.
