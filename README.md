# Методичка по выполнению модуля Б: Разработка серверной части веб-приложения «Фестиваль возможностей»

## Часть 1: Подготовка проекта и настройка окружения

**Цель:** Создать базовую структуру серверной части на Node.js с Express и Sequelize.

**Шаги:**

1. **Инициализация проекта:**
   - Создайте папку для сервера, например `server`.
   - Откройте терминал в этой папке и выполните:
     ```bash
     npm init -y
     ```

2. **Установка зависимостей:**
   Установите основные пакеты:
   ```bash
   npm install express sequelize sqlite3 cors bcryptjs jsonwebtoken multer
   ```
   - `express` — фреймворк для создания сервера.
   - `sequelize` — ORM для работы с базой данных.
   - `sqlite3` — база данных (легкая, не требует отдельной установки).
   - `cors` — для разрешения междоменных запросов.
   - `bcryptjs` — для хэширования паролей.
   - `jsonwebtoken` — для аутентификации через JWT.
   - `multer` — для загрузки файлов (фото участников, задания по компетенциям).

3. **Структура папок:**
   Создайте следующую структуру:
   ```
   server/
   ├── models/
   ├── routes/
   ├── controllers/
   ├── middleware/
   ├── uploads/
   ├── config/
   ├── app.js
   └── package.json
   ```

4. **Настройка Express:**
   В файле `app.js` создайте базовый сервер:
   ```javascript
   const express = require('express');
   const cors = require('cors');
   const app = express();
   const PORT = process.env.PORT || 5000;

   app.use(cors());
   app.use(express.json());
   app.use('/uploads', express.static('uploads')); // для доступа к загруженным файлам

   app.listen(PORT, () => {
     console.log(`Server is running on port ${PORT}`);
   });
   ```

---

**Объяснение:**
Мы создали основу сервера. `express.json()` позволяет читать JSON из запросов. `cors()` разрешает запросы с фронтенда (который будет на другом порту). Папка `uploads` будет хранить загруженные файлы (фото, задания).
