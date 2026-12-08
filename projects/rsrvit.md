# Rsrvit

A reservation app for Android and iOS. Customers find places, check open time slots, and book them. Business owners manage their listings and availability from inside the same app.

[![Get it on Google Play](https://img.shields.io/badge/Google_Play-414141?style=for-the-badge&logo=google-play&logoColor=white)](https://play.google.com/store/apps/details?id=com.rsrvit.app)

**My role:** I was responsible for the mobile development on Android and iOS, including the CI/CD pipeline for builds and releases.

## Tech stack

[![Stack](https://skillicons.dev/icons?i=flutter,dart,firebase,androidstudio,apple)](https://skillicons.dev)

- **Flutter / Dart**, one codebase for Android and iOS
- **Firebase:** Auth, Firestore, Cloud Messaging, Crashlytics, Analytics, Remote Config, Dynamic Links
- **Google Maps** and geolocation for finding places nearby
- **Google Pay / Apple Pay** checkout
- **Provider** and **Riverpod** for state management
- **CI/CD** with **Fastlane**: automated release builds, test builds sent to testers through Firebase App Distribution, and uploads to the Google Play testing track

## Features

- Browse and search listings by category and location on a map
- Calendar-based booking with available time slots
- Checkout with in-app payments and order history
- In-app chat between customers and businesses
- Push notifications for bookings and messages
- Owner admin area: create listings, manage availability calendars, block out slots, and read reviews
- Supports five languages, including Arabic (right-to-left): English, Arabic, Indonesian, Russian, Ukrainian
