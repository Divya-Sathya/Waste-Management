# Quick Start Guide

## 🚀 Getting Started

### 1. Database Setup
Run this SQL in your Supabase SQL Editor:
```sql
-- Copy content from: supabase/migrations/20251117000000_add_auth_and_roles.sql
```

### 2. Environment Setup
Create `.env` file (use `.env.example` as reference):
```env
VITE_SUPABASE_URL=https://your-project-id.supabase.co
VITE_SUPABASE_ANON_KEY=your-anon-key-here
```

### 3. Install & Run
```bash
npm install
npm run dev
```

## 📱 User Roles

### 👤 User (Citizen)
- Report waste issues
- Track complaint status
- Dashboard: `/user-dashboard`

### 👷 Worker
- View assigned tasks
- Track and complete tasks
- Dashboard: `/worker-dashboard`

### 👨‍💼 Admin
- Create and assign tasks
- Manage workers
- Monitor all complaints
- Dashboard: `/admin-dashboard`

## 🔐 First Time Setup

1. Go to `http://localhost:5173/signup`
2. Create an **Admin** account first
3. Create a **Worker** account for testing
4. Create a **User** account for testing

## 🎯 Test Flow

1. **Admin**: Login → Create task → Assign to worker
2. **Worker**: Login → View task → Start → Complete
3. **User**: Login → Report issue → Track status
4. **Admin**: Review complaints → Update status

## 📄 Key Files Created

- `src/contexts/AuthContext.tsx` - Authentication logic
- `src/components/ProtectedRoute.tsx` - Route guards
- `src/pages/LoginPage.tsx` - Login UI
- `src/pages/SignupPage.tsx` - Registration UI
- `src/pages/AdminDashboardPage.tsx` - Admin dashboard
- `src/pages/WorkerDashboardPage.tsx` - Worker dashboard
- `src/pages/UserDashboardPage.tsx` - User dashboard
- `supabase/migrations/20251117000000_add_auth_and_roles.sql` - Database schema

## 🔧 Features

### Admin Can:
✅ Create waste collection tasks
✅ Assign tasks to workers
✅ Set priority levels
✅ Track all tasks and complaints
✅ Manage worker assignments

### Worker Can:
✅ View assigned tasks
✅ Update task status (start/complete)
✅ See task details and deadlines
✅ Track personal task history

### User Can:
✅ Report waste issues
✅ Set priority for reports
✅ Track complaint status
✅ Delete pending reports
✅ View complaint history

## 🔒 Security Features

- Row Level Security (RLS) enabled
- Role-based access control
- Protected routes
- Automatic profile creation
- Secure password authentication

## 📞 Support

For detailed setup instructions, see `AUTH_SETUP.md`
