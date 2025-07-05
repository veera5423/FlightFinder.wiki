# 📘 FlightFinder – GitHub Wiki Documentation

## 1. Overview
**FlightFinder** is a MERN-stack flight booking application that allows users to search, book, and manage flights.  
It features role-based dashboards for **Users**, **Airline Operators**, and **Admins**, offering a complete and scalable flight booking management system.

---

## 2. Features
- User registration and login (Email + Google OAuth)
- Flight search by source, destination, and date
- Seat selection and booking confirmation
- Cart and secure checkout process
- Admin dashboard for user/operator approvals and statistics
- Operator dashboard for managing flights and bookings
- JWT and cookie-based authentication
- Zustand for global state management

---

## 3. Tech Stack
**Frontend:**  
- React + Vite  
- Zustand (for state management)  
- React Router  
- Font Awesome  

**Backend:**  
- Node.js  
- Express.js  

**Database:**  
- MongoDB + Mongoose  

**Authentication:**  
- JWT  
- Cookies  
- Google OAuth  

**Deployment:**  
- Render  
- GitHub  
- MongoDB Atlas  

---

## 4. Installation

### 🔧 Frontend
```bash
cd client
npm install
npm run dev
🔧 Backend
bash
Copy
Edit
cd server
npm install
# Create a .env file and configure your environment variables
npm run dev
5. Folder Structure
bash
Copy
Edit
FlightFinder/
├── client/             # React Frontend
│   └── ...             # Components, Pages, Zustand Stores, etc.
├── server/             # Node/Express Backend
│   ├── controllers/    # Route Handlers
│   ├── models/         # MongoDB Schemas
│   ├── routes/         # API Routes
│   ├── middleware/     # Auth & Error Handling
│   └── utils/          # Token, Email, Helpers
└── README.md
6. Contributing
We welcome contributions from the community! 🚀
To contribute:

Fork the repo

Create a new branch (git checkout -b feature-name)

Make your changes

Commit (git commit -m "Added feature X")

Push (git push origin feature-name)

Create a pull request

Please follow consistent code formatting and write meaningful commit messages.