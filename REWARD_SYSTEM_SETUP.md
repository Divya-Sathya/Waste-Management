# Reward System Setup Guide

## Overview

The Reward System gamifies user participation by awarding points for actions, granting achievement badges, and displaying a public leaderboard. This encourages active citizenship and consistent engagement with the waste management platform.

## Features Implemented

### 1. Points System
- **Automatic Point Awards:**
  - +10 points when filing a complaint
  - +25 points when complaint is resolved
  - +5 points when providing a rating
- **Manual Bonus Points:**
  - Admins can award custom bonus points to any user
  - Requires description/reason for transparency

### 2. Badge System
- **12 Default Badges** across 5 categories:
  - **Participation:** First Reporter (1), Active Citizen (5), Super Reporter (10), Community Guardian (25), Eco Warrior (50 complaints)
  - **Milestones:** Century Club (100pts), Point Master (500pts), Top Contributor (1000pts)
  - **Quality:** Quality Feedback (4+ avg rating)
  - **Consistency:** 7-Day Streak, 30-Day Streak
  - **Special:** Resolution Hero (manual award)
- **Auto-Awards:** Badges automatically awarded when criteria met
- **Custom Badges:** Admins can create new badge types

### 3. Level System
- Users level up every 100 points
- Formula: `Level = floor(total_points / 100) + 1`
- Displayed prominently in user dashboard

### 4. Leaderboard
- Ranks top 10 users by total points
- Shows level, badge count, and complaints filed
- User's own rank highlighted
- Crown icons for top 3 positions

## Database Schema

### Tables Created

**user_rewards**
```sql
- user_id (uuid, FK to profiles)
- total_points (int, default 0)
- current_level (int, default 1)
- complaints_filed (int, default 0)
- complaints_resolved (int, default 0)
- avg_rating_given (numeric)
- streak_days (int, default 0)
- last_activity_date (date)
```

**badges**
```sql
- id (uuid, PK)
- name (text)
- description (text)
- icon (text, emoji)
- category (text: participation/quality/consistency/milestone/special)
- points_required (int, for milestone badges)
- criteria_type (text: points/complaints_count/rating/streak/custom)
- criteria_value (int)
```

**user_badges** (junction table)
```sql
- user_id (uuid, FK to profiles)
- badge_id (uuid, FK to badges)
- awarded_at (timestamp)
- Primary Key: (user_id, badge_id)
```

**points_history** (audit trail)
```sql
- id (uuid, PK)
- user_id (uuid, FK to profiles)
- points (int)
- action_type (text: complaint_filed/complaint_resolved/rating_given/bonus)
- reference_id (uuid, optional FK)
- description (text)
- created_at (timestamp)
```

### RPC Functions

**award_points(user_id, points, action_type, reference_id, description)**
- Awards points to user
- Creates points_history entry
- Updates user_rewards.total_points
- Recalculates current_level
- Returns success status

**check_and_award_badges(user_id)**
- Checks all badge criteria for user
- Auto-awards eligible badges not yet earned
- Skips custom badges (manual award only)
- Returns newly awarded badges

**update_user_complaint_stats()**
- Trigger function on complaints table
- Fires on INSERT/UPDATE
- Awards points based on action
- Updates complaint stats
- Auto-checks badge eligibility

**get_leaderboard(limit)**
- Returns top users ranked by total_points
- Includes: rank, user info, points, level, badge count, complaints filed
- Default limit: 10

### Triggers

**reward_complaint_actions**
- Fires on complaints table (INSERT, UPDATE)
- Calls update_user_complaint_stats()
- Awards points automatically:
  - New complaint → +10 points
  - Status changed to 'resolved' → +25 points
  - Rating added → +5 points

## Setup Instructions

### Step 1: Run Database Migration

1. Open Supabase Dashboard → SQL Editor
2. Run the migration file:
   ```bash
   supabase/migrations/20251118000005_add_reward_system.sql
   ```
3. Verify tables created:
   ```sql
   SELECT * FROM user_rewards LIMIT 1;
   SELECT * FROM badges;
   SELECT * FROM user_badges LIMIT 1;
   SELECT * FROM points_history LIMIT 1;
   ```

### Step 2: Verify Default Badges

Check that 12 badges were created:
```sql
SELECT name, category, criteria_type, criteria_value 
FROM badges 
ORDER BY category, criteria_value;
```

Expected output:
- 5 participation badges (1, 5, 10, 25, 50 complaints)
- 3 milestone badges (100, 500, 1000 points)
- 1 quality badge (4.0 avg rating)
- 2 consistency badges (7, 30 day streaks)
- 1 special badge (custom)

### Step 3: Test RPC Functions

Test point awarding:
```sql
-- Award 50 bonus points to a user
SELECT * FROM award_points(
  'user_id_here'::uuid,
  50,
  'bonus',
  NULL,
  'Test bonus points'
);

-- Check leaderboard
SELECT * FROM get_leaderboard(10);
```

### Step 4: Test Auto-Triggers

1. Have a user file a complaint
2. Check their points increased by 10:
   ```sql
   SELECT total_points FROM user_rewards WHERE user_id = 'user_id_here';
   ```
3. Have admin mark complaint as resolved
4. Check user's points increased by 25
5. Have user rate the resolution
6. Check user's points increased by 5

### Step 5: Verify Badge Auto-Awards

File 1 complaint as a new user:
```sql
-- Should automatically earn "First Reporter" badge
SELECT b.name, ub.awarded_at 
FROM user_badges ub
JOIN badges b ON b.id = ub.badge_id
WHERE ub.user_id = 'user_id_here';
```

