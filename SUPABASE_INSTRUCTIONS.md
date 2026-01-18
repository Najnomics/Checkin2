# How to Update Admin Password Hash in Supabase

## Step-by-Step Instructions

### 1. Access Supabase Dashboard
- Go to: **https://supabase.com**
- Sign in with your account credentials

### 2. Select Your Project
- Your project URL: `https://jsontnuqndbbtkoectdo.supabase.co`
- Click on your project from the dashboard

### 3. Navigate to Table Editor
- In the left sidebar, click **"Table Editor"** (icon looks like a table/grid)
- Or go to: **SQL Editor** → **Table Editor**

### 4. Open the `settings` Table
- Find and click on the **`settings`** table in the list
- This table stores global system settings

### 5. Find the Settings Row
- Look for the row where:
  - **`id`** column = `'global_settings'`
- There should be columns:
  - `id` (should be 'global_settings')
  - `cutoff_time` (e.g., '10:30')
  - `admin_password_hash` (the hash you need to update)

### 6. Update the Password Hash
- Click on the **`admin_password_hash`** cell in that row
- **Delete** the current value: `7a2e0f111175bf0a76fbb5f0694b26fbe677f1a507f0bdd4cdeefd8c715b140c`
- **Paste** your new hash from the password generator tool
- Press **Enter** or click outside the cell to save

### 7. Verify the Change
- The row should show a checkmark or "Saved" indicator
- Refresh your application
- Try logging in with your new password

## Alternative: Using SQL Editor

If you prefer using SQL:

1. Go to **SQL Editor** in the left sidebar
2. Click **"New query"**
3. Run this SQL (replace `YOUR_NEW_HASH_HERE` with the hash from the generator):

```sql
UPDATE settings
SET admin_password_hash = 'YOUR_NEW_HASH_HERE'
WHERE id = 'global_settings';
```

4. Click **"Run"** or press `Ctrl+Enter` (or `Cmd+Enter` on Mac)

## Quick Access Links

- **Supabase Dashboard**: https://supabase.com/dashboard
- **Your Project**: https://supabase.com/dashboard/project/jsontnuqndbbtkoectdo
- **Table Editor Direct**: https://supabase.com/dashboard/project/jsontnuqndbbtkoectdo/editor

## Troubleshooting

**Can't find the settings table?**
- Make sure you're in the correct project
- Check if the table exists - you may need to create it first

**Can't edit the cell?**
- Make sure you have write permissions
- Try using the SQL Editor method instead

**Changes not saving?**
- Check your internet connection
- Refresh the page and try again
- Verify you're editing the correct row (id = 'global_settings')
