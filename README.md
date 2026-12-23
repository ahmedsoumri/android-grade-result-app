# Android Grade Result App

A native Android Java exercise that collects three marks and three coefficients, computes a result, and displays a success or failure screen.

## What's included

- A main form for inputting marks and coefficients.
- Navigation to separate success and failure activities based on a threshold of 10.
- Passing the calculated result between activities using Android intents.

The existing calculation divides the sum of the marks by the sum of the coefficients, rather than implementing a conventional weighted average. It is a learning exercise, not an official grading tool.

## Getting started

Open the repository in Android Studio, use JDK 17 and install Android SDK 34. Sync Gradle and run the app on an emulator or device with API 33 or higher.

## Structure

- `MainActivity.java` — form, calculation and navigation.
- `SuccessActivity.java` and `FailActivity.java` — result displays.
- `app/src/main/res/layout/` — form and result layouts.

The Java activities are under `app/src/main/java/com/example/myapplication/`.
