# Authentication Setup Guide

## Overview
This application now has role-based authentication with three user types:
- **Admin**: Create and assign waste management tasks, manage workers
- **Worker**: View and track assigned tasks
- **User**: Report waste issues and track complaints

## Setup Instructions

### 1. Run the Database Migration

Go to your Supabase project dashboard:
1. Navigate to **SQL Editor**
2. Run the migration file: `supabase/migrations/20251117000000_add_auth_and_roles.sql`
3. This will create:
   - `profiles` table for user data
   - `tasks` table for waste management assignments
   - Row Level Security policies
   - Trigger to auto-create profiles on signup

### 2. Configure Environment Variables

Make sure your `.env` file has:
```
VITE_SUPABASE_URL=https://your-project-id.supabase.co
VITE_SUPABASE_ANON_KEY=your-anon-key-here
```

### 3. Enable Email Authentication in Supabase

1. Go to **Authentication** > **Providers** in Supabase dashboard
2. Enable **Email** provider
3. Configure email templates if needed

### 4. Start the Application

```bash
npm run dev
```

## Features

### Admin Features
- **Admin Dashboard** (`/admin-dashboard`)
  - View all tasks with status
  - Create new waste collection tasks
  - Assign tasks to workers
  - Set priority levels (low, medium, high, urgent)
  - Track task completion
  - View statistics (total tasks, pending, completed)

- **Access to all pages**:
  - Collection tracking
  - Worker management
  - Complaint management
  - Facilities

### Worker Features
- **Worker Dashboard** (`/worker-dashboard`)
  - View assigned tasks
  - Start tasks (change status to "in progress")
  - Mark tasks as complete
  - View task details (location, waste type, quantity)
  - Track personal statistics

### User Features
- **User Dashboard** (`/user-dashboard`)
  - Report waste issues
  - Track complaint status
  - View complaint history
  - Delete pending complaints
  - Set priority for reports

## Authentication Flow

### Sign Up
1. Navigate to `/signup`
2. Enter full name, email, and password
3. Select role (Citizen/Worker/Administrator)
4. Account is created and profile is auto-generated

### Sign In
1. Navigate to `/login`
2. Enter email and password
3. Redirected to role-specific dashboard

### Sign Out
- Click the "Logout" button in the navigation bar

## Database Schema

### profiles
- Extends `auth.users` with additional fields
- Stores role, name, phone, city

### tasks
- Waste management assignments
- Links admin (assigned_by) to worker (assigned_to)
- Tracks status: pending → assigned → in_progress → completed

### complaints (updated)
- Now linked to user profiles
- Users can create and track their own complaints
- Admins can update all complaints

## Security

### Row Level Security (RLS)
- All tables have RLS enabled
- Users can only see/edit their own data
- Role-based policies enforce permissions
- Admins have elevated access

### Route Protection
- All main routes require authentication
- Role-based route guards prevent unauthorized access
- Automatic redirect to appropriate dashboard based on role

## Testing the Application

### Create Test Accounts

1. **Admin Account**:
   - Sign up with role "Administrator"
   - Access admin dashboard to create tasks

2. **Worker Account**:
   - Sign up with role "Worker"
   - Will see assigned tasks in worker dashboard

3. **User Account**:
   - Sign up with role "Citizen"
   - Can report waste issues

### Test Workflow

1. **Admin** creates a task and assigns it to a worker
2. **Worker** logs in, sees the task, starts it, and completes it
3. **User** reports a waste issue
4. **Admin** views the complaint and can update its status

## Troubleshooting

### "No tasks assigned yet"
- Admin needs to create and assign tasks first
- Make sure worker email matches the assigned worker

### "Profile not found"
- Ensure the trigger `on_auth_user_created` is working
- Check that profiles table exists
- Manually insert profile if needed

### Authentication errors
- Check Supabase URL and anon key in `.env`
- Verify email provider is enabled
- Check browser console for specific errors

## Next Steps

1. Add email verification
2. Implement password reset
3. Add profile editing
4. Add file uploads for complaints
5. Add real-time notifications
6. Implement task comments/notes
7. Add geolocation for tasks and complaints
