# Profile Management Guide

## Overview
All users (Admin, Worker, and User) now have access to a comprehensive profile page where they can:
- View and edit their personal information
- Update contact details
- Admins can create additional administrator accounts

## Access Profile Page

Click on your name in the top-right corner of the navigation bar to access your profile.

URL: `/profile`

## Profile Features

### For All Users

#### View Profile Information
- Full Name
- Email Address (read-only)
- Phone Number
- City
- Role Badge (Admin/Worker/User)
- Member Since date

#### Edit Profile
1. Click "Edit Profile" button
2. Update your information:
   - Full Name
   - Phone Number
   - City
3. Click "Save Changes" or "Cancel"

### For Admins Only

#### Admin Management Section
Admins have an additional section to manage administrator accounts.

#### Add New Admin
1. Navigate to your profile page
2. Scroll to "Admin Management" section
3. Click "Add Admin" button
4. Fill in the new admin details:
   - Full Name (required)
   - Email Address (required)
   - Password (required, minimum 6 characters)
   - Phone Number (optional)
   - City (optional)
5. Click "Create Admin Account"

#### View All Admins
- See a list of all administrator accounts
- View admin name, email, and city
- See when each admin was added
- Current user is marked with "You" tag

## Database Setup

Run the additional migration:
```sql
-- Copy content from: supabase/migrations/20251117000001_admin_management.sql
```

This adds policies for:
- Admins to create profiles for new users
- Admins to update any profile

## Features by Role

### Admin Profile Features
✅ Edit personal profile
✅ View all personal information
✅ Create new admin accounts
✅ View list of all admins
✅ See admin account creation dates

### Worker Profile Features
✅ Edit personal profile
✅ View all personal information
✅ Update phone and city
✅ See account information notice

### User Profile Features
✅ Edit personal profile
✅ View all personal information
✅ Update phone and city
✅ See account information notice

## Security

### Row Level Security
- Users can only update their own profile
- Admins can update any profile (for admin creation workflow)
- All users can view profiles (needed for task assignments)

### Validation
- Email cannot be changed (security measure)
- Password minimum 6 characters for new admins
- Role is set automatically and cannot be changed via UI

## Use Cases

### Admin Creates Another Admin
1. Super admin logs in
2. Goes to profile page
3. Clicks "Add Admin"
4. Enters new admin details
5. New admin can immediately log in

### Worker Updates Contact Info
1. Worker logs in
2. Goes to profile page
3. Clicks "Edit Profile"
4. Updates phone number and city
5. Saves changes

### User Keeps Profile Current
1. User logs in
2. Goes to profile page
3. Updates personal information
4. Helps with better communication for complaints

## Important Notes

### Admin Creation
- New admins are created with immediate access
- They receive the credentials you provide
- No email confirmation required (for quick setup)
- Consider implementing email notifications separately

### Email Verification
- By default, Supabase may require email confirmation
- For production, configure email templates in Supabase dashboard
- For development, disable email confirmation in Supabase Auth settings

### Profile Trigger
- Profile is automatically created on signup via database trigger
- Phone and city are updated after account creation
- If profile update fails, main account is still created

## Troubleshooting

### "Error creating admin"
- Check if email already exists
- Verify admin has proper permissions in database
- Check Supabase logs for detailed error

### Profile not updating
- Ensure you're logged in
- Check RLS policies are applied
- Verify internet connection

### Can't see "Add Admin" button
- Only visible to users with 'admin' role
- Check your role in the profile page
- Contact super admin if you should have access

## Next Steps

Potential enhancements:
1. Add profile picture upload
2. Email notifications for new admin accounts
3. Admin approval workflow
4. Ability to deactivate/remove admins
5. Role change functionality
6. Activity logs for admin actions
7. Two-factor authentication
