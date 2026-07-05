# meals-app

A delightful Flutter app that lets you explore and filter through an extensive collection of meals. Whether you're looking for quick snacks or hearty dinners, this app has got you covered!

[![Dart](https://img.shields.io/badge/language-Dart-blue.svg)] [![Flutter](https://img.shields.io/badge/framework-Flutter-green.svg)] [![License](https://img.shields.io/github/license/PartORG/meals-app.svg)] [![Tests](https://img.shields.io/github/actions/workflow/status/PartORG/meals-app/flutter.yml?branch=main&label=tests)] [![GitHub stars](https://img.shields.io/github/stars/PartORG/meals-app.svg?style=social)] [![GitHub forks](https://img.shields.io/github/forks/PartORG/meals-app.svg?style=social)]

## Introduction

Welcome to meals-app! This Flutter application is designed to provide a user-friendly interface for browsing and filtering through various meal options. With its intuitive design and powerful filtering capabilities, you can easily find the perfect meal for any occasion.

### Primary Workflow

1. **Launch the App**: Open the app on your device.
2. **Explore Categories**: Browse through different categories of meals.
3. **Filter Meals**: Use filters to narrow down your search based on ingredients, dietary preferences, and more.
4. **View Details**: Click on a meal to view detailed information and prepare it.

### Main Advantages

- **User-Friendly Interface**: Designed with simplicity in mind for an enjoyable user experience.
- **Powerful Filtering**: Easily find meals that match your specific needs.
- **Cross-Platform Compatibility**: Available on multiple platforms including Android, iOS, web, and desktop.

## Features

### Meal Categories
Explore a wide range of meal categories such as Italian, Asian, American, and more. Each category is designed to help you quickly find the type of meal you're in the mood for.

### Advanced Filtering
Filter meals based on various criteria:
- **Ingredients**: Search for meals that include specific ingredients.
- **Dietary Preferences**: Filter by vegetarian, vegan, gluten-free, etc.
- **Preparation Time**: Find meals within a certain time frame.

### Detailed Meal Information
Click on any meal to view detailed information including:
- Ingredients
- Preparation steps
- Nutritional value

## How It Works

The app is built using Flutter, a popular framework for building natively compiled applications for mobile, web, and desktop from a single codebase. The architecture follows the Model-View-Provider (MVP) pattern to separate concerns and improve maintainability.

### Architecture Overview
```
meals-app/
├── lib/
│   ├── data/
│   │   └── dummy_data.dart
│   ├── main.dart
│   ├── models/
│   │   ├── category.dart
│   │   └── meal.dart
│   ├── providers/
│   │   ├── favorites_provider.dart
│   │   ├── filters_provider.dart
│   │   └── meals_provider.dart
│   ├── screens/
│   │   ├── categories.dart
│   │   ├── filters.dart
│   │   ├── meal_details.dart
│   │   └── meals.dart
│   ├── widgets/
│   │   ├── category_grid_item.dart
│   │   ├── main_drawer.dart
│   │   └── meal_item.dart
├── test/
│   └── widget_test.dart
```

## Technology Stack

| Technology | Purpose |
|------------|---------|
| **Flutter** | Cross-platform framework for building natively compiled applications. |
| **Dart** | Programming language used by Flutter. |
| **Provider** | State management library to manage app state efficiently. |
| **Firebase (not shown in the repository)** | For real-time database and authentication (planned feature). |

## Requirements

- **Flutter SDK**: Ensure you have the latest version of Flutter installed.
- **Android Studio / Xcode**: For Android and iOS development, respectively.

## Installation

To get started with meals-app, follow these steps:

1. Clone the repository:
   ```sh
   git clone https://github.com/PartORG/meals-app.git
   ```

2. Navigate to the project directory:
   ```sh
   cd meals-app
   ```

3. Install dependencies:
   ```sh
   flutter pub get
   ```

4. Run the app on your device or emulator:
   - For Android:
     ```sh
     flutter run
     ```
   - For iOS:
     ```sh
     flutter run
     ```
   - For web:
     ```sh
     flutter run -d chrome
     ```

## Configuration

No additional configuration is required for this project.

## Quick Start

1. Open the app on your device.
2. Navigate to the "Categories" screen and select a category.
3. Use the filters at the top of the screen to refine your search.
4. Click on a meal to view detailed information.

## Usage

To explore meals, follow these steps:

- **Categories**: Browse through different categories using the bottom navigation bar.
- **Filters**: Apply filters by clicking on the filter icon and selecting options.
- **Meal Details**: Tap on a meal to see its details and prepare it.

## Project Structure

```
meals-app/
├── android/
│   ├── app/
│   │   └── src/
│   │       ├── main/
│   │       │   ├── java/com/example/meals_app/
│   │       │   │   └── MainActivity.kt
│   │       │   └── res/
│   │       │       ├── drawable-v21/
│   │       │       │   └── launch_background.xml
│   │       │       ├── drawable/
│   │       │       │   └── launch_background.xml
│   │       │       ├── mipmap-hdpi/
│   │       │       │   └── ic_launcher.png
│   │       │       ├── mipmap-mdpi/
│   │       │       │   └── ic_launcher.png
│   │       │       ├── mipmap-xhdpi/
│   │       │       │   └── ic_launcher.png
│   │       │       ├── mipmap-xxhdpi/
│   │       │       │   └── ic_launcher.png
│   │       │       ├── mipmap-xxxhdpi/
│   │       │       │   └── ic_launcher.png
│   │       │       ├── values-night/
│   │       │       │   └── styles.xml
│   │       │       └── values/
│   │       │           └── styles.xml
├── ios/
│   ├── Runner/
│   │   ├── AppDelegate.swift
│   │   ├── Assets.xcassets/
│   │   ├── Info.plist
│   │   └── Runner-Bridging-Header.h
├── lib/
│   ├── data/
│   │   └── dummy_data.dart
│   ├── main.dart
│   ├── models/
│   │   ├── category.dart
│   │   └── meal.dart
│   ├── providers/
│   │   ├── favorites_provider.dart
│   │   ├── filters_provider.dart
│   │   └── meals_provider.dart
│   ├── screens/
│   │   ├── categories.dart
│   │   ├── filters.dart
│   │   ├── meal_details.dart
│   │   └── meals.dart
│   ├── widgets/
│   │   ├── category_grid_item.dart
│   │   ├── main_drawer.dart
│   │   └── meal_item.dart
├── test/
│   └── widget_test.dart
```

## Development

Contributions are welcome! If you have any ideas or improvements, feel free to open an issue or submit a pull request.

1. Fork the repository.
2. Create a new branch for your feature or bug fix.
3. Make your changes and commit them.
4. Push your changes to your forked repository.
5. Open a pull request.

## Testing

This project includes unit tests for key components:

```sh
flutter test
```

## Limitations

- **Offline Support**: Currently, the app requires an internet connection to fetch meal data.
- **Firebase Integration**: Firebase features (real-time database and authentication) are planned but not yet implemented.

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

---

Thank you for using meals-app! Enjoy exploring delicious meals with ease.