# 🐢 TurtleDrive

**Parcel Delivery Mobile Application — Sender, Receiver & Rider Platform**

> A cross-platform parcel delivery application built with **Flutter (Dart)** and **Firebase**, connecting **Senders**, **Receivers**, and **Riders** with phone-number lookup, map-based navigation, and photo proof of delivery.

[Overview](#-overview) • [Delivery Workflow](#-delivery-workflow) • [Key Features](#-key-features) • [Tech Stack](#-tech-stack) • [Getting Started](#-getting-started)

## 📌 Overview

**TurtleDrive** makes peer-to-peer parcel delivery simple and fast with a real-time workflow for three user roles inside a single application:

* **📦 Sender:** Searches for receivers by **phone number**, creates delivery jobs, and tracks shipment status.

* **📍 Receiver:** Receives incoming parcel details and confirms receipt upon delivery.

* **🛵 Rider:** Accepts available delivery jobs, navigates to pickup and drop-off **coordinates on a map**, and uploads **photo proof** at both pickup and delivery stages.

## 🔄 Delivery Workflow

```mermaid
flowchart LR
    A[📦 Sender<br/>Search Receiver by Phone] --> B[📝 Create Delivery Job<br/>Save to Firebase]
    B --> C[🛵 Rider<br/>Accept Available Job]
    C --> D[📸 Pickup Proof<br/>Take Photo of Parcel]
    D --> E[🗺️ Map Navigation<br/>Follow Coordinates to Receiver]
    E --> F[📸 Delivery Proof<br/>Take Photo & Complete Job]
```

## ✨ Key Features

| Role / Module | Feature Details |
| ----- | ----- |
| **Authentication & Roles** | Separate sign-up and login flows for **Users** (Senders/Receivers) and **Riders** (`RegisterUser`, `RegisterDriver`, `Login`). |
| **Phone-Number Lookup** | Senders can quickly find registered receivers using their **phone number**. |
| **Maps & Coordinates** | Displays pickup and drop-off **coordinates** on a map to guide riders to the receiver. |
| **Photo Proof of Delivery** | Riders capture and upload photos as verification at both **pickup** and **delivery**. |
| **Cloud Sync** | Uses **Firebase** as the backend so data updates in real time across Senders, Receivers, and Riders. |

## 🛠️ Tech Stack

| Layer | Technologies |
| ----- | ----- |
| **Frontend (Mobile / Cross-Platform)** | `Flutter` • `Dart` |
| **Backend & Database** | `Firebase` (Auth / Firestore / Storage) |
| **Device Capabilities** | Maps & GPS Coordinates • Camera (Photo Upload) |
| **Supported Platforms** | Android • iOS • Web (Flutter multi-platform setup) |

## 📂 Project Structure

```text
turtledrive-main/
├── assets/
│   └── image/
│       ├── logo.png              # Main application logo
│       └── logohaft.png          # Secondary UI logo
├── lib/
│   ├── main.dart                 # Application entry point
│   └── pages/
│       ├── Login.dart            # Login screen for users and riders
│       ├── RegisterUser.dart     # Registration screen for senders / receivers
│       └── RegisterDriver.dart   # Registration screen for riders
├── android/                      # Android configuration files
├── ios/                          # iOS configuration files
├── web/                          # Web configuration files
├── pubspec.yaml                  # Flutter dependencies and assets
└── test/
    └── widget_test.dart          # Basic widget test
```

## 🚀 Getting Started

```bash
# 1. Clone the repository from GitHub
git clone https://github.com/<your-username>/turtledrive.git
cd turtledrive

# 2. Install Flutter dependencies
flutter pub get

# 3. Run the application (make sure a device or emulator is connected)
flutter run
```

> **Note:** Make sure your Firebase configuration files (`google-services.json` for Android / `GoogleService-Info.plist` for iOS) are set up before running the app.
