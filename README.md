# Book My Ticket – Backend

### Backend API Server

The backend service for **Book My Ticket**, responsible for user authentication, ticket booking, database operations and handling API requests.

Built using Node.js and Express.js with MongoDB for data storage.

---

## 🛠️ Technology Stack

- Node.js
- Express.js
- MongoDB
- JWT Authentication
- JavaScript
- npm

---

## 📁 Project Structure

```text
server/
│
├── api/
│   ├── controllers/
│   │   ├── ticket.js
│   │   └── user.js
│   │
│   └── routes/
│       ├── ticket.js
│       └── users.js
│
├── db/
│   ├── models/
│   │   ├── ticket-schema.js
│   │   └── user-schema.js
│   │
│   ├── repository/
│   │   └── ticket-operations.js
│   │
│   └── connection.js
│
├── .gitignore
├── app.js
├── package.json
└── package-lock.json
```

---

## ⚙️ Backend Responsibilities

- **User Management:** Handles user-related operations and authentication.
- **Authentication:** Supports JWT-based user authentication.
- **Ticket Management:** Handles ticket booking operations.
- **API Routes:** Defines endpoints for user and ticket-related requests.
- **Controllers:** Manages application logic and request handling.
- **Database Models:** Defines user and ticket data structures.
- **Repository:** Organizes database operations.
- **Database Connection:** Establishes connectivity with MongoDB.

---

## 🚀 Getting Started

### 1. Install Dependencies

```bash
npm install
```

### 2. Configure Environment Variables

Create a `.env` file in the server directory and configure the required application settings, including the MongoDB connection string and JWT configuration.

### 3. Start the Server

Run the application using the start script defined in `package.json`.

```bash
npm start
```

---

## 🔗 Frontend Integration

This backend provides API services for the Book My Ticket React frontend.

The frontend communicates with the backend to handle authentication, ticket booking and related application operations.

---

## 👨‍💻 Developer

**Soumay Kumar**

- GitHub: [@soumaykumar](https://github.com/soumaykumar)
- LinkedIn: [soumaykumar248](https://www.linkedin.com/in/soumaykumar248/)

---

<p align="center">
  <b>Book My Ticket | Backend Services</b>
</p>
