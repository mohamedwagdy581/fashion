<div align="center">

# 👗 Fashop: Fashion Store App

**A Flutter fashion e-commerce app backed by Firebase: browse categories, view product details, save favorites and build a cart.**

![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black)
![BLoC](https://img.shields.io/badge/State-Cubit-8A2BE2?style=flat-square)
![Platforms](https://img.shields.io/badge/Platforms-Android%20%7C%20iOS-success?style=flat-square)

</div>

<!-- SCREENSHOTS: add 3-4 images in /screenshots and paste the gallery here -->

> This is the **customer app**. Products, categories and brands are managed from the companion admin app: [admin_fashop](https://github.com/mohamedwagdy581/admin_fashop).

## ✨ Features

- **Authentication** with Firebase Auth: email & password sign-up / login and **Sign in with Google**; user profiles are stored in Cloud Firestore
- **Persistent session**: the signed-in user id is cached with `shared_preferences`, so returning users skip the login screen
- **Home screen** with an auto-playing image carousel, a horizontal **category bar** (Shirt, Dress, Casual, Formal, Shoe, Accessories) and a live **Recent Products** grid streamed from Firestore
- **Category pages** that stream products for the selected category
- **Product details**: price and old price, brand, description, size / color / quantity pickers and a **similar products** section
- **Favorites**: add or remove a product from the details screen; the Favorites screen lists them live and lets you move a selected item to the cart
- **Cart**: items saved per user in Firestore, shown in a live list with a quantity stepper
- **Navigation drawer** with account header, Cart, Favorites and Sign Out
- Splash screen and toast feedback messages

## 🧱 Tech stack

| Layer | Tools |
|---|---|
| State management | `flutter_bloc` / `bloc` (Cubit) |
| Backend | `firebase_core`, `firebase_auth`, `cloud_firestore`, `google_sign_in` |
| Local storage | `shared_preferences` |
| UI | `carousel_pro_nullsafety`, `font_awesome_flutter`, `fluttertoast`, `hexcolor`, `conditional_builder_null_safety` |

## 📂 Project structure

```
lib/
├── main.dart              # Firebase init, cached session, app theme
├── splash_screen.dart
├── home_layout/           # Home screen: carousel, categories, products, drawer
├── model/                 # ProductModel, UserModel
├── modules/
│   ├── login/             # Login screen + LoginCubit (email & Google)
│   ├── register/          # Register screen + RegisterCubit
│   ├── products/          # Category products
│   ├── favorites/         # Favorites list
│   ├── cart/              # Cart list
│   └── product_details.dart
└── shared/
    ├── components/        # Reusable widgets, product grid, constants
    ├── network/           # AppCubit, local cache helper
    └── style/             # Themes, colors, custom icons
```

### Firestore layout

```
products/{productId}                      # Recent products grid
products/{productId}/similarProducts/...  # Similar products on the details screen
shirts | dress | casual | formal | shoes | accessories   # One collection per category
users/{uid}                               # Profile
users/{uid}/favorites/{productId}
users/{uid}/cart/{itemId}
```

## 🚀 Getting started

1. Clone the repo
   ```bash
   git clone https://github.com/mohamedwagdy581/fashion.git
   cd fashion
   ```
2. **Add your own Firebase project.** Create a project in the Firebase console, enable **Email/Password** and **Google** sign-in, and create a Cloud Firestore database. Then put your own config files in place:
   - `android/app/google-services.json`
   - `ios/Runner/GoogleService-Info.plist`
3. Install packages and run
   ```bash
   flutter pub get
   flutter run
   ```

## 🚧 Status

A work in progress. Checkout / orders, search, settings and the account screen are placeholders in the UI and are not wired up yet.

## 👤 Author

**Mohamed Wagdy**, Flutter & iOS Developer · [GitHub](https://github.com/mohamedwagdy581) · [Email](mailto:mohamedwagdy2030@outlook.com)
