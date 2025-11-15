# 🏥 MediScan AI - Frontend

Modern React frontend for MediScan AI with real-time analytics and document management.

---

## 🎯 Overview

This is the frontend application that provides:
- **Authentication**: Firebase Auth with Email/Password and Google OAuth
- **Document Upload**: Drag-and-drop interface for medical documents
- **Real-time Dashboard**: Live analytics with Firestore integration
- **Patient Management**: CRUD operations for patient records
- **Analytics**: Interactive charts and visualizations
- **Responsive Design**: Mobile-friendly interface with Tailwind CSS

---

## 📋 Prerequisites

- Node.js 16 or higher
- npm or yarn package manager
- Firebase project configured with:
  - Authentication enabled
  - Firestore Database
  - Firebase Hosting (for deployment)

---

## 🚀 Quick Start

### 1. Clone the Repository

```bash
git clone <your-frontend-repo-url>
cd frontend
```

### 2. Install Dependencies

```bash
npm install
# or
yarn install
```

### 3. Firebase Configuration

Create a `.env` file in the frontend root directory:

```env
VITE_FIREBASE_API_KEY=your_api_key_here
VITE_FIREBASE_AUTH_DOMAIN=your-project.firebaseapp.com
VITE_FIREBASE_PROJECT_ID=your_project_id
VITE_FIREBASE_STORAGE_BUCKET=your-project.appspot.com
VITE_FIREBASE_MESSAGING_SENDER_ID=123456789
VITE_FIREBASE_APP_ID=1:123456789:web:abc123
VITE_API_URL=http://localhost:5000
```

