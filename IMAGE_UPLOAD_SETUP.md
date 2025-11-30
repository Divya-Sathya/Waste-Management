# Image Upload Feature - Setup Instructions

## ✅ Completed Implementation

The image upload feature has been fully implemented with the following components:

### 1. Database Migration
- File: `supabase/migrations/20251118000001_add_image_storage.sql`
- Added image fields to profiles, tasks, and complaints tables
- Created `task_images` and `complaint_images` tables for multiple images
- Implemented Row Level Security (RLS) policies

### 2. Reusable Components
- **ImageUpload Component** (`src/components/ImageUpload.tsx`)
  - File validation (size and type)
  - Image preview with thumbnail
  - Upload to Supabase Storage
  - Remove uploaded images
  - Support for single or multiple images
  - Circular option for profile pictures

- **ImageGallery Component** (in `ImageUpload.tsx`)
  - Display multiple images in a grid
  - Modal viewer for full-size images
  - Navigate between images with keyboard arrows

### 3. Feature Integration

#### Profile Pictures
- **File**: `src/pages/ProfilePage.tsx`
- Users can upload/change profile pictures
- Avatar displayed in profile card
- Camera button overlay in edit mode
- Circular image preview

#### Complaint Images
- **File**: `src/pages/UserDashboardPage.tsx`
- Citizens can upload images when reporting waste issues
- Multiple images supported
- Images displayed in complaint list
- Helps provide visual evidence of problems

#### Task Images (Before/After)
- **File**: `src/pages/AdminDashboardPage.tsx`
- Admins can upload "before" and "after" images when creating tasks
- Useful for tracking work completion
- Visual comparison of waste sites

## 🔧 Required Setup Steps

### Step 1: Run Database Migration

Execute the SQL migration in your Supabase dashboard:

1. Go to your Supabase project: https://app.supabase.com
2. Navigate to **SQL Editor**
3. Open the file: `supabase/migrations/20251118000001_add_image_storage.sql`
4. Copy the entire contents
5. Paste into SQL Editor and click **Run**

This will add the necessary database fields and tables.

### Step 2: Create Storage Buckets

You need to create three storage buckets in Supabase:

1. Go to **Storage** in your Supabase dashboard
2. Click **New bucket**

#### Create "avatars" bucket:
- **Name**: `avatars`
- **Public**: ✅ Yes (enable public access)
- **File size limit**: 5 MB
- **Allowed MIME types**: `image/jpeg, image/png, image/gif, image/webp`
- Click **Create bucket**

#### Create "task-images" bucket:
- **Name**: `task-images`
- **Public**: ✅ Yes
- **File size limit**: 10 MB
- **Allowed MIME types**: `image/jpeg, image/png, image/gif, image/webp`
- Click **Create bucket**

#### Create "complaint-images" bucket:
- **Name**: `complaint-images`
- **Public**: ✅ Yes
- **File size limit**: 10 MB
- **Allowed MIME types**: `image/jpeg, image/png, image/gif, image/webp`
- Click **Create bucket**

### Step 3: Configure Bucket Policies (Optional but Recommended)

For better security, configure storage policies:

1. Go to **Storage** → Select a bucket → **Policies**
2. Add the following policies for each bucket:

#### For "avatars" bucket:
```sql
-- Allow users to upload their own avatar
CREATE POLICY "Users can upload own avatar"
ON storage.objects FOR INSERT
TO authenticated
WITH CHECK (
  bucket_id = 'avatars' AND
  auth.uid()::text = (storage.foldername(name))[1]
);

-- Allow users to update their own avatar
CREATE POLICY "Users can update own avatar"
ON storage.objects FOR UPDATE
TO authenticated
USING (
  bucket_id = 'avatars' AND
  auth.uid()::text = (storage.foldername(name))[1]
);

-- Allow public read access
CREATE POLICY "Public avatar access"
ON storage.objects FOR SELECT
TO public
USING (bucket_id = 'avatars');
```

