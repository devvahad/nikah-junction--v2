# nikah-junction--v2
Documentation only. Production code is private to protect live user data and comply with company restrictions. Code review available during interviews.


Nikah Junction — Backend (v2)

Production backend powering nikahjunction.com — a matrimony platform serving 6,700+ registered users, currently being migrated from Firebase to a custom Node.js/Express/MongoDB architecture.

Tech Stack

Runtime: Node.js Framework: Express.js Database: MongoDB + Mongoose Authentication: JWT (Access + Refresh Token Rotation) Storage: Cloudinary (profile image uploads) Architecture: Controller–Service pattern with centralized middleware and error handling

Features Authentication & Authorization

User registration with email verification flow JWT-based login with refresh token rotation Password reset via email Role-Based Access Control (RBAC) — user and admin roles

User Management

User profile creation and updates Secure access control per role

Biodata Module

Create, update and retrieve matrimony biodata profiles Separated from user auth data — users collection handles auth/authorization, biodatas collection stores profile data

Admin Module

Admin dashboard APIs for platform management Profile search, filtering and status management

Architecture

This project follows a Feature-Based Modular Monolith Architecture, where each business domain is isolated inside the modules/ directory

src/ 
├── config/          # Application configuration (DB, env, constants) 
├── errors/          # Custom error classes & error definitions 
├── middlewares/     # Express middlewares (auth, error handler, etc.) 
├── models/          # Shared/global Mongoose models (if any) 
├── modules/         # Feature-based modules (core business logic) 
├── utils/           # Helper utilities & reusable functions 
├── validators/      # Request validation schemas 
├── app.js           # Express app configuration 
└── server.js        # Application entry point

Modules Structure 
modules/
├── auth/
│   ├── auth.routes.js
│   ├── auth.controller.js
│   └── auth.service.js
│
├── biodata/
│   ├── biodata.routes.js
│   ├── biodata.controller.js
│   └── biodata.service.js
│
├── email/
│   ├── email.routes.js
│   ├── email.controller.js
│   └── email.service.js
│
├── login/
│   ├── login.routes.js
│   ├── login.controller.js
│   └── login.service.js
│
├── media/
│   ├── media.routes.js
│   ├── media.controller.js
│   └── media.service.js
│
└── verification/
    ├── verification.routes.js
    ├── verification.controller.js
    └── verification.service.js

Data Design: Migrated from Firestore to MongoDB with a redesigned schema — concerns separated across collections (users for auth/authorization, biodatas for profile data) to improve query efficiency and maintainability.

Getting Started Prerequisites

Node.js v18+ MongoDB (local or Atlas) Cloudinary account

Installation bashgit clone https://github.com/devvahad/nikah-junction-v2.git cd nikah-junction-v2 cd backend npm install

Environment Variables Create a .env file in the root directory:

Application PORT=5000 NODE_ENV=development PROJECT_NAME=Nikah Junction V2

Database MONGO_URI=your_mongodb_connection_string

Authentication (JWT) JWT_SECRET=your_access_token_secret JWT_EXPIRES_IN=7d

Cloudinary (Media Storage) CLOUDINARY_NAME=your_cloud_name CLOUDINARY_KEY=your_api_key CLOUDINARY_SECRET=your_api_secret CLOUDINARY_URL=cloudinary://api_key:api_secret@cloud_name

Email (Gmail SMTP) EMAIL_HOST=smtp.gmail.com EMAIL_PORT=587 EMAIL_USER=your_email@gmail.com EMAIL_PASS=your_app_specific_password

Frontend & CORS FRONTEND_URL=http://localhost:5173 ALLOWED_ORIGINS=http://localhost:5173,http://localhost:3000

Run Locally bash# Development npm run dev

Production npm start

API Overview ModuleBase RouteDescriptionAuth/api/authRegister, login, refresh token, password resetUsers/api/usersProfile managementBiodata/api/biodataMatrimony profile CRUDAdmin/api/adminPlatform management

Related

Frontend (v1 — Live): github.com/devvahad/Nikah-Junction Live Platform: nikahjunction.com
