# 🎵 iMusic - Cross-Platform Audio Player

**iMusic** is a sleek, cross-platform local music player application built with Flutter. Designed with a focus on user experience and seamless media management, it allows users to effortlessly organize, browse, and play their local audio files. It features a modern interface with dedicated library management, custom playlists, and persistent playback controls.

## ✨ Key Features

* **Comprehensive Library Management:** Automatically scans local storage and dynamically categorizes audio files into intelligent views like "All Songs," "Recently Added," "Recently Played," and "Most Played" for quick access.
* **Custom Playlists & Bookmarking:** Empowers users to curate their listening experience by creating custom playlists and bookmarking favorite tracks via intuitive, interactive dialogs.
* **Persistent Bottom Player:** Features a globally accessible mini-player widget pinned to the bottom of the navigation stack, ensuring users always have immediate playback control while browsing the app.
* **Dedicated Full-Screen Player:** A rich, full-screen playback interface offering advanced audio controls, track scrubbing, and album art visualization.
* **Centralized Audio State:** Utilizes a dedicated `playerController` to seamlessly manage background audio playback, queueing, and state synchronization across all UI components.

## 🏗️ System Architecture

* **Frontend Framework:** Built entirely with Flutter, enabling compilation to native code across mobile (Android/iOS), desktop (Windows/macOS/Linux), and web platforms from a single codebase.
* **Modular Code Structure:** Adheres to a clean, scalable directory pattern separating UI views (`Screens/`), reusable components (`widgets/`), data blueprints (`models/`), and business logic (`controllers/`).
* **Design System:** Maintains visual consistency and a customized theme engine using a centralized constants file for app-wide colors and styling.

## 🛠️ Tech Stack

* **Framework:** Flutter & Dart
* **State/Audio Management:** Dart Controllers (`playerController.dart`)
* **Data Modeling:** Typed Dart models for Playlists and Bookmarks

## 🚀 Getting Started

### Prerequisites
* Flutter SDK (latest stable release)
* Dart SDK
* An IDE like VS Code or Android Studio

### Installation

1.  **Clone the repository:**
    ```bash
    git clone [https://github.com/ajee139/imusic.git](https://github.com/ajee139/imusic.git)
    cd imusic
    ```

2.  **Install dependencies:**
    ```bash
    flutter pub get
    ```

3.  **Run the application:**
    Connect a physical device or start an emulator/simulator, then execute:
    ```bash
    flutter run
    ```

---
## 👨‍💻 About the Developer
Engineered by **Ajijolaoluwa Adesoji**, Full-Stack & AI Engineer. This application demonstrates proficiency in mobile application development, state management, and crafting responsive, native-feeling media interfaces using the Flutter framework.
