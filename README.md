# Evently

An event discovery and planning app built with Flutter and Firebase.

## Screenshots

| Personalize | Login | Home (Light) | Home (Dark / AR) | Create Event |
| :---: | :---: | :---: | :---: | :---: |
| <img src="screenshots/onboarding.png" width="170" /> | <img src="screenshots/login.png" width="170" /> | <img src="screenshots/home_light.png" width="170" /> | <img src="screenshots/home_dark_ar.png" width="170" /> | <img src="screenshots/create_event.png" width="170" /> |

## Features

- Email/password and Google authentication
- Create, edit, and delete owned events
- Event categories, favorites, and search
- Arabic and English localization (`l10n` / `intl`)
- Light and dark themes
- Cloud Firestore persistence

## Built with

Flutter, Dart, Firebase Authentication, Cloud Firestore, Provider, and Google Sign-In.

## Run locally

Configure Firebase for your platform, then run:

```bash
flutter pub get
flutter run
```

## Security note

Firestore rules restrict event changes to the event owner. Firebase API keys are client configuration, but the Firebase project should still have API restrictions and authorized app domains configured.
