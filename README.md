# CamVitals — Mobile Health & rPPG Vital Signs App (React Native / Expo)

Cross-platform mobile application for **CamVitals** (Graduation Project, graded **Excellent** — Computer & Systems Engineering, Helwan University). Built with **React Native (Expo)** and **Firebase**, enabling contactless camera-based vital signs monitoring, doctor-patient workflows, telemedicine video calls, and nearby clinic maps.

<p align="center">
  <img src="./screenshots/login_screen.jpg" alt="CamVitals Login Screen" width="28%" />
  <img src="./screenshots/signup_screen.jpg" alt="CamVitals Role-Based Sign Up" width="28%" />
  <img src="./screenshots/forgot_password_screen.jpg" alt="CamVitals Password Reset" width="28%" />
</p>

## Key Features
- **Role-Based Firebase Authentication (`src/auth/`, `LoginScreen`, `SignUpScreen`, `ForgotPasswordScreen`):** Separate **Patient** and **Doctor** registration/sign-in flows with email verification, input validation, and password reset via Firebase Auth.
- **Contactless Vital Signs Capture (`CaptureVitalSignsScreen`, `ResultsScreen`, `VitalSignBox`):** Camera integration (`expo-camera`, `expo-av`) to capture face video for rPPG vital signs estimation and display structured results.
- **Health Reports & Trends (`ReportsScreen`, `PatientReportsScreen`):** Interactive health charts powered by `react-native-chart-kit` for tracking patient readings over time.
- **Doctor & Patient Management (`HomeScreen`, `MyDoctorsScreen`, `PatientsScreen`):** Dedicated dashboards and tab/stack navigation (`@react-navigation`) for both roles.
- **Telemedicine Video Consultations (`PreMeetingScreen`, `VideoCallScreen`):** Integrated pre-meeting lobby and in-app video call workflow.
- **Nearby Clinics & Location Map (`MapsScreen`):** Interactive map view using `react-native-maps` and `expo-location`, plus local notifications (`expo-notifications`).

## Tech Stack
- **Mobile Framework:** React Native (`0.76`), Expo (`~52`), React Navigation (`bottom-tabs`, `native-stack`)
- **Backend & Auth:** Firebase Authentication (`firebase` v11)
- **Device & UI Modules:** `expo-camera`, `expo-av`, `expo-location`, `expo-notifications`, `react-native-maps`, `react-native-chart-kit`, `react-native-webview`

## Setup & Run
1. Install dependencies:
   ```bash
   npm install
   ```
2. Add your Firebase credentials in `src/config/firebase.config.js`.
3. Start the Expo dev server:
   ```bash
   npx expo start
   ```
