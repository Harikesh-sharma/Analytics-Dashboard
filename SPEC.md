# Analytical Dashboard - Technical Specification

## 1. Project Overview

**Project Name:** Analytical Dashboard
**Type:** Full-stack Web Application (SPA)
**Core Functionality:** Real-time analytics dashboard with data visualization, user management, reports, and export capabilities
**Target Users:** Business analysts, administrators, and team members who need to monitor KPIs and generate reports

## 2. Tech Stack

- **Frontend:** React 18 (Vite) + Tailwind CSS
- **Charts:** Recharts
- **Backend:** Node.js + Express.js
- **Database:** MongoDB with Mongoose ODM
- **Authentication:** JWT-based with bcrypt password hashing
- **Real-time:** Socket.io for WebSocket connections
- **Export:** xlsx (Excel), jspdf (PDF), csv parser
- **State Management:** React Context API
- **HTTP Client:** Axios
- **Icons:** Lucide React
- **Forms:** React Hook Form
- **Notifications:** React Hot Toast

## 3. UI/UX Specification

### Color Palette
- **Primary:** #3B82F6 (Blue-500)
- **Primary Dark:** #2563EB (Blue-600)
- **Secondary:** #10B981 (Emerald-500)
- **Accent:** #8B5CF6 (Violet-500)
- **Background Light:** #F8FAFC (Slate-50)
- **Background Dark:** #0F172A (Slate-900)
- **Surface Light:** #FFFFFF
- **Surface Dark:** #1E293B (Slate-800)
- **Text Light:** #1E293B (Slate-800)
- **Text Dark:** #F1F5F9 (Slate-100)
- **Border Light:** #E2E8F0 (Slate-200)
- **Border Dark:** #334155 (Slate-700)
- **Error:** #EF4444 (Red-500)
- **Warning:** #F59E0B (Amber-500)
- **Success:** #10B981 (Emerald-500)

### Typography
- **Font Family:** Inter (Google Fonts)
- **Headings:** 
  - H1: 32px, font-weight 700
  - H2: 24px, font-weight 600
  - H3: 20px, font-weight 600
  - H4: 16px, font-weight 600
- **Body:** 14px, font-weight 400
- **Small:** 12px, font-weight 400

### Layout Structure
- **Sidebar:** 256px width (collapsed: 80px)
- **Navbar:** 64px height
- **Content Area:** Fluid, max-width 1440px
- **Cards:** Border-radius 12px, soft shadows
- **Spacing Scale:** 4px base (4, 8, 12, 16, 24, 32, 48, 64)

### Responsive Breakpoints
- Mobile: < 640px
- Tablet: 640px - 1024px
- Desktop: > 1024px

### Components
- **Buttons:** Primary (blue), Secondary (gray), Danger (red), Success (green)
- **Inputs:** Rounded-lg, focus ring, error states
- **Cards:** Elevated with soft shadows, hover lift effect
- **Tables:** Striped rows, sortable headers, pagination
- **Modals:** Centered, backdrop blur, slide-in animation
- **Toasts:** Bottom-right, auto-dismiss, colored by type
- **Skeleton Loaders:** Pulse animation during loading

### Animations
- **Page Transitions:** Fade in (200ms ease)
- **Card Hover:** Transform scale(1.02), shadow increase
- **Button Click:** Scale(0.98)
- **Sidebar Toggle:** Slide (300ms ease-in-out)
- **Modal:** Fade + scale (200ms)

## 4. Functionality Specification

### Authentication System
- JWT tokens with 24-hour expiration
- Refresh token mechanism
- Protected route middleware
- Role-based access control (Admin, User)
- Password hashing with bcrypt (12 rounds)
- Login/Register/Logout functionality

### Dashboard Features
- **KPI Cards:** Total Revenue, Active Users, Conversion Rate, Sales Today
- **Charts:**
  - Line Chart: Revenue over time (last 12 months)
  - Bar Chart: Monthly sales comparison
  - Pie Chart: User distribution by role
  - Area Chart: Traffic trends
- **Filters:** Date range, user, status
- **Real-time:** WebSocket updates every 5 seconds
- **Theme:** Dark/Light mode toggle with persistence

### Reports Features
- Paginated data table (10, 25, 50 per page)
- Column sorting (asc/desc)
- Search functionality
- Date range filtering
- Export: CSV, Excel (.xlsx), PDF
- Summary statistics header

### Users Management (Admin Only)
- CRUD operations for users
- Role assignment (Admin, User)
- Status toggle (Active/Inactive)
- Search by name/email
- Bulk actions

### Profile Features
- View profile information
- Edit name/email
- Change password
- Avatar upload with preview
- Activity log display

### Settings Features
- Theme preference toggle
- Notification preferences
- API key management (admin)
- Dashboard refresh interval
- System settings (admin only)

## 5. Database Schema

