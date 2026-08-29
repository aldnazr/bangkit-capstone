# 🧠 Blendit – Face Recognition for Makeup Recommendation

**Blendit** is an intelligent Android application developed as part of the **Bangkit 2024 Capstone Project**. The app leverages face recognition and image analysis to provide personalized makeup product recommendations based on users' facial features, skin tone, and skin conditions.

The goal of Blendit is to simplify the decision-making process for users when choosing makeup products by using AI-powered analysis, making beauty more inclusive, data-driven, and accessible—especially for beginners or users with unique skin profiles.

## 🚀 Key Features

- **🔍 Face Recognition Technology**
  Uses machine learning to detect facial features such as skin tone, undertone, and facial shape.

- **💄 Personalized Makeup Recommendations**
  Recommends suitable makeup products (foundation, lipstick, etc.) tailored to each user's skin profile.

- **📊 Skin Analysis**
  Identifies skin concerns (e.g., acne, dark spots) to suggest suitable product types or ingredients.

- **📝 Makeup Tutorials**
  Step-by-step makeup tutorials matched to the user's face shape and skin profile.

- **📁 Product Catalog & Search**
  Browse the product catalog, search for products, and view details with brand info, shades, and image carousels.

- **❤️ Favorites**
  Save products to a personal favorites list.

- **🔐 User Account**
  Register, login, manage profile picture, and change password.

- **🧑‍🤝‍🧑 User-Centric Design**
  Simple and intuitive interface designed for non-tech-savvy users with a focus on accessibility and inclusivity.

## 📱 Preview

<div style="display: flex; justify-content: center; gap: 10px;">
  <img src="preview/1.png" style="width:270px"/>
  <img src="preview/2.png" style="width:270px"/>
  <img src="preview/3.png" style="width:270px"/>
</div>

## 🛠 Tech Stack

| Layer | Technology |
|---|---|
| Language | Kotlin 1.9.23 |
| UI | Views + XML (ViewBinding, Material Design, Navigation Component) |
| Architecture | MVVM (Activity/Fragment + ViewModel + LiveData) |
| Asynchronous | Kotlin Coroutines |
| Networking | Retrofit 2 + Gson, OkHttp Logging Interceptor |
| Image Loading | Glide 4 |
| Camera | CameraX (Camera2, Lifecycle, View) |
| Pagination | Paging 3 |
| Carousel | ImageSlideshow |
| Skeleton Loading | SkeletonLayout |

## ⚙️ Project Configuration

| Property | Value |
|---|---|
| Package Name | `com.android.blendit` |
| minSdk | 26 (Android 8.0) |
| targetSdk / compileSdk | 34 (Android 14) |
| JVM Target | 17 |
| Build Tools | AGP 8.3.0, Gradle Kotlin DSL + Version Catalog |
| App Version | 1.2 (versionCode 1) |

## 🚀 Getting Started

### Prerequisites

- Android Studio (Koala or newer, recommended)
- Android SDK 34
- A device/emulator running Android 8.0 (API 26) or higher with a camera for the face analysis feature

### Running the App

```bash
# Clone the repository
git clone https://github.com/aldnazr/bangkit-capstone.git
cd bangkit-capstone

# Build with Gradle (or simply open & run in Android Studio)
./gradlew assembleDebug
```

1. Open the project in Android Studio.
2. Let Gradle sync finish.
3. Run the `app` module on a connected device or emulator.

### API Configuration

The backend base URL and Unsplash API credentials are defined in `app/build.gradle.kts` as `BuildConfig` fields:

```kotlin
buildConfigField("String", "BASE_URL", "\"https://capstone-blendit.et.r.appspot.com/\"")
buildConfigField("String", "UNSPLASH_BASE_URL", "\"https://api.unsplash.com/\"")
buildConfigField("String", "UNSPLASH_CLIENT_ID", "\"<your-unsplash-client-id>\"")
```

Update these values if you host your own backend.

## 📂 Project Structure

```text
app/src/main/java/com/android/blendit/
├── adapter/          # RecyclerView adapters (product list, favorites, recommendations, ...)
├── data/             # Paging 3 data sources (ProductPagingSource, FindProductPagingSource)
├── preference/       # Local storage helpers (AccountPreference)
├── remote/
│   ├── retrofit/     # Retrofit setup (ApiConfig, ApiService)
│   ├── response/     # API response models
│   └── Result.kt     # Common sealed result wrapper
└── ui/
    ├── activity/
    │   ├── analysis/       # Face analysis & results
    │   ├── camera/         # Camera capture (CameraX)
    │   ├── category/       # Makeup tutorial categories
    │   ├── detail/         # Product detail
    │   ├── login/          # Login
    │   ├── main/           # Main shell + bottom navigation
    │   ├── recommendation/ # Recommendation screen
    │   ├── register/       # Registration
    │   ├── search/         # Product search
    │   ├── splash/         # Splash screen
    │   └── tutorial/       # Onboarding tutorial
    └── fragments/          # Home, Category, Favorite, Account fragments
```

## 🔌 Main API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | `/register` | Register a new account |
| POST | `/login` | Login |
| GET | `/listproduct` | Paginated product list |
| GET | `/findproduct` | Paginated product search |
| GET | `/listfavorite` | User's favorite products |
| POST | `/addfavorite` | Add product to favorites |
| DELETE | `/removefavorite` | Remove product from favorites |
| POST | `/predict` | Upload face image → skin analysis (ML) |
| GET | `/recommendation` | Makeup recommendations from skin profile |
| GET | `/tutorial` | Makeup tutorials matched to face shape & skin profile |
| GET | `/category`, `/categorytutorial` | Tutorial categories |
| POST | `/upload-profile-picture` | Upload profile picture (multipart) |
| DELETE | `/delete-profile-picture` | Delete profile picture |
| POST | `/changepassword` | Change password |

External: `GET /search/photos` on the **Unsplash API** for image carousels.

## 📄 License

This project is developed as part of the Bangkit 2024 Capstone Program and is provided for educational purposes.

---

Made with 💄 by the Blendit Capstone Team.
