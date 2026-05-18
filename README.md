# TimeIn/Timeout System - Campus Access Control Platform

## Overview

A comprehensive mobile attendance and access control system designed for educational institutions. Built with **React Native**, **Expo**, and **Firebase**, this platform provides real-time student presence tracking, guard monitoring, and administrative oversight through role-based portals.

The system enables seamless check-in/check-out management using QR code scanning or manual vehicle plate entry, with instant notifications and activity logging for enhanced campus security and attendance accountability.

---

## 🎯 Key Features

### User Portal (Students, Staff, Faculty, Guests)

#### Student Features
- **QR-based Check-in/Check-out**: View personal QR code access card for campus entry/exit
- **Real-time Notifications**: Instant alerts when scanned by guards
- **Notification History**: Track all time-in/time-out events with timestamps and details
- **Activity Dashboard**: Personal attendance records and enrollment status
- **Class Schedule Integration**: View scheduled classes and campus locations
- **Absence Tracking**: Monitor attendance percentage and absence records

#### Staff Features
- **QR Access Card**: Personal QR code for campus entry/exit and facility access
- **Real-time Notifications**: Instant alerts for all check-in/check-out events
- **Attendance Records**: Comprehensive work hour and attendance tracking
- **Activity History**: Detailed logs of all access events with timestamps
- **Department Dashboard**: View department-wide activity and schedules
- **Compliance Reports**: Access attendance reports for HR and compliance purposes

#### Faculty Features
- **QR Access Card**: Personal QR code for campus access and office entry
- **Real-time Notifications**: Instant alerts when accessing campus facilities
- **Class Attendance Logs**: Monitor student attendance for courses taught
- **Office Hours Tracking**: Track time in office and availability
- **Department Integration**: View department events and faculty schedules
- **Attendance Analytics**: Generate reports on student/staff attendance patterns

#### Guest Features
- **Temporary QR Code**: Time-limited QR code provided at check-in
- **Basic Notifications**: Receive check-in/check-out confirmations
- **Limited History**: View personal access events during visit
- **Restricted Access**: Limited to designated areas based on guest permissions
- **Contact Information**: Emergency contact and visit purpose on file
- **Visit Duration Tracking**: See remaining time for campus visit

### Guard Portal
- **QR Code Scanner**: Real-time camera-based QR code scanning for student verification
- **Manual Plate Entry**: Alternative vehicle plate recognition and entry logging
- **Scan Notifications**: Immediate confirmation of successful entries with action details
- **Activity Monitoring**: Live feed of all scanned entries
- **Notification History**: Complete record of all scanned events

### Admin Dashboard
- **User Management**: Create, manage, and monitor student and guard accounts
- **Security Controls**: Role-based access control and firestore security rules
- **Activity Analytics**: Comprehensive logs and attendance statistics
- **System Configuration**: Admin panel for system-wide settings

### Core Features
- **Role-Based Access Control**: Student, Staff, Faculty, Guest, Guard, and Admin roles with distinct permissions
- **Real-time Notifications**: Firebase-powered instant notifications and banners
- **Notification History with Clear Function**: View, manage, and clear past notifications
- **Secure Authentication**: Firebase Auth integration with email/password authentication
- **Activity Logging**: Complete audit trail of all system activities
- **Responsive Design**: Mobile-optimized UI with support for iOS, Android, and Web

---

## 🛠️ Tech Stack

### Frontend
- **React Native** - Cross-platform mobile development
- **Expo** - React Native framework with easy deployment
- **Expo Router** - File-based routing system
- **TypeScript** - Type-safe development
- **React Hooks** - State management and side effects

### Backend & Services
- **Firebase Firestore** - Real-time NoSQL database
- **Firebase Authentication** - Secure user auth and session management
- **Firebase Rules** - Custom security rules for data access control

### UI & Styling
- **React Native StyleSheet** - Native styling
- **Ionicons** - Icon library for UI components
- **Expo Vector Icons** - Additional icon support
- **Custom Components** - Reusable alert, loader, and notification components

### Additional Tools
- **ESLint** - Code quality and style enforcement
- **Expo Camera** - QR code scanning functionality
- **Haptic Feedback** - Tactile user feedback

---

## 📋 Project Structure

```
StudentPortalApp/
├── app/                              # App routing & screens
│   ├── (tabs)/                      # Tab navigation
│   ├── screens/
│   │   ├── GuardScreen.tsx          # Guard QR scanner & manual entry
│   │   ├── StudentScreen.tsx        # Student dashboard
│   │   ├── AdminScreen.tsx          # Admin dashboard
│   │   └── GuardActivityScreen.tsx  # Guard activity logs
│   ├── index.tsx                    # Home screen
│   ├── admin.tsx                    # Admin route
│   ├── guard.tsx                    # Guard route
│   ├── student.tsx                  # Student route
│   └── _layout.tsx                  # App layout
│
├── components/                       # Reusable UI components
│   ├── NotificationHistory.tsx      # Notification list with clear button
│   ├── NotificationHistoryModal.tsx # Modal wrapper for history
│   ├── ScanNotificationBanner.tsx   # Real-time scan notifications
│   ├── CustomAlert.tsx              # Custom alert dialog
│   ├── LoaderComponent.tsx          # Full-screen loader
│   └── [other UI components]
│
├── services/                         # Business logic & API integration
│   ├── authService.ts               # Authentication logic
│   ├── guardService.ts              # Guard operations (QR scanning, plate entry)
│   ├── notificationService.ts       # Notification management
│   ├── firebaseConfig.ts            # Firebase configuration
│   ├── securityService.ts           # Security & validation
│   └── [other services]
│
├── types/                            # TypeScript type definitions
├── hooks/                            # Custom React hooks
├── constants/                        # App constants & theme
├── assets/                           # Images & static assets
└── package.json
```

