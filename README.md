# 📦 Inventory & Order Management System

<div align="center">

![License](https://img.shields.io/badge/license-MIT-blue?style=flat-square)
![Python](https://img.shields.io/badge/Python-3.11-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.100+-009688?style=flat-square&logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-18-61DAFB?style=flat-square&logo=react&logoColor=black)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15-336791?style=flat-square&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=flat-square&logo=docker&logoColor=white)

**A full-stack inventory and order management system built with FastAPI, React, and PostgreSQL.**  
Manage products, customers, and orders with real-time stock tracking and business rule enforcement.

[View Demo](#) · [Report Bug](https://github.com/alwaysprince05/inventory-system/issues) · [Request Feature](https://github.com/alwaysprince05/inventory-system/issues)

</div>

---

## 🚀 Tech Stack

| Layer | Technology |
|-------|-----------|
| **Frontend** | React 18 + Vite + Tailwind CSS |
| **Backend** | FastAPI (Python 3.11) |
| **Database** | PostgreSQL 15 |
| **ORM** | SQLAlchemy |
| **Container** | Docker + Docker Compose |
| **Frontend Deploy** | Vercel |
| **Backend Deploy** | Render |

---

## ✨ Features

- ✅ Product management with **unique SKU** enforcement
- ✅ Customer management with **unique email** enforcement
- ✅ Order creation with **automatic stock deduction**
- ✅ Orders **blocked** when stock is insufficient
- ✅ Stock **restored** when order is cancelled/deleted
- ✅ Low stock alerts dashboard
- ✅ Full CRUD for Products, Customers, Orders
- ✅ Dashboard with real-time stats
- ✅ Fully containerized with Docker Compose
- ✅ REST API with Swagger/OpenAPI documentation

---

## 📁 Project Structure

```
inventory-system/
├── backend/
│   ├── app/
│   │   ├── core/           # Database config
│   │   ├── models/         # SQLAlchemy models
│   │   ├── routers/        # API route handlers
│   │   ├── schemas/        # Pydantic schemas
│   │   └── main.py         # FastAPI app entry point
│   ├── Dockerfile
│   └── requirements.txt
├── frontend/
│   ├── src/
│   │   ├── api/            # API client
│   │   ├── components/     # Reusable UI components
│   │   └── pages/          # Dashboard, Products, Customers, Orders
│   ├── Dockerfile
│   └── vite.config.js
├── docker-compose.yml
├── .env.example
└── README.md
```

---

## 🐳 Local Development (Docker) — Recommended

### 1. Clone the repo
```bash
git clone https://github.com/alwaysprince05/inventory-system.git
cd inventory-system
```

### 2. Set up environment
```bash
cp .env.example .env
# Edit .env if you want custom passwords
```

### 3. Start with Docker Compose
```bash
docker-compose up --build
```

### 4. Access the app
| Service | URL |
|---------|-----|
| Frontend | http://localhost:3000 |
| Backend API | http://localhost:8000 |
| API Docs (Swagger) | http://localhost:8000/docs |

### Stop
```bash
docker-compose down
```

### Stop and delete database
```bash
docker-compose down -v
```

---

## 🛠️ Local Development (Without Docker)

### Backend
```bash
cd backend
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt

# Set env var
export DATABASE_URL=postgresql://postgres:postgres@localhost:5432/inventory_db

uvicorn app.main:app --reload --port 8000
```

### Frontend
```bash
cd frontend
npm install

# Create .env file
echo "VITE_API_URL=http://localhost:8000" > .env

npm run dev
```

---

## ☁️ Deployment

### Backend → Render
1. Go to [render.com](https://render.com) → **New Web Service**
2. Connect this GitHub repo
3. Configure:
   - **Root Directory**: `backend`
   - **Runtime**: Python 3
   - **Build Command**: `pip install -r requirements.txt`
   - **Start Command**: `uvicorn app.main:app --host 0.0.0.0 --port $PORT`
4. Add Environment Variable: `DATABASE_URL` (from Render PostgreSQL)

### Frontend → Vercel
1. Go to [vercel.com](https://vercel.com) → **New Project**
2. Import this GitHub repo
3. Configure:
   - **Root Directory**: `frontend`
   - **Framework**: Vite
   - **Build Command**: `npm run build`
   - **Output Directory**: `dist`
4. Add Environment Variable: `VITE_API_URL` = your Render backend URL

### Docker Hub
```bash
docker login
docker build -t alwaysprince05/inventory-backend:latest ./backend
docker push alwaysprince05/inventory-backend:latest
```

---

## 📡 API Reference

### Products
| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/products/` | List all products |
| `POST` | `/api/products/` | Create product (unique SKU) |
| `GET` | `/api/products/{id}` | Get product by ID |
| `PUT` | `/api/products/{id}` | Update product |
| `DELETE` | `/api/products/{id}` | Delete product |
| `GET` | `/api/products/low-stock` | Get low stock products |
| `GET` | `/api/products/stats/dashboard` | Dashboard stats |

### Customers
| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/customers/` | List all customers |
| `POST` | `/api/customers/` | Create customer (unique email) |
| `GET` | `/api/customers/{id}` | Get customer by ID |
| `PUT` | `/api/customers/{id}` | Update customer |
| `DELETE` | `/api/customers/{id}` | Delete customer |

### Orders
| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/orders/` | List all orders |
| `POST` | `/api/orders/` | Create order (validates stock) |
| `GET` | `/api/orders/{id}` | Get order details |
| `PUT` | `/api/orders/{id}` | Update order status |
| `DELETE` | `/api/orders/{id}` | Delete order (restores stock) |

---

## 📐 Business Rules

| Rule | Behavior |
|------|----------|
| **Unique SKU** | Duplicate SKU returns `409 Conflict` |
| **Unique Email** | Duplicate customer email returns `409 Conflict` |
| **Stock Validation** | All items checked before order is processed |
| **Atomic Stock Deduction** | Stock deducted only after all validations pass |
| **Stock Restoration** | Cancelling/deleting an order restores stock |
| **Zero-stock Block** | Out-of-stock products disabled in order form UI |

---

## 🤝 Contributing

Contributions are welcome! Please open an issue first to discuss any changes.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

---

## 👨‍💻 Author

**alwaysprince05**  
GitHub: [@alwaysprince05](https://github.com/alwaysprince05)

---

<div align="center">
  Made with ❤️ by <a href="https://github.com/alwaysprince05">alwaysprince05</a>
</div>
