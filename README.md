# SCALIBR Dart package_config.json Testbed

This repository is a minimal Dart project created to verify the OSV-SCALIBR inventory extractor for `.dart_tool/package_config.json`.

## Purpose

The project generates a standard `package_config.json` using:

```bash
dart pub get
```

This artifact can be used to test dependency extraction for Dart and Pub packages.

## Build the Docker image

```bash
docker build -t scalibr-dart-test .
```

## Generate package_config.json

```bash
dart pub get
```

The generated file is located at:

```
.dart_tool/package_config.json
```