---

## 🚀 Getting Started

### Prerequisites
- **Node.js** 18+ and npm
- **Expo CLI** (optional, but recommended)
- Physical device or emulator with camera support (for QR scanning)

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd StudentPortalApp
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Configure Firebase**
   - Add your `google-services.json` (Android) and `GoogleService-Info.plist` (iOS) to the project

4. **Start the development server**
   ```bash
   npx expo start
   ```

5. **Open on your device**
   - Android: Press `a`
   - iOS: Press `i`
   - Web: Press `w`

### Test Accounts
- **Student**: Use provided student credentials
- **Staff**: Use provided staff credentials
- **Faculty**: Use provided faculty credentials
- **Guest**: Use provided guest credentials
- **Guard**: Use provided guard credentials
- **Admin**: Use provided admin credentials

---

## 📲 Usage Guide

### For Students
1. Login with student credentials
2. View personal QR code on dashboard
3. Present QR code to guard for scanning
4. Receive instant notification when scanned
5. Check notification history for attendance records

### For Staff & Faculty
1. Login with staff/faculty credentials
2. Access personal QR code for campus entry/exit
3. Receive real-time notifications when scanned
4. Track attendance and access history
5. View activity logs for compliance purposes

### For Guests
1. Use guest access credentials provided by institution
2. Display QR code at entry points
3. Receive notifications of check-in/check-out events
4. Limited access to system features based on guest role

### For Guards
1. Login with guard credentials
2. **Option A - QR Scanning**: Point camera at student QR code
3. **Option B - Manual Entry**: Enter vehicle plate number directly
4. View real-time confirmation notifications
5. Access activity logs and notification history
6. Clear past notifications from history

### For Admins
1. Access admin dashboard
2. Manage user accounts and roles
3. Review system activity logs
4. Monitor attendance and security events
5. Configure system settings

---

## 🔒 Security Features

- **Firebase Security Rules**: Custom Firestore rules for data access control
- **Role-Based Access Control (RBAC)**: Distinct permissions for each user role
- **Secure Authentication**: Firebase Auth with encrypted credentials
- **Session Management**: Automatic logout and session cleanup
- **Data Validation**: Input validation and sanitization
- **Audit Logging**: Complete activity tracking for compliance

---

## 🎨 UI/UX Highlights

- **Dark/Light Theme Support**: Adaptive color scheme based on system preferences
- **Real-time Notifications**: Toast-style banners for immediate feedback
- **Loading States**: Clear visual feedback during async operations
- **Error Handling**: User-friendly error messages and recovery options
- **Responsive Layout**: Works seamlessly on all device sizes

---

## 📊 API & Services

### Guard Service
- `processGuardEntry()` - Handle QR scan or manual plate entry
- `logGuardActivity()` - Record guard actions

### Notification Service
- `createScanNotification()` - Create notification on successful scan
- `fetchUserNotificationHistory()` - Retrieve user notifications
- `fetchGuardNotificationHistory()` - Retrieve guard notifications
- `clearUserNotifications()` - Mark user notifications as read
- `clearGuardNotifications()` - Mark guard notifications as read

### Auth Service
- `loginUser()` - Authenticate users
- `logoutUser()` - Terminate sessions
- `getCurrentUser()` - Get active user info

---

## 🧪 Testing

```bash
# Run linter
npm run lint

# Format code
npm run lint -- --fix

# Start development server
npm start

# Run on Android emulator
npm run android

# Run on iOS simulator
npm run ios

# Run on web
npm run web
```

---

## 📝 Configuration

### Theme
- Located in `constants/theme.ts`
- Primary color: `#1f8e4d` (Green)
- Secondary colors and typography defined centrally

### Firebase
- Configuration in `services/firebaseConfig.ts`
- Firestore database setup
- Authentication providers

---

## 🚧 Development

### Adding New Features
1. Create new component in `components/` or screen in `app/screens/`
2. Add type definitions in `types/index.ts`
3. Create service functions in `services/`
4. Update routing in `app/_layout.tsx` if needed

### Code Style
- ESLint configured for code quality
- TypeScript for type safety
- Follow React best practices and hooks patterns

---

## 📦 Deployment

### Android
```bash
npx expo build:android
```

### iOS
```bash
npx expo build:ios
```

### Web
```bash
npx expo build:web
```

---

## 🐛 Troubleshooting

- **Camera not working**: Ensure camera permissions are granted
- **Firebase connection errors**: Verify Firebase configuration
- **QR scanner not working on web**: QR scanner is device-only; use manual plate entry on web
- **Build errors**: Clear cache with `npm run reset-project` and reinstall

---

## 📄 License

MIT License

Copyright (c) 2026 Quezon City University

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

---

## 👥 Contributing

Contributions are welcome! Please follow the existing code style and create pull requests with clear descriptions.

---

## 📞 Support

For issues or questions, please contact the development team or open an issue in the repository.

---

**Built with ❤️ for campus safety and attendance management**
