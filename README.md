# MERN Stack Dashboard
video link :- https://drive.google.com/file/d/138KRvecTfTyubA48087hohp8lSIWBXOb/view?usp=sharing
A comprehensive, scalable dashboard application built with the MERN stack (MongoDB, Express.js, React.js, Node.js) featuring interactive data visualizations, Google OAuth authentication, and innovative UI/UX features.

## 🚀 Features

- **Responsive Dashboard UI** - Sleek and intuitive design across all devices
- **Google OAuth Integration** - Secure user authentication
- **Interactive Data Visualizations** - Charts and graphs for data insights
- **Real-time Updates** - WebSocket integration for dynamic data
- **User Profile Management** - Complete user profile CRUD operations
- **Modern UI/UX** - Extraordinary micro-interactions and animations
- **Scalable Architecture** - Clean separation of concerns

## 🏗️ Architecture

The project follows a **layered architecture pattern** with clear separation between:
- **Frontend**: React.js with component-based architecture
- **Backend**: Express.js with MVC pattern
- **Database**: MongoDB with Mongoose ODM
- **Authentication**: JWT-based with Google OAuth
- **Real-time**: WebSocket integration

## 📁 Project Structure

```
mern-dashboard/
├── frontend/          # React.js application
├── backend/           # Node.js/Express.js server
├── package.json       # Root package configuration
├── .gitignore         # Git ignore rules
└── README.md          # Project documentation
```

## 🛠️ Tech Stack

### Frontend
- React.js 18+
- TailwindCSS
- Chart.js/Recharts
- Axios
- React Router
- Context API

### Backend
- Node.js
- Express.js
- MongoDB + Mongoose
- JWT Authentication
- Socket.io
- Joi Validation

## 🚀 Quick Start

### Prerequisites
- Node.js 16+ 
- MongoDB
- Google OAuth credentials

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd mern-dashboard
   ```

2. **Install dependencies**
   ```bash
   npm run install-all
   ```

3. **Environment Setup**
   - Copy `.env.example` to `.env` in both frontend and backend
   - Configure your environment variables

4. **Start development servers**
   ```bash
   npm run dev
   ```

This will start both frontend (port 3000) and backend (port 5000) servers concurrently.

## 🔧 Available Scripts

- `npm run dev` - Start both frontend and backend in development mode
- `npm run server` - Start only the backend server
- `npm run client` - Start only the frontend application
- `npm run build` - Build the frontend for production
- `npm start` - Start the production backend server

## 🌐 Environment Variables

### Backend (.env)
```
PORT=5000
MONGODB_URI=mongodb://localhost:27017/dashboard
JWT_SECRET=your_jwt_secret
GOOGLE_CLIENT_ID=your_google_client_id
GOOGLE_CLIENT_SECRET=your_google_client_secret
```

### Frontend (.env)
```
REACT_APP_API_URL=http://localhost:5000/api
REACT_APP_GOOGLE_CLIENT_ID=your_google_client_id
```

## 📊 API Endpoints

- `POST /api/auth/google` - Google OAuth authentication
- `GET /api/users/profile` - Get user profile
- `PUT /api/users/profile` - Update user profile
- `GET /api/data` - Get dashboard data
- `POST /api/data` - Create new data entry

## 🧪 Testing

```bash
# Frontend tests
cd frontend && npm test

# Backend tests
cd backend && npm test
```

## 🚀 Deployment

### Frontend (Vercel)
1. Connect your GitHub repository
2. Configure build settings
3. Deploy automatically on push

### Backend (Render/Heroku)
1. Connect your repository
2. Set environment variables
3. Deploy with auto-restart

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License.

## 🆘 Support

For support, please open an issue in the GitHub repository or contact the development team.