**To get your Firebase config:**
1. Go to [Firebase Console](https://console.firebase.google.com/)
2. Select your project
3. Go to Project Settings → General
4. Scroll to "Your apps" section
5. Click the web app icon (</>)
6. Copy the configuration values

### 4. Run Development Server

```bash
npm run dev
# or
yarn dev
```

The app will open at `http://localhost:5173` (Vite default port)

---

## 📂 Project Structure

```
frontend/
├── index.html                 # Entry HTML file
├── package.json               # Dependencies and scripts
├── vite.config.js            # Vite configuration
├── tailwind.config.js        # Tailwind CSS configuration
├── postcss.config.js         # PostCSS configuration
└── src/
    ├── main.jsx              # Application entry point
    ├── App.jsx               # Root component with routing
    ├── index.css             # Global styles
    ├── components/           # Reusable components
    │   ├── Layout.jsx        # Main layout wrapper
    │   └── ProtectedRoute.jsx # Route guard
    ├── pages/                # Page components
    │   ├── Login.jsx         # Authentication page
    │   ├── Dashboard.jsx     # Main dashboard
    │   ├── Upload.jsx        # Document upload
    │   ├── Patients.jsx      # Patient management
    │   ├── PatientDetail.jsx # Patient details
    │   └── Analytics.jsx     # Analytics dashboard
    ├── contexts/             # React contexts
    │   └── AuthContext.jsx   # Authentication state
    └── services/             # External services
        ├── firebase.js       # Firebase configuration
        └── api.js            # API client for backend
```

---

## 🎨 Features

### 🔐 Authentication
- Email/Password login and registration
- Google OAuth integration
- Persistent sessions
- Protected routes

### 📊 Dashboard
- Real-time statistics
- Recent analyses table
- Quick action buttons
- Live data updates via Firestore

### 📤 Document Upload
- Drag-and-drop file upload
- Image preview
- Document type selection
- Patient ID input
- Progress indicators

### 👥 Patient Management
- Add new patients
- View patient list
- Edit patient details
- Delete patients
- Search functionality

### 📈 Analytics
- Medicine frequency charts
- Diagnosis pattern analysis
- Daily analysis trends
- Interactive visualizations with Chart.js

---

## 🌐 Deployment (Firebase Hosting - Free)

### 1. Install Firebase CLI

```bash
npm install -g firebase-tools
```

### 2. Login to Firebase

```bash
firebase login
```

### 3. Initialize Firebase

```bash
firebase init hosting
```

Select:
- **Project**: Choose your existing Firebase project
- **Public directory**: `dist`
- **Single-page app**: Yes
- **GitHub Actions**: No (optional)

### 4. Update Environment Variables

Update `.env` with production backend URL:

```env
VITE_API_URL=https://your-backend.onrender.com
```

### 5. Build and Deploy

```bash
# Build the production bundle
npm run build

# Deploy to Firebase Hosting
firebase deploy --only hosting
```

Your app will be live at: `https://your-project.web.app`

---

## 🛠️ Tech Stack

### Core
- **React 18**: Modern React with hooks
- **Vite**: Fast build tool and dev server
- **React Router v6**: Client-side routing

### UI/Styling
- **Tailwind CSS**: Utility-first CSS framework
- **Lucide React**: Modern icon library
- **Chart.js**: Interactive charts
- **react-chartjs-2**: React wrapper for Chart.js

### Backend Integration
- **Firebase**: Authentication, Firestore, Hosting
- **Axios**: HTTP client for API calls

---

## 🔧 Available Scripts

```bash
# Start development server
npm run dev

# Build for production
npm run build

# Preview production build locally
npm run preview

# Deploy to Firebase (requires build first)
npm run deploy
```

---

## 🎨 Customization

### Changing Colors

Edit `tailwind.config.js`:

```javascript
module.exports = {
  theme: {
    extend: {
      colors: {
        primary: '#your-color',
        secondary: '#your-color',
      }
    }
  }
}
```

### Modifying Layout

The main layout is in `src/components/Layout.jsx`. Customize the navigation, sidebar, or header there.

### Adding New Pages

1. Create a new component in `src/pages/`
2. Add route in `src/App.jsx`
3. Update navigation in `src/components/Layout.jsx`

---

## 🔒 Security

### Firestore Security Rules

Deploy these rules to protect your data:

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    // Users collection
    match /users/{userId} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
    
    // Patients collection
    match /patients/{patientId} {
      allow read, write: if request.auth != null;
    }
    
    // Analyses collection
    match /analyses/{analysisId} {
      allow read, write: if request.auth != null;
    }
  }
}
```

Deploy rules:
```bash
firebase deploy --only firestore:rules
```

---

## 🐛 Troubleshooting

### Issue: Vite dev server not starting
**Solution**: 
- Check if port 5173 is already in use
- Delete `node_modules` and run `npm install` again

### Issue: Firebase configuration error
**Solution**: 
- Verify all `VITE_FIREBASE_*` variables in `.env`
- Ensure `.env` file is in the frontend root directory
- Restart dev server after changing `.env`

### Issue: CORS errors when calling backend
**Solution**: 
- Ensure `VITE_API_URL` points to correct backend
- Verify backend CORS configuration allows your frontend origin

### Issue: Build fails
**Solution**: 
- Clear cache: `rm -rf node_modules dist`
- Reinstall: `npm install`
- Check for TypeScript errors in console

### Issue: Firebase Auth not working
**Solution**: 
- Enable Email/Password in Firebase Console → Authentication → Sign-in methods
- Enable Google OAuth if using it
- Check auth domain in Firebase settings

---

## 📊 Performance Optimization

### Code Splitting
Routes are automatically code-split by React Router. For additional splitting:

```javascript
import { lazy, Suspense } from 'react';

const Analytics = lazy(() => import('./pages/Analytics'));

<Suspense fallback={<div>Loading...</div>}>
  <Analytics />
</Suspense>
```

### Build Optimization

The production build is automatically optimized by Vite:
- Minification
- Tree shaking
- Asset compression
- Code splitting

---

## 🎓 Development Tips

### Hot Module Replacement (HMR)
Vite supports HMR out of the box. Changes will reflect instantly without full page reload.

### Component Development
Use React DevTools browser extension for debugging components and state.

### Debugging Firestore
Use Firebase Console to view and manage Firestore data in real-time.

### API Testing
Test API endpoints using tools like Postman or Thunder Client before integrating.

---

## 📝 License

MIT License - see LICENSE file for details

---

## 👨‍💻 Support

For issues and questions, please open an issue in the repository.

---

**Made with ❤️ using React and Firebase**

