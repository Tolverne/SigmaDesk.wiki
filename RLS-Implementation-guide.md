-- 🔐 COMPLETE ROW LEVEL SECURITY IMPLEMENTATION GUIDE
-- This guide helps you implement proper RLS policies without infinite recursion
-- Run these commands in Supabase SQL Editor

-- =============================================================================
-- PART 1: BACKUP CURRENT STATE (RUN THIS FIRST!)
-- =============================================================================

-- Check current RLS status (should show 'f' for disabled)
SELECT 
    schemaname,
    tablename, 
    rowsecurity as rls_enabled,
    CASE 
        WHEN rowsecurity = true THEN '✅ RLS Enabled' 
        ELSE '❌ RLS Disabled' 
    END as status
FROM pg_tables 
WHERE tablename = 'user_profiles';

-- Backup existing policies (should be empty after your fix)
SELECT 
    'POLICY BACKUP: ' || policyname as backup_info,
    'CREATE POLICY "' || policyname || '" ON ' || tablename || 
    ' FOR ' || cmd || 
    CASE WHEN qual IS NOT NULL THEN ' USING (' || qual || ')' ELSE '' END ||
    CASE WHEN with_check IS NOT NULL THEN ' WITH CHECK (' || with_check || ')' ELSE '' END || ';' as restore_command
FROM pg_policies 
WHERE tablename = 'user_profiles';

-- =============================================================================
-- PART 2: REVERT TO CURRENT STATE (SAFE FALLBACK)
-- Use this if RLS implementation causes issues
-- =============================================================================

-- REVERT COMMAND - Copy this for emergencies:
/*
-- Emergency revert to current working state:
ALTER TABLE user_profiles DISABLE ROW LEVEL SECURITY;
DROP POLICY IF EXISTS "users_select_own_profile" ON user_profiles;
DROP POLICY IF EXISTS "users_update_own_profile" ON user_profiles;
DROP POLICY IF EXISTS "users_insert_own_profile" ON user_profiles;
DROP POLICY IF EXISTS "admins_full_access" ON user_profiles;
GRANT ALL ON user_profiles TO authenticated;
GRANT ALL ON user_profiles TO anon;
*/

-- =============================================================================
-- PART 3: PROPER RLS IMPLEMENTATION (RUN AFTER TESTING PERIOD)
-- =============================================================================

-- Step 1: Ensure we start clean
ALTER TABLE user_profiles DISABLE ROW LEVEL SECURITY;
DROP POLICY IF EXISTS "users_select_own_profile" ON user_profiles;
DROP POLICY IF EXISTS "users_update_own_profile" ON user_profiles;
DROP POLICY IF EXISTS "users_insert_own_profile" ON user_profiles;
DROP POLICY IF EXISTS "admins_full_access" ON user_profiles;

-- Step 2: Create safe, non-recursive policies

-- Policy 1: Users can view their own profile
-- SAFE: Direct auth.uid() comparison, no subqueries
CREATE POLICY "users_select_own_profile" ON user_profiles
    FOR SELECT
    USING (auth.uid() = id);

-- Policy 2: Users can update their own profile
-- SAFE: Same user for USING and WITH CHECK
CREATE POLICY "users_update_own_profile" ON user_profiles
    FOR UPDATE
    USING (auth.uid() = id)
    WITH CHECK (auth.uid() = id);

-- Policy 3: Users can create their own profile
-- SAFE: Only checks that they're creating for themselves
CREATE POLICY "users_insert_own_profile" ON user_profiles
    FOR INSERT
    WITH CHECK (auth.uid() = id);

-- Policy 4: Service role and admins have full access
-- SAFE: Role-based, doesn't query user_profiles
CREATE POLICY "admins_full_access" ON user_profiles
    FOR ALL
    USING (
        -- Service role (for server-side operations)
        auth.role() = 'service_role'
        OR 
        -- Users with admin/super_admin role in their JWT
        (auth.jwt() ->> 'role')::text IN ('admin', 'super_admin')
    );

-- Step 3: Enable RLS
ALTER TABLE user_profiles ENABLE ROW LEVEL SECURITY;

-- Step 4: Set proper permissions
REVOKE ALL ON user_profiles FROM anon;
GRANT SELECT, INSERT, UPDATE ON user_profiles TO authenticated;
GRANT ALL ON user_profiles TO service_role;

-- =============================================================================
-- PART 4: TESTING THE RLS IMPLEMENTATION
-- =============================================================================

