# 🎨 Library UI (React + Vite)

Frontend application for the **Library Management System**, built using **React**, **TypeScript**, and **Vite**.

---

##  Clone Repository

```bash
git clone https://github.com/bond0510/library-ui.git
cd library-ui
```

---

##  Local Setup

### Install Dependencies

```bash
npm install
```

---

### Run Development Server

```bash
npm run dev
```

---

###  Access Application

```text
http://localhost:5173
```

---

##  Backend Configuration

Update API base URL in your code:

```ts
const API_BASE_URL = "http://localhost:8000/api/v1";
```

👉 Ensure backend (FastAPI) is running

---

##  Docker Setup

### Build Docker Image

```bash
docker build -t library-ui .
```

---

###  Run Container

```bash
docker run -d -p 3000:80 --name library-ui library-ui
```

---

###  Access UI

```text
http://localhost:3000
```

---

## ️ Prerequisites

* Node.js **20+** (required for Vite)
* npm / yarn
* Backend API running

---

##  Project Structure

```text
src/
 ├── pages/
 ├── components/
 ├── services/
 ├── hooks/
 └── App.tsx
```

---

## Features

*  Book Management UI
*  Member Management UI
*  Borrow / Return UI
*  Search, Filter & Pagination
* ️ Error handling (ErrorBanner)
*  Toast notifications

---

## ️ Notes

* Do NOT commit:

  ```
  node_modules/
  dist/
  ```
* Ensure correct API URL for local vs Docker:

  * Local → `localhost:8000`
  * Docker → `http://api:8000`

---

##  Future Enhancements

*  Authentication (JWT)
*  UI improvements (ShadCN / Material UI)
*  Dashboard & analytics
*  Deployment (Docker + Nginx)


