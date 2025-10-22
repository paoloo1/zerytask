# ZeryTask - Micro-Tasks Platform

## Project Overview
ZeryTask is a comprehensive micro-tasks platform where users earn money by completing simple tasks like watching advertisements, clicking links, testing applications, and filling out surveys. The platform features a modern dark theme UI with bilingual support (English/French) and includes a full admin panel for managing tasks, advertisements, and withdrawal requests.

## Features

### User Features
- **Authentication**: Secure registration and login with JWT tokens and bcrypt password hashing
- **Dashboard**: View balance, total earnings, tasks completed, and pending withdrawals with embedded ads
- **Tasks**: Browse and complete micro-tasks earning $0.01 - $0.50 per task
- **Withdrawals**: Request withdrawals with $8.00 minimum threshold via PayPal, crypto, or bank transfer
- **Referrals**: Earn $0.50 bonus for each friend who signs up with your referral code
- **Bilingual**: Full support for English and French languages with instant switching

### Admin Features
- **Task Management**: Create and manage tasks with bilingual titles/descriptions
- **Ad Management**: Create and manage advertisements with placement targeting
- **Withdrawal Management**: Approve or reject pending withdrawal requests
- **Secure Access**: Admin-only routes protected by JWT middleware

## Technical Stack

### Frontend
- **React** with TypeScript
- **Wouter** for routing
- **TanStack Query** for data fetching and state management
- **Tailwind CSS** with custom design tokens
- **Shadcn UI** components
- **Bilingual support** with i18n context

### Backend
- **Express.js** server
- **JWT** authentication with bcrypt password hashing
- **In-memory storage** (can be upgraded to PostgreSQL)
- **RESTful API** with full CRUD operations
- **Middleware** for auth and admin authorization

## API Endpoints

### Public Endpoints
- `POST /api/register` - Register new user
- `POST /api/login` - Login user/admin
- `GET /api/ads` - Get active advertisements

### Protected User Endpoints (requires JWT token)
- `GET /api/stats` - Get user statistics (balance, earnings, tasks completed)
- `GET /api/tasks` - Get available tasks for user
- `POST /api/tasks/complete` - Complete a task and receive reward
- `GET /api/transactions` - Get user transaction history
- `POST /api/withdraw` - Request a withdrawal
- `GET /api/withdrawals` - Get user withdrawal requests
- `GET /api/referrals` - Get user referral statistics

### Admin Endpoints (requires admin JWT token)
- `GET /api/admin/tasks` - Get all tasks
- `POST /api/admin/tasks` - Create new task
- `GET /api/admin/ads` - Get all ads
- `POST /api/admin/ads` - Create new ad
- `GET /api/admin/withdrawals` - Get all withdrawal requests
- `PATCH /api/admin/withdrawals/:id` - Update withdrawal status
- `POST /api/admin/create` - Create new admin account

## Project Structure

```
├── client/
│   ├── src/
│   │   ├── components/
│   │   │   ├── ui/           # Shadcn UI components
│   │   │   ├── Navbar.tsx    # Main navigation
│   │   │   └── LanguageSwitcher.tsx
│   │   ├── contexts/
│   │   │   ├── AuthContext.tsx      # Authentication state
│   │   │   └── LanguageContext.tsx  # i18n state
│   │   ├── lib/
│   │   │   ├── i18n.ts              # Translations
│   │   │   └── queryClient.ts       # TanStack Query config
│   │   ├── pages/
│   │   │   ├── Landing.tsx
│   │   │   ├── Login.tsx
│   │   │   ├── Register.tsx
│   │   │   ├── Dashboard.tsx
│   │   │   ├── Tasks.tsx
│   │   │   ├── Withdraw.tsx
│   │   │   ├── Referrals.tsx
│   │   │   └── Admin.tsx
│   │   └── App.tsx
│   └── index.html
├── server/
│   ├── routes.ts    # API endpoints
│   ├── storage.ts   # In-memory storage
│   └── index.ts
├── shared/
│   └── schema.ts    # Shared TypeScript types and Zod schemas
└── design_guidelines.md
```

## Getting Started

### Creating an Admin Account
To access the admin panel, first create an admin account by making a POST request:

```bash
curl -X POST http://localhost:5000/api/admin/create \
  -H "Content-Type: application/json" \
  -d '{"username":"admin","password":"admin123"}'
```

Then login at `/login` with these credentials. The admin panel will be accessible at `/admin`.

### Default Sample Data
The application comes with pre-seeded sample data:
- 4 sample tasks (view ad, click link, test app, survey)
- 1 sample advertisement for the dashboard

### User Flow
1. **Register**: Create account at `/register` (optionally with referral code)
2. **Dashboard**: View balance and stats at `/dashboard`
3. **Complete Tasks**: Browse and complete tasks at `/tasks`
4. **Earn Money**: Watch balance increase with each completed task
5. **Withdraw**: Request withdrawal at `/withdraw` when balance reaches $8.00
6. **Refer Friends**: Share referral link at `/referrals` to earn $0.50 per signup

## Design System

### Colors
- **Primary**: Teal/Green (#45d9b8) - Associated with earnings and success
- **Dark Background**: Deep blue-gray for modern dark aesthetic
- **Gradients**: Used for cards, buttons, and accents
- **Semantic Colors**: Green for earnings, yellow for pending, red for errors

### Typography
- **Sans**: Inter - Clean and modern for UI
- **Display**: Space Grotesk - Bold headings and monetary values

### Components
- Cards with subtle elevation and hover effects
- Gradient buttons with primary actions
- Badges for rewards and status indicators
- Progress bars for withdrawal thresholds
- Responsive grid layouts

## Security Features
- JWT token-based authentication
- Bcrypt password hashing (10 rounds)
- Protected routes with middleware
- Admin-only endpoints
- Input validation with Zod schemas
- Authorization headers for API requests
- **Sanitized DTOs**: PublicUser and PublicAdmin types prevent password hash exposure to client
- All auth responses strip sensitive fields before serialization

## Future Enhancements
- PostgreSQL database integration
- Real payment processing (PayPal, Stripe)
- Email verification
- Task verification/fraud prevention
- Premium membership tier
- Analytics dashboard
- Email notifications
- Task categories and filtering
- User profiles and avatars