-- Test 1: Basic functionality test
-- Should return current user's profile only
SELECT 'Test 1: Own profile access' as test;
SELECT id, email, role FROM user_profiles WHERE id = auth.uid();

-- Test 2: Security test - try to access other profiles
-- Should return empty (unless you're admin)
SELECT 'Test 2: Security check' as test;
SELECT count(*) as should_be_1_or_0 FROM user_profiles;

-- Test 3: Insert test (optional - only run if you want to test)
-- Uncomment if you want to test profile creation
/*
INSERT INTO user_profiles (id, email, full_name, role) 
VALUES (auth.uid(), auth.email(), 'Test User', 'student')
ON CONFLICT (id) DO NOTHING;
*/

-- Test 4: Update test
-- Should work for own profile
UPDATE user_profiles 
SET updated_at = now() 
WHERE id = auth.uid();

-- =============================================================================
-- PART 5: MONITORING QUERIES
-- =============================================================================

-- Check RLS status
SELECT 
    'RLS Status Check' as info,
    tablename,
    rowsecurity as rls_enabled,
    CASE WHEN rowsecurity THEN 'Secure ✅' ELSE 'Insecure ❌' END as security_status
FROM pg_tables 
WHERE tablename = 'user_profiles';

-- View all policies
SELECT 
    'Active Policies' as info,
    policyname,
    cmd,
    permissive,
    CASE 
        WHEN cmd = 'SELECT' THEN 'Read Access'
        WHEN cmd = 'INSERT' THEN 'Create Access'
        WHEN cmd = 'UPDATE' THEN 'Modify Access'
        WHEN cmd = 'DELETE' THEN 'Delete Access'
        ELSE 'All Access'
    END as access_type
FROM pg_policies 
WHERE tablename = 'user_profiles'
ORDER BY cmd;

-- Check for potential recursion issues
SELECT 
    'Recursion Check' as info,
    policyname,
    CASE 
        WHEN qual LIKE '%user_profiles%' OR with_check LIKE '%user_profiles%' 
        THEN '⚠️ Potential recursion risk' 
        ELSE '✅ Safe policy' 
    END as recursion_risk
FROM pg_policies 
WHERE tablename = 'user_profiles';

-- =============================================================================
-- PART 6: ADVANCED POLICIES (OPTIONAL)
-- =============================================================================

-- If you need more complex access patterns, add these AFTER basic policies work:

-- Allow users to see profiles in their organization
/*
CREATE POLICY "users_view_org_profiles" ON user_profiles
    FOR SELECT
    USING (
        organization_id IN (
            SELECT organization_id 
            FROM user_profiles 
            WHERE id = auth.uid() 
            AND organization_id IS NOT NULL
        )
    );
*/

-- Allow teachers to see student profiles in their organization
/*
CREATE POLICY "teachers_view_students" ON user_profiles
    FOR SELECT
    USING (
        role = 'student' 
        AND organization_id IN (
            SELECT organization_id 
            FROM user_profiles 
            WHERE id = auth.uid() 
            AND role IN ('teacher', 'admin', 'super_admin')
        )
    );
*/

-- =============================================================================
-- PART 7: TROUBLESHOOTING
-- =============================================================================

-- If you get recursion errors, run this diagnostic:
SELECT 
    'Diagnostic Info' as info,
    current_user as database_user,
    auth.uid() as auth_user_id,
    auth.role() as auth_role,
    (auth.jwt() ->> 'email')::text as jwt_email;

-- If policies seem wrong, check what's actually being enforced:
EXPLAIN (ANALYZE, BUFFERS) 
SELECT * FROM user_profiles WHERE id = auth.uid();

-- =============================================================================
-- IMPLEMENTATION TIMELINE RECOMMENDATION
-- =============================================================================

/*
WEEK 1-2 (Current): Keep RLS disabled, test app functionality
WEEK 3: Implement basic RLS policies (steps 1-4 above)
WEEK 4: Test RLS thoroughly, monitor for issues
WEEK 5+: Add advanced policies if needed

EMERGENCY ROLLBACK: Use Part 2 commands if anything breaks
*/

-- =============================================================================
-- SECURITY CHECKLIST
-- =============================================================================

/*
Before going to production, verify:
✅ RLS is enabled on user_profiles table
✅ Users can only see their own profiles
✅ Users can only update their own profiles  
✅ New user signup creates profile correctly
✅ Admin users have appropriate access
✅ No infinite recursion errors in logs
✅ Performance is acceptable
✅ All policies tested individually
*/