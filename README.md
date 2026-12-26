🐢 TurtleDriveParcel Delivery Mobile Application — Sender, Receiver & Rider PlatformA cross-platform parcel delivery application built with Flutter (Dart) and Firebase, connecting Senders, Receivers, and Riders with phone-number lookup, map-based navigation, and photo proof of delivery.Overview • Workflow • Features • Tech Stack • Getting Started📌 OverviewTurtleDrive simplifies peer-to-peer parcel delivery by providing a seamless real-time workflow for three distinct user roles within a single cross-platform application:📦 Sender: Searches for receivers using their phone number, creates delivery jobs, and tracks shipment status.📍 Receiver: Receives incoming parcel details and confirms receipt upon delivery.🛵 Rider: Accepts available delivery jobs, navigates directly to pickup/drop-off coordinates via an interactive map, and uploads photo proof at both pickup and delivery stages.🔄 Delivery Workflowflowchart LR
    A[📦 Sender<br/>Search Receiver by Phone] --> B[📝 Create Delivery Job<br/>Saved to Firebase]
    B --> C[🛵 Rider<br/>Accepts Available Job]
    C --> D[📸 Pickup Proof<br/>Take Photo of Parcel]
    D --> E[🗺️ Map Navigation<br/>Follow Coordinates to Receiver]
    E --> F[📸 Delivery Proof<br/>Take Photo & Complete Job]
✨ Key FeaturesRole / ModuleFeaturesAuthentication & RolesDedicated registration & login flows for Users (Senders/Receivers) and Riders (RegisterUser, RegisterDriver, Login).Phone-Number LookupSenders can quickly locate registered receivers by searching their phone number.Map & Location TrackingInteractive map displaying delivery coordinates to guide riders directly to the receiver's location.Photo Proof of DeliveryRiders capture and upload photos as verification when picking up and dropping off parcels.Cloud Backend SyncPowered by Firebase for real-time data synchronization across Sender, Receiver, and Rider devices.🛠️ Tech StackLayerTechnologiesFrontend (Mobile / Cross-Platform)Flutter • DartBackend & DatabaseFirebase (Auth / Firestore / Storage)Device CapabilitiesMaps & GPS Coordinates • Camera (Photo Upload)Platforms SupportedAndroid • iOS • Web (Flutter multi-platform setup)📂 Project Structureturtledrive-main/
├── assets/
│   └── image/
│       ├── logo.png              # Main application logo
│       └── logohaft.png          # Secondary UI logo
├── lib/
│   ├── main.dart                 # Application entry point
│   └── pages/
│       ├── Login.dart            # User & Rider login screen
│       ├── RegisterUser.dart     # Sender / Receiver registration
│       └── RegisterDriver.dart   # Rider registration
├── android/                      # Android native configuration
├── ios/                          # iOS native configuration
├── web/                          # Web configuration
├── pubspec.yaml                  # Flutter dependencies & assets
└── test/
    └── widget_test.dart          # Basic widget test
🚀 Getting Started# 1. Clone the repository
git clone https://github.com/<your-username>/turtledrive.git
cd turtledrive

# 2. Install Flutter dependencies
flutter pub get

# 3. Run the application (ensure an emulator or device is connected)
flutter run
Note: Make sure your Firebase configuration files (google-services.json for Android / GoogleService-Info.plist for iOS) are properly set up before running the app.
