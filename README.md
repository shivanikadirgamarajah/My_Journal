
#  My Journal

**A simple, offline-first journaling app built with Flutter.**

My Journal is a mobile application designed to provide a distraction-free space for recording thoughts, documenting everyday moments, and revisiting personal reflections.

Built with Flutter and Dart, the app features a clean Material Design interface, local data persistence, and passcode-based access.

##  Features

-  **Create Journal Entries** — Write and save personal thoughts and reflections.
-  **Automatic Timestamps** — Each entry is automatically assigned a creation date and time.
-  **Journal History** — Browse previously saved entries, organized from newest to oldest.
-  **Expandable Entries** — Expand and collapse entries for easier reading.
-  **Delete Entries** — Remove journal entries you no longer need.
-  **Passcode Access** — Set a passcode to restrict access to the application.
-  **Offline Functionality** — Write and access entries without an internet connection.
-  **Material Design 3** — Modern, minimal interface with rounded cards and soft gradients.

##  Tech Stack

| Technology | Purpose |
|------------|---------|
| Flutter | Cross-platform mobile development |
| Dart | Application logic |
| Material Design 3 | UI components and styling |
| SharedPreferences | Local data persistence |

## Getting Started

### Prerequisites

Before running the application, ensure you have:

- Flutter SDK
- Dart SDK
- Android Studio or Visual Studio Code
- Android emulator or physical Android device

### Installation

**1. Clone the repository**

```bash
git clone https://github.com/shivanikadirgamarajah/My_Journal.git
cd My_Journal
```

**2. Install dependencies**

```bash
flutter pub get
```

**3. Run the application**

```bash
flutter run
```

### Build for Android

Generate a release APK:

```bash
flutter build apk --release
```

Generate an Android App Bundle:

```bash
flutter build appbundle --release
```

For publishing, configure Android signing credentials according to the [Flutter deployment documentation](https://docs.flutter.dev/deployment/android).

##  How It Works

1. **Launch the app** — First-time users create a passcode.
2. **Write an entry** — Enter your thoughts using the journal editor.
3. **Save your entry** — The app stores the entry locally with a timestamp.
4. **Browse your journal** — Previously saved entries appear in chronological order, newest first.
5. **Manage entries** — Expand entries to read them or delete entries you no longer need.

##  Project Structure

```text
My_Journal/
├── lib/
│   └── main.dart           # Application UI, passcode flow and journal logic
├── assets/
│   └── icon/               # Application icons
├── android/                # Android configuration
├── ios/                    # iOS project scaffolding
├── test/                   # Flutter tests
├── pubspec.yaml            # Dependencies and configuration
└── README.md               # Project documentation
```

##  Data Persistence

My Journal uses Flutter's `shared_preferences` package to store journal entries locally on the device.

This approach allows users to:

- Access entries without an internet connection.
- Save and retrieve entries between app sessions.
- Use the journal without creating an online account.

The application currently does not support cloud synchronization or automatic backups.

## Privacy & Security

My Journal includes a basic passcode screen that restricts access through the application interface.

**Important:** The current implementation does not encrypt stored entries or the saved passcode. The passcode should not be considered protection against someone with access to the underlying device storage.

Journal entries are stored locally rather than uploaded to a remote server.

Uninstalling the application or clearing its data may permanently delete saved entries.

## Testing

Run the available Flutter tests using:

```bash
flutter test
```

Check the project for static analysis issues:

```bash
flutter analyze
```

Format the Dart source code:

```bash
dart format .
```


##  Contributing

Contributions, feature suggestions, and bug reports are welcome.

1. Fork the repository.
2. Create a feature branch.
3. Commit your changes.
4. Push the branch to your fork.
5. Open a pull request.

You can also [open an issue](https://github.com/shivanikadirgamarajah/My_Journal/issues) to suggest improvements or report bugs.

##  Author

**Shivani Kadirgamarajah**

[GitHub](https://github.com/shivanikadirgamarajah)

---

 If you find this project useful, consider starring the repository!

