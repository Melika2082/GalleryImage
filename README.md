# Image Gallery

A **photo gallery** app built with **Flutter**: browse photos by category and open them in a full-screen viewer with pinch-to-zoom.

## Key Features

- ð¼ï¸ Category list (spring, autumn, summer, winter) alongside a scrollable image list
- ð **Full-screen photo viewer** with zoom and pan (powered by `photo_view`)
- ð®ð· RTL Persian interface

## Technologies

- **Flutter / Dart**
- **photo_view** â zoomable image gallery

## Getting Started

1. Install the [Flutter SDK](https://docs.flutter.dev/get-started/install).
2. Clone and run:

```bash
git clone https://github.com/Melika2082/GalleryImage.git
cd GalleryImage
flutter pub get
flutter run
```

> **Note:** `lib/image_data_class.dart` references sample images in an `images/` folder (e.g. `images/bahar.jpg`) that is not included in this repository.

## Project Structure

```
lib/
âââ home_page.dart         # List + categories layout
âââ category_list.dart     # Category column
âââ photo_view.dart        # Full-screen zoom viewer
âââ image_data_class.dart  # Image data
âââ main.dart
```
