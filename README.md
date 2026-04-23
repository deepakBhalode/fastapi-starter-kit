# 🚀 FastAPI Starter Kit

A clean and scalable FastAPI starter template following a layered architecture approach. This project is designed to help you quickly bootstrap production-ready APIs with proper structure and separation of concerns.

---

## 📁 Project Structure

```
src/
 ├── common/
 │    └── constants.py        # Shared constants
 │
 ├── module-1/
 │    ├── models.py           # Data models (ORM / plain classes / optional)
 │    ├── schemas.py          # Pydantic schemas (request/response)
 │    ├── repository.py       # Data access layer (DB / external services)
 │    ├── service.py          # Business logic layer
 │    ├── router.py           # API routes (entry point)
 │
 ├── module-2/
 │
 ├── tests/
 │
 ├── main.py                  # App entry point
```

---

## 🧠 Architecture Overview

This project follows a **layered architecture**:

```
Client → Router → Service → Repository → Data Source
                         ↓
                      Schemas
```

### Responsibilities:

- **Router** → Handles HTTP requests & responses  
- **Service** → Contains business logic  
- **Repository** → Handles data access (DB / APIs / files)  
- **Schemas** → Data validation using Pydantic  
- **Models** → Optional data representation (ORM or plain classes)

---

## ⚙️ Flexibility

This starter kit is **not tightly coupled to any database or ORM**.

You can use it with:
- SQLAlchemy / ORM
- Raw SQL queries
- No database (external APIs only)
- NoSQL databases (MongoDB, etc.)

The **repository layer abstracts the data source**, making it easy to switch implementations.

---

## ⚙️ Setup & Installation

### 1. Clone the repository

```bash
git clone <your-repo-url>
cd FASTAPI-STARTER-KIT
```

### 2. Create virtual environment

```bash
python -m venv venv
source venv/bin/activate   # Linux/Mac
venv\Scripts\activate      # Windows
```

### 3. Install dependencies

```bash
pip install fastapi uvicorn
```

---

## ▶️ Running the Application

```bash
uvicorn src.main:app --reload
```

App will be available at:

- API: http://127.0.0.1:8000  
- Docs (Swagger): http://127.0.0.1:8000/docs  

---

## 🧪 Example API Flow

### Create User (Example)

1. Request hits → `router.py`  
2. Router calls → `service.py`  
3. Service calls → `repository.py`  
4. Repository interacts with → Data Source  
5. Response returned via → schema  

---

## 🧱 How to Add a New Module

1. Create a new folder under `src/` (e.g., `module-3`)
2. Add:
   - `models.py` *(optional)*
   - `schemas.py`
   - `repository.py`
   - `service.py`
   - `router.py`
3. Register router in `main.py`

---

## 🧪 Testing

Tests can be added under the `tests/` directory.

Run tests using:

```bash
pytest
```

---

## 🎯 Goals of This Starter Kit

- Clean and maintainable structure  
- Clear separation of concerns  
- Scalable for real-world applications  
- Beginner-friendly but production-oriented  

---

## 🚧 Future Improvements

- Database integrations (SQL / NoSQL)
- Authentication (JWT)
- Logging & middleware
- Docker support
- CI/CD setup

---

## 🤝 Contribution

Feel free to fork and improve this starter kit.

---

## 📌 Note

This starter kit is designed to be flexible. You can plug in any data source or architecture pattern as per your project needs.

---

## 👨‍💻 Author

@deepakBhalodes
