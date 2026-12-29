# Chess Coach – Offline Rescue · Android 1.2.1 (13)

[Download the Android source archive](https://github.com/anhnguyen-apps/chess-coach-source/releases/download/android-1.2.1-13/Chess-Coach-Android-1.2.1-13-source.zip) · [SHA-256](https://github.com/anhnguyen-apps/chess-coach-source/blob/main/SHA256SUMS)

This release provides the Flutter application, Android project, assets, native bridge, Stockfish and both NNUE files, Maia-3 checkpoint, export code, model code and converted ONNX model. The Android tree was reconstructed after iOS work by restoring the build number and the original portrait orientation call. The app assets match the published bundle. The native engine and converted model were rebuilt byte for byte. An identical signed application binary has not been verified.

## Build

Use Flutter stable revision 6655482ec06e547f90abf8ae7590466f4415978d with the Android SDK, JDK 17, NDK 28.2.13676358 and CMake 3.22.1. From the extracted root run `shasum -a 256 -c SHA256SUMS`, `chmod +x android/gradlew`, `flutter pub get` and `flutter build apk --debug --target-platform=android-arm64`. For a release build supply your own signing credentials in android/key.properties with storeFile, storePassword, keyAlias and keyPassword. Run `flutter build appbundle --release --target-platform=android-arm64`. No publisher signing credentials are included. Do not enable ad flags or reuse AdMob identifiers for another application.

See vendor/coach_engine/BUILD.md for the native build. For Maia use Python 3.11 with the upstream requirements, torch 2.8.0, chess 1.11.2, numpy 2.4.6, onnx 1.24.0 and onnxruntime 1.32.0. Run `PYTHONPATH=model-source/maia3-main python tool/export_maia.py model-source/maia3-5m.pt` from the extracted root. The script checks the converted policy against PyTorch on 121 positions.

## Licensing

Original Chess Coach code and original game assets are provided under GNU AGPL version 3. Third-party code, data and assets retain their respective licenses. See LICENSE, vendor/coach_engine/ios/Copying.txt, vendor/coach_engine/ios/AUTHORS and the notices under assets. The owner grants no rights to third-party marks. The Google Mobile Ads SDK is an external dependency subject to Google's own terms and is not included in this source archive. Ad requests are disabled in build 13.

- [Stockfish 18](https://github.com/official-stockfish/Stockfish/tree/sf_18) and the Chess Coach C++ adapter use the GPL. The adapter exposes engine analysis to Flutter.
- [Maia-3 by CSSLab](https://github.com/CSSLab/maia3) and [5M weights](https://huggingface.co/UofTCSSLab/Maia3-5M/tree/b6559de2398d7140b985f28fd2c19fb5e47ddabe) are covered by AGPLv3. The mobile conversion exports the policy with separate skill inputs and a portable normalization operation. See tool/export_maia.py.
- [Flutter ONNX Runtime](https://pub.dev/packages/flutter_onnxruntime/versions/1.10.0) and ONNX Runtime use the MIT license. Dependency versions are recorded in pubspec.lock.

## Tiếng Việt

Tải mã nguồn Android ở đầu trang. Gói gồm mã Flutter, tài nguyên, Stockfish, trọng số Maia-3 và công cụ chuyển đổi. Dùng khóa ký của bạn để biên dịch bản phát hành. Mã và tài nguyên gốc của Chess Coach được cấp phép theo GNU AGPL phiên bản 3. Các thành phần bên thứ ba giữ giấy phép riêng.
