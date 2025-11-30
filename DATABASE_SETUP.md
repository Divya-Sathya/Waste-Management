# Database Setup Instructions

## Step-by-Step Migration Guide

### ⚠️ Run migrations in this EXACT order:

### Step 1: Create Basic Schema and Auth Tables
1. Open Supabase Dashboard → SQL Editor
2. Copy and paste the content from:
   ```
   supabase/migrations/20251117000000_add_auth_and_roles.sql
   ```
3. Click "Run" or press Ctrl+Enter
4. Wait for success message

**This creates:**
- `profiles` table
- `tasks` table  
- RLS policies for basic auth
- Trigger for auto-creating profiles

### Step 2: Add Admin Management Policies
1. In Supabase SQL Editor (same place)
2. Copy and paste the content from:
   ```
   supabase/migrations/20251117000001_admin_management.sql
   ```
3. Click "Run" or press Ctrl+Enter
4. Wait for success message

**This creates:**
- Policy for admins to create other admins
- Policy for admins to update profiles

### Step 3: (Optional) Run Original Schema
If you want sample data and the original tables:
1. In Supabase SQL Editor
2. Copy and paste the content from:
   ```
   supabase/migrations/20251116064122_create_waste_management_schema.sql
   ```
3. Click "Run"

**This creates:**
- Sample facilities
- Sample training modules
- Sample workers
- Sample complaints

---

## Quick Verification

After running migrations, verify in Supabase:

1. **Tables tab** - Should see:
   - ✅ profiles
   - ✅ tasks
   - ✅ complaints
   - ✅ facilities
   - ✅ workers
   - ✅ waste_collections
   - ✅ training_modules
   - ✅ user_progress

2. **Authentication → Policies** - Should see multiple policies for each table

3. **Database → Functions** - Should see:
   - ✅ handle_new_user()
   - ✅ update_updated_at_column()

---

## Test the Setup

1. Start your app: `npm run dev`
2. Go to: `http://localhost:5173/signup`
3. Create an admin account
4. Login and test profile page
5. Try creating another admin

---

## Common Issues

### "relation does not exist"
- You skipped Step 1
- Run migrations in order (Step 1, then Step 2)

### "policy already exists"
- You ran the migration twice
- Safe to ignore, or drop the policy first

### "trigger already exists"  
- You ran Step 1 twice
- Safe to ignore

---

## Reset Database (if needed)

If you need to start over:

1. Go to Supabase Dashboard → Database → Tables
2. Drop tables in this order:
   - tasks
   - user_progress
   - waste_collections
   - complaints
   - workers
   - profiles
   - facilities
   - training_modules

3. Go to Database → Functions → Drop:
   - handle_new_user
   - update_updated_at_column

4. Run all migrations again from Step 1
