# Vanilla Full-Stack Scaffold

A minimal full-stack starter using **Vanilla HTML/CSS/JS**, **Node.js/Express**, and **PostgreSQL**.

---

## 🧱 Stack

- **Frontend:** Vanilla HTML5, CSS3, JavaScript (ES6+)
- **Backend:** Node.js & Express
- **Database:** PostgreSQL (via `pg` Pool)
- **Environment Variables:** Dotenv
- **Development Tooling:** Nodemon

---

## 📂 Project Structure

```text
my-scaffold/
├── client/              # Frontend Assets
│   └── src/
│       ├── css/         # Stylesheets (style.css)
│       ├── js/          # Client-side logic (main.js)
│       └── index.html   # Entry point
├── server/              # Backend Logic
│   ├── config/          # DB connection setup
│   ├── routes/          # API Endpoints
│   └── app.js           # Express application logic
├── .env                 # Local secrets (ignored by git)
├── .env.example         # Template for environment variables
├── .gitignore           # Prevents sensitive files from being pushed
├── database.sql         # SQL schema blueprints
└── package.json         # Dependencies and scripts
```

---

# 🚀 How to Start a New Project from this Scaffold

Follow these steps to spin up a new application in seconds.

---

## 1️⃣ Initialize Your Repo

If using GitHub:

Click **"Use this template"**.

If cloning locally:

```bash
git clone <your-scaffold-url> my-new-project
cd my-new-project
rm -rf .git          # Removes scaffold history
git init             # Starts fresh git history
npm install          # Installs dependencies
```

---

## 2️⃣ Configure Database (pgAdmin)

1. Open **pgAdmin**
2. Create a new database (example: `enterprise_app_db`)
3. Open the **Query Tool** for that database
4. Define your new tables:

```sql
CREATE TABLE resources (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    description TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

5. Update your `.env` file:

```env
DATABASE_URL=postgres://postgres:password@localhost:5432/enterprise_app_db
```

---

## 3️⃣ Customize the API

### Rename Routes

Rename:

```
server/routes/itemRoutes.js
```

to something meaningful:

```
server/routes/resourceRoutes.js
```

### Update `app.js`

```js
const resourceRoutes = require("./routes/resourceRoutes");
app.use("/api/resources", resourceRoutes);
```

---

## 4️⃣ Build the UI

- Open `client/src/index.html` and update titles/labels.
- Open `client/src/js/main.js` and update your `fetch()` calls:

```js
fetch("/api/resources");
```

---

## 5️⃣ Launch the App

```bash
npm run dev
```

## 6 How to start a new project

```text
Click "Use this template" > "Create a new repository".

Give your new project a name (e.g., my-cool-todo-app).

GitHub will copy all the files (except the .git history) into a brand-new repo for you.

You just git clone your new project, run npm install, and you're ready to code!
---
```
