name: Build APK
on: [push, workflow_dispatch]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with: {distribution: temurin, java-version: 17}
      - uses: gradle/actions/setup-gradle@v4
        with: {gradle-version: 8.9}
      - run: unzip -q Aitlife0.zip
      - run: cd Aitlife0Android && gradle assembleDebug --no-daemon
      - uses: actions/upload-artifact@v4
        with:
          name: Aitlife0-APK
          path: Aitlife0Android/app/build/outputs/apk/debug/app-debug.apk
