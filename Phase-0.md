# SigmaDesk - Phase 0 Setup Guide
## Complete Step-by-Step Instructions

---

## Prerequisites Checklist

Before we start, make sure you have these installed:

- [ ] **Node.js** (version 18 or higher) - [[Download here](https://nodejs.org/)](https://nodejs.org/)
  - Check version: `node --version`
- [ ] **Git** - [[Download here](https://git-scm.com/)](https://git-scm.com/)
  - Check version: `git --version`
- [ ] **Code Editor** (VS Code recommended) - [[Download here](https://code.visualstudio.com/)](https://code.visualstudio.com/)
- [ ] **GitHub Account** - [[Sign up here](https://github.com/)](https://github.com/)
- [ ] **Vercel Account** - [[Sign up here](https://vercel.com/)](https://vercel.com/) (use GitHub to sign up)
- [ ] **Supabase Account** - [[Sign up here](https://supabase.com/)](https://supabase.com/) (use GitHub to sign up)

---

## Part 1: GitHub Repository Setup

### Step 1.1: Create Repository on GitHub

1. Go to https://github.com/new
2. Fill in:
   - **Repository name**: `sigmadesk`
   - **Description**: "Digital workbook platform for education - Where Every Step Counts"
   - **Privacy**: Choose Public or Private
   - **DO NOT** initialize with README, .gitignore, or license (we'll create these locally)
3. Click "Create repository"
4. Keep this page open - you'll need the URL in a moment

### Step 1.2: Create Local Project Folder

Open your terminal (Command Prompt on Windows, Terminal on Mac/Linux):

```bash
# Navigate to where you want to create your project
cd ~/Desktop  # or wherever you prefer

# Create project folder
mkdir sigmadesk
cd sigmadesk
```

---

## Part 2: React Application Setup

### Step 2.1: Create React App with TypeScript

```bash
# Create React app with TypeScript template
npx create-react-app . --template typescript

# This will take a few minutes - it's installing all dependencies
```

### Step 2.2: Install Essential Additional Packages

```bash
# Install React Router for navigation
npm install react-router-dom
npm install --save-dev @types/react-router-dom

# Install Tailwind CSS and its dependencies
npm install --save-dev tailwindcss postcss autoprefixer

# Initialize Tailwind CSS
npx tailwindcss init -p
```

### Step 2.3: Configure Tailwind CSS

Open `tailwind.config.js` and replace its contents with:

```javascript
/** @type {import('tailwindcss').Config} */
module.exports = {
  content: [
    "./src/**/*.{js,jsx,ts,tsx}",
  ],
  theme: {
    extend: {
      colors: {
        'sigma-blue': '#0066CC',
        'sigma-dark': '#1a1a2e',
        'sigma-light': '#f5f5f5',
        'teacher-red': '#ef4444',
        'teacher-green': '#10b981',
      },
    },
  },
  plugins: [],
}
```

### Step 2.4: Update CSS for Tailwind

Replace the contents of `src/index.css` with:

```css
@tailwind base;
@tailwind components;
@tailwind utilities;

/* Custom styles for SigmaDesk */
:root {
  --sigma-blue: #0066CC;
  --sigma-dark: #1a1a2e;
  --sigma-light: #f5f5f5;
}

body {
  margin: 0;
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', 'Roboto', 'Oxygen',
    'Ubuntu', 'Cantarell', 'Fira Sans', 'Droid Sans', 'Helvetica Neue',
    sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}
```

### Step 2.5: Create Folder Structure

```bash
# Create organized folder structure
mkdir -p src/components
mkdir -p src/pages
mkdir -p src/features
mkdir -p src/hooks
mkdir -p src/utils
mkdir -p src/styles
mkdir -p src/types
```

---

## Part 3: Supabase Setup

### Step 3.1: Create Supabase Project

1. Go to https://app.supabase.com/
2. Click "New Project"
3. Fill in:
   - **Organization**: Choose or create one
   - **Project name**: `sigmadesk`
   - **Database Password**: Generate a strong password and SAVE IT
   - **Region**: Choose closest to you
   - **Plan**: Free tier is fine for development
4. Click "Create Project" (this takes 2-3 minutes)

### Step 3.2: Install Supabase Client

While your Supabase project is being created, install the client library:

```bash
npm install @supabase/supabase-js
```

### Step 3.3: Get Supabase Credentials

Once your project is ready:
1. Go to Settings → API in your Supabase dashboard
2. You'll need:
   - **Project URL**: `https://[your-project].supabase.co`
   - **anon/public key**: A long string starting with `eyJ...`

### Step 3.4: Create Environment Variables

Create a file called `.env.local` in your project root:

```bash
touch .env.local
```

Add your Supabase credentials to `.env.local`:

```env
REACT_APP_SUPABASE_URL=https://[your-project].supabase.co
REACT_APP_SUPABASE_ANON_KEY=eyJ[your-long-anon-key]
```

### Step 3.5: Create Supabase Client Configuration

Create `src/utils/supabase.ts`:

```typescript
import { createClient } from '@supabase/supabase-js'

const supabaseUrl = process.env.REACT_APP_SUPABASE_URL!
const supabaseAnonKey = process.env.REACT_APP_SUPABASE_ANON_KEY!

export const supabase = createClient(supabaseUrl, supabaseAnonKey)
```

---

## Part 4: Create Basic SigmaDesk UI

### Step 4.1: Create Layout Component

Create `src/components/Layout.tsx`:

```typescript
import React from 'react';
import { Link } from 'react-router-dom';

interface LayoutProps {
  children: React.ReactNode;
}

const Layout: React.FC<LayoutProps> = ({ children }) => {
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
              <span className="ml-4 text-sm text-gray-500 italic">
                Where Every Step Counts
              </span>
            </div>
            <nav>
              <span className="text-sm text-gray-500">
                v0.0.1 - Development
              </span>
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

### Step 4.2: Create Home Page

Create `src/pages/HomePage.tsx`:

```typescript
import React, { useEffect, useState } from 'react';
import { supabase } from '../utils/supabase';

const HomePage: React.FC = () => {
  const [connected, setConnected] = useState<boolean>(false);
  const [loading, setLoading] = useState<boolean>(true);

  useEffect(() => {
    checkConnection();
  }, []);

  const checkConnection = async () => {
    try {
      const { data, error } = await supabase
        .from('test')
        .select('*')
        .limit(1);
      
      // Even if the table doesn't exist, no error means we're connected
      setConnected(!error || error.code === '42P01');
    } catch (err) {
      setConnected(false);
    } finally {
      setLoading(false);
    }
  };

  return (
    <div className="space-y-6">
      <div className="bg-white rounded-lg shadow p-6">
        <h1 className="text-3xl font-bold text-gray-800 mb-4">
          Welcome to SigmaDesk
        </h1>
        <p className="text-gray-600 mb-6">
          Digital workbook platform for modern education. This is your development
          environment for building the future of educational technology.
        </p>
        
        {/* Status Checks */}
        <div className="space-y-4">
          <h2 className="text-xl font-semibold text-gray-700">
            System Status
          </h2>
          
          <div className="space-y-2">
            <div className="flex items-center space-x-2">
              <div className="w-3 h-3 bg-green-500 rounded-full"></div>
              <span className="text-sm text-gray-600">React App Running</span>
            </div>
            
            <div className="flex items-center space-x-2">
              <div className="w-3 h-3 bg-green-500 rounded-full"></div>
              <span className="text-sm text-gray-600">Tailwind CSS Configured</span>
            </div>
            
            <div className="flex items-center space-x-2">
              <div className={`w-3 h-3 rounded-full ${
                loading ? 'bg-yellow-500 animate-pulse' : 
                connected ? 'bg-green-500' : 'bg-red-500'
              }`}></div>
              <span className="text-sm text-gray-600">
                Supabase Connection: {
                  loading ? 'Checking...' : 
                  connected ? 'Connected' : 'Not Connected'
                }
              </span>
            </div>
            
            <div className="flex items-center space-x-2">
              <div className="w-3 h-3 bg-gray-300 rounded-full"></div>
              <span className="text-sm text-gray-600">
                Vercel Deployment: Pending
              </span>
            </div>
          </div>
        </div>

        {/* Next Steps */}
        <div className="mt-8 p-4 bg-sigma-blue bg-opacity-10 rounded-lg">
          <h3 className="text-lg font-semibold text-sigma-blue mb-2">
            Next Steps
          </h3>
          <ol className="list-decimal list-inside space-y-1 text-sm text-gray-700">
            <li>Complete Supabase setup</li>
            <li>Deploy to Vercel</li>
            <li>Begin Phase 1: Authentication</li>
          </ol>
        </div>
      </div>
    </div>
  );
};

export default HomePage;
```

### Step 4.3: Update App.tsx

Replace `src/App.tsx` with:

```typescript
import React from 'react';
import { BrowserRouter as Router, Routes, Route } from 'react-router-dom';
import Layout from './components/Layout';
import HomePage from './pages/HomePage';

function App() {
  return (
    <Router>
      <Layout>
        <Routes>
          <Route path="/" element={<HomePage />} />
        </Routes>
      </Layout>
    </Router>
  );
}

export default App;
```

### Step 4.4: Test Locally

```bash
# Start the development server
npm start

# Your browser should open to http://localhost:3000
# You should see the SigmaDesk homepage with status indicators
```

---

## Part 5: Git Setup and First Commit

### Step 5.1: Initialize Git and Create .gitignore

Create `.gitignore` file:

```bash
# Dependencies
node_modules/
/.pnp
.pnp.js

# Testing
/coverage

# Production
/build

# Misc
.DS_Store
.env.local
.env.development.local
.env.test.local
.env.production.local

npm-debug.log*
yarn-debug.log*
yarn-error.log*

# IDE
.idea/
.vscode/
*.swp
*.swo
```

### Step 5.2: Make First Commit

```bash
# Initialize git
git init

# Add all files
git add .

# Make first commit
git commit -m "feat: Initial SigmaDesk setup with React, Tailwind, and Supabase"
```

### Step 5.3: Connect to GitHub

```bash
# Add your GitHub repository as origin
# Replace [your-username] with your GitHub username
git remote add origin https://github.com/[your-username]/sigmadesk.git

# Push to GitHub
git branch -M main
git push -u origin main
```

---

## Part 6: Deploy to Vercel

### Step 6.1: Connect to Vercel

1. Go to https://vercel.com/dashboard
2. Click "Add New..." → "Project"
3. Click "Import Git Repository"
4. Find and select your `sigmadesk` repository
5. Click "Import"

### Step 6.2: Configure Environment Variables

On the Vercel configuration page:

1. Expand "Environment Variables"
2. Add your Supabase variables:
   - Name: `REACT_APP_SUPABASE_URL`, Value: `[your-supabase-url]`
   - Name: `REACT_APP_SUPABASE_ANON_KEY`, Value: `[your-anon-key]`
3. Click "Deploy"

### Step 6.3: Wait for Deployment

- Vercel will build and deploy your app (takes 2-3 minutes)
- Once complete, you'll get a URL like `sigmadesk-[random].vercel.app`
- Click the URL to see your live app!

---

## Part 7: Verify Everything Works

### Checklist:
- [ ] Local development server runs at http://localhost:3000
- [ ] SigmaDesk homepage displays with styling
- [ ] Supabase connection shows as "Connected"
- [ ] Code is pushed to GitHub
- [ ] App is live on Vercel
- [ ] Environment variables are set in Vercel

---

## Troubleshooting

### If npm commands fail:
```bash
# Clear npm cache
npm cache clean --force

# Delete node_modules and reinstall
rm -rf node_modules package-lock.json
npm install
```

### If Supabase connection fails:
1. Check `.env.local` file has correct values
2. Restart development server after adding env variables
3. Check Supabase dashboard that project is active

### If Vercel deployment fails:
1. Check build logs in Vercel dashboard
2. Ensure environment variables are set correctly
3. Try redeploying from Vercel dashboard

---

## What's Next?

Congratulations! You now have:
- ✅ Working React app with TypeScript
- ✅ Tailwind CSS configured
- ✅ Supabase connected
- ✅ GitHub repository
- ✅ Live deployment on Vercel

### Next Session: Phase 1 - Authentication
We'll add:
- Google and Microsoft login
- User roles and permissions
- Protected routes
- User profile management

---

## Useful Commands Reference

```bash
# Start development server
npm start

# Build for production
npm run build

# Run tests
npm test

# Check for issues
npm run lint

# Git commands
git status              # Check what's changed
git add .              # Stage all changes
git commit -m "message" # Commit changes
git push               # Push to GitHub
```

---

*Remember: If you get stuck at any point, each step is reversible. Take your time and make sure each part works before moving to the next.