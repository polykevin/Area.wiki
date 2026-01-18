# Mobile Client

## Overview

The AREA project includes a **mobile client built with Flutter**.  
The mobile application provides a lightweight way to access the platform, authenticate users, and interact with the backend API.

The mobile client shares the **same backend and API** as the web client, ensuring consistency across platforms.

---

## Technologies

- **Flutter**
- **Dart**
- **REST API (NestJS backend)**
- **JWT Authentication**
- **OAuth (Google)**

---

## Architecture

The mobile client follows a simple layered architecture:

UI (Flutter Widgets)
↓
Services (API calls)
↓
Backend API (NestJS)
↓
Database (PostgreSQL)

The mobile app does not contain business logic related to automation execution.  
All workflows are handled server-side by the Automation Engine.

---

## Authentication

### Email / Password

- The mobile client uses the `/auth/login` and `/auth/register` endpoints
- Credentials are sent securely via HTTPS
- The backend returns a **JWT token**
- The token is stored locally and attached to future API requests

### Google Authentication

- Google OAuth is supported on mobile using an **ID token**
- The mobile app sends the Google ID token to the backend
- The backend verifies the token and creates or retrieves the user
- A JWT token is then issued by the server

This approach avoids exposing OAuth secrets on the mobile client.

---

## Features

Currently supported features on mobile:

- User authentication
- Secure token-based API access
- Interaction with shared backend services
- APK generation for Android deployment

The mobile client focuses on **core access and authentication**, while advanced workflow creation is primarily handled on the web interface.

---

## APK Generation

The project includes automated APK generation using Docker.

During the build process:
- The Flutter app is compiled
- A release APK is generated
- The APK is copied to a shared volume
- The web client can access and distribute the APK if needed

This ensures a reproducible and portable build process.

---

## Limitations

- AREA creation and advanced configuration are not fully available on mobile
- The mobile client is designed as a companion app
- Automation logic remains entirely server-side

These limitations were intentional to keep the mobile client stable and lightweight.

---

## Future Improvements

Possible future enhancements include:
- Full AREA creation from mobile
- Push notifications for triggered automations
- Improved service management
- iOS support

---

## Conclusion

The mobile client demonstrates:
- Cross-platform support
- Secure authentication
- Clean separation of concerns
- Reuse of the same backend architecture

It complements the web client and validates the scalability of the AREA platform.