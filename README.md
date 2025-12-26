# 📘 Praktikum 8 – Secure & Observable RESTful CRUD API  
**Web Service Engineering (WSE) 20251**
- **Nama**: NOR HAYATI  
- **NIM**: 230104040203  
- **Mata Kuliah**: Web Service Engineering  
- **Dosen Pengampu**: Muhayat, M.IT  
- **Tahun Akademik**: 2025/2026  

---

## 📌 Deskripsi Proyek
Project ini merupakan implementasi **RESTful CRUD API tingkat lanjut** dengan fokus pada **keamanan (JWT & RBAC)**, **hardening API**, dan **observability** sesuai Modul Praktikum #8 Web Service Engineering.

API dibangun menggunakan **Node.js + Express.js** dengan database **MongoDB Atlas**, serta menerapkan:
- RESTful Principles (7 prinsip)
- JWT Authentication & Refresh Token
- Role-Based Access Control (RBAC)
- Security Hardening
- Structured Logging & Correlation-ID
- OpenAPI (Swagger Documentation)

---

## 🎯 Tujuan
- Membangun RESTful API yang **stateless, aman, dan terobservasi**
- Mengimplementasikan **JWT Authentication & Authorization**
- Menerapkan **best practice backend production-ready**
- Menyediakan dokumentasi API yang **lengkap & siap integrasi**

---

## 🛠️ Tech Stack
- **Node.js** 18+
- **Express.js**
- **MongoDB Atlas**
- **Mongoose**
- **JWT (jsonwebtoken)**
- **bcrypt**
- **Joi** (Validation)
- **Helmet**
- **CORS**
- **express-rate-limit**
- **Pino** (Structured Logging)
- **Swagger UI (OpenAPI 3.1)**

---

## 📂 Struktur Folder
````bash
P8-SECUREARTICLES-230104040203/
├── foto/
│   ├── 1.health.png
│   ├── 2.articles.png
│   ├── 3.docs.png
│   ├── 4.url.png
│   ├── 5.articles.png
│   ├── 6.postarticles.png
│   ├── 7.limit=5.png
│   ├── 8.published.png
│   ├── 9.wse.png
│   ├── 10.hello.png
│   ├── 11.asc.png
│   ├── 12.invalid.png
│   ├── 13.valid.png
│   ├── 14.register.png
│   ├── 15.login.png
│   ├── 16.bearertoken.png
│   ├── 17.put.png
│   ├── 18.admin.png
│   ├── 19.tokenadmin.png
│   ├── 20.delete.png
│   ├── 21.refresh.png
│   └── 22.logout.png
│
├── src/
│   ├── app.js
│   ├── server.js
│   │
│   ├── config/
│   │   ├── db.js
│   │   └── env.js
│   │
│   ├── controllers/
│   │   ├── articles.controller.js
│   │   ├── auth.controller.js
│   │   └── system.controller.js
│   │
│   ├── docs/
│   │   └── openapi.yaml
│   │
│   ├── middlewares/
│   │   ├── auth.middleware.js
│   │   ├── correlationId.middleware.js
│   │   ├── error.middleware.js
│   │   ├── notFound.middleware.js
│   │   ├── rateLimit.middleware.js
│   │   ├── role.middleware.js
│   │   └── validate.middleware.js
│   │
│   ├── repositories/
│   │   ├── articles.repo.js
│   │   └── users.repo.js
│   │
│   ├── routes/
│   │   ├── articles.routes.js
│   │   ├── auth.routes.js
│   │   └── system.routes.js
│   │
│   ├── services/
│   │   ├── articles.service.js
│   │   └── auth.service.js
│   │
│   └── utils/
│       ├── articles.dto.js
│       ├── articles.validation.js
│       ├── auth.validation.js
│       ├── jwt.js
│       ├── logger.js
│       └── response.js
│
├── .env
├── .env.example
├── nodemon.json
├── package.json
├── package-lock.json
└── README.md
````

---

## ⚙️ Cara Menjalankan Project

### 1️⃣ Clone Repository
```bash
git clone https://github.com/username/P8-SecureArticles-NIM.git
cd P8-SecureArticles-NIM
```
## 2️⃣ Install Dependencies
```bash
npm install
```
## 3️⃣ Setup Environment
Buat file .env berdasarkan .env.example
```bash
PORT=3000
DB_URI=mongodb+srv://username:password@cluster0.mongodb.net/wse
JWT_ACCESS_SECRET=your_access_secret
JWT_REFRESH_SECRET=your_refresh_secret
JWT_ACCESS_EXPIRES=15m
JWT_REFRESH_EXPIRES=7d
```
## 4️⃣ Jalankan Server
```bash
npm run dev
```

