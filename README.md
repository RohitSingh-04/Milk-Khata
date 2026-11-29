# Milk Khata 🥛

An intelligent Android application designed to automate the tracking and management of daily milk delivery slips. Built with Java and Android Studio, Milk Khata leverages Google ML Kit for seamless OCR extraction, Room Database for local storage, and MPAndroidChart for visual data analysis.

## ✨ Key Features

**📸 Smart OCR & Auto-Fill (Home Tab)**
* **Unified Document Scanner:** A single streamlined interface for both live camera scanning and gallery imports, enhanced with custom 3x3 Convolution Kernel sharpening and ColorMatrix contrast optimization.
* **Smart Math Extraction & Auto-Fill:** Regex-powered extraction parses Date, Quantity, Rate, Amount, and Incentive. If values are missing or misaligned, the app automatically calculates them (e.g., auto-filling Amount when Qty and Rate are detected or manually entered).
* **Live Validation:** Enforces strict `dd/MM/yyyy` date formats and validates arithmetic with a 0.10 floating-point tolerance before saving to the local database.

**📜 History & Tracking (History Tab)**
* **Chronological Sorting:** View all saved slips accurately sorted by calendar date.
* **Duplicate Detection:** Smart logic instantly highlights multiple entries saved on the exact same date.
* **Date Filtering & Management:** Precise Start and End date filtering. Tap to view receipt details, or clear the entire database easily using the fixed footer layout.
* **Image Export:** Save internally stored receipt images directly to the public device gallery.

**📊 Analytics Dashboard (Analysis Tab)**
* **Dynamic Visual Charts:** Interactive graphs powered by MPAndroidChart.
* **Comprehensive Metrics:** Track **Amount per Day** (Line Chart), **Average Rate per Day** (Bar Chart), **Quantity per Day** (Bar Chart), **Entry Frequency**, and **Total Incentives**.
* **Custom Date Ranges:** Apply calendar filters to isolate specific billing periods and update chart data dynamically.

**📁 Export & Share**
* **CSV Generation:** One-click database export to a fully formatted `.csv` spreadsheet.
* **Native Sharing:** Share exports directly to WhatsApp, Google Drive, or Email using the Android Share Sheet via `FileProvider`.

## 🛠️ Tech Stack

* **Language:** Java
* **UI/UX:** XML, Material Design components, ColorStateLists, Dark Mode Support
* **Database:** Room Persistence Library (SQLite)
* **Machine Learning:** Google ML Kit (Document Scanner API, Text Recognition API)
* **Data Visualization:** MPAndroidChart (v3.1.0)
* **Concurrency:** `java.util.concurrent.Executors` for non-blocking database operations

## 🚀 Installation

### Option 1: Install the APK directly
1. Go to the [Releases](../../releases) section of this repository.
2. Download the latest `Milk_Khata.apk`.
3. Transfer the file to your Android device and install it (ensure "Install from Unknown Sources" is enabled in your device settings).

### Option 2: Build from Source
1. Clone the repository:
   ```bash
   git clone [https://github.com/RohitSingh-04/Milk-Khata.git](https://github.com/RohitSingh-04/Milk-Khata.git)
   ```
2. Open the project in Android Studio.
3. Allow Gradle to sync and download the required dependencies (Room, ML Kit, MPAndroidChart).
4. Click Run (Shift + F10) to deploy to an emulator or connected physical device

##👨‍💻 Developer
Rohit Singh
- GitHub: @RohitSingh-04
- LinkedIn: linkedin.com/in/rohiyaa