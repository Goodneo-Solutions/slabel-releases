# sLabel SDKs

[Download the current release](https://github.com/Goodneo-Solutions/slabel-releases/releases/latest) for Flutter and the web. Download both archives for a mobile integration that hosts its own models. Verify the archives against the release SHA256SUMS.

- **Web** — Extract the web archive under /slabel/ on your HTTPS origin. Keep the sdk, ort and models directories together. Serve .wasm as application/wasm. The included README shows how to initialise a reader.
- **Flutter** — Extract the Flutter archive beside your app's pubspec.yaml. Run `flutter pub add slabel_flutter --path ./slabel_flutter`. Serve models/ and SHA256SUMS from the web archive. Set modelsUrl to the models/ URL with its trailing slash, and sumsUrl to the SHA256SUMS URL on that host. Android and iOS binaries are included.
- **Privacy** — The reader processes images on the device. Your app controls what it sends, stores and displays. Check ambiguous results before saving orders.

The [Superroute SDK License](LICENSE) and [third-party notices](NOTICE) apply. GitHub's automatic source archives contain only this distribution information.
