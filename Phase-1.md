# SigmaDesk - Phase 1: Authentication & User Management
## Complete Implementation Guide

---

## Phase 1 Overview

**What We're Building:**
- Google and Microsoft login (SSO)
- User roles (Student, Teacher, Admin)
- Protected routes
- Role-based navigation
- User profile management

**Time Estimate:** 2-3 hours for full implementation

---

## Part 1: Supabase Database Setup

### Step 1.1: Access Supabase SQL Editor

1. Go to https://app.supabase.com
2. Open your SigmaDesk project
3. Click **SQL Editor** in the left sidebar
4. Click **New Query**

### Step 1.2: Create User Tables and Roles

Copy and paste this entire SQL script into the editor:

```sql
-- Create custom types for roles
CREATE TYPE user_role AS ENUM ('student', 'teacher', 'admin', 'super_admin');

-- Create organizations table
CREATE TABLE organizations (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name TEXT NOT NULL,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Create user_profiles table (extends Supabase auth.users)
CREATE TABLE user_profiles (
    id UUID PRIMARY KEY REFERENCES auth.users(id) ON DELETE CASCADE,
    email TEXT NOT NULL,
    first_name TEXT,
    last_initial TEXT,
    full_name TEXT GENERATED ALWAYS AS (
        CASE 
            WHEN first_name IS NOT NULL AND last_initial IS NOT NULL 
            THEN first_name || ' ' || last_initial || '.'
            WHEN first_name IS NOT NULL 
            THEN first_name
            ELSE email
        END
    ) STORED,
    role user_role DEFAULT 'student',
    organization_id UUID REFERENCES organizations(id),
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Create index for faster queries
CREATE INDEX idx_user_profiles_organization_id ON user_profiles(organization_id);
CREATE INDEX idx_user_profiles_role ON user_profiles(role);

-- Enable Row Level Security
ALTER TABLE organizations ENABLE ROW LEVEL SECURITY;
ALTER TABLE user_profiles ENABLE ROW LEVEL SECURITY;

-- RLS Policies for organizations
CREATE POLICY "Users can view their own organization" ON organizations
    FOR SELECT USING (
        id IN (
            SELECT organization_id FROM user_profiles 
            WHERE id = auth.uid()
        )
    );

-- RLS Policies for user_profiles
CREATE POLICY "Users can view their own profile" ON user_profiles
    FOR SELECT USING (auth.uid() = id);

CREATE POLICY "Users can update their own profile" ON user_profiles
    FOR UPDATE USING (auth.uid() = id);

CREATE POLICY "Admins can view all profiles in their organization" ON user_profiles
    FOR SELECT USING (
        EXISTS (
            SELECT 1 FROM user_profiles admin_profile
            WHERE admin_profile.id = auth.uid()
            AND admin_profile.role IN ('admin', 'super_admin')
            AND admin_profile.organization_id = user_profiles.organization_id
        )
    );

-- Function to handle new user signup
CREATE OR REPLACE FUNCTION public.handle_new_user()
RETURNS trigger AS $$
BEGIN
    INSERT INTO public.user_profiles (id, email, first_name, last_initial, role)
    VALUES (
        new.id,
        new.email,
        new.raw_user_meta_data->>'first_name',
        SUBSTRING(COALESCE(new.raw_user_meta_data->>'last_name', ''), 1, 1),
        COALESCE((new.raw_user_meta_data->>'role')::user_role, 'student')
    );
    RETURN new;
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;

-- Trigger to automatically create profile on signup
CREATE TRIGGER on_auth_user_created
    AFTER INSERT ON auth.users
    FOR EACH ROW EXECUTE FUNCTION public.handle_new_user();

-- Create a demo organization and some test users (for development)
INSERT INTO organizations (name) 
VALUES ('Demo School') 
RETURNING id;

-- Note: Save the organization ID that appears after running this!
```

Click **Run** to execute the script. You should see "Success" messages.

### Step 1.3: Save Your Demo Organization ID

After running the script, you'll see an organization ID (a UUID). Copy it - we'll use it for test users.

---

## Part 2: Configure OAuth Providers

### Step 2.1: Enable Google OAuth in Supabase