-----

🔐 Authentication & Authorization

JWT Access Token & Refresh Token

Role-Based Access Control:

admin → full access

user → hanya resource miliknya

-----

## 🧪 Uji Postman

### Health Check
**GET /health**

![Health Check](./foto/1.health.png)

---

### List Articles
**GET /api/articles**

![Articles](./foto/2.articles.png)

---

### Swagger Docs
**GET /docs**

![Swagger](./foto/3.docs.png)

---

### Pagination
**GET /api/articles?limit=5**

![Pagination](./foto/7.limit=5.png)

---

### Published Articles
**GET /api/articles?status=published**

![Published](./foto/8.published.png)

---

### Search Article
**GET /api/articles?q=hello**

![Search](./foto/10.hello.png)

---

### Sort ASC
**GET /api/articles?sortBy=title&order=asc**

![Sort ASC](./foto/11.asc.png)

---

### Invalid Validation
**POST /api/articles**

![Invalid](./foto/12.invalid.png)

---

### Valid Validation
**POST /api/articles**

![Valid](./foto/13.valid.png)

---

### Register
**POST /api/auth/register**

![Register](./foto/14.register.png)

---

### Login
**POST /api/auth/login**

![Login](./foto/15.login.png)

---

### Bearer Token
![Bearer](./foto/16.bearertoken.png)

---

### Create Article
**POST /api/articles**

![Create](./foto/6.postarticles.png)

---

### Update Article
**PUT /api/articles/:id**

![Update](./foto/17.put.png)

---

### Admin Login
![Admin](./foto/18.admin.png)

---

### Admin Token
![Admin Token](./foto/19.tokenadmin.png)

---

### Delete Article
**DELETE /api/articles/:id**

![Delete](./foto/20.delete.png)

---

### Refresh Token
**POST /api/auth/refresh**

![Refresh](./foto/21.refresh.png)

---

### Logout
**POST /api/auth/logout**

![Logout](./foto/22.logout.png)

------

## Daftar Endpoint
# 🛡️ Auth
```bash
| Method | Endpoint           | Auth   | Deskripsi     |
| ------ | ------------------ | ------ | ------------- |
| POST   | /api/auth/register | Public | Register user |
| POST   | /api/auth/login    | Public | Login         |
| POST   | /api/auth/refresh  | Public | Refresh token |
| POST   | /api/auth/logout   | JWT    | Logout        |
| GET    | /api/auth/me       | JWT    | Profile user  |
```

-----

# 📰 Articles
```bash
| Method | Endpoint          | Auth   | Role        |
| ------ | ----------------- | ------ | ----------- |
| GET    | /api/articles     | Public | Public      |
| POST   | /api/articles     | JWT    | user/admin  |
| PUT    | /api/articles/:id | JWT    | owner/admin |
| DELETE | /api/articles/:id | JWT    | admin       |
```

-----

# ⚙️ System
```bash 
| Method | Endpoint | Deskripsi    |
| ------ | -------- | ------------ |
| GET    | /health  | Health Check |
| GET    | /docs    | Swagger UI   |
```
-----

## 🔒 Security Hardening
```bash
✔ Input validation (Joi)
✔ Password hashing (bcrypt)
✔ JWT Authentication
✔ Rate limiting
✔ Security headers (Helmet)
✔ CORS policy
✔ Error hygiene
✔ Environment secrets
```

## 📊 Observability
```bash
✔ Structured logging (Pino)
✔ Correlation-ID
✔ Request duration logging
✔ Health Check
✔ Swagger Documentation
```

## 📸 Evidence Screenshot

--> Register

--> Login

--> Create Article

--> List Article (Pagination)

--> Update / Delete Article

--> Log dengan Correlation-ID

--> /health

--> /docs

-----

## Kesimpulan
RESTful CRUD API pada Praktikum 8 Web Service Engineering berhasil dibangun sesuai standar RESTful API modern. API ini menerapkan 7 RESTful Principles, bersifat stateless, serta menggunakan HTTP method dan status code yang tepat.

Sistem keamanan telah diimplementasikan menggunakan JWT Authentication dan Role-Based Access Control (RBAC), dilengkapi dengan hardening seperti validasi input, password hashing, rate limiting, security headers, dan CORS policy. Selain itu, API juga memiliki observability yang baik melalui structured logging, correlation-id, health check, dan dokumentasi Swagger.

Seluruh endpoint berhasil diuji menggunakan Postman dan berjalan sesuai dengan spesifikasi, sehingga API ini siap digunakan untuk pengembangan lanjutan dan integrasi lintas layanan.
