# 📊 Software Engineering RGR  
## Версіонування бази даних за допомогою Liquibase

---

## 📌 Опис проєкту

Цей проєкт виконано в рамках розрахунково-графічної роботи (РГР) з дисципліни **Software Engineering**.

Метою є:
- ознайомлення з системами керування версіями баз даних
- практичне використання інструменту **Liquibase**
- відстеження змін структури бази даних (міграції)

---

## ⚙️ Використані технології

- Java
- Liquibase


---

## 📦 Як запустити проєкт

1.Клонувати репозиторій:

git clone https://github.com/EgorAntonenko/Software-engineering-RGR.git

2.Перейти в папку проєкту командою:

cd project

3.Перевірити з’єднання між базою даних і Liquibase командою

liquibase status -- username=dbuser -- password=letmein -- changelog-file= changelog.sql


