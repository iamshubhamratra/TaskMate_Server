# TaskMate

[![License: ISC](https://img.shields.io/badge/License-ISC-blue.svg)](https://opensource.org/licenses/ISC)
[![Node.js](https://img.shields.io/badge/Node.js-18+-green.svg)](https://nodejs.org/)
[![React](https://img.shields.io/badge/React-19+-blue.svg)](https://reactjs.org/)
[![MongoDB](https://img.shields.io/badge/MongoDB-8+-green.svg)](https://www.mongodb.com/)
[![Next.js](https://img.shields.io/badge/Next.js-15+-black.svg)](https://nextjs.org/)

A modern, full-stack MERN application for seamless team collaboration and management. TaskMate empowers users to create, join, and manage teams with robust authentication, real-time features, and an intuitive user interface.

## 📋 Table of Contents

- [✨ Demo](#-demo)
- [🌟 Features](#-features)
- [🚀 Quick Start](#-quick-start)
- [📖 Usage](#-usage)
- [🔧 API Reference](#-api-reference)
- [🏗️ Project Structure](#️-project-structure)
- [🛠️ Technologies Used](#️-technologies-used)
- [🚀 Deployment](#-deployment)
- [🤝 Contributing](#-contributing)
- [📞 Support](#-support)
- [🙏 Acknowledgments](#-acknowledgments)

## ✨ Demo

![TaskMate Preview](./public/images/taskmate-preview.png)

![SignUp Page](./public/images/signup-page.png)

![Dashboard Page](./public/images/dashboard-page.png)

![Teams Page](./public/images/teams-page.png)

![Profile Page](./public/images/profile-page.png)

## 🌟 Features

- **🔐 Secure Authentication**: JWT-based login/signup with OTP verification and password reset
- **👥 Team Management**: Create, join, update, and delete teams with unique keys
- **📧 Email Notifications**: Automated OTP and notification emails via Nodemailer
- **🎨 Modern UI/UX**: Responsive design with animations, dark mode, and accessibility
- **📊 Real-time Collaboration**: Built for team productivity and communication
- **🛡️ Security First**: Bcrypt password hashing, CORS configuration, and input validation
- **📱 Mobile Responsive**: Optimized for all devices with Tailwind CSS
- **🔍 Advanced Search**: Find and join teams easily
- **📈 Analytics Ready**: Integrated with charting libraries for future analytics

## 🚀 Quick Start

### Prerequisites

- **Node.js** (v18 or higher)
- **MongoDB** (local installation or cloud service like MongoDB Atlas)
- **npm** or **yarn**

### Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/iamshubhamratra/TaskMate_Server.git
   cd taskmate-production
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Set up environment variables:**
   Create a `.env` file in the root directory:
   ```env
   MONGO_URI=mongodb://localhost:27017/taskmate
   JWT_SECRET=your-super-secret-jwt-key-here
   PORT=8080
   NODE_ENV=development
   ```

   > **Security Note:** Never commit your `.env` file to version control. Use strong, unique secrets for production.

4. **Start MongoDB:**
   Ensure MongoDB is running locally or update `MONGO_URI` for your cloud instance.

5. **Run the application:**
   ```bash
   npm run dev
   ```

6. **Open your browser:**
   Navigate to `http://localhost:3000`

## 📖 Usage

1. **Sign Up/Login:** Create an account or log in with existing credentials.
2. **Dashboard:** Access your personalized team management interface.
3. **Team Operations:** Create, join, update, or delete teams from the teams page.
4. **Profile Management:** Update your profile information and settings.
5. **Collaboration:** Work with team members in real-time.

## 📋 Prerequisites

- Node.js (v18 or higher)
- MongoDB (local or cloud instance like MongoDB Atlas)
- npm or yarn package manager
- Git

## 🚀 Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/iamshubhamratra/TaskMate_Server.git
   cd taskmate-production
   ```

2. **Install backend dependencies:**
   ```bash
   cd taskmate-Backend
   npm install
   ```

3. **Install frontend dependencies:**
   ```bash
   cd ../orchids-taskmate-frontend-redesign
   npm install
   ```

4. **Set up environment variables:**

   Create `.env` files in both backend and frontend directories.

   **Backend (.env):**
   ```env
   # Server Configuration
   SERVERPORT=8080
   ORIGIN_URL=http://localhost:8080
   CLIENT_URL=http://localhost:3000

   # Database
   MONGODB_URI=mongodb://localhost:27017/taskmate

   # JWT
   JWT_SECRET=your_super_secret_jwt_key_here

   # Email Configuration
   EMAIL_HOST=smtp.gmail.com
   EMAIL_PORT=587
   EMAIL_USER=your_email@gmail.com
   EMAIL_PASS=your_app_password

   # Environment
   NODE_ENV=development
   ```

   **Frontend (.env.local):**
   ```env
   NEXT_PUBLIC_API_URL=http://localhost:8080/taskmate
   NEXT_PUBLIC_CLIENT_URL=http://localhost:3000
   ```

5. **Start MongoDB:**
   Ensure MongoDB is running locally or update the connection string for cloud instance.

## 🏃‍♂️ Usage

### Development

1. **Start the backend server:**
   ```bash
   cd taskmate-Backend
   npm run dev
   ```

2. **Start the frontend development server:**
   ```bash
   cd orchids-taskmate-frontend-redesign
   npm run dev
   ```

3. **Access the application:**
   - Frontend: [http://localhost:3000](http://localhost:3000)
   - Backend API: [http://localhost:8080/taskmate](http://localhost:8080/taskmate)

### Production

1. **Build the frontend:**
   ```bash
   cd orchids-taskmate-frontend-redesign
   npm run build
   npm start
   ```

2. **Start the backend:**
   ```bash
   cd taskmate-Backend
   npm start
   ```

### Available Scripts

**Backend:**
- `npm start` - Start production server
- `npm run dev` - Start development server with nodemon
- `npm run lint` - Lint code with ESLint
- `npm run format` - Format code with Prettier
- `npm run check` - Run linting and formatting

**Frontend:**
- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm start` - Start production server
- `npm run lint` - Lint code with Next.js ESLint

## 📚 API Documentation

Base URL: `http://localhost:8080/taskmate`

All API responses follow this structure:
```json
{
  "status": "success" | "error",
  "message": "Response description",
  "data": {} // Optional data object
}
```

### Authentication Endpoints

#### POST `/auth/signup`
Create a new user account.
```json
{
  "email": "user@example.com",
  "password": "securepassword"
}
```

#### POST `/auth/login`
Authenticate user and return JWT token.
```json
{
  "email": "user@example.com",
  "password": "securepassword"
}
```

#### POST `/auth/logout`
Logout user and invalidate session.

#### PUT `/auth/reset-password`
Change password for authenticated user.
```json
{
  "oldPassword": "oldpassword",
  "newPassword": "newpassword"
}
```

### Team Management Endpoints

#### GET `/team/list-all-teams`
Get all available teams to join.

#### POST `/team/createTeam`
Create a new team (requires authentication).
```json
{
  "teamName": "My Awesome Team",
  "teamDescription": "Team description",
  "teamPhoto": "https://example.com/photo.jpg"
}
```

#### PUT `/team/updateTeam`
Update team details (admin only).

#### DELETE `/team/deleteTeam`
Delete a team (admin only).

#### POST `/team/searchTeam`
Search for a team by unique key.
```json
{
  "teamKey": "unique-team-key"
}
```

#### POST `/team/join-team`
Join an existing team.

### OTP Endpoints

#### POST `/otp/send-otp`
Send OTP for verification.
```json
{
  "email": "user@example.com",
  "mobile": "1234567890"
}
```

#### POST `/otp/verify-otp`
Verify OTP code.
```json
{
  "email": "user@example.com",
  "otp": "123456"
}
```

For complete API documentation with detailed request/response examples, see the [Backend README](taskmate-Backend/README.md).

## 🏗️ Project Structure

```
taskmate-production/
├── orchids-taskmate-frontend-redesign/     # Next.js Frontend
│   ├── src/
│   │   ├── app/                            # Next.js App Router
│   │   │   ├── dashboard/                  # Dashboard pages
│   │   │   ├── login/                      # Login page
│   │   │   ├── signup/                     # Signup page
│   │   │   ├── forgot-password/            # Password reset
│   │   │   └── ...
│   │   ├── components/                     # Reusable components
│   │   │   ├── ui/                         # UI components (Radix)
│   │   │   ├── landing/                    # Landing page components
│   │   │   └── ...
│   │   ├── context/                        # React contexts
│   │   ├── hooks/                          # Custom hooks
│   │   └── lib/                            # Utilities and API client
│   ├── public/                             # Static assets
│   └── package.json
├── taskmate-Backend/                       # Express.js Backend
│   ├── controllers/                        # Business logic
│   │   ├── authController/                 # Authentication logic
│   │   ├── teamController/                 # Team management
│   │   └── otp/                            # OTP handling
│   ├── models/                             # Mongoose schemas
│   │   ├── userModel.js                    # User schema
│   │   ├── teamModel.js                    # Team schema
│   │   └── otpModel.js                     # OTP schema
│   ├── routes/                             # API routes
│   │   ├── auth/                           # Auth routes
│   │   ├── team/                           # Team routes
│   │   └── otp/                            # OTP routes
│   ├── middleware/                         # Express middleware
│   ├── helper/                             # Utility functions
│   ├── config/                             # Configuration files
│   └── app.js                              # Main application
├── README.md                                # Project documentation
└── .gitignore
```

## 🛠️ Technologies Used

### Frontend
- **Framework**: Next.js 15 with App Router
- **Language**: TypeScript
- **Styling**: Tailwind CSS v4, Radix UI components
- **Animations**: Framer Motion, Motion
- **State Management**: React Context API
- **Forms**: React Hook Form with Zod validation
- **Charts**: Recharts
- **Icons**: Lucide React, Tabler Icons

### Backend
- **Runtime**: Node.js
- **Framework**: Express.js
- **Database**: MongoDB with Mongoose ODM
- **Authentication**: JSON Web Tokens (JWT)
- **Security**: bcrypt, CORS
- **Email**: Nodemailer
- **Logging**: Winston
- **Validation**: Custom validators

### DevOps & Tools
- **Linting**: ESLint, Prettier
- **Version Control**: Git with Husky pre-commit hooks
- **Package Manager**: npm
- **Deployment**: Vercel (Frontend), Railway/Heroku (Backend)

## 🚀 Deployment

### Environment Setup
1. Set `NODE_ENV=production` in your `.env` file.
2. Update `MONGODB_URI` to your production MongoDB instance.
3. Ensure `JWT_SECRET` is a strong, random string.
4. Configure CORS origin for your domain.

### Production Checklist
- [ ] Environment variables configured
- [ ] MongoDB connection tested
- [ ] HTTPS enabled (recommended)
- [ ] CORS origins restricted
- [ ] Rate limiting implemented (optional)
- [ ] Logging configured (optional)

### Example Deployment Commands
```bash
# Using PM2 (recommended for production)
npm install -g pm2
pm2 start app.js --name "taskmate"
pm2 startup
pm2 save
```

## 🤝 Contributing

We welcome contributions! Please follow these steps:

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature-name`
3. Commit changes: `git commit -m 'Add some feature'`
4. Push to branch: `git push origin feature/your-feature-name`
5. Open a Pull Request

### Development Guidelines

- Follow the existing code style
- Write clear, concise commit messages
- Add tests for new features
- Update documentation as needed
- Run `npm run check` before submitting

## 📄 License

This project is licensed under the ISC License - see the [LICENSE](LICENSE) file for details.

## 👨‍💻 Authors

- **Shubham Ratra** - [GitHub](https://github.com/iamshubhamratra)

## 🙏 Acknowledgments

- Next.js team for the amazing framework
- Radix UI for accessible component primitives
- Tailwind CSS for utility-first styling
- MongoDB community for the database

---

**TaskMate** - Empowering teams to collaborate seamlessly. 🚀
