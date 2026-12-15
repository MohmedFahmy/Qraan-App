# Qraan

A Quran reading app built in Flutter, with an Arabic right-to-left interface. The surah list and the surah text ship inside the app, so it opens and reads with no network and no API.

## What's in it

- **Splash screen** that leads into the home screen.
- **Home** with two tabs, السور (the surahs) and الادوات (tools), plus a drawer.
- **Surah list**: every surah with its name, whether it was revealed in Mecca or Medina, and its number of ayat.
- **Ayat screen**: the full text of the selected surah, with its name in the app bar.
- **Tasbeeh counter**: counts, resets, and lets you change the phrase being repeated. The counter lives in a Cubit, so the count survives the rebuilds.

## How it's built

- Flutter with `flutter_bloc` (Cubit) for the state that matters (home and tasbeeh), plain widgets for the rest.
- Feature-first layout: `lib/features/<feature>/cubit` and `lib/features/<feature>/view`, with shared styling in `lib/core/style`.
- The surah data is a Dart list of `AyatSour` models in `lib/project data/data/sour.dart` (name, type, ayah count, index, text).
- `flutter_spinkit` for the loading indicator; the images in `images/` are declared as assets in `pubspec.yaml`.

## Run it

```bash
flutter pub get
flutter run
```

No backend, no API keys, no configuration.
