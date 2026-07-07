# E-Book Store App

A Java desktop application for browsing, searching, and purchasing e-books, built with a Swing GUI and a Microsoft Access database backend.

**Course:** Object Oriented Programming (CSL-210) — Bahria University, Karachi  
**Team:** Muhammad Umer Farooqui · Maham Faisal · Syed Taha Mustufa

---

## What This Project Does

This is a fully functional e-book store desktop app where users can create an account, log in, browse available e-books by category, add them to a cart, and place an order — all through a clean graphical interface. On the backend, a connected database keeps track of the book inventory, registered users, and completed transactions.

---

## How It Works

### User Authentication

When the app launches, users are greeted with a login screen. New users can register an account, and returning users sign in with their credentials. Authentication is verified against the user records stored in the MS Access database before granting access to the store.

### Browsing & Searching

Once logged in, users can browse the e-book catalogue filtered by genre/category or search for a specific title. Each listing shows the book's details — title, author, price, and a short preview — so users can make informed choices before buying.

### Cart & Order Processing

Users add books to a cart and can review their selections before checkout. The app handles the full order flow: updating the cart, confirming the purchase, and logging the transaction to the database. Inventory is updated accordingly after each successful order.

### Database Integration

All persistent data — books, users, orders — is managed through a **Microsoft Access** database connected via JDBC. Relationships between tables (users ↔ orders ↔ inventory) are defined within the database to keep data consistent.

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Language | Java |
| GUI Framework | Java Swing |
| IDE | Apache NetBeans |
| Database | Microsoft Access (via JDBC) |
| Design Principles | Object-Oriented Programming (OOP) |

---

## Key Features

- **User registration & login** with credential validation
- **Book catalogue** with category-based browsing
- **Search functionality** to find specific titles
- **Shopping cart** with add/remove support
- **Order processing** with transaction logging
- **Inventory management** through a relational database

---

## Project Structure

```
BookApp/
├── src/
│   ├── auth/          # Login, registration, session handling
│   ├── ui/            # Swing frames and panels (GUI)
│   ├── models/        # Book, User, Order, Cart classes
│   ├── db/            # Database connection and query logic
│   └── Main.java      # Application entry point
├── database/
│   └── bookstore.accdb   # MS Access database file
└── assets/
    └── images/           # Icons, logos, UI assets
```

---

## How to Run

### Prerequisites
- Java JDK 8 or higher
- Apache NetBeans IDE
- Microsoft Access (or the Access Database Engine for JDBC connectivity)
- UCanAccess JDBC driver (to connect Java with `.accdb` files)

### Setup Steps

1. Clone or download the project.
2. Open the project in **NetBeans**.
3. Add the **UCanAccess** JAR files to the project's classpath:
   - `ucanaccess-x.x.x.jar`
   - `hsqldb.jar`, `jackcess.jar`, `commons-lang.jar`, `commons-logging.jar`
4. Update the database path in the DB connection class to point to your local `bookstore.accdb` file.
5. Build and run `Main.java`.

---

## OOP Concepts Applied

- **Encapsulation** — Each entity (Book, User, Order) is modeled as a class with private fields and public getters/setters.
- **Inheritance** — Shared UI components and base classes reduce code repetition across screens.
- **Abstraction** — Database operations are abstracted behind a data-access layer, keeping UI code clean.
- **Polymorphism** — Used in event handling across different GUI components.

---

## Limitations

- Desktop-only; no web or mobile version.
- MS Access is not suited for concurrent multi-user access at scale — a production version would use MySQL or PostgreSQL.
- No payment gateway integration; order processing is simulated.