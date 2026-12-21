# Arabic devotional reader

An Android collection of Quran passages, hadith, daily remembrances and a tasbih counter.

## Screen previews

Static previews rendered from the Android XML layouts. Runtime content and custom controls may differ.

| [Main menu](app/src/main/res/layout/activity_main.xml) | [Tasbih counter](app/src/main/res/layout/activity_tasbeh.xml) | [Reading](app/src/main/res/layout/activity_talab.xml) |
| :---: | :---: | :---: |
| <img src="docs/screens/activity_main.png" width="235" alt="Main menu"> | <img src="docs/screens/activity_tasbeh.png" width="235" alt="Tasbih counter"> | <img src="docs/screens/activity_talab.png" width="235" alt="Reading"> |

## How it works

The reader parses bundled JSON into models for list adapters. Selecting a remembrance passes its position to the detail screen. The counter has its own interaction flow.

**Android / Java** · [azkar.java](app/src/main/java/com/emad11/Sebha/azkar.java) · [azkardetails.java](app/src/main/java/com/emad11/Sebha/azkardetails.java) · [tasbeh.java](app/src/main/java/com/emad11/Sebha/tasbeh.java)

## Run locally

Open the repository root in Android Studio. Install Android SDK Platform 30 for the [app module](app/build.gradle), sync with the included Gradle wrapper and run `app` on a device or emulator running API 14 or later.

## Try it

Open a remembrance, compare its detail text with the selected list entry, then try the counter. Bundled reading content can be explored in airplane mode.
