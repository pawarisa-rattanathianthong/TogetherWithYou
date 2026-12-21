# TogetherWithYou

## Overview

TogetherWithYou is a Flutter-based application designed
to provide a lighthearted experience through uplifting
images and cartoon discovery.

The project demonstrates mobile application development,
interactive UI design, state management, and REST API
integration.

## Features

- Randomized images from 24 local image assets
- Interactive image refresh
- Cartoon discovery through an external REST API
- Cartoon image preview
- API loading and error handling
- Multi-page navigation

## Technologies Used

| Technology | Purpose |
|---|---|
| Flutter | Application development |
| Dart | Programming language |
| Dio | HTTP requests |
| REST API | External data retrieval |
| JSON | Data parsing |
| Material Design | User interface |

## Application Flow

Welcome Page
→ Random Image Page
→ Cartoon List
→ Cartoon Image Preview

## Project Structure

```text
TogetherWithYou/
├── lib/
│   ├── main.dart
│   └── apicartoon.dart
├── assets/
│   └── images/
├── android/
├── ios/
├── web/
├── pubspec.yaml
└── README.md
```

## API Integration

The application retrieves cartoon titles and images
from the SampleAPIs cartoon endpoint using Dio.

API endpoint:
https://api.sampleapis.com/cartoons/cartoons2D

## Installation

Requirements:
- Flutter SDK
- Dart SDK >= 3.2.2 and < 4.0.0

```bash
git clone https://github.com/pawarisa-rattanathianthong/togetherwithyou.git
cd togetherwithyou
flutter pub get
flutter run
```

## Skills Demonstrated

- Flutter and Dart development
- REST API integration
- JSON data parsing
- Asynchronous programming
- State management using setState
- UI development
- Application navigation

## Developer

Pawarisa Rattanathianthong

Computer Science, Silpakorn University

Developed in 2024.

## Project Demo

[![TogetherWithYou Demo](https://img.youtube.com/vi/lrFh9_pnJMg/0.jpg)](https://www.youtube.com/watch?v=lrFh9_pnJMg)

[Watch the application demo on YouTube](https://www.youtube.com/watch?v=lrFh9_pnJMg)

## Application Screenshots

| Welcome Page | Random Image | Cartoon API |
|---|---|---|
| ![](screenshots/welcome.png) | ![](screenshots/random_image.png) | ![](screenshots/cartoon_api.png) |
