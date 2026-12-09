# GearUp – Sports & Outdoor Gear Rental Platform (Frontend)

**Rent Sports & Outdoor Gear Instantly**

GearUp is a modern and responsive web application for renting sports and outdoor equipment. Customers can explore available gear, place rental orders, make online payments, and leave reviews. Providers can manage their products and rental orders, while administrators oversee platform activities.

---

## 📖 Project Overview

GearUp is a full-stack sports and outdoor equipment rental platform designed to provide a smooth and user-friendly rental experience.

The frontend provides an intuitive interface for three different user roles:

- **CUSTOMER** – Browse gear, rent equipment, make payments, and submit reviews.
- **PROVIDER** – Manage gear listings, inventory, and rental orders.
- **ADMIN** – Manage users, categories, gear listings, and rental activities.

The application communicates with a separate REST API backend to handle authentication, database operations, rental management, and payment processing.

---

## ✨ Features

### 🌍 Public Features

- Simple and responsive landing page
- Browse available sports and outdoor gear
- Search gear by keyword
- Filter products by category
- Filter products by brand
- Filter by availability
- View detailed gear information
- Pagination and sorting
- Responsive navigation

### 👤 Customer Features

- User registration and login
- Customer dashboard
- Profile management
- Profile image upload
- Browse available gear
- View gear details
- Create rental orders
- View rental history
- Online payment integration
- Payment history
- Submit reviews after completing rentals
- Track rental order status

### 🏪 Provider Features

- Provider dashboard
- Provider profile management
- Add new gear
- Manage product inventory
- Manage stock availability
- View rental orders
- Update rental status
- Monitor rental activities

### 🛡️ Admin Features

- Admin dashboard
- View all users
- Activate or suspend users
- Manage categories
- View all gear listings
- View all rental orders
- Monitor platform activities

### 💳 Payment Integration

- Stripe payment integration
- Online rental payment
- Secure payment workflow
- Payment verification through backend
- Payment status tracking

### 🎨 UI & User Experience

- Responsive design
- Reusable UI components
- shadcn/ui components with Base UI
- Tailwind CSS styling
- Toast notifications
- Loading states and skeletons
- Form validation
- User-friendly dashboards

---

## 🛠️ Technology Stack

### Frontend

| Category             | Technologies         |
| -------------------- | -------------------- |
| Framework            | Next.js              |
| Language             | TypeScript           |
| Styling              | Tailwind CSS         |
| UI Components        | shadcn/ui            |
| Component Foundation | Base UI              |
| Icons                | Lucide React         |
| Theme Management     | next-themes          |
| Notifications        | Sonner               |
| API Communication    | Fetch / API Services |

### Backend Integration

| Category       | Technologies |
| -------------- | ------------ |
| Runtime        | Node.js      |
| Framework      | Express.js   |
| Language       | TypeScript   |
| Database       | PostgreSQL   |
| ORM            | Prisma ORM   |
| Authentication | JWT          |
| Payment        | Stripe       |

---

## 🔄 Application Flow

1. Users visit the GearUp website.
2. Users register or log in.
3. The application provides role-specific dashboard access.
4. Providers add and manage sports and outdoor gear.
5. Customers browse and select available equipment.
6. Customers create rental orders.
7. Customers complete payments through the integrated payment gateway.
8. The backend verifies payment and updates rental status.
9. Customers track their rental orders.
10. Customers submit reviews after completing rentals.
11. Administrators manage users, categories, gear, and rental activities.

---

## 💳 Payment Workflow

The frontend integrates with the backend payment system to provide a smooth checkout experience.

```text
Customer Selects Gear
        |
        ▼
Create Rental Order
        |
        ▼
Initiate Payment
        |
        ▼
Redirect to Payment Gateway
        |
        ▼
Complete Payment
        |
        ▼
Backend Payment Verification
        |
        ▼
Payment Status Updated
        |
        ▼
Rental Status Updated
        |
        ▼
Payment Success / Failure
```

---

## 📁 Project Structure

```text
gearup-client-side/
│
├── public/
│
├── src/
│   │
│   ├── app/
│   │
│   ├── components/
│   │   ├── admin/
│   │   ├── auth/
│   │   ├── customer/
│   │   ├── provider/
│   │   └── ui/
│   │
│   ├── actions/
│   │
│   ├── services/
│   │
│   ├── lib/
│   │
│   └── types/
│
├── components.json
├── next.config.ts
├── package.json
├── tsconfig.json
└── ...
```

---

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone YOUR_FRONTEND_REPOSITORY_URL
```

### 2. Navigate to the Project Directory

```bash
cd gearup-client-side
```

### 3. Install Dependencies

```bash
npm install
```

### 4. Configure Environment Variables

Create a `.env.local` file in the project root.

```env
NEXT_PUBLIC_BACKEND_URL=http://localhost:5000
```

For production, use your deployed backend URL:

```env
NEXT_PUBLIC_BACKEND_URL=https://assigenment4-three.vercel.app
```

**Note:** Use the exact environment variable names required by your frontend API configuration. Add other variables only if required.

### 5. Run the Development Server

```bash
npm run dev
```

Open your browser:

```text
http://localhost:3000
```

### 6. Build for Production

```bash
npm run build
```

### 7. Start Production Server

```bash
npm run start
```

---

## 🔐 Authentication & Authorization

The frontend communicates with the backend authentication system.

Supported roles:

- CUSTOMER
- PROVIDER
- ADMIN

Features include:

- Login and registration
- Role-based dashboard access
- Protected pages
- Authentication state management
- Secure API communication
- User profile management

---

## 🌍 Deployment

The frontend is designed to be deployed on Vercel.

To deploy your own version:

1. Push the frontend repository to GitHub.
2. Import the repository into Vercel.
3. Configure the required environment variables.
4. Deploy the application.
5. Verify the backend API connection.
6. Test authentication, rental, and payment workflows.

---

## 🌐 Live Links

- **Frontend Repository:** https://github.com/Mahmudul150/Gearup-client
- **Live Frontend:** https://gearupclient-theta.vercel.app/
- **Backend Repository:** https://github.com/Mahmudul150/assigenment--4
- **Live Backend:** https://assigenment4-three.vercel.app/
- **API Documentation:** https://documenter.getpostman.com/view/50323079/2sBY4QreQL

---

## 👨‍💻 Author

**Mahmudul Hasan**

Full Stack Developer

Diploma in Computer Technology  
Feni Polytechnic Institute

GitHub: https://github.com/Mahmudul150

---

## 📜 License

This project is created for educational purposes.

---

⭐ If you find this project interesting, consider giving it a star!

**GearUp – Rent Sports & Outdoor Gear Instantly.**
