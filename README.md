# Zen PC Enterprise — PC Specification Recommendation System

An Android application that helps customers assemble a compatible PC build and
recommends component specifications, while giving store staff a full catalog
management system for PC parts.

Developed as my **Final Year Project** for the Bachelor of Information Technology
(Hons.) in Information Systems Engineering at **Universiti Teknologi MARA (UiTM)**,
in collaboration with **Zen PC Enterprise** to support their in-store sales process.

## Overview

Customers often don't know which components fit together or suit their needs and
budget. This app guides them through building a PC part-by-part, generates a
recommended build, and lets store staff keep the component catalog up to date.

## Features

**Customer**
- Register / log in (Firebase Authentication)
- Build a PC part-by-part and swap individual components
- Generate a recommended PC build
- View and update profile

**Staff / Admin**
- Separate staff login and dashboard
- Manage a full catalog of PC components — add and view:
  CPU, CPU Cooling, GPU, RAM, Motherboard, Storage, PSU, and Case
- Manage products and staff profile

## Tech Stack

- **Platform:** Android (`minSdk 21`, `targetSdk 32`, `compileSdk 32`)
- **Language:** Java
- **Build tool:** Gradle 7.2
- **Backend:** Firebase — Authentication, Realtime Database, Firestore, and Storage
- **UI:** Material Components, RecyclerView, CardView, ViewBinding & DataBinding
- **Image loading:** Glide
- **IDE:** Android Studio

## Screenshots

| Login | Customer Home | Budget Entry |
|:---:|:---:|:---:|
| <img src="screenshots/01-login.png" width="240"> | <img src="screenshots/02-customer-home.png" width="240"> | <img src="screenshots/03-build-budget.png" width="240"> |

| Generated Build (budget recommendation) | Staff Catalog (admin) |
|:---:|:---:|
| <img src="screenshots/04-generated-build.png" width="240"> | <img src="screenshots/05-staff-catalog.png" width="240"> |

## Getting Started

> **Note:** This app used a Firebase project (free tier) that is no longer active.
> It will build and launch, but won't load live data until connected to a new
> Firebase project (see below).

### Prerequisites
- Android Studio (Arctic Fox or newer)
- Android SDK with API level 32
- A device or emulator running Android 5.0 (API 21) or higher
- A Firebase project (to replace the original backend)

### Run locally
```bash
git clone https://github.com/AimanHaikal/Mobile-Application-Zen-PC-Enterprise-Specification-Recommendation-System.git
```
1. Open the project in Android Studio.
2. Create a Firebase project and register an Android app with the package name
   `com.example.zenpcenterprise`.
3. Enable **Authentication**, **Realtime Database**, **Firestore**, and **Storage**.
4. Download the generated `google-services.json` and place it in the `app/` folder.
5. Let Gradle sync and download dependencies.
6. Run the app on an emulator or connected device.

## Project Structure
```
app/
  src/main/
    java/com/example/zenpcenterprise/   # 42 activities & helper classes
    res/                                # layouts, drawables, values
    AndroidManifest.xml
  build.gradle                          # module config & dependencies
build.gradle                            # project config
settings.gradle
```

## Author

**Aiman Haikal Bin Azman**
Bachelor of Information Technology (Hons.) Information Systems Engineering — UiTM
- GitHub: [@AimanHaikal](https://github.com/AimanHaikal)
- LinkedIn: [aiman-haikal-azman](https://www.linkedin.com/in/aiman-haikal-azman-073b651b0/)

## License

Developed for academic purposes as a Final Year Project.
