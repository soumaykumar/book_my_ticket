# 🎬 Book My Ticket

### Movie Ticket Booking Application

A full-stack movie ticket booking application built using the **MERN Stack**, allowing users to register, log in, book movie tickets and manage their booking history through a responsive interface.


## ✨ Features

- **User Authentication:** Secure registration and login with JWT authentication.
- **Movie Ticket Booking:** Book movie tickets through an intuitive interface.
- **Unique Ticket ID:** Automatic generation of a unique ticket ID for bookings.
- **Booking History:** View previously booked tickets.
- **Responsive Design:** User-friendly interface across different screen sizes.
- **User Management:** Dedicated user authentication and account functionality.

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| React.js | Frontend Development |
| Node.js | Backend Runtime |
| Express.js | Backend Framework |
| MongoDB | Database |
| Bootstrap | UI Styling |
| JWT | Authentication |
| Git & GitHub | Version Control |
| Vercel / Render | Deployment |

---

## 📁 Project Structure

The application follows a frontend and backend architecture:

```text
Book-My-Ticket/
│
├── client/
│   ├── public/
│   ├── src/
│   │   ├── assets/
│   │   │   └── img/
│   │   │       └── logo.svg
│   │   ├── components/
│   │   │   ├── Auth/
│   │   │   ├── Footer/
│   │   │   ├── Movies/
│   │   │   ├── Navbar/
│   │   │   ├── Slider/
│   │   │   ├── bookings/
│   │   │   └── bookticket/
│   │   ├── App.css
│   │   ├── App.js
│   │   ├── index.css
│   │   └── index.js
│   ├── .gitignore
│   ├── package-lock.json
│   └── package.json
│
├── server/
│   ├── api/
│   │   ├── controllers/
│   │   │   ├── ticket.js
│   │   │   └── user.js
│   │   └── routes/
│   │       ├── ticket.js
│   │       └── users.js
│   ├── db/
│   │   ├── models/
│   │   │   ├── ticket-schema.js
│   │   │   └── user-schema.js
│   │   ├── repository/
│   │   │   └── ticket-operations.js
│   │   └── connection.js
│   ├── .gitignore
│   ├── app.js
│   ├── package-lock.json
│   └── package.json
│
└── README.md

---

## ⚙️ Installation & Setup

### 1. Clone the Repository

```bash
git clone <repository-url>
cd Book-My-Ticket
```

### 2. Setup Backend

```bash
cd backend
npm install
```

Configure the required environment variables for MongoDB connection, JWT authentication and server configuration.

Start the backend:

```bash
npm start
```

### 3. Setup Frontend

Open another terminal:

```bash
cd frontend
npm install
npm start
```

The frontend and backend can now run locally with the appropriate API configuration.

---

<p align="center">
  <b>Book your movie. Enjoy the experience! 🎬</b>
</p>
