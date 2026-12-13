<p align="center">
  <img src="assets/logo-kontaka.png" width="140" alt="Kontaka logo"/>
</p>

<h1 align="center">Kontaka</h1>

<p align="center">
  <b>Bangladeshi banknote recognition for visually impaired people</b><br/>
  Point the camera at a note, and the phone says its value aloud in Bangla.
</p>

<p align="center">
  <a href="https://github.com/omarfaruk-k/kontaka/releases/tag/v1.0"><img src="https://img.shields.io/github/v/release/omarfaruk-k/kontaka?label=APK&color=2ea44f" alt="Latest release"/></a>
  <img src="https://img.shields.io/badge/platform-Android-3DDC84?logo=android&logoColor=white" alt="Android"/>
  <img src="https://img.shields.io/badge/Flutter-02569B?logo=flutter&logoColor=white" alt="Flutter"/>
  <img src="https://img.shields.io/badge/TensorFlow%20Lite-FF6F00?logo=tensorflow&logoColor=white" alt="TensorFlow Lite"/>
  <img src="https://img.shields.io/badge/accuracy-99.89%25-blue" alt="Validation accuracy 99.89%"/>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-CC%20BY--NC%204.0-lightgrey" alt="License CC BY-NC 4.0"/></a>
</p>

---

## Why Kontaka?

Many Bangladeshi banknotes are similar in size and feel, so telling them apart without sight is hard. Visually impaired people often have to rely on others to check the money they are given.

Kontaka lets them identify any Bangladeshi paper note on their own, using only a smartphone camera. The app works **fully offline** and needs no account.

---

## Features

- **Real-time recognition** with the phone camera
- **Bangla voice output**: the value is spoken aloud (for example, "৫০০ টাকা")
- **Spoken guidance** when the app opens, so no reading is needed
- **Simple interaction**: press and hold anywhere on the screen to scan
- **Works offline**: the model runs on the phone with TensorFlow Lite
- **Lightweight** MobileNetV2 model, built for ordinary Android phones
- **No login**, no internet, no data collection

---

## How to use

1. Open the app. It says: *"ক্যামেরার সামনে নোট ধরুন এবং স্ক্রিনে চাপ দিন"* (hold the note in front of the camera and press the screen).
2. Hold the banknote in front of the rear camera.
3. **Press and hold anywhere on the screen.**
4. The app announces the value in Bangla.

---

## Supported banknotes

| Note | Design variants in dataset |
|------|:-:|
| ৳2 | 2 |
| ৳5 | 2 |
| ৳10 | 1 |
| ৳20 | 2 |
| ৳50 | 3 |
| ৳100 | 1 |
| ৳200 | 1 |
| ৳500 | 1 |
| ৳1000 | 2 |

**9 denominations, 15 classes.** Older and newer designs of the same note are trained as separate classes and announced as the same value.

---

## How it works

```
Camera frame → Resize to 224×224 → Normalize → MobileNetV2 (TFLite) → Top prediction → Bangla speech
```

- A prediction is announced only when the model is at least **40% confident**.
- The result clears automatically after a few seconds, ready for the next note.

---

## Dataset

A custom dataset was collected for training.

- Total images: **17,836**
- Classes: **15**
- Denominations: **9 Bangladeshi banknotes**

Images were captured under different:

- Lighting conditions
- Orientations
- Backgrounds

---

## Model

The model uses **MobileNetV2 with transfer learning**, converted to **TensorFlow Lite** to run on the phone.

| Metric | Value |
|--------|-------|
| Validation accuracy | **99.89%** |
| Average processing time | **~627 ms per frame** |
| Input size | 224 × 224 RGB |

---

## Installation

### Download the APK

Get the latest APK from the **[Releases page](https://github.com/omarfaruk-k/kontaka/releases/tag/v1.0)** and install it on your Android phone.

**Requirements**

- Android 7.0 (API 24) or newer
- A rear camera
- A Bangla text-to-speech voice. Most phones have one through Google Speech Services. If the app stays silent, install the Bangla voice in your phone's text-to-speech settings.

### Build from source

```bash
git clone https://github.com/omarfaruk-k/kontaka.git
cd kontaka
flutter pub get
flutter run            # on a connected Android device
flutter build apk      # release APK
```

---

## Tech stack

| Part | Technology |
|------|-----------|
| App | Flutter (Dart) |
| On-device ML | TensorFlow Lite (`tflite_flutter`) |
| Model | MobileNetV2, transfer learning |
| Camera | `camera` |
| Image processing | `image` |
| Voice output | `flutter_tts` (Bangla, `bn-BD`) |

---

## Project structure

```
kontaka/
├── assets/
│   └── currency_model_final.tflite   # trained model
├── lib/
│   └── main.dart                     # camera, inference and voice output
├── android/                          # Android project
└── pubspec.yaml
```

---

## Contributing

Ideas, bug reports and pull requests are welcome. You can help by:

- Reporting notes that are recognized wrongly, with the lighting and angle you used
- Suggesting accessibility improvements from real users
- Improving speed or accuracy on low-end phones

Please open an [issue](https://github.com/omarfaruk-k/kontaka/issues) first to discuss larger changes.

---

## Support the project

If Kontaka is useful to you or someone you know, please **⭐ star this repository**. It helps more people find it.

---

## License

This project is licensed under the **Creative Commons Attribution–NonCommercial 4.0 International License (CC BY-NC 4.0)**. See [LICENSE](LICENSE).

You are free to:

- Use
- Share
- Modify

Under these conditions:

- Proper attribution must be given.
- **Commercial use is not permitted without explicit permission from the author.**
