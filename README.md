<p align="center">
  <img src="assets/images/header.png" 
       alt="DormEase Banner" 
       width="100%">
</p>

<h1 align="center">DormEase</h1>

<p align="center">
  <img alt="Flutter" src="https://img.shields.io/badge/Flutter-Mobile%20Framework-6B8E23?style=for-the-badge&logo=flutter&logoColor=white">
  <img alt="Dart" src="https://img.shields.io/badge/Dart-Programming%20Language-8FAF65?style=for-the-badge&logo=dart&logoColor=white">
  <img alt="Supabase" src="https://img.shields.io/badge/Supabase-Backend%20%26%20Auth-4F772D?style=for-the-badge&logo=supabase&logoColor=white">
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-Database-718C45?style=for-the-badge&logo=postgresql&logoColor=white">
  <img alt="CARTO" src="https://img.shields.io/badge/CARTO-Map%20Tiles-A3B86C?style=for-the-badge&logo=carto&logoColor=white">
  <img alt="OpenStreetMap" src="https://img.shields.io/badge/OpenStreetMap-Map%20Data-9DBD45?style=for-the-badge&logo=openstreetmap&logoColor=white">
</p>

<p align="center">
DormEase is a mobile application designed to help students find dormitories and boarding houses in Golden Country Homes, Batangas City. It provides a convenient platform where students can explore available accommodations, view listing details, save preferred dormitories, and communicate with landlords.
</p>

<p align="center">
The application also allows landlords to manage their property listings and handle student inquiries and visit requests.
</p>

## Features

### Student / Tenant Features

- **User Authentication** – Register and log in using Supabase Authentication.
- **Browse Dormitories** – Explore available dormitory and boarding house listings.
- **Search and Filter** – Find accommodations based on relevant preferences.
- **Dormitory Details** – View property information, pricing, amenities, photos, and availability.
- **Interactive Map** – Explore dormitory locations through an interactive map.
- **Saved Listings** – Save preferred accommodations for easy access.
- **Inquiries** – Send inquiries to landlords about their listings.
- **Visit Requests** – Request visits to available accommodations.
- **Reviews** – View and submit feedback about accommodations.
- **Notifications** – Keep track of relevant updates.
- **Profile Management** – Manage personal account information.

### Landlord Features

- **Landlord Dashboard** – View and manage dormitory listings.
- **Listing Management** – Add, edit, and delete property listings.
- **Photo Uploads** – Upload property images for listings.
- **Inquiry Management** – View and manage student inquiries.
- **Visit Management** – Handle and manage student visit requests.

## Technology Stack

| Technology | Purpose |
|---|---|
| Flutter | Mobile application development |
| Dart | Programming language |
| Supabase | Backend services and database |
| Supabase Auth | User authentication |
| Flutter Map | Interactive map integration |
| CARTO | Map tile provider |
| OpenStreetMap | Map data |
| Image Picker | Selecting images from the device |

## Project Structure

```text
dormease/
├── android/
├── assets/
│   ├── fonts/
│   ├── icons/
│   └── images/
├── lib/
│   ├── core/
│   │   ├── config/
│   │   ├── constants/
│   │   ├── theme/
│   │   └── utils/
│   ├── features/
│   │   ├── auth/
│   │   ├── landlord/
│   │   ├── student/
│   │   └── widgets/
│   ├── services/
│   ├── app.dart
│   └── main.dart
├── test/
├── env.json.example
├── pubspec.yaml
└── README.md
```

## Getting Started

### Prerequisites

Before running the application, make sure you have installed:

- [Flutter SDK](https://docs.flutter.dev/get-started/install)
- [Dart SDK](https://dart.dev/get-dart)
- [Visual Studio Code](https://code.visualstudio.com/) or Android Studio
- Git
- A Supabase project
- A CARTO API key

### 1. Clone the Repository

```bash
git clone https://github.com/JayDimatulac/DormEase.git
```

Navigate to the project directory:

```bash
cd DormEase
```

### 2. Install Dependencies

Run the following command:

```bash
flutter pub get
```

### 3. Configure Environment Variables

The application uses compile-time environment variables for its Supabase and CARTO configuration.

Create a copy of `env.json.example` and name it:

```text
env.json
```

Add your credentials:

```json
{
  "SUPABASE_URL": "YOUR_SUPABASE_URL",
  "SUPABASE_PUBLISHABLE_KEY": "YOUR_SUPABASE_PUBLISHABLE_KEY",
  "CARTO_API_KEY": "YOUR_CARTO_API_KEY"
}
```

Replace the placeholder values with your actual project credentials.

**Important:** Never commit your actual `env.json` file or expose private credentials in your repository. Make sure it is included in `.gitignore`.

### 4. Run the Application

To run DormEase on a connected device or emulator:

```bash
flutter run --dart-define-from-file=env.json
```

### 5. Build the APK

To generate a release APK:

```bash
flutter build apk --release --dart-define-from-file=env.json
```

Once the build is successful, the APK will be available at:

```text
build/app/outputs/flutter-apk/app-release.apk
```

## Development Commands

| Command | Description |
|---|---|
| `flutter pub get` | Install project dependencies |
| `flutter run` | Run the application |
| `flutter analyze` | Analyze the project for issues |
| `flutter test` | Run automated tests |
| `flutter clean` | Clear generated build files |
| `flutter build apk --release` | Build a release APK |

## Map Integration

DormEase uses `flutter_map` to display an interactive map.

- **CARTO** provides the map tiles.
- **OpenStreetMap** provides the underlying map data.
- Dormitory listings are represented through map markers to help students identify accommodation locations.

## Backend and Database

DormEase uses **Supabase** as its backend service.

Supabase provides the application's authentication and database functionality. The application connects to the configured Supabase project using the credentials supplied through environment variables.

## Contributors

| Name | 
|---|
| De Gracia, Niela Alena V. |
| Dimtulac, John Joseph S. |
| Magbuhat, Julian Carlo C. |
| Verana, Stella Abigail L. |

## Acknowledgements

- [Flutter](https://flutter.dev/)
- [Supabase](https://supabase.com/)
- [CARTO](https://carto.com/)
- [OpenStreetMap](https://www.openstreetmap.org/)

---

**DormEase** — Making the search for student accommodation easier and more convenient.
