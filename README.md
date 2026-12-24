<div align="center">
  <h1>Java Labs &amp; Coursework</h1>
  <p><strong>Java OOP labs, client-server applications and a bug-tracker course project</strong><br/>
  <em>Лабораторные по Java, клиент-серверные приложения и курсовой проект bug-трекера</em></p>
  <p>
    <img src="https://img.shields.io/badge/Java-OOP-ED8B00?logo=openjdk&logoColor=white" alt="Java OOP">
    <img src="https://img.shields.io/badge/Build-Maven-C71A36?logo=apachemaven&logoColor=white" alt="Maven">
    <img src="https://img.shields.io/badge/UI-JavaFX-4A90E2" alt="JavaFX">
    <img src="https://img.shields.io/badge/Backend-Hibernate-59666C" alt="Hibernate">
  </p>
</div>

## Overview · Обзор

A collection of university Java assignments: object-oriented modelling, collections, interfaces, logging, Maven, JDBC/Hibernate and TCP client-server applications, finished with a multi-module bug-tracker course project.

Сборник университетских работ по Java: объектно-ориентированное моделирование, коллекции, интерфейсы, логирование, Maven, JDBC/Hibernate и TCP-клиент-серверные приложения, завершённый многомодульным курсовым проектом — bug-трекером.

## Labs · Лабораторные

| Folder · Папка | Focus · Содержание |
| --- | --- |
| `Lab1/` | Array utilities and console entry point · Работа с массивами и консольный запуск |
| `Lab2/` | Farm OOP model: animals, enums, services and log4j2 · ООП-модель фермы: животные, enum’ы, сервисы и log4j2 |
| `Lab3/` | Interfaces and inheritance: feeding, production, vaccination journal · Интерфейсы и наследование: кормление, продуктивность, журнал вакцинации |
| `Lab4/` | Collections, small tasks and refactored farm model · Коллекции, малые задачи и доработанная модель фермы |
| `Lab5/` | Client-server app: console client, multithreaded server, serialization and Hibernate repositories · Клиент-серверное приложение: консольный клиент, многопоточный сервер, сериализация и Hibernate-репозитории |
| `курсовой проект (5-6-7 лаба)/` | Bug tracker: `client` / `server` / `common` modules, JavaFX UI, tasks, projects, comments, tags and statistics · Курсовой bug-трекер: модули `client` / `server` / `common`, JavaFX, задачи, проекты, комментарии, теги и статистика |

## Run · Запуск

Open the required module in **IntelliJ IDEA** as a Maven project and run its entry point:

- `Lab1`–`Lab4` — console applications (`Main.java`).
- `Lab5` — start `Lab5_server`, then `Lab5_client`.
- Coursework — start the `server` module, then the `client` module.

Откройте нужный модуль в **IntelliJ IDEA** как Maven-проект и запустите точку входа:

- `Lab1`–`Lab4` — консольные приложения (`Main.java`).
- `Lab5` — сначала `Lab5_server`, затем `Lab5_client`.
- Курсовой — сначала модуль `server`, затем `client`.

> Database and server connection settings live in the module resource files (`*.properties`, `hibernate.cfg.xml`).  
> *Настройки БД и подключения к серверу находятся в ресурсах модулей (`*.properties`, `hibernate.cfg.xml`).*
