# 📱 Life Organizer

> **100% Offline Personal Life, Inventory, Financial & Health Management Hub**  
> *Developed by **TthBrother***

---

## 🌟 Overview

**Life Organizer** is an all-in-one, privacy-focused Android application designed to help users track, organize, and optimize every aspect of their daily life—completely offline without relying on external cloud databases or third-party servers.

From tracking home inventory and managing financial expenses to monitoring daily fitness steps, managing maintenance schedules, and securing important documents—**Life Organizer** stores 100% of your data locally on your device.

---

## ✨ Key Features & Modules

### 📦 1. Inventory & Stuff Manager
- Track personal belongings, serial numbers, purchase values, and warranties.
- **Hierarchical Storage Locations**: Organize items by `Home ➔ Room ➔ Furniture ➔ Shelf / Cabinet / Drawer`.
- Filter by categories (*Electronics, Clothing, Tools, Kitchenware, Books, etc.*).

### 💰 2. Money & Expense Tracker
- Comprehensive **Income & Expense** transaction logging.
- Categorized spending breakdown with interactive pie charts.
- Support for multiple currencies (**USD $, PKR Rs, SAR, EUR €, GBP £, AED, INR ₹**).
- **Payment Method Tagging**: Cash, Credit Card, Debit Card, Online Bank, UPI.
- Budget usage tracking and spending limit notifications.

### 🧾 3. Receipts Vault & Auto-Expense Sync
- Attach receipt images stored safely in app internal storage (`/receipts/`).
- **Auto-Expense Sync**: Automatically convert saved receipts into expense transactions in the Money Tracker with a single tap.

### 📊 4. Advanced Personal Analytics & Reports
- **Multi-Domain KPI Dashboard**: Real-time aggregated metrics for **Finance**, **Life**, **Health**, and **Productivity**.
- Time range filtering (*Daily, Weekly, Monthly, Yearly*).
- Visual charts for monthly expense breakdown and asset maintenance costs.

### 🏋️ 5. Health & Lifestyle System
- **Accurate Step Counter**: Sensor-driven step detection with hardware DSP filters and hand-shake noise rejection to count actual walking accurately.
- Workout tracker (*Exercise flow, sets, reps, weight, duration, calories*).
- Water intake logging & daily hydration targets.
- Sleep score tracking & weight/BMI metric trends.

### 🛠️ 6. Asset Maintenance System
- Log service histories, oil changes, repairs, and recurring maintenance for vehicles, appliances, and assets.
- Asset-wise total cost accumulation and alert scheduling.

### ✈️ 7. Travel & Trip Organizer
- Plan trips, destinations, start/end dates, and budget tracking.
- Interactive trip packing checklists and expense association.

### 📄 8. Document & Expiry Vault
- Store document details, policy numbers, and expiration dates.
- Expiry warning notifications before critical dates.

### ⏰ 9. Reminders & Exact Alarms
- Schedule exact alarms that trigger even after device reboot or app closure.
- Flexible recurrence rules (*Daily, Weekly, Monthly, Yearly*).
- Quick notification actions (*Mark Complete, Snooze, Clear*).

### 📋 10. Productivity, Habits & Goals
- **Task Manager**: Tasks, subtasks, due dates, priority tags, and overdue alerts.
- **Habit Tracker**: Daily habit tracking with streak counters.
- **Goal Setter**: Milestone tracking and progress bars.
- **Shopping Lists**: Interactive checklist with estimated cost calculation.

### 🎁 11. Special Dates & Gift Ideas
- Save birthdays, anniversaries, and special occasions with auto-detected days of the week.
- Track gift ideas, recipient names, target dates, and purchase status.

---

## 🔒 Security & Privacy

- **100% Offline & Local First**: Zero cloud sync, zero telemetry, zero analytics tracking.
- **Local SHA-256 + Salt Encryption**: Secure PIN lock with dynamic salting.
- **Biometrics Support**: Unlock with Fingerprint or Face recognition.
- **Sensitive Alert Masking**: Option to hide sensitive document numbers and notes on lockscreen notifications.

---

## ⚙️ System & Utility Features

- **Unified Favorites System**: Filter starred items across modules (*Items, Documents, Receipts, Goals, Recipes, Trips*).
- **Central Archive Manager**: Safely archive completed tasks, trips, documents, and items with full restore/delete capabilities.
- **Offline JSON Backup & Restore**: Export complete encrypted JSON snapshots of your database to transfer between devices.
- **GitHub Release Auto-Updater**: In-app updater powered by GitHub Releases (`tahir7890/game`) with semantic version checking (`1.0.0 < 1.1.0`), progress dialog, and `FileProvider` package installation.
- **Dark & Light Mode**: Native Material 3 theming support.

---

## 🛠️ Technology Stack

- **Language**: Java 17
- **Architecture**: MVVM (Model-View-ViewModel), Android Architecture Components
- **Database**: Room SQLite (Local Persistence, Schema v8)
- **UI Components**: Material Design 3, ViewBinding, Navigation Component, ConstraintLayout, MaterialCardView, RecyclerView
- **Concurrency & Backgrounding**: LiveData, Executors, WorkManager, BroadcastReceivers
- **Target SDK**: Android 14 (API Level 34)
- **Min SDK**: Android 7.0 (API Level 24)

---

## 📥 Installation & Setup

1. **Clone the Repository**:
   ```bash
   git clone https://github.com/tahir7890/game.git
   ```
2. **Open in Android Studio**:
   - Open Android Studio (Ladybug / Hedgehog or newer).
   - Select **Open an existing project** and select the cloned directory.
3. **Build APK**:
   ```bash
   ./gradlew assembleDebug
   ```
4. **Install on Device**:
   ```bash
   adb install app/build/outputs/apk/debug/app-debug.apk
   ```

---

## 👤 Author

Developed with ❤️ by **TthBrother**  
- **GitHub**: [@tahir7890](https://github.com/tahir7890)  
- **Repository**: [tahir7890/game](https://github.com/tahir7890/game)

---

## 📄 License

This project is licensed under the MIT License - see the `LICENSE` file for details.
