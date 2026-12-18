<div align="center">

<h1>Shuki</h1>

</div>

---

## Overview

Shuki keeps your notes and your tasks in one simple app. Jot down a thought, add something to do, and switch between the two with a tap. Everything is saved on your phone and works offline, with no account.

---

## ✨ Key Features

### Notes
- **Quick Notes:** Write a note in a clean, distraction-free editor.
- **View & Edit:** Open any note to read it in full or change it.

### Tasks
- **To-Do List:** Add the things you need to do.
- **View & Edit:** Open a task to see its details or update it.

### And More
- **Simple Navigation:** Notes and tasks side by side, with smooth animated transitions.
- **Works Offline:** Everything is stored on the device.

---

## Technical Architecture

Shuki follows MVVM with a repository layer over a Room database.

```text
Language:             Kotlin
UI Framework:         Jetpack Compose (Material 3)
Architecture:         MVVM + Repository pattern
Local Database:       Room
Concurrency:          Kotlin Coroutines & Flow
Min / Target SDK:     26 (Android 8.0) / 35
```

### Tech Stack

* **Kotlin** - Modern, concise, and safe programming language.
* **Jetpack Compose** - Declarative UI toolkit for building native Android interfaces.
* **Material 3** - Material Design system for beautiful, accessible UIs.
* **MVVM Architecture** - Separation of concerns for maintainable code.
* **Room Database** - Notes and tasks, stored on the device.
* **Navigation Compose** - Moving between screens, with animated transitions.
* **Coroutines & Flow** - Asynchronous programming made simple.

---

## Setup & Installation

### Prerequisites

* Android Studio (latest version recommended)
* JDK 11 or higher
* Android SDK API 26+

### Steps

1. **Clone the Repository**
```bash
git clone https://github.com/MohammadAliUstad/Shuki.git
cd Shuki
```

2. **Build & Run**
* Open the project in Android Studio
* Sync Gradle files
* Select your target device/emulator
* Click Run ▶️

---

## 🤝 Contributing

Pull requests are welcome: fork the repo, make your change on a branch, and open a pull request against `master`.

---

## 📄 License

Shuki is free and open source software, licensed under the **GNU General Public License v3.0 or later** (`GPL-3.0-or-later`). See [`LICENSE`](LICENSE) for the full text and [`NOTICE.md`](NOTICE.md) for the copyright notice and additional terms.

In short, you may use, study, modify and share the code. If you distribute a modified version, you must release its full source code under the same license and keep the copyright notices.


### Name and branding

The license covers the code, not the brand. The **Shuki** name, the **Yugen Tech** name, the logo and the app icon are **not** licensed under the GPL and remain all rights reserved.

If you publish a fork, give it a different name, icon and application ID, and don't present it as an official Shuki release. You're welcome to describe it as "based on Shuki" and link back here. See [`NOTICE.md`](NOTICE.md) for details.

### Contributing and licensing

By submitting a pull request, you agree that your contribution is licensed under GPL-3.0-or-later.

---

## Contact

Found a bug or have an idea? [Open an issue](https://github.com/MohammadAliUstad/Shuki/issues) or [send an email](mailto:mohammadaliustad@gmail.com).

Shuki is made by [Mohammad Ali Ustad](https://github.com/MohammadAliUstad) under [Yugen Tech](https://play.google.com/store/apps/developer?id=Yugen+Tech).
