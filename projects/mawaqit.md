# MAWAQIT, Android TV app

**Jan 2022 to Nov 2023**

[MAWAQIT](https://mawaqit.net) is a platform that mosques use to publish prayer times. The Android TV app runs on screens inside mosques and shows prayer times, announcements, and the right screen for each moment of the day, such as the Adhan, the Iqama countdown, and screens shown after prayer.

[![Get it on Google Play](https://img.shields.io/badge/Google_Play-414141?style=for-the-badge&logo=google-play&logoColor=white)](https://play.google.com/store/apps/details?id=com.mawaqit.androidtv)

**My role:** I worked on the Android TV version of the app.

## Tech stack

[![Stack](https://skillicons.dev/icons?i=flutter,dart,androidstudio)](https://skillicons.dev)

- **Flutter / Dart** on Android TV
- **Crowdin** for localization in 20+ languages

## What I built

### CI/CD to Google Play

I built a CI/CD pipeline that builds the app and rolls new versions out to Google Play automatically, so a release needs no manual build or upload.

### Automated translation workflow

The app supports more than 20 languages, so adding or updating translations by hand was slow. I set up a workflow with Crowdin that does it automatically: it finds new translation keys, translates them, and opens a pull request with the results. New text can go into the app without anyone handling each language manually.

### Declarative screen scheduling

**The problem:** the TV has to change screens on its own based on the time of day. When a prayer time arrives, it shows the Adhan screen, then the screen that follows it, then another, and each one stays up for a set time. Coding each of these time-based changes by hand was hard to follow and easy to break.

**The solution:** a system where developers *describe* what should be on screen and when, and the app takes care of running it. A developer declares:

- **When it starts:** a fixed time, a time tied to a prayer, or a repeating interval
- **What it shows:** a single screen, or a **sequence of screens**
- **How long each screen stays up**

The scheduler then works out which screen should be visible at any moment and moves through each sequence by itself. New flows, such as Adhan, then a dua, then the Iqama countdown, are added by describing them, without writing new timer code.

### Offline mode and long-term caching

Mosque TVs often have unreliable internet. The app caches prayer times and mosque data for the long term, so it keeps showing correct times and screens without a connection, and syncs again when the connection returns.

### Automatic updates

Many TVs are mounted on walls and nobody touches them. I built automatic updates so these screens install new versions on their own, with no manual work at each mosque.
