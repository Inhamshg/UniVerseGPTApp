# UniVerseGPT

UniVerseGPT is an Android AI chat application built with Java.

## Overview

The project provides an Android interface for interacting with an AI assistant using OpenAI API integration.

## Technologies

- Java
- Android SDK
- AndroidX AppCompat
- Material Components
- OkHttp
- Gson
- OpenAI API integration

## Requirements

- Android Studio
- JDK 17 or newer
- Android Gradle Plugin 8.12.0
- Gradle 8.13
- Android SDK 36

## Android Configuration

- Package: `com.universe.gpt`
- Minimum SDK: 24
- Target SDK: 37
- Compile SDK: 36
- Version: 1.0

## Build Instructions

1. Clone or download this repository.
2. Open the project folder in Android Studio.
3. Allow Gradle synchronization to finish.
4. Build the project using Build > Make Project.

## API Security

Never store OpenAI API keys directly inside an Android application.

For production use, route API requests through a secure backend that stores the API key in server-side environment variables.

## License

No license has been specified yet.
