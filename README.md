# Smart Activity Monitor 🏃‍♀️

A comprehensive Android fitness tracking application built with Java that helps users monitor their daily activity, track workouts, and achieve their fitness goals.

## Features

### Core Functionality
- **User Authentication**
  - Secure registration and login system
  - Two-factor authentication (2FA) with email verification codes
  - Password validation and confirmation

- **Profile Management**
  - Personal information storage (name, email, height, weight)
  - BMI calculation and categorization (Underweight, Normal, Overweight, Obese)
  - Personalized fitness goal recommendations based on BMI
  - Customizable fitness goals (Weight Loss, Muscle Gain, Maintenance, General Fitness)

- **24/7 Step Tracking**
  - Background service for continuous step counting
  - Uses phone's built-in step counter sensor
  - Fallback to accelerometer if step counter unavailable
  - Automatic daily reset at midnight
  - Real-time notification showing daily progress
  - Progress bar tracking toward daily step goal (default: 10,000 steps)

- **Workout Tracking**
  - Live workout sessions with real-time metrics:
    - Step count
    - Distance traveled (km)
    - Speed (km/h)
    - Calories burned (calculated based on BMI and activity)
    - Duration timer
  - Start, stop, and save functionality
  - Quit without saving option

- **Workout Log**
  - Complete history of all saved workouts
  - Displays newest workouts first
  - Beautiful card-based UI with emojis
  - Shows: date, time, duration, steps, distance, calories
  - Total workout count display

## Technology Stack

- **Language:** Java
- **IDE:** Android Studio
- **Minimum SDK:** Android 7.0 (API 24)
- **Target SDK:** Android 13 (API 33)

### Key Libraries & APIs
- **AndroidX AppCompat** - Backwards compatibility
- **Material Design Components** - Modern UI elements
- **RecyclerView** - Efficient list displays
- **CardView** - Card-based layouts
- **Sensor API** - Step counting and accelerometer
- **SharedPreferences** - Local data storage
- **Foreground Service** - Background step tracking
- **Notification API** - Step counter notifications

## Project Structure

```
app/
├── src/main/java/com/example/smartactivitymonitoringapplication/
│   ├── MainActivity.java              # App launcher and router
│   ├── LoginActivity.java             # User login screen
│   ├── RegisterActivity.java          # User registration
│   ├── TwoFactorActivity.java         # 2FA verification
│   ├── ProfileActivity.java           # User profile display
│   ├── CreateProfileActivity.java     # Profile setup (height, weight, goals)
│   ├── WorkoutActivity.java           # Live workout tracking
│   ├── WorkoutLogActivity.java        # Workout history display
│   ├── StepCounterService.java        # Background step counting service
│   ├── Workout.java                   # Workout data model
│   └── WorkoutAdapter.java            # RecyclerView adapter for workout list
│
├── src/main/res/
│   ├── layout/
│   │   ├── activity_main.xml
│   │   ├── activity_login.xml
│   │   ├── activity_register.xml
│   │   ├── activity_two_factor.xml
│   │   ├── activity_profile.xml
│   │   ├── activity_create_profile.xml
│   │   ├── activity_workout.xml
│   │   ├── activity_workout_log.xml
│   │   └── item_workout.xml
│   │
│   └── drawable/
│       └── splash_background.xml      # Gradient background
│
└── AndroidManifest.xml                # App configuration and permissions
```

## Installation & Setup

### Prerequisites
- Android Studio Arctic Fox (2020.3.1) or later
- Android SDK 24 or higher
- Java Development Kit (JDK) 8 or higher

### Steps
1. **Clone or Download** the project
   ```bash
   git clone <repository-url>
   ```

2. **Open in Android Studio**
   - File → Open → Select project directory

3. **Sync Gradle Files**
   - Click "Sync Project with Gradle Files" when prompted
   - Or: File → Sync Project with Gradle Files

4. **Add Dependencies**
   
   Ensure `build.gradle (Module: app)` includes:
   ```gradle
   dependencies {
       implementation 'androidx.appcompat:appcompat:1.6.1'
       implementation 'com.google.android.material:material:1.9.0'
       implementation 'androidx.recyclerview:recyclerview:1.3.2'
       implementation 'androidx.cardview:cardview:1.0.0'
   }
   ```

5. **Update AndroidManifest.xml**
   
   Required permissions:
   ```xml
   <uses-permission android:name="android.permission.ACTIVITY_RECOGNITION" />
   <uses-permission android:name="android.permission.FOREGROUND_SERVICE" />
   <uses-permission android:name="android.permission.POST_NOTIFICATIONS" />
   <uses-permission android:name="android.permission.FOREGROUND_SERVICE_HEALTH" />
   ```

