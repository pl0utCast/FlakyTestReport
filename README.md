# Сводка прогона

Java 21, только стримы, без циклов.

Запуск:

```bash
java src/Main.java
```

Вывод:

```text
=== Сводка прогона ===
PASSED (4): LoginTest, CreateTaskTest, CommentTest, LogoutTest
FAILED (2): UpdateStatusTest, DeleteTaskTest
SKIPPED (1): StatsTest
Топ-3 долгих: UpdateStatusTest, CreateTaskTest, DeleteTaskTest
Среднее время прошедших: 382.5 ms
```
