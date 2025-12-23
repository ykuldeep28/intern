# 🔧 Troubleshooting Guide - Add School to Supabase

## Quick Test Steps

### Option 1: Use the Test Page

1. Open `test-supabase.html` in your browser
2. Click "🔍 Test Connection" button
3. Check the log for any errors
4. If you see "Table 'schools' does not exist", follow the steps below

### Option 2: Test in Main App

1. Open `mygurukul/index.html` in your browser
2. Open Browser Console:
   - **Chrome/Edge:** Press `Cmd + Option + J`
   - **Safari:** Press `Cmd + Option + C` (Enable Developer menu first in Safari Preferences)
3. Type `testSupabaseConnection()` and press Enter
4. Check the console output for errors

## Common Issues and Solutions

### ❌ Issue 1: "relation 'schools' does not exist"

**This means the database table hasn't been created yet.**

**Solution:**

1. Go to your Supabase Dashboard: https://supabase.com/dashboard
2. Select your project
3. Go to SQL Editor (left sidebar)
4. Click "New Query"
5. Paste this SQL and click "Run":

```sql
-- Create the schools table
CREATE TABLE schools (
  id TEXT PRIMARY KEY,
  name TEXT NOT NULL,
  location TEXT NOT NULL,
  district TEXT NOT NULL,
  state TEXT NOT NULL,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT TIMEZONE('utc', NOW())
);

-- Add indexes for better performance
CREATE INDEX idx_schools_state ON schools(state);
CREATE INDEX idx_schools_district ON schools(district);
CREATE INDEX idx_schools_name ON schools(name);

-- Enable Row Level Security
ALTER TABLE schools ENABLE ROW LEVEL SECURITY;

-- Allow anyone to read schools
CREATE POLICY "Allow public read access" ON schools
  FOR SELECT
  USING (true);

-- Allow anyone to insert schools (you may want to restrict this)
CREATE POLICY "Allow public insert access" ON schools
  FOR INSERT
  WITH CHECK (true);
```

6. You should see "Success. No rows returned"
7. Now test again!

### ❌ Issue 2: "Supabase client could not be initialized"

**This means the Supabase JavaScript library isn't loading.**

**Solution:**

1. Check your internet connection
2. Open the browser console and look for network errors
3. Try refreshing the page
4. Make sure this line is in your HTML:
   ```html
   <script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
   ```

### ❌ Issue 3: "infinite recursion detected in policy for relation"

**This means Row Level Security policies have circular references.**

**Solution - Quick Fix:**
Run this SQL in Supabase SQL Editor to reset the schools table:

```sql
-- Drop and recreate the schools table
DROP TABLE IF EXISTS schools CASCADE;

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

-- Enable RLS with simple, non-recursive policies
ALTER TABLE schools ENABLE ROW LEVEL SECURITY;

CREATE POLICY "schools_select_policy" ON schools
  FOR SELECT TO public USING (true);

CREATE POLICY "schools_insert_policy" ON schools
  FOR INSERT TO public WITH CHECK (true);
```

After running this, refresh your browser and test again!

### ❌ Issue 4: "permission denied for table schools"

**This means Row Level Security is blocking access.**

**Solution:**
Run these SQL commands in Supabase SQL Editor:

```sql
-- Remove old policies if any
DROP POLICY IF EXISTS "Allow public read access" ON schools;
DROP POLICY IF EXISTS "Allow public insert access" ON schools;

-- Create new policies
CREATE POLICY "Allow public read access" ON schools
  FOR SELECT
  USING (true);

CREATE POLICY "Allow public insert access" ON schools
  FOR INSERT
  WITH CHECK (true);
```

### ❌ Issue 4: Nothing happens when clicking "Add School"

**Check the console for errors.**

**Steps to debug:**

1. Open browser console (Cmd + Option + J)
2. Click "Add School" button
3. Fill the form and submit
4. Look for console messages starting with 📝, 🔄, ✅, or ❌
5. Share the error message you see

### ❌ Issue 5: Wrong Supabase URL or Key

**Check your credentials in `main.js`:**

```javascript
const SUPABASE_URL = "https://xmbygaeixvzlyhbtkbnp.supabase.co";
const SUPABASE_ANON_KEY = "your-key-here";
```

**To find your credentials:**

1. Go to Supabase Dashboard
2. Select your project
3. Click Settings (gear icon) → API
4. Copy "Project URL" and "anon/public key"
5. Update the values in `main.js`

## Verification Checklist

After creating the table, verify everything works:

1. ✅ Open the test page (`test-supabase.html`)
2. ✅ Click "Test Connection" - should show success
3. ✅ Click "Test Add School" - should add a test school
4. ✅ Go to Supabase Dashboard → Table Editor → schools
5. ✅ You should see the test school in the table
6. ✅ Now test in your main app - click "Add School" and add a real school

## Still Not Working?

If you're still having issues:

1. **Check browser console** for the exact error message
2. **Take a screenshot** of the console
3. **Check Supabase logs:** Dashboard → Logs → API Logs
4. **Verify your Supabase project is not paused** (free tier projects auto-pause after inactivity)

## Testing the Full Flow

1. Open `mygurukul/index.html`
2. Click "Add School" button
3. Fill in:
   - School Name: `My Test School`
   - State: `Maharashtra`
   - District: `Mumbai`
   - Location: `Mumbai, Maharashtra`
4. Click "Add School" button in the modal
5. You should see: "School 'My Test School' added successfully with ID: SCH-MH-MUM-0001"
6. The school should appear in the schools list
7. Check Supabase Dashboard to confirm it's saved

## Console Messages You Should See

When adding a school successfully:

```
📝 Adding school: {name: "My Test School", state: "Maharashtra", ...}
🔄 Ensuring Supabase is initialized...
✅ Supabase client ready: true
🏷️ State code: MH District code: MUM
🔍 Fetching existing schools from Supabase...
✅ Found existing schools: 0
🆔 Generated school ID: SCH-MH-MUM-0001
💾 Inserting school into Supabase...
✅ School added to Supabase: [{id: "SCH-MH-MUM-0001", ...}]
```
