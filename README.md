# Homestead Pipeline

A jobs pipeline application for managing customers, jobs, and deals for Homestead Cabinet Design.

## Features

- **Customers**: Create and manage customer information (name, contact, address, notes)
- **Jobs**: Define job templates with types, specifications, and estimated values
- **Deals**: Link customers to jobs and track through your pipeline
- **Pipeline View**: Drag-and-drop Kanban board to move deals through stages

### Deal Stages

1. Lead
2. Appointment Set
3. Quoted
4. Sold
5. In Shop
6. Installed
7. Completed

### Date Tracking

Each deal tracks three key dates:
- **Appointment Date**: Initial customer meeting
- **Shop Date**: When work begins in the shop
- **Installation Date**: On-site installation

## Setup & Deployment

### 1. Create GitHub Repository

1. Go to [github.com/new](https://github.com/new)
2. Name your repository (e.g., `homestead-pipeline`)
3. Set to Private if desired
4. Click "Create repository"

### 2. Push Code to GitHub

From your terminal in the project folder:

```bash
git init
git add .
git commit -m "Initial commit - Homestead Pipeline app"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/homestead-pipeline.git
git push -u origin main
```

### 3. Deploy to Netlify

1. Go to [netlify.com](https://netlify.com) and log in (or sign up)
2. Click "Add new site" → "Import an existing project"
3. Connect to GitHub and authorize Netlify
4. Select your `homestead-pipeline` repository
5. Build settings should auto-detect:
   - Build command: `npm run build`
   - Publish directory: `dist`
6. Click "Deploy site"

Your site will be live in about 1-2 minutes at a Netlify URL like `random-name.netlify.app`.

### 4. Custom Domain (Optional)

1. In Netlify, go to Site settings → Domain management
2. Add your custom domain
3. Follow DNS setup instructions

## Local Development

```bash
# Install dependencies
npm install

# Start dev server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview
```

## Data Storage

Currently uses browser localStorage for data persistence. Data is stored locally in your browser and persists between sessions.

**Note**: Data is browser-specific. If you clear browser data or use a different browser/device, you'll start fresh.

### Future Enhancements

To add cloud storage and sync across devices, you could integrate:
- Supabase (PostgreSQL + Auth)
- Firebase (Firestore)
- Airtable API

## Tech Stack

- React 18
- Vite (build tool)
- Vanilla CSS (no framework)
- localStorage (data persistence)