## User Interface

### User View: RewardsPage (/rewards)

**Stats Cards:**
- Total Points (yellow gradient)
- Current Level (purple gradient)
- Badges Earned (blue gradient)
- Leaderboard Rank (green gradient)

**Tabs:**
1. **Overview:** Level progress bar, recent achievements
2. **Badges:** All badges with progress bars for locked ones
3. **Leaderboard:** Top 10 users with ranks
4. **History:** Last 20 point transactions

**Educational Section:**
- "How to Earn Points" with clear point values
- Encourages user engagement

### Admin View: AdminRewardsPage (/admin-rewards)

**Stats Dashboard:**
- Active Users count
- Total Points distributed
- Total Badges available
- Awards Given count

**Tabs:**
1. **User Rewards:** Table with all users, points, level, badges
   - "Award Points" button for each user
2. **Badges:** Grid view of all badge types
   - Shows criteria and category
3. **Recent Awards:** Feed of badge awards

**Admin Actions:**
- Create new badge types
- Award bonus points with reason
- View user statistics

## Testing Checklist

### Automatic Point Awards
- [ ] File complaint → +10 points
- [ ] Complaint resolved → +25 points  
- [ ] Give rating → +5 points
- [ ] Points appear in history

### Badge System
- [ ] First complaint → "First Reporter" badge
- [ ] 5 complaints → "Active Citizen" badge
- [ ] 100 points → "Century Club" badge
- [ ] 4.0+ avg rating → "Quality Feedback" badge
- [ ] Badge progress bars update correctly
- [ ] Earned badges show with gradient background

### Leaderboard
- [ ] Top 10 users displayed
- [ ] Sorted by total_points descending
- [ ] Current user highlighted
- [ ] Crown icons for top 3
- [ ] Rank numbers displayed correctly

### Level System
- [ ] 0-99 points = Level 1
- [ ] 100-199 points = Level 2
- [ ] 200-299 points = Level 3
- [ ] Progress bar shows correct percentage

### Admin Features
- [ ] Create custom badge
- [ ] Award bonus points to user
- [ ] View all user stats
- [ ] See recent badge awards
- [ ] New badge appears in user view

### Navigation
- [ ] Users see "Rewards" menu item
- [ ] Admins see "Reward Management" menu item
- [ ] Routes work correctly
- [ ] Icons display properly

## Point Values Reference

| Action | Points | Trigger |
|--------|--------|---------|
| File Complaint | +10 | Automatic |
| Complaint Resolved | +25 | Automatic |
| Provide Rating | +5 | Automatic |
| Bonus Award | Variable | Manual (Admin) |

## Badge Criteria Reference

| Badge Name | Category | Criteria | Value |
|------------|----------|----------|-------|
| First Reporter | Participation | Complaints | 1 |
| Active Citizen | Participation | Complaints | 5 |
| Super Reporter | Participation | Complaints | 10 |
| Community Guardian | Participation | Complaints | 25 |
| Eco Warrior | Participation | Complaints | 50 |
| Century Club | Milestone | Points | 100 |
| Point Master | Milestone | Points | 500 |
| Top Contributor | Milestone | Points | 1000 |
| Quality Feedback | Quality | Avg Rating | 4.0 |
| 7-Day Streak | Consistency | Streak | 7 |
| 30-Day Streak | Consistency | Streak | 30 |
| Resolution Hero | Special | Custom | Manual |

## Troubleshooting

### Points Not Awarded
1. Check trigger exists: `SELECT * FROM pg_trigger WHERE tgname = 'reward_complaint_actions';`
2. Check user_rewards entry exists for user
3. Check points_history for transaction log
4. Verify RLS policies allow user to read their rewards

### Badges Not Auto-Awarding
1. Verify check_and_award_badges() is called in trigger
2. Check badge criteria matches user stats
3. Ensure badge not already awarded (unique constraint)
4. Check user_rewards stats are updating correctly

### Leaderboard Empty
1. Check if any users have points > 0
2. Verify get_leaderboard() function exists
3. Test function directly: `SELECT * FROM get_leaderboard(10);`
4. Check RLS policies on user_rewards table

### Level Not Updating
1. Check award_points() function updates current_level
2. Formula: `floor(NEW.total_points / 100) + 1`
3. Verify total_points is incrementing correctly

## Future Enhancements

### Potential Features
- Weekly/monthly challenges
- Team competitions
- Seasonal leaderboard resets
- Badge rarity tiers (common/rare/legendary)
- Social sharing of achievements
- Redemption rewards (points → prizes)
- Activity streaks (login daily)
- Referral bonuses

### Performance Optimizations
- Cache leaderboard (refresh hourly)
- Batch badge checks (run nightly)
- Paginate points history
- Index optimization for large datasets

## Integration Notes

### Works With
- Complaint Tracking System (triggers on complaint actions)
- User Authentication (profiles table)
- Analytics Dashboard (can add reward metrics)

### Dependencies
- Supabase PostgreSQL database
- RLS policies enabled
- profiles table with user data
- complaints table for triggers

## Support

For issues or questions:
1. Check Supabase logs for errors
2. Verify migration ran successfully
3. Test RPC functions directly in SQL Editor
4. Review RLS policies for permission issues
5. Check browser console for frontend errors

---

**Migration File:** `supabase/migrations/20251118000005_add_reward_system.sql`  
**User Page:** `src/pages/RewardsPage.tsx`  
**Admin Page:** `src/pages/AdminRewardsPage.tsx`  
**Routes:** `/rewards` (user), `/admin-rewards` (admin)  
**Navigation:** Trophy icon (user), Award icon (admin)
