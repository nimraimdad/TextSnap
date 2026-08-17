# 📱 TextSnap — Smart OCR Text Scanner

TextSnap is a Flutter-based Android application that extracts text from images using **Google ML Kit Text Recognition**. The app is designed to provide fast, simple, and privacy-friendly text scanning without requiring a backend or server.

## ✨ Features

* 📷 **Camera Text Scanning** — Capture an image and extract text instantly.
* 🖼️ **Gallery Import** — Select existing images or screenshots for text extraction.
* ✏️ **Text Review & Editing** — Review and correct recognized text before using it.
* 📋 **Copy to Clipboard** — Easily copy extracted text.
* 📤 **Native Share** — Share extracted text through WhatsApp, email, notes, and other supported apps.
* 🕘 **Scan History** — Automatically save previous scans locally with date and time.
* 🔍 **History Search & Delete** — Find and manage previously saved scans.
* 🔦 **Flash Toggle** — Use the camera flash for low-light scanning.
* 🔢 **Word & Character Count** — View text statistics on the result screen.
* 🌙 **Dark & Light Mode** — Supports Material 3 theming and follows the system appearance setting.
* 📱 **Offline OCR Processing** — Core OCR processing is performed on-device using Google ML Kit.

## 🛠️ Technologies Used

| Technology           | Purpose                                       |
| -------------------- | --------------------------------------------- |
| **Flutter**          | Cross-platform mobile application development |
| **Dart**             | Application programming language              |
| **Google ML Kit**    | On-device text recognition / OCR              |
| **SQLite (sqflite)** | Local scan history storage                    |
| **camera**           | Camera preview and image capture              |
| **image_picker**     | Gallery image selection                       |
| **share_plus**       | Native text sharing                           |
| **Material 3**       | Application UI and theming                    |
| **Git & GitHub**     | Version control and source management         |

## 🏗️ Application Workflow

```text
Image Source
     │
     ├── Camera
     │
     └── Gallery
          │
          ▼
   Google ML Kit OCR
          │
          ▼
     Extracted Text
          │
          ├── Edit
          ├── Copy
          ├── Share
          └── Save to History
                     │
                     ▼
              Local SQLite Storage
```

## 🔒 Backend-Free Architecture

TextSnap does not require a custom backend server or API for its core OCR functionality.

The text recognition process is performed directly on the device using Google ML Kit. Scan history is also stored locally using SQLite.

This allows the core scanning functionality to work without sending images to a custom server.

## 📂 Project Structure

```text
textsnap/
├── android/
├── ios/
├── assets/
├── lib/
├── test/
├── web/
├── windows/
├── linux/
├── macos/
├── pubspec.yaml
├── pubspec.lock
└── README.md
```

## 🚀 Getting Started

### Prerequisites

Make sure the following are installed:

* Flutter SDK
* Dart SDK
* Android Studio / Android SDK
* VS Code or another Flutter-compatible IDE
* A physical Android device or Android emulator

### Installation

Clone the repository:

```bash
git clone https://github.com/nimraimdad/TextSnap.git
```

Navigate to the project directory:

```bash
cd TextSnap
```

Install dependencies:

```bash
flutter pub get
```

Run the application:

```bash
flutter run
```

## 📦 Play Store Testing

A signed Android App Bundle (`.aab`) was generated for the project and the application was successfully submitted to the **Google Play Store Internal Testing** track.

The release build was also installed and tested on a physical Android device through the Play Store.

## 🧪 Testing & Debugging

During development, the application was tested through:

* Physical Android device testing
* USB debugging
* Google Play Store Internal Testing
* Flutter debugging and logs
* Release build testing

Several development and release issues were identified and resolved, including:

* Android package name mismatch
* `MainActivity` package/folder mismatch
* Release signing configuration issues
* R8 build issues
* Debug vs. release signing conflicts
* Play Store release notes formatting

## 🤖 AI-Assisted Development

AI assistance using **Claude** was used during the development process for coding support, debugging, problem solving, and development guidance.

The application development, testing, configuration, debugging, and release process were performed as part of the internship project.

## 📌 Current Status

**Status: Internal Testing**

TextSnap has been built as a functional Flutter Android application and submitted to the Google Play Store Internal Testing track.

## 🔮 Future Improvements

Possible future improvements include:

* Crop-before-scan functionality
* Further OCR accuracy improvements
* Additional usability improvements based on testing feedback
* Public Google Play Store release

## 👩‍💻 Developer

**Nimra Choudhary**

BS Computer Science
COMSATS University Islamabad, Sahiwal Campus

---

⭐ If you find this project useful, feel free to explore the repository.
