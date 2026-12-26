# sLabel SDKs

[Download the current release](https://github.com/Goodneo-Solutions/slabel-releases/releases/latest) for Flutter and the web. Verify the archives against the release SHA256SUMS.

- **Models** — The archives hold no model files. Superroute hands them out to your account: your server calls `POST https://open.superroute.ca/v1/models/grant` with your API token and `{"product":"slabel"}`, and passes the answer to your page or app. sLabel's own models are encrypted and open only with a licence made for the device that asks. The licence is exchanged with X25519 and ML-KEM-768.
- **Web** — Extract the web archive under /slabel/ on your HTTPS origin. Keep the sdk and ort directories together. Serve .wasm as application/wasm. The included README shows how to initialise a reader with the grant.
- **Flutter** — Extract the Flutter archive beside your app's pubspec.yaml. Run `flutter pub add slabel_flutter --path ./slabel_flutter`. `SLabelModels.ensure` downloads the models with the grant and keeps the licence; the device reads up to 60 days without a connection. Android and iOS binaries are included.
- **Privacy** — The reader processes images on the device. Your app controls what it sends, stores and displays. Check ambiguous results before saving orders.

Version 0.2.2 and earlier: the web archives and the model files are no longer available for download.

The [Superroute SDK License](LICENSE) and [third-party notices](NOTICE) apply. The model files are licensed separately; the licence says how. GitHub's automatic source archives contain only this distribution information.
