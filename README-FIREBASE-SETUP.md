# Firebase Setup Guide for Doctor Booking App

## Step 1: Install Firebase CLI
```bash
npm install -g firebase-tools
```

## Step 2: Create Firebase Project
1. Go to [Firebase Console](https://console.firebase.google.com/)
2. Click "Create a project"
3. Enter project name: `doctor-booking-app`
4. Follow the setup wizard

## Step 3: Configure Firebase in Your Project

### 3.1 Update Firebase Configuration
Replace the placeholder values in `lib/firebase.ts` with your actual Firebase config:
```typescript
const firebaseConfig = {
  apiKey: "your-actual-api-key",
  authDomain: "your-project.firebaseapp.com",
  projectId: "your-project-id",
  storageBucket: "your-project.appspot.com",
  messagingSenderId: "your-sender-id",
  appId: "your-app-id"
};
```

### 3.2 Set Environment Variables
Create `.env.local` file in your project root:
```bash
NEXT_PUBLIC_FIREBASE_API_KEY=your_api_key
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=your_project.firebaseapp.com
NEXT_PUBLIC_FIREBASE_PROJECT_ID=your_project_id
NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=your_project.appspot.com
NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=your_sender_id
NEXT_PUBLIC_FIREBASE_APP_ID=your_app_id
```

## Step 4: Initialize Firebase in Your Project
```bash
firebase login
firebase init
```

During initialization, select:
- **Hosting**: Configure files for Firebase Hosting
- **Firestore**: Set up Firestore database
- **Emulators**: Optional, for local development

## Step 5: Set Up Firestore Database

### 5.1 Create Collections
1. Go to Firebase Console → Firestore Database
2. Click "Create database"
3. Choose "Start in production mode"
4. Select your location (e.g., `us-central1`)

### 5.2 Upload Sample Data
```bash
node scripts/seed-firebase.js
```

## Step 6: Configure Firestore Security Rules
The rules are already configured in `firestore.rules`. To deploy:
```bash
firebase deploy --only firestore:rules
```

## Step 7: Deploy to Firebase Hosting

### 7.1 Build the Project
```bash
npm run build
```

### 7.2 Deploy
```bash
firebase deploy
```

## Step 8: Test Your Setup

### 8.1 Test Database Connection
Create a test component to verify Firebase connection:

```typescript
// Test component
import { bookingService } from '@/lib/booking-service';

async function testFirebase() {
  try {
    const doctors = await bookingService.getDoctors();
    console.log('Doctors loaded:', doctors);
    
    const appointments = await bookingService.getUserAppointments('test-user-id');
    console.log('Appointments:', appointments);
    
    console.log('Firebase setup successful!');
  } catch (error) {
    console.error('Firebase error:', error);
  }
}
```

## Step 9: Update Components to Use Firebase

### 9.1 Update Doctor List Component
Replace local data with Firebase data:
```typescript
// In your doctor list component
import { bookingService } from '@/lib/booking-service';
import { useEffect, useState } from 'react';

export function DoctorList() {
  const [doctors, setDoctors] = useState([]);
  
  useEffect(() => {
    bookingService.getDoctors().then(setDoctors);
  }, []);
  
  // Render doctors...
}
```

### 9.2 Update Booking Form
Use Firebase for appointment creation:
```typescript
// In booking form
import { bookingService } from '@/lib/booking-service';

const handleBooking = async (formData) => {
  try {
    const appointmentId = await bookingService.createAppointment({
      ...formData,
      userId: currentUser.uid,
      status: 'pending'
    });
    console.log('Appointment created:', appointmentId);
  } catch (error) {
    console.error('Booking error:', error);
  }
};
```

## Step 10: Environment Variables for Production

### 10.1 Production Environment
Create `.env.production` with production Firebase config:
```bash
NEXT_PUBLIC_FIREBASE_API_KEY=production_api_key
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=production_project.firebaseapp.com
# ... other production values
```

### 10.2 Deploy to Production
```bash
firebase use production
firebase deploy
```

## Troubleshooting

### Common Issues

1. **Module not found errors**
   - Run `npm install firebase firebase-admin`
   - Ensure all imports are correct

2. **Firebase config errors**
   - Double-check your Firebase project settings
   - Verify environment variables are set correctly

3. **Firestore permission errors**
   - Check Firestore security rules
   - Ensure proper authentication setup

4. **Deployment issues**
   - Make sure `firebase.json` is configured correctly
   - Check that all environment variables are set

## Support

For issues with Firebase setup:
1. Check Firebase documentation: https://firebase.google.com/docs
2. Review Next.js Firebase integration: https://firebase.google.com/docs/web/nextjs
3. Check the Firebase community on GitHub

## Next Steps

1. Set up Firebase Authentication
2. Add real-time updates with Firestore listeners
3. Implement Firebase Cloud Functions for server-side logic
4. Add Firebase Analytics for tracking
5. Set up Firebase Performance Monitoring
