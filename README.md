<div align="right">

**English** · [Bahasa Indonesia](README.id.md)

</div>

# Cuacaku: weather for your current location

[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)](#tech-stack)
[![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)](#tech-stack)
[![BLoC](https://img.shields.io/badge/BLoC-1E88E5?style=flat-square)](#tech-stack)

Cuacaku reads the phone's location and shows the current weather from OpenWeatherMap, with temperature, condition, sunrise, sunset and the day's minimum and maximum.

**Product form:** a mobile app for Android and iOS that uses location and a public API. It is a learning project.

## Table of contents

- [Background](#background)
- [Features](#features)
- [Architecture](#architecture)
- [Tech stack](#tech-stack)
- [Testing](#testing)
- [Status](#status)
- [Getting started](#getting-started)
- [Author](#author)

## Background

Weather is a small app with two outside dependencies, location permission and a network call. This project wires both through one BLoC with loading, success and failure states.

## Features

**Weather**
- Current location through geolocator.
- Temperature and condition with a matching illustration.
- Sunrise, sunset, minimum and maximum temperature.

## Architecture

```mermaid
flowchart LR
    U["User"] --> S["Home page"]
    S --> B["WeatherBloc"]
    B --> G["geolocator"]
    B --> A["OpenWeatherMap API"]
```

## Tech stack

| Layer | Technology |
| --- | --- |
| Language and framework | Flutter, Dart (SDK `>=3.1.0 <4.0.0`) |
| State management | flutter_bloc (BLoC/Cubit) |
| Network | weather (OpenWeatherMap) |
| Data models | Equatable |
| Interface | intl |
| Device features | geolocator |

## Testing

No project tests yet. The only test is the counter test that `flutter create` generates, and it does not match this app.

## Status

A learning project. The OpenWeatherMap API key is written in the source code; move it to build configuration and rotate it before reuse.

## Getting started

### Requirements

- Flutter 3.13 or a later 3.x release (Dart SDK `>=3.1.0 <4.0.0`)

### Run

```bash
git clone https://github.com/Rizky28eka/cuacaku.git
cd cuacaku
flutter pub get
flutter run
```

## Author

**Rizky Eka Haryadi**  
[GitHub](https://github.com/Rizky28eka) · [LinkedIn](https://www.linkedin.com/in/rizky28eka/) · [Portfolio](https://heyeka.io)
