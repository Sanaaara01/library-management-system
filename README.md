# 📚 Library Management System (Full Stack)

A full-stack Library Management System built using **Spring Boot**, **React (Vite)**, and **MySQL**.  
The application allows users to view books, borrow books, return books, and track borrowing records.

---

## 🚀 Tech Stack

### Backend
- Java
- Spring Boot
- Spring Data JPA (Hibernate)
- MySQL
- REST APIs

### Frontend
- React (Vite)
- JavaScript
- Axios / Fetch API
- HTML, CSS

---

## ✨ Features

- View all available books
- Add new books
- Borrow a book
- Return a book
- Track borrow records
- Real-time update of available copies
- Backend–Frontend integration using REST APIs

---

## 🧠 System Flow

1. User opens the frontend (React)
2. React fetches book data from Spring Boot backend
3. Backend communicates with MySQL database
4. Borrow/Return actions update database and UI instantly

---

## 🔗 API Endpoints

### Book APIs
- `GET /api/books` → Get all books
- `POST /api/books` → Add a new book

### User APIs
- `POST /api/users` → Add a new user

### Borrow APIs
- `POST /api/borrow?userId={id}&bookId={id}` → Borrow a book
- `POST /api/borrow/return?borrowId={id}` → Return a book
- `GET /api/borrow` → Get all borrow records

---

## 🛠️ Common Issues Solved

- Fixed **404 errors** caused by incorrect request mappings
- Resolved **ambiguous endpoint mapping** in controllers
- Debugged **frontend “Failed to fetch” errors**
- Handled backend validation using custom exceptions

---

## 📸 Screenshots

Screenshots of:
- Frontend book list
- Borrow button interaction
- API responses via browser / HTTP client

(Added in the repository)

---

## 📸 Screenshots

### Frontend – Book List
![Books UI](screenshots/books-ui.png.png)

### Borrow Book – Success
![Borrow Success](screenshots/borrow-success.png.png)

### Backend API Response
![API Books](screenshots/api-books.png.png)


## ▶️ How to Run the Project

### Backend (Spring Boot)
- Runs on: `http://localhost:8080`
- Health check: `http://localhost:8080/ping`
- Books API: `http://localhost:8080/api/books`

To start backend:
```bash
mvn spring-boot:run


### Frontend (React + Vite)
Runs on: http://localhost:5173

To start frontend:
npm install
npm run dev


## 👤 Author

**Sana Aara**  
Software Developer (Fresher)  
Java | Spring Boot | React | MySQL
