# Supabase Setup for Add School Feature

## Changes Made

### 1. Fixed Supabase Initialization (main.js)

- Fixed the `initSupabase()` function to properly check for the Supabase library
- Added `ensureSupabase()` helper function for better reliability
- Improved error handling and retry logic

### 2. Updated Add School Functionality

- `handleAddSchool()` now saves schools to Supabase database
- `renderSchoolSelector()` now fetches schools from Supabase
- `filterSchools()` now searches schools from Supabase
- All methods maintain backward compatibility with localStorage

## Supabase Database Setup Required

You need to create a `schools` table in your Supabase database with the following structure:

### Table: `schools`

**IMPORTANT: Run these commands in order in your Supabase SQL Editor**

```sql
-- Step 1: Create the schools table (if it doesn't exist)
CREATE TABLE IF NOT EXISTS schools (
  id TEXT PRIMARY KEY,
  name TEXT NOT NULL,
  location TEXT NOT NULL,
  district TEXT NOT NULL,
  state TEXT NOT NULL,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT TIMEZONE('utc', NOW())
);

-- Step 2: Add indexes for better performance
CREATE INDEX IF NOT EXISTS idx_schools_state ON schools(state);
CREATE INDEX IF NOT EXISTS idx_schools_district ON schools(district);
CREATE INDEX IF NOT EXISTS idx_schools_name ON schools(name);

-- Step 3: Drop all existing policies on schools table to avoid conflicts
DROP POLICY IF EXISTS "Allow public read access" ON schools;
DROP POLICY IF EXISTS "Allow public insert access" ON schools;
DROP POLICY IF EXISTS "Enable read access for all users" ON schools;
DROP POLICY IF EXISTS "Enable insert for all users" ON schools;

-- Step 4: Disable RLS temporarily to clean up
ALTER TABLE schools DISABLE ROW LEVEL SECURITY;

-- Step 5: Re-enable RLS
ALTER TABLE schools ENABLE ROW LEVEL SECURITY;

-- Step 6: Create simple, non-recursive policies
CREATE POLICY "Enable read access for all users" ON schools
  FOR SELECT
  TO public
  USING (true);

CREATE POLICY "Enable insert for all users" ON schools
  FOR INSERT
  TO public
  WITH CHECK (true);

CREATE POLICY "Enable update for all users" ON schools
  FOR UPDATE
  TO public
  USING (true)
  WITH CHECK (true);

CREATE POLICY "Enable delete for all users" ON schools
  FOR DELETE
  TO public
  USING (true);
```

### If you're getting "infinite recursion detected" error:

This means there are circular references in your RLS policies. Run this to completely reset:

```sql
-- RESET EVERYTHING for schools table
DROP TABLE IF EXISTS schools CASCADE;

-- Recreate from scratch
CREATE TABLE schools (
  id TEXT PRIMARY KEY,
  name TEXT NOT NULL,
  location TEXT NOT NULL,
  district TEXT NOT NULL,
  state TEXT NOT NULL,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT TIMEZONE('utc', NOW())
);

-- Add indexes
CREATE INDEX idx_schools_state ON schools(state);
CREATE INDEX idx_schools_district ON schools(district);
CREATE INDEX idx_schools_name ON schools(name);

-- Enable RLS with simple policies
ALTER TABLE schools ENABLE ROW LEVEL SECURITY;

CREATE POLICY "schools_select_policy" ON schools
  FOR SELECT TO public USING (true);

CREATE POLICY "schools_insert_policy" ON schools
  FOR INSERT TO public WITH CHECK (true);
```

**Note:** For production, you should restrict these policies to authenticated users only. The above allows public access for testing.

## Testing Steps

1. **Open the browser console**

   - **Windows/Linux:** Press `F12` or Right-click → Inspect → Console
   - **Mac:** Press `Cmd + Option + J` (Chrome/Edge) or `Cmd + Option + C` (Safari)

2. **Test Supabase connection:**

   ```javascript
   // Should log "Supabase client initialized successfully"
   console.log(window.supabaseClient);

   // Or run the built-in test function
   testSupabaseConnection();
   ```

3. **Click "Add School" button** in the website

4. **Fill in the form:**

   - School Name: Test School
   - State: Maharashtra
   - District: Mumbai
   - Location: Mumbai, Maharashtra

5. **Click "Add School"** button in the modal

6. **Expected Results:**
   - Alert showing: "School 'Test School' added successfully with ID: SCH-MH-MUM-0001"
   - School appears in the school list
   - Console logs show successful Supabase operations

## Troubleshooting

### Error: "relation 'schools' does not exist"

**Solution:** Create the `schools` table in Supabase using the SQL above

### Error: "Supabase client could not be initialized"

**Solution:** Check that the Supabase library is loading correctly in index.html:

```html
<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
```

### Error: "permission denied for table schools"

**Solution:** Enable RLS policies using the SQL commands above

### Schools not showing up

**Solution:**

1. Check browser console for errors
2. Verify the Supabase URL and API key in main.js
3. Test the connection manually in the console:
   ```javascript
   const test = await window.supabaseClient.from("schools").select("*");
   console.log(test);
   ```

## Configuration

Current Supabase configuration in `main.js`:

- URL: `https://xmbygaeixvzlyhbtkbnp.supabase.co`
- API Key: (Already configured in the code)

If you need to change these, update the constants at the top of `main.js`:

```javascript
const SUPABASE_URL = "your-supabase-url";
const SUPABASE_ANON_KEY = "your-supabase-anon-key";
```

## Features

✅ Add schools through the website interface
✅ Schools are stored in Supabase database
✅ Schools are fetched from Supabase on page load
✅ Search functionality works with Supabase data
✅ Backward compatibility with localStorage
✅ Automatic school ID generation (SCH-{State}-{District}-{Serial})
✅ Error handling and user feedback
✅ Loading states for better UX
