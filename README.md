<p align="center"><img src="https://capsule-render.vercel.app/api?type=waving&color=0:1e3a8a,100:0ea5e9&height=180&section=header&text=Android-AntiTheft&fontSize=42&fontColor=ffffff&animation=fadeIn" alt="Android-AntiTheft Banner" /></p>

<p align="center">
  <img src="https://img.shields.io/badge/Java-100.0%25-orange?style=for-the-badge">
  <img src="https://img.shields.io/github/stars/xn-coder/Android-AntiTheft?style=for-the-badge">
  <img src="https://img.shields.io/github/last-commit/xn-coder/Android-AntiTheft?style=for-the-badge">
  <img src="https://img.shields.io/github/license/xn-coder/Android-AntiTheft?style=for-the-badge">
</p>

# Android-AntiTheft

Secure your Android device against theft with this powerful, open-source anti-theft application. Keep your data safe and locate your device with ease.

## 📱 Overview

**Android-AntiTheft** is a native Android security application designed to protect lost or stolen devices through comprehensive SMS-based remote control. Built with Java and Firebase, it provides location tracking, ringer control, camera flash, and secure authentication features for devices running SDK 26+.

## 🛠️ Tech Stack

| Category | Details |
| :--- | :--- |
| **Language** | Java 1.8 (100.0%) |
| **Build System** | Gradle with Android Gradle Plugin 8.4.0 |
| **Firebase Services** | Authentication, Location, Database |
| **AndroidX Libraries** | AppCompat, Material Design, ConstraintLayout |
| **Local Database** | SQLiteOpenHelper (two databases) |
| **Min SDK** | 26 (Android 8.0 Oreo) |
| **Target SDK** | 34 (Android 14) |

## 📂 Project Structure

```mermaid
graph TD
    subgraph app/src/main/java/com/xncoder/advanceprotection
        W[Welcome.java] -->|auto-navigate| H[Home.java]
        H -->|login flow| L[Login.java]
        L -->|register| R[Register.java]
        R -->|verify email| V[Verify.java]
        S[SecureCode.java] -->|PIN setup| SmsReceiver[SmsReceiver.java]
        SmsReceiver -->|SMS commands| SmsService[SmsService.java]
        SaveC[SaveCredentials] -->|auto-login| W
        SaveL[SaveLocation] -->|GPS links| DB[(SQLite DBs)]
    end

    subgraph app/src/main/res
        L[layouts (XML)] -->|UI| D[drawables & mipmaps]
        M[values/] -->|themes, strings, colors| xml[xml rules]
    end

    style Android-AntiTheft fill:#e1f5fe,stroke:#01579b,stroke-width:2px
```

## 📦 Installation & Setup

### Prerequisites
- Android Studio (latest version recommended)
- JDK 8+ compatibility
- Firebase project configured with Authentication enabled

### Setup Steps
1. **Clone repository:**
   ```bash
   git clone https://github.com/xn-coder/Android-AntiTheft.git
   cd Android-AntiTheft
   ```

2. **Open in Android Studio:**
   - Open `Android-AntiTheft/` directory
   - Allow Gradle to sync

3. **Firebase Configuration:**
   - Place `google-services.json` in `app/` directory (already present)
   - Enable Email/Password authentication in Firebase Console
   - Enable required Firebase services (Auth, Location)

4. **Environment Variables:**
   - No `.env` file required; Firebase config embedded in `google-services.json`
   - Package name: `com.xncoder.advanceprotection`

### Build & Run Commands

**Gradle Tasks (from project root):**
```bash
# Sync project with Gradle files
./gradlew syncGradle

# Build debug APK
./gradlew assembleDebug

# Build release APK (with minify disabled per build.gradle)
./gradlew assembleRelease

# Run unit tests
./gradlew test

# Run instrumented tests (on device/emulator)
./gradlew connectedAndroidTest
```

### Development Commands
```bash
# Clean build cache
./gradlew clean

# Run app on connected device/emulator
./gradlew installDebug

# Generate ProGuard mapping (release mode configured but minifyEnabled=false)
# Proguard rules defined in app/proguard-rules.pro
```

### Test Suites
- **Unit Tests:** `ExampleUnitTest.java` - Basic JUnit test (addition verification)
- **Instrumented Tests:** `ExampleInstrumentedTest.java` - Android context verification

### Release Configuration
- `minSdk = 26` (Android 8.0 Oreo)
- `targetSdk = 34` (Android 14)
- `versionCode = 1`, `versionName = "1.0"`
- Release build: `isMinifyEnabled = false`, ProGuard files configured
- Baseline profiles generated for API levels 28-30 and 31+

## 📸 Repository Images

![Background](app/src/main/res/drawable/background.png)
![ic_launcher (mdpi)](app/src/main/res/mipmap-mdpi/ic_launcher.webp)
![ic_launcher (xhdpi)](app/src/main/res/mipmap-xhdpi/ic_launcher.webp)
![ic_launcher (xxhdpi)](app/src/main/res/mipmap-xxhdpi/ic_launcher.webp)
![ic_launcher (xxxhdpi)](app/src/main/res/mipmap-xxxhdpi/ic_launcher.webp)

## 🔧 Scripts & Environment Variables

| Key | Value / Description |
| :--- | :--- |
| **minSdk** | 26 (Android 8.0 Oreo) |
| **targetSdk** | 34 (Android 14) |
| **versionCode** | 1 |
| **versionName** | "1.0" |
| **Proguard** | `isMinifyEnabled = false` (release), rules in `app/proguard-rules.pro` |
| **Package Name** | `com.xncoder.advanceprotection` |
| **Firebase Config** | `app/google-services.json` (Project #: 331990668182, ID: android-security-3e7d5) |

## 🧪 Test Suites

| Test Type | File | Description |
| :--- | :--- | :--- |
| **Unit Test** | `ExampleUnitTest.java` | Basic JUnit test verifying addition |
| **Instrumented Test** | `ExampleInstrumentedTest.java` | Android context verification test |

## 📄 License

License information not specified in repository. Please refer to the `LICENSE` file or GitHub repository for usage terms.

<!-- readme-builder:fingerprint=9f69d91a97084b73 -->
