# 🚀 Gigtern - Freelancer Marketplace Platform

A complete, full-featured online marketplace for freelancers (Fiverr clone) with beautiful particle animations and modern UI.

## ✨ Features

### 🎨 **Frontend Features**
- **Beautiful Particle Animation Background** - Dynamic interconnected particles
- **Glass-morphism UI Design** - Modern semi-transparent components
- **Responsive Design** - Works on all devices
- **Role-based Dashboards** - Different views for clients, freelancers, and admins
- **Real-time Messaging** - Chat system with online indicators
- **Professional Navigation** - Sidebar with icons and active states

### 🔧 **Backend Features**
- **JWT Authentication** - Secure user authentication
- **Role-based Authorization** - Client, Freelancer, Admin roles
- **MongoDB Integration** - Scalable database
- **RESTful APIs** - Complete CRUD operations
- **File Upload Support** - Image handling capabilities

### 💼 **Core Functionality**
- **Gig Management** - Create, edit, delete, and browse gigs
- **Order System** - Complete order lifecycle management
- **Review & Rating System** - Star-based reviews
- **Earnings Dashboard** - Financial tracking and analytics
- **User Profiles** - Settings and account management

## 🛠️ Tech Stack

### Frontend
- **React.js** - Modern UI framework
- **Tailwind CSS** - Utility-first CSS framework
- **React Router** - Client-side routing
- **Axios** - HTTP client for API calls
- **Particles.js** - Beautiful background animations

### Backend
- **Node.js** - Server runtime
- **Express.js** - Web framework
- **MongoDB** - NoSQL database
- **Mongoose** - MongoDB object modeling
- **JWT** - JSON Web Tokens for authentication
- **bcryptjs** - Password hashing

## 🚀 Quick Start

### Prerequisites
- Node.js (v14 or higher)
- MongoDB (local or Atlas)
- Git

### Installation

1. **Clone the repository**
   ```bash
   git clone <your-repo-url>
   cd gigtern
   ```

2. **Install backend dependencies**
   ```bash
   cd server
   npm install
   ```

3. **Install frontend dependencies**
   ```bash
   cd ../client
   npm install
   ```

4. **Set up environment variables**
   Create `server/.env` file:
   ```env
   MONGO_URI=mongodb://localhost:27017/gigtern
   JWT_SECRET=your-secret-key-here
   PORT=5000
   ```

5. **Start the backend server**
   ```bash
   cd server
   node server.js
   ```

6. **Start the frontend development server**
   ```bash
   cd client
   npm start
   ```

7. **Open your browser**
   Navigate to `http://localhost:3000`

## 📁 Project Structure

```
gigtern/
├── client/                 # React frontend
│   ├── src/
│   │   ├── components/    # Reusable components
│   │   ├── pages/        # Page components
│   │   └── App.js        # Main app component
│   └── package.json
├── server/                # Node.js backend
│   ├── models/           # MongoDB schemas
│   ├── routes/           # API routes
│   ├── middleware/       # Custom middleware
│   └── server.js         # Server entry point
├── .gitignore
└── README.md
```

## 🎯 Key Features

### **User Authentication**
- Registration with role selection (Client/Freelancer)
- Secure login with JWT tokens
- Password hashing with bcryptjs

### **Gig Management**
- Create and manage gigs
- Browse available services
- Category-based filtering
- Price and delivery time settings

### **Order System**
- Place orders for gigs
- Track order status
- Payment integration ready
- Order history and analytics

### **Messaging System**
- Real-time chat between users
- Online/offline indicators
- Message history
- User-friendly interface

### **Reviews & Ratings**
- Star-based rating system
- Written reviews
- Average rating calculations
- Review management

### **Earnings Dashboard**
- Financial analytics
- Revenue tracking
- Performance metrics
- Transaction history

## 🎨 UI/UX Features

### **Particle Animation**
- 158 dynamic particles
- Interconnected network effect
- Smooth movement and bouncing
- Performance optimized

### **Glass-morphism Design**
- Semi-transparent components
- Backdrop blur effects
- Modern card-based layout
- Consistent styling

### **Responsive Design**
- Mobile-first approach
- Tablet and desktop optimized
- Flexible grid layouts
- Touch-friendly interactions

## 🔐 Security Features

- **JWT Authentication** - Secure token-based auth
- **Password Hashing** - bcryptjs for security
- **Role-based Access** - Protected routes
- **Input Validation** - Server-side validation
- **CORS Configuration** - Cross-origin handling

## 📊 Database Schema

### **Users Collection**
```javascript
{
  username: String,
  email: String,
  password: String (hashed),
  role: String (client/freelancer/admin),
  createdAt: Date
}
```

### **Gigs Collection**
```javascript
{
  title: String,
  description: String,
  category: String,
  price: Number,
  deliveryTime: Number,
  userId: ObjectId,
  createdAt: Date
}
```

### **Orders Collection**
```javascript
{
  gigId: ObjectId,
  buyerId: ObjectId,
  sellerId: ObjectId,
  status: String,
  totalAmount: Number,
  createdAt: Date
}
```

## 🚀 Deployment

### **Backend Deployment (Heroku)**
1. Create Heroku app
2. Set environment variables
3. Connect MongoDB Atlas
4. Deploy with Git

### **Frontend Deployment (Netlify/Vercel)**
1. Build the React app
2. Upload to hosting platform
3. Configure environment variables
4. Set up custom domain

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 📝 License

This project is licensed under the MIT License.

## 🙏 Acknowledgments

- **Particles.js** for beautiful animations
- **Tailwind CSS** for utility-first styling
- **React Router** for navigation
- **MongoDB** for database

---

**Built with ❤️ for the freelancer community** 