#### For "task-images" and "complaint-images":
```sql
-- Allow authenticated users to upload
CREATE POLICY "Authenticated users can upload"
ON storage.objects FOR INSERT
TO authenticated
WITH CHECK (bucket_id = 'task-images');

-- Allow public read access
CREATE POLICY "Public read access"
ON storage.objects FOR SELECT
TO public
USING (bucket_id = 'task-images');
```

(Repeat for `complaint-images`)

## 📝 Usage Guide

### For Users (Citizens)
1. Go to User Dashboard
2. Click "Report Waste Issue"
3. Fill in the complaint form
4. Click the image upload area to add photos
5. Upload up to 10MB per image
6. Submit the complaint

### For Admins
1. Go to Admin Dashboard
2. Click "Create New Task"
3. Fill in task details
4. Optionally upload "Before" and "After" images
5. Assign to a worker
6. Submit the task

### For All Users (Profile Picture)
1. Go to Profile page
2. Click "Edit Profile"
3. Click the camera icon overlay on the avatar
4. Select an image from your device
5. Image will be uploaded and displayed
6. Save the profile

## 🎨 Features

- ✅ Image validation (size and file type)
- ✅ Preview before upload
- ✅ Progress indication during upload
- ✅ Remove uploaded images
- ✅ Multiple image support
- ✅ Responsive design
- ✅ Error handling
- ✅ Circular avatars for profile pictures
- ✅ Gallery view for multiple images
- ✅ Modal viewer with keyboard navigation

## 🔍 Testing Checklist

After completing the setup, test the following:

- [ ] Upload profile picture and verify it displays correctly
- [ ] Remove profile picture and upload a new one
- [ ] Create a complaint with multiple images
- [ ] View complaint images in the list
- [ ] Create a task with before/after images
- [ ] Verify images are stored in correct Supabase buckets
- [ ] Test file size validation (try uploading >10MB file)
- [ ] Test file type validation (try uploading a PDF)
- [ ] Test on mobile devices

## 🚀 Next Steps (Optional Enhancements)

Consider adding these features in the future:

1. **Image Compression**: Compress images before upload to save storage
2. **Drag & Drop**: Add drag-and-drop functionality
3. **Crop Tool**: Allow users to crop images before upload
4. **Video Support**: Allow video uploads for complaints
5. **Image Annotations**: Let users draw/mark areas on images
6. **Automatic Thumbnails**: Generate thumbnails for faster loading
7. **Completion Photos**: Allow workers to upload proof of completion
8. **Image Comparison Slider**: Before/after comparison slider for tasks

## 📞 Troubleshooting

### Images not uploading?
- Check that storage buckets are created correctly
- Verify bucket names match exactly: `avatars`, `task-images`, `complaint-images`
- Ensure buckets are set to "public"
- Check browser console for errors

### Images not displaying?
- Verify the image URL is correct in the database
- Check bucket permissions
- Ensure images are publicly accessible
- Clear browser cache

### Database errors?
- Ensure migration was run successfully
- Check that all columns exist in the tables
- Verify RLS policies are not blocking operations

## 📚 Technical Details

### File Upload Flow
1. User selects file from device
2. Component validates file size and type
3. File is uploaded to Supabase Storage bucket
4. Public URL is generated
5. URL is saved to database
6. Image preview is displayed

### Storage Structure
```
avatars/
  └── {user_id}/
      └── avatar.jpg

task-images/
  └── {task_id}/
      └── before.jpg
      └── after.jpg

complaint-images/
  └── {complaint_id}/
      └── image_1.jpg
      └── image_2.jpg
```

### Database Schema
- `profiles.avatar_url` - Profile picture URL
- `tasks.before_image_url` - Before image URL
- `tasks.after_image_url` - After image URL
- `tasks.completion_image_url` - Completion proof URL
- `complaints.image_url` - Main complaint image URL
- `task_images` table - Multiple images per task
- `complaint_images` table - Multiple images per complaint

---

**Status**: ✅ Ready for testing after completing setup steps
**Last Updated**: 2024