1. In Supabase dashboard, go to **Authentication** → **Providers**
2. Find **Google** and click to expand
3. Toggle **Enable Sign in with Google** to ON
4. You'll see a **Callback URL** - copy this, you'll need it

### Step 2.2: Create Google OAuth Credentials

1. Go to [[Google Cloud Console](https://console.cloud.google.com/)](https://console.cloud.google.com/)
2. Create a new project or select existing
3. Go to **APIs & Services** → **Credentials**
4. Click **+ CREATE CREDENTIALS** → **OAuth client ID**
5. Choose **Web application**
6. Add:
   - **Name**: SigmaDesk Development
   - **Authorized redirect URIs**: Paste the Supabase callback URL
   - Add another URI: `http://localhost:3000` (for local testing)
7. Click **Create**
8. Copy the **Client ID** and **Client Secret**

### Step 2.3: Add Google Credentials to Supabase

Back in Supabase:
1. Paste the **Client ID** in the Google provider settings
2. Paste the **Client Secret**
3. Click **Save**

### Step 2.4: Enable Microsoft OAuth (Optional but Recommended)

Similar process for Microsoft:
1. Go to [[Azure Portal](https://portal.azure.com/)](https://portal.azure.com/)
2. Navigate to **Azure Active Directory** → **App registrations**
3. Click **New registration**
4. Configure:
   - **Name**: SigmaDesk
   - **Supported account types**: Personal Microsoft accounts only
   - **Redirect URI**: Your Supabase callback URL
5. After creation, go to **Certificates & secrets**
6. Create a new client secret
7. Copy the Application (client) ID and secret
8. Add these to Supabase Microsoft provider settings

---

## Part 3: Install Required Packages

Back in your terminal, in the sigmadesk directory:

```bash
# Make sure you're in the right directory
pwd
# Should show: .../sigmadesk

# Install additional packages for auth
npm install @supabase/auth-ui-react @supabase/auth-ui-shared
```

---

## Part 4: Create Authentication Components

### Step 4.1: Create Auth Context

Create `src/contexts/AuthContext.tsx`:

```typescript
import React, { createContext, useContext, useState, useEffect } from 'react';
import { User, Session } from '@supabase/supabase-js';
import { supabase } from '../utils/supabase';

interface UserProfile {
  id: string;
  email: string;
  first_name: string | null;
  last_initial: string | null;
  full_name: string;
  role: 'student' | 'teacher' | 'admin' | 'super_admin';
  organization_id: string | null;
}

interface AuthContextType {
  user: User | null;
  profile: UserProfile | null;
  session: Session | null;
  loading: boolean;
  signOut: () => Promise<void>;
  refreshProfile: () => Promise<void>;
}

const AuthContext = createContext<AuthContextType | undefined>(undefined);

export const useAuth = () => {
  const context = useContext(AuthContext);
  if (context === undefined) {
    throw new Error('useAuth must be used within an AuthProvider');
  }
  return context;
};

export const AuthProvider: React.FC<{ children: React.ReactNode }> = ({ children }) => {
  const [user, setUser] = useState<User | null>(null);
  const [profile, setProfile] = useState<UserProfile | null>(null);
  const [session, setSession] = useState<Session | null>(null);
  const [loading, setLoading] = useState(true);

  const fetchProfile = async (userId: string) => {
    try {
      const { data, error } = await supabase
        .from('user_profiles')
        .select('*')
        .eq('id', userId)
        .single();

      if (error) throw error;
      setProfile(data);
    } catch (error) {
      console.error('Error fetching profile:', error);
      setProfile(null);
    }
  };

  useEffect(() => {
    // Check active session
    supabase.auth.getSession().then(({ data: { session } }) => {
      setSession(session);
      setUser(session?.user ?? null);
      if (session?.user) {
        fetchProfile(session.user.id);
      }
      setLoading(false);
    });

    // Listen for auth changes
    const {
      data: { subscription },
    } = supabase.auth.onAuthStateChange(async (_event, session) => {
      setSession(session);
      setUser(session?.user ?? null);
      if (session?.user) {
        await fetchProfile(session.user.id);
      } else {
        setProfile(null);
      }
      setLoading(false);
    });

    return () => subscription.unsubscribe();
  }, []);

  const signOut = async () => {
    await supabase.auth.signOut();
    setUser(null);
    setProfile(null);
    setSession(null);
  };

  const refreshProfile = async () => {
    if (user) {
      await fetchProfile(user.id);
    }
  };

  const value = {
    user,
    profile,
    session,
    loading,
    signOut,
    refreshProfile,
  };

  return <AuthContext.Provider value={value}>{children}</AuthContext.Provider>;
};
```

### Step 4.2: Create Protected Route Component

Create `src/components/ProtectedRoute.tsx`:

```typescript
import React from 'react';
import { Navigate } from 'react-router-dom';
import { useAuth } from '../contexts/AuthContext';

interface ProtectedRouteProps {
  children: React.ReactNode;
  allowedRoles?: Array<'student' | 'teacher' | 'admin' | 'super_admin'>;
}

const ProtectedRoute: React.FC<ProtectedRouteProps> = ({ 
  children, 
  allowedRoles 
}) => {
  const { user, profile, loading } = useAuth();

  if (loading) {
    return (
      <div className="flex items-center justify-center min-h-screen">
        <div className="text-center">
          <div className="animate-spin rounded-full h-12 w-12 border-b-2 border-sigma-blue mx-auto"></div>
          <p className="mt-4 text-gray-600">Loading...</p>
        </div>
      </div>
    );
  }

  if (!user) {
    return <Navigate to="/login" replace />;
  }

  if (allowedRoles && profile && !allowedRoles.includes(profile.role)) {
    return <Navigate to="/unauthorized" replace />;
  }

  return <>{children}</>;
};

export default ProtectedRoute;
```

### Step 4.3: Create Login Page

Create `src/pages/LoginPage.tsx`:

```typescript
import React, { useEffect } from 'react';
import { useNavigate } from 'react-router-dom';
import { Auth } from '@supabase/auth-ui-react';
import { ThemeSupa } from '@supabase/auth-ui-shared';
import { supabase } from '../utils/supabase';
import { useAuth } from '../contexts/AuthContext';

const LoginPage: React.FC = () => {
  const navigate = useNavigate();
  const { user } = useAuth();

  useEffect(() => {
    if (user) {
      navigate('/dashboard');
    }
  }, [user, navigate]);

  return (
    <div className="min-h-screen bg-gradient-to-br from-sigma-blue to-sigma-dark flex items-center justify-center px-4">
      <div className="max-w-md w-full">
        <div className="bg-white rounded-lg shadow-xl p-8">
          <div className="text-center mb-8">
            <h1 className="text-4xl font-bold text-sigma-blue mb-2">
              Σ SigmaDesk
            </h1>
            <p className="text-gray-600 italic">Where Every Step Counts</p>
          </div>

          <Auth
            supabaseClient={supabase}
            appearance={{
              theme: ThemeSupa,
              variables: {
                default: {
                  colors: {
                    brand: '#0066CC',
                    brandAccent: '#0052A3',
                  },
                },
              },
              className: {
                container: 'auth-container',
                button: 'auth-button',
              },
            }}
            providers={['google']}
            redirectTo={`${window.location.origin}/dashboard`}
            onlyThirdPartyProviders
            localization={{
              variables: {
                sign_in: {
                  email_label: 'Email',
                  password_label: 'Password',
                  email_input_placeholder: 'Your email address',
                  password_input_placeholder: 'Your password',
                  button_label: 'Sign in',
                  loading_button_label: 'Signing in ...',
                  social_provider_text: 'Sign in with {{provider}}',
                },
              },
            }}
          />

          <div className="mt-6 text-center text-sm text-gray-500">
            <p>For demo purposes, you'll be assigned a student role.</p>
            <p className="mt-2">Contact admin to change roles.</p>
          </div>
        </div>
      </div>
    </div>
  );
};

export default LoginPage;
```

### Step 4.4: Create Dashboard Page

Create `src/pages/DashboardPage.tsx`:

```typescript
import React from 'react';
import { useAuth } from '../contexts/AuthContext';
import { useNavigate } from 'react-router-dom';

const DashboardPage: React.FC = () => {
  const { user, profile, signOut } = useAuth();
  const navigate = useNavigate();

  const handleSignOut = async () => {
    await signOut();
    navigate('/login');
  };

  const getRoleBadgeColor = (role: string | undefined) => {
    switch (role) {
      case 'admin':
      case 'super_admin':
        return 'bg-red-100 text-red-800';
      case 'teacher':
        return 'bg-green-100 text-green-800';
      case 'student':
        return 'bg-blue-100 text-blue-800';
      default:
        return 'bg-gray-100 text-gray-800';
    }
  };

  return (
    <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-8">
      <div className="bg-white shadow rounded-lg">
        <div className="px-6 py-4 border-b border-gray-200">
          <div className="flex justify-between items-center">
            <h1 className="text-2xl font-bold text-gray-800">Dashboard</h1>
            <button
              onClick={handleSignOut}
              className="px-4 py-2 bg-red-600 text-white rounded-md hover:bg-red-700 transition-colors"
            >
              Sign Out
            </button>
          </div>
        </div>

        <div className="p-6">
          <div className="mb-6">
            <h2 className="text-lg font-semibold text-gray-700 mb-4">User Information</h2>
            <div className="space-y-3">
              <div className="flex items-center">
                <span className="text-gray-600 w-32">Email:</span>
                <span className="text-gray-800">{user?.email}</span>
              </div>
              
              <div className="flex items-center">
                <span className="text-gray-600 w-32">Name:</span>
                <span className="text-gray-800">{profile?.full_name || 'Not set'}</span>
              </div>
              
              <div className="flex items-center">
                <span className="text-gray-600 w-32">Role:</span>
                <span className={`px-2 py-1 rounded-full text-xs font-semibold ${getRoleBadgeColor(profile?.role)}`}>
                  {profile?.role?.toUpperCase() || 'PENDING'}
                </span>
              </div>

              <div className="flex items-center">
                <span className="text-gray-600 w-32">User ID:</span>
                <span className="text-gray-400 text-sm font-mono">{user?.id}</span>
              </div>
            </div>
          </div>

          {/* Role-specific content */}
          <div className="mt-8 p-4 bg-gray-50 rounded-lg">
            <h3 className="text-lg font-semibold text-gray-700 mb-3">
              {profile?.role === 'teacher' && 'Teacher Tools'}
              {profile?.role === 'admin' && 'Admin Controls'}
              {profile?.role === 'super_admin' && 'Super Admin Panel'}
              {profile?.role === 'student' && 'Student Resources'}
              {!profile?.role && 'Getting Started'}
            </h3>
            
            <div className="space-y-2 text-gray-600">
              {profile?.role === 'student' && (
                <>
                  <p>• View enrolled courses</p>
                  <p>• Complete assignments</p>
                  <p>• Track progress</p>
                </>
              )}
              
              {profile?.role === 'teacher' && (
                <>
                  <p>• Manage classes</p>
                  <p>• Review student work</p>
                  <p>• Create shared canvases</p>
                </>
              )}
              
              {(profile?.role === 'admin' || profile?.role === 'super_admin') && (
                <>
                  <p>• Manage users</p>
                  <p>• Create courses</p>
                  <p>• View analytics</p>
                  {profile?.role === 'super_admin' && <p>• System configuration</p>}
                </>
              )}

              {!profile?.role && (
                <p>Your account is being set up. Please wait for role assignment.</p>
              )}
            </div>
          </div>

          {/* Quick Actions */}
          <div className="mt-8">
            <h3 className="text-lg font-semibold text-gray-700 mb-3">Quick Actions</h3>
            <div className="grid grid-cols-1 md:grid-cols-3 gap-4">
              <button 
                className="p-4 bg-sigma-blue text-white rounded-lg hover:bg-blue-700 transition-colors"
                onClick={() => navigate('/courses')}
              >
                Browse Courses
              </button>
              
              {profile?.role !== 'student' && (
                <button 
                  className="p-4 bg-green-600 text-white rounded-lg hover:bg-green-700 transition-colors"
                  onClick={() => navigate('/manage')}
                >
                  Management Panel
                </button>
              )}
              
              <button 
                className="p-4 bg-gray-600 text-white rounded-lg hover:bg-gray-700 transition-colors"
                onClick={() => navigate('/profile')}
              >
                Edit Profile
              </button>
            </div>
          </div>
        </div>
      </div>
    </div>
  );
};

export default DashboardPage;
```

### Step 4.5: Create Unauthorized Page

Create `src/pages/UnauthorizedPage.tsx`:

```typescript
import React from 'react';
import { useNavigate } from 'react-router-dom';

const UnauthorizedPage: React.FC = () => {
  const navigate = useNavigate();

  return (
    <div className="min-h-screen bg-gray-50 flex items-center justify-center px-4">
      <div className="max-w-md w-full text-center">
        <div className="bg-white rounded-lg shadow-lg p-8">
          <div className="text-6xl mb-4">🚫</div>
          <h1 className="text-2xl font-bold text-gray-800 mb-4">
            Access Denied
          </h1>
          <p className="text-gray-600 mb-6">
            You don't have permission to access this page. 
            Please contact your administrator if you believe this is an error.
          </p>
          <div className="space-x-4">
            <button
              onClick={() => navigate('/dashboard')}
              className="px-4 py-2 bg-sigma-blue text-white rounded-md hover:bg-blue-700 transition-colors"
            >
              Go to Dashboard
            </button>
            <button
              onClick={() => navigate(-1)}
              className="px-4 py-2 bg-gray-300 text-gray-700 rounded-md hover:bg-gray-400 transition-colors"
            >
              Go Back
            </button>
          </div>
        </div>
      </div>
    </div>
  );
};

export default UnauthorizedPage;
```

---

## Part 5: Update Navigation Component

### Step 5.1: Update Layout Component

Update `src/components/Layout.tsx`:

```typescript
import React from 'react';
import { Link, useNavigate } from 'react-router-dom';
import { useAuth } from '../contexts/AuthContext';

interface LayoutProps {
  children: React.ReactNode;
}

const Layout: React.FC<LayoutProps> = ({ children }) => {
  const { user, profile, signOut } = useAuth();
  const navigate = useNavigate();

  const handleSignOut = async () => {
    await signOut();
    navigate('/login');
  };

  return (
    <div className="min-h-screen bg-sigma-light">
      {/* Header */}
      <header className="bg-white shadow-md">
        <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div className="flex justify-between items-center h-16">
            <div className="flex items-center">
              <Link to="/" className="flex items-center">
                <span className="text-2xl font-bold text-sigma-blue">Σ</span>
                <span className="ml-2 text-xl font-semibold text-gray-800">
                  SigmaDesk
                </span>
              </Link>
              <span className="ml-4 text-sm text-gray-500 italic hidden sm:inline">
                Where Every Step Counts
              </span>
            </div>
            
            <nav className="flex items-center space-x-4">
              {user ? (
                <>
                  <Link 
                    to="/dashboard" 
                    className="text-gray-600 hover:text-gray-800"
                  >
                    Dashboard
                  </Link>
                  
                  {profile?.role !== 'student' && (
                    <Link 
                      to="/manage" 
                      className="text-gray-600 hover:text-gray-800"
                    >
                      Manage
                    </Link>
                  )}
                  
                  <span className="text-sm text-gray-500">
                    {profile?.full_name || user.email}
                  </span>
                  
                  {profile?.role && (
                    <span className={`px-2 py-1 rounded-full text-xs font-semibold ${
                      profile.role === 'admin' || profile.role === 'super_admin' 
                        ? 'bg-red-100 text-red-800'
                        : profile.role === 'teacher'
                        ? 'bg-green-100 text-green-800'
                        : 'bg-blue-100 text-blue-800'
                    }`}>
                      {profile.role.toUpperCase()}
                    </span>
                  )}
                  
                  <button
                    onClick={handleSignOut}
                    className="px-3 py-1 text-sm bg-gray-600 text-white rounded-md hover:bg-gray-700 transition-colors"
                  >
                    Sign Out
                  </button>
                </>
              ) : (
                <Link 
                  to="/login"
                  className="px-4 py-2 bg-sigma-blue text-white rounded-md hover:bg-blue-700 transition-colors"
                >
                  Sign In
                </Link>
              )}
            </nav>
          </div>
        </div>
      </header>

      {/* Main Content */}
      <main className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-8">
        {children}
      </main>
    </div>
  );
};

export default Layout;
```

---

## Part 6: Wire Everything Together

### Step 6.1: Update App.tsx

Replace `src/App.tsx` with:

```typescript
import React from 'react';
import { BrowserRouter as Router, Routes, Route, Navigate } from 'react-router-dom';
import { AuthProvider } from './contexts/AuthContext';
import Layout from './components/Layout';
import ProtectedRoute from './components/ProtectedRoute';
import HomePage from './pages/HomePage';
import LoginPage from './pages/LoginPage';
import DashboardPage from './pages/DashboardPage';
import UnauthorizedPage from './pages/UnauthorizedPage';

function App() {
  return (
    <Router>
      <AuthProvider>
        <Routes>
          {/* Public routes without layout */}
          <Route path="/login" element={<LoginPage />} />
          
          {/* Routes with layout */}
          <Route path="/" element={<Layout><HomePage /></Layout>} />
          <Route path="/unauthorized" element={<Layout><UnauthorizedPage /></Layout>} />
          
          {/* Protected routes */}
          <Route
            path="/dashboard"
            element={
              <ProtectedRoute>
                <Layout>
                  <DashboardPage />
                </Layout>
              </ProtectedRoute>
            }
          />
          
          {/* Add more protected routes here */}
          {/* Example for admin-only route:
          <Route
            path="/admin"
            element={
              <ProtectedRoute allowedRoles={['admin', 'super_admin']}>
                <Layout>
                  <AdminPage />
                </Layout>
              </ProtectedRoute>
            }
          />
          */}
          
          {/* Catch all - redirect to home */}
          <Route path="*" element={<Navigate to="/" replace />} />
        </Routes>
      </AuthProvider>
    </Router>
  );
}

export default App;
```

### Step 6.2: Create the contexts folder

```bash
mkdir src/contexts
```

---

## Part 7: Testing Your Authentication

### Step 7.1: Start your development server

```bash
npm start
```

### Step 7.2: Test the login flow

1. Go to http://localhost:3000
2. Click "Sign In" in the header
3. Click "Sign in with Google"
4. Complete the Google login
5. You should be redirected to the dashboard
6. Check that your email and role appear

### Step 7.3: Check the database

Go to your Supabase dashboard:
1. Click **Table Editor** 
2. Select `user_profiles`
3. You should see your user with their information

---

## Part 8: Commit and Deploy

### Step 8.1: Commit your changes

```bash
git add .
git commit -m "feat: Add authentication with Google OAuth and role-based access"
git push
```

### Step 8.2: Watch Vercel auto-deploy

1. Go to your Vercel dashboard
2. You should see a new deployment starting
3. Once complete, test login on your live site

---

## Part 9: Adding Test Users with Different Roles (Optional)

### Step 9.1: Create test users with different roles

In Supabase SQL Editor, run this to update a user's role (replace the email):

```sql
-- Update a specific user's role
UPDATE user_profiles 
SET role = 'teacher' 
WHERE email = 'your-email@gmail.com';

-- Or create test entries (after users sign in naturally)
-- They need to login first, then you can change their role
```

### Step 9.2: Test role-based access

1. Login with different accounts
2. Update their roles in the database
3. Refresh the page
4. Verify different UI elements appear based on role

---

## Troubleshooting

### Google OAuth not working?
1. Check that the callback URL in Google Console matches Supabase exactly
2. Ensure Google provider is enabled in Supabase
3. Check browser console for specific errors

### User profile not creating?
1. Check that the trigger was created successfully
2. Look at Supabase logs (Settings → Logs → Recent Logs)
3. Manually insert a profile if needed

### Role not showing?
1. Check user_profiles table has the user
2. Verify role is set correctly
3. Check RLS policies aren't blocking the query

### Deployed site login not working?
1. Add your Vercel URL to Google OAuth authorized domains
2. Update Supabase URL settings to include your production URL
3. Check Vercel environment variables are set

---

## What's Next?

Congratulations! You now have:
✅ Google authentication working  
✅ User profiles with roles  
✅ Protected routes  
✅ Role-based UI elements  

### Next Session: Phase 2 - Course Structure
We'll build:
- Course, topic, and lesson tables
- Course browsing UI
- Navigation between lessons
- Progress tracking

---

## Summary of What We Built

1. **Database**: User profiles with roles, organizations
2. **Authentication**: Google OAuth (and optional Microsoft)
3. **Components**: Auth context, protected routes, login page
4. **UI**: Role badges, user info display, sign out
5. **Security**: RLS policies, role-based access control

The authentication system is now ready for the rest of SigmaDesk to build upon!