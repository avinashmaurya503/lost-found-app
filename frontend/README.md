# Frontend Setup Guide

## Introduction
This guide will help you set up the frontend of the Lost & Found App.

## Technologies Used
- **React Native**
- **Flutter**

## Folder Structure
```
frontend/
  ├── assets/          # Contains images, fonts, and other assets.
  ├── components/      # Reusable components.
  ├── screens/         # Screen components for various app pages.
  ├── navigation/      # Navigation configuration.
  ├── services/        # API services and utilities.
  └── App.js           # Main application file.
```

## React Native Setup Instructions
1. **Install Node.js**: Ensure that you have Node.js installed on your machine.
2. **Install Expo CLI** (recommended): Run the following command:
   ```bash
   npm install -g expo-cli
   ```
3. **Create a new project**:
   ```bash
   expo init lost-found-app
   cd lost-found-app
   ```
4. **Install required dependencies**:
   ```bash
   npm install react-navigation react-navigation-stack
   npm install axios
   ```
5. **Start the development server**:
   ```bash
   expo start
   ```

## Flutter Setup Instructions
1. **Install Flutter SDK**: Follow the instructions on the [official Flutter website](https://flutter.dev/docs/get-started/install).
2. **Set up an editor**: Use [Visual Studio Code](https://code.visualstudio.com/) or [Android Studio](https://developer.android.com/studio).
3. **Create a new Flutter project**:
   ```bash
   flutter create lost_found_app
   cd lost_found_app
   ```
4. **Add required dependencies** to your `pubspec.yaml`:
   ```yaml
   dependencies:
     flutter:
       sdk: flutter
     http: ^0.13.3
   ```
5. **Run the app**:
   ```bash
   flutter run
   ```

## Conclusion
Follow this guide to set up the frontend environment for the Lost & Found App successfully. Happy coding!