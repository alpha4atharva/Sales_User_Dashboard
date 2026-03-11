# Sales & User Management Dashboard 🚀

A modern, full-stack Sales and User Management Dashboard built with **Next.js**, **Node.js (Express)**, and **Prisma**. This application provides an intuitive interface for monitoring sales performance, managing users, tracking orders, and generating professional reports.

## ✨ Features

- **📊 Real-time Dashboard**: Interactive charts and metrics for sales tracking using **Recharts**.
- **👥 User Management**: Full CRUD operations for users with role-based access control (Admin/Sales User).
- **📦 Order Tracking**: Efficient management of sales orders and customer data.
- **📄 Report Generation**: Export sales and user reports directly to **PDF** using `jsPDF`.
- **🔐 Secure Authentication**: JWT-based authentication with encrypted passwords via `bcrypt`.
- **⚡ Modern UI**: Responsive design with **Tailwind CSS 4**, smooth animations with **Framer Motion**, and sleek icons from **Lucide-React**.
- **🛠 Robust Backend**: Built with **TypeScript**, **Express**, and **Zod** for schema validation.

## 🛠 Tech Stack

### Frontend
- **Framework**: [Next.js](https://nextjs.org/) (React 19)
- **Styling**: [Tailwind CSS 4](https://tailwindcss.com/)
- **Charts**: [Recharts](https://recharts.org/)
- **Animations**: [Framer Motion](https://www.framer.com/motion/)
- **Icons**: [Lucide-React](https://lucide.dev/)
- **PDF Export**: [jsPDF](https://github.com/parallax/jsPDF)

### Backend
- **Runtime**: [Node.js](https://nodejs.org/)
- **Framework**: [Express.js](https://expressjs.com/)
- **Language**: [TypeScript](https://www.typescriptlang.org/)
- **ORM**: [Prisma](https://www.prisma.io/)
- **Validation**: [Zod](https://zod.dev/)
- **Database**: PostgreSQL

---

## 🚀 Getting Started

### Prerequisites
- Node.js (v18+)
- PostgreSQL Database

### Installation

1. **Clone the repository**:
   ```bash
   git clone https://github.com/alpha4atharva/Sales_User_Dashboard.git
   cd Sales_User_Dashboard/sales-dashboard
   ```

2. **Backend Setup**:
   - Navigate to the `server` directory:
     ```bash
     cd server
     ```
   - Install dependencies:
     ```bash
     npm install
     ```
   - Configure environment variables: Create a `.env` file in the `server` folder:
     ```env
     DATABASE_URL="postgresql://USER:PASSWORD@HOST:PORT/DATABASE"
     JWT_SECRET="your_jwt_secret"
     PORT=5000
     ```
   - Initialize Prisma:
     ```bash
     npx prisma generate
     npx prisma migrate dev
     ```
   - Start the server:
     ```bash
     npm run dev
     ```

3. **Frontend Setup**:
   - Navigate to the `client` directory:
     ```bash
     cd ../client
     ```
   - Install dependencies:
     ```bash
     npm install
     ```
   - Configure environment variables: Create a `.env.local` file:
     ```env
     NEXT_PUBLIC_API_URL="http://localhost:5000"
     ```
   - Start the development server:
     ```bash
     npm run dev
     ```

## 📜 License
This project is licensed under the MIT License.