6. **Run the App**
   - Connect Android device or start emulator
   - Click Run (green play button) or Shift + F10

## App Flow

```
1. Launch App (MainActivity)
   ↓
2. Login/Register Screen
   ↓
3. Two-Factor Authentication (2FA Code)
   ↓
4. Profile Screen
   ├── View today's step count
   ├── See BMI & recommendations
   ├── Edit profile
   └── View Workout Log
       ↓
       5. Workout Log Screen
          ├── View past workouts
          └── Add New Workout
              ↓
              6. Workout Tracking Screen
                 ├── Start workout
                 ├── Track steps in real-time
                 ├── Save workout
                 └── Quit without saving
```

## Security Features

- **Password Validation**
  - Minimum 6 characters
  - Confirmation matching
  
- **Two-Factor Authentication**
  - 6-digit verification codes
  - Code expiration (10 minutes)
  - Resend functionality with 60-second cooldown
  - Email masking for privacy

- **Data Storage**
  - Local storage using SharedPreferences
  - No external database required
  - User data persists across sessions

## Key Algorithms

### BMI Calculation
```java
BMI = weight (kg) / (height (m))²
```

### Calorie Calculation
```java
Calories = MET × weight (kg) × time (hours)
```

MET (Metabolic Equivalent) values:
- Slow walk (< 4 km/h): 3.0
- Moderate walk (4-6 km/h): 4.5
- Brisk walk/light jog (6-8 km/h): 7.0
- Running (> 8 km/h): 10.0

### Distance Calculation
```java
Distance (km) = (steps × 0.762 meters) / 1000
```

### Daily Step Reset
- Checks current date vs. last saved date
- Resets at midnight automatically
- Maintains step count throughout the day

## UI/UX Features

- **Material Design** principles
- **Card-based layouts** for better readability
- **Progress bars** for visual goal tracking
- **Color-coded BMI categories**
- **Emoji icons** for intuitive navigation (👟 📍 🔥)
- **Real-time updates** throughout the app
- **Responsive layouts** that adapt to different screen sizes

## Functional Requirements Met

- ✅ FR-1 & FR-2: User account creation with unique username and password
- ✅ FR-3: Log and update personal information (height, weight, goals)
- ✅ FR-4: Track footstep patterns
- ✅ FR-5: Calculate user's BMI
- ✅ FR-6: Suggest target activity goals based on BMI
- ✅ FR-7: Track distance, speed, and footsteps for workouts
- ✅ FR-8: Show calories burned based on BMI, speed, and distance
- ✅ FR-9: Allow users to set their own target goals
- ✅ FR-10: Show number of times target activity level was met
- ✅ FR-11: Display activity level with comparisons to target

## Known Issues & Limitations

1. **Data Persistence**
   - Uses SharedPreferences (local only)
   - No cloud backup
   - Data lost if app is uninstalled

2. **Step Counter Accuracy**
   - Depends on device sensor quality
   - May not work on all devices
   - Falls back to accelerometer (less accurate)

3. **Email Verification**
   - 2FA codes shown in Toast for testing
   - Production version needs real email integration (SendGrid, AWS SES)

4. **Weekly Goal Tracking**
   - Increments counter but doesn't reset weekly
   - Manual reset required

## 🔮 Future Enhancements

- [ ] Cloud database integration (Firebase)
- [ ] Social features (friend challenges, leaderboards)
- [ ] GPS-based route tracking
- [ ] Heart rate monitoring
- [ ] Nutrition tracking
- [ ] Custom workout plans
- [ ] Data export (CSV, PDF)
- [ ] Dark mode support
- [ ] Widget for home screen
- [ ] Integration with wearables (Fitbit, Apple Watch)
- [ ] Real email service for 2FA
- [ ] Password reset functionality
- [ ] Profile photo upload
- [ ] Achievement badges
- [ ] Weekly/Monthly statistics and charts

## Contributors

- Shannon Crandley - Lead Developer

## License

This project is created for educational purposes.

## Acknowledgments

- Android Sensor API documentation
- Material Design guidelines
- Stack Overflow community

---

## Support

For issues or questions:
1. Check existing issues in the repository
2. Review Android Studio Logcat for error messages
3. Ensure all permissions are granted in device settings
4. Verify step counter sensor availability on your device

---

**Built using Android Studio and Java**
