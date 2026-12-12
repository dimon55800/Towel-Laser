# Towel Laser

Android arcade game wrapper project.

## Build

The GitHub Actions workflow builds a debug APK on pushes to `main` or via manual workflow dispatch. The APK is uploaded as the `Towel-Laser-debug` artifact.

## Game source

Place the complete original game HTML, CSS, JavaScript, and local assets in `app/src/main/assets/`. The Android app loads `index.html` in a fullscreen WebView.