### User Model
```
{
  _id: ObjectId,
  name: String (required, 2-50 chars),
  email: String (required, unique, valid email),
  password: String (required, hashed),
  role: String (enum: ['admin', 'user'], default: 'user'),
  avatar: String (URL),
  isActive: Boolean (default: true),
  createdAt: Date,
  updatedAt: Date
}
```

### ActivityLog Model
```
{
  _id: ObjectId,
  userId: ObjectId (ref: User),
  action: String,
  description: String,
  ipAddress: String,
  createdAt: Date
}
```

### Analytics Model
```
{
  _id: ObjectId,
  date: Date,
  revenue: Number,
  sales: Number,
  activeUsers: Number,
  conversionRate: Number,
  traffic: Number,
  createdAt: Date
}
```

## 6. API Endpoints

### Auth Routes
- POST /api/auth/register
- POST /api/auth/login
- POST /api/auth/logout
- GET /api/auth/me
- PUT /api/auth/profile
- PUT /api/auth/change-password

### User Routes (Admin)
- GET /api/users
- GET /api/users/:id
- POST /api/users
- PUT /api/users/:id
- DELETE /api/users/:id
- PUT /api/users/:id/toggle-status

### Analytics Routes
- GET /api/analytics/dashboard
- GET /api/analytics/kpis
- GET /api/analytics/charts
- GET /api/analytics/reports
- POST /api/analytics/generate-mock

### Activity Routes
- GET /api/activities
- GET /api/activities/user/:userId

## 7. Project Structure

```
/analytical-dashboard
├── /client (React Frontend)
│   ├── /src
│   │   ├── /components
│   │   │   ├── /common (Button, Input, Card, Modal, Table, etc.)
│   │   │   ├── /layout (Sidebar, Navbar, Layout)
│   │   │   ├── /charts (LineChart, BarChart, PieChart, AreaChart)
│   │   │   └── /features (AuthForms, UserForms, FilterPanel)
│   │   ├── /pages
│   │   │   ├── Login.jsx
│   │   │   ├── Register.jsx
│   │   │   ├── Dashboard.jsx
│   │   │   ├── Reports.jsx
│   │   │   ├── Users.jsx
│   │   │   ├── Profile.jsx
│   │   │   └── Settings.jsx
│   │   ├── /context
│   │   │   ├── AuthContext.jsx
│   │   │   └── ThemeContext.jsx
│   │   ├── /hooks
│   │   ├── /services
│   │   │   ├── api.js
│   │   │   ├── authService.js
│   │   │   ├── userService.js
│   │   │   └── analyticsService.js
│   │   ├── /utils
│   │   ├── /data (mock data)
│   │   ├── App.jsx
│   │   ├── main.jsx
│   │   └── index.css
│   ├── index.html
│   ├── package.json
│   ├── vite.config.js
│   └── tailwind.config.js
├── /server (Node.js Backend)
│   ├── /config
│   │   └── db.js
│   ├── /controllers
│   │   ├── authController.js
│   │   ├── userController.js
│   │   └── analyticsController.js
│   ├── /middleware
│   │   ├── authMiddleware.js
│   │   └── roleMiddleware.js
│   ├── /models
│   │   ├── User.js
│   │   ├── ActivityLog.js
│   │   └── Analytics.js
│   ├── /routes
│   │   ├── authRoutes.js
│   │   ├── userRoutes.js
│   │   └── analyticsRoutes.js
│   ├── /utils
│   │   ├── generateMockData.js
│   │   └── exportUtils.js
│   ├── server.js
│   └── package.json
├── README.md
├── .env.example
└── SPEC.md
```

## 8. Acceptance Criteria

### Authentication
- [ ] User can register with name, email, password
- [ ] User can login with email and password
- [ ] JWT token is stored and sent with requests
- [ ] Protected routes redirect to login
- [ ] Admin routes are protected for non-admin users

### Dashboard
- [ ] KPI cards display with real data
- [ ] All 4 chart types render correctly
- [ ] Filters update chart data
- [ ] Real-time updates work via WebSocket
- [ ] Dark/Light mode toggle works
- [ ] Responsive on mobile devices

### Reports
- [ ] Table displays with pagination
- [ ] Search filters results
- [ ] Sorting works on all columns
- [ ] Export to CSV downloads file
- [ ] Export to Excel downloads file
- [ ] Export to PDF downloads file

### Users (Admin)
- [ ] List all users with pagination
- [ ] Create new user with validation
- [ ] Edit existing user
- [ ] Delete user with confirmation
- [ ] Toggle user status
- [ ] Search by name/email

### Profile
- [ ] Display user info
- [ ] Edit name/email
- [ ] Change password with validation
- [ ] Upload avatar
- [ ] View activity logs

### Settings
- [ ] Toggle theme
- [ ] Save notification preferences
- [ ] Manage API keys (admin)
- [ ] Set dashboard refresh interval