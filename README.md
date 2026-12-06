# Pocket Money Tracker

A native Android personal finance and savings tracker built with **Kotlin**, **Jetpack Compose**, and **Firebase** (Authentication & Cloud Firestore). Designed to help students and individuals log daily income and expenses, manage category budgets, track recurring transactions, and visualize spending patterns in real time.

---

## Features

- **Authentication:** User sign-up and sign-in powered by Firebase Authentication (`AuthScreen`).
- **Interactive Dashboard:** Real-time overview of current balance, recent transactions, and quick-action navigation (`DashboardScreen`).
- **Transaction Logging:** Add income or expense entries with category, payment method (`Cash`, etc.), notes, and timestamps (`AddTransactionScreen`).
- **Category Budgets:** Set and monitor monthly spending limits per category (`BudgetsScreen`).
- **History & Search:** Browse full transaction history (`HistoryScreen`) and filter/search entries (`SearchScreen`).
- **Spending Analytics:** Visual breakdown of income vs. expenses and category-level insights (`StatsScreen`).
- **Notifications & Settings:** In-app notification components (`NotificationComponents`) and user preferences (`SettingsScreen`).

---

## Tech Stack

- **Language & UI:** Kotlin, Jetpack Compose (Material 3), Navigation Compose
- **Architecture:** MVVM (`MainViewModel`, `StateFlow` / Compose state) with `FirebaseRepository`
- **Backend & Sync:** Firebase Authentication, Cloud Firestore
- **Async & Serialization:** Kotlin Coroutines, Moshi
- **Local Persistence:** Room (`androidx.room`)
- **Testing:** JUnit, Robolectric, Roborazzi screenshot tests, AndroidX Instrumented tests

---

## Project Structure

```text
app/src/main/java/com/example/
├── MainActivity.kt
├── data/
│   ├── FirebaseRepository.kt
│   └── Models.kt               # User, Transaction, Budget, RecurringTransaction
├── ui/
│   ├── screens/
│   │   ├── AddTransactionScreen.kt
│   │   ├── AuthScreen.kt
│   │   ├── BudgetsScreen.kt
│   │   ├── DashboardScreen.kt
│   │   ├── HistoryScreen.kt
│   │   ├── NotificationComponents.kt
│   │   ├── SearchScreen.kt
│   │   ├── SettingsScreen.kt
│   │   └── StatsScreen.kt
│   └── theme/
└── viewmodel/
    └── MainViewModel.kt
```

---

## Setup & Running Locally

**Prerequisites:** Android Studio (Iguana or newer), JDK 11+, Android SDK (minSdk 24, targetSdk 36).

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Ashish-51/pocket-money-tracker.git
   cd pocket-money-tracker
   ```
2. **Configure environment variables:**
   Copy `.env.example` to `.env` and add your API keys (handled by the Secrets Gradle Plugin).
3. **Configure Firebase:**
   Ensure your Firebase project configuration (`google-services.json` if required for your own Firebase instance) is in place for Authentication and Firestore.
4. **Open in Android Studio:**
   Open the project directory, allow Gradle to sync, and run the `app` configuration on an emulator or physical Android device (API 24+).
