# CropSense — Plant Disease Detection

<div align="center">

**Offline, on-device crop disease identification from a single leaf photo — no internet required.**

[![Build](https://github.com/sahilsingh2109/Plant-diseases-Detection/actions/workflows/build.yml/badge.svg)](https://github.com/sahilsingh2109/Plant-diseases-Detection/actions/workflows/build.yml)
![Platform](https://img.shields.io/badge/Android%209%2B-API%2028-3DDC84?logo=android&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-2.0-7F52FF?logo=kotlin&logoColor=white)
![TensorFlow Lite](https://img.shields.io/badge/TensorFlow_Lite-2.14-FF6F00?logo=tensorflow&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)

</div>

CropSense is an Android application that detects plant diseases from leaf images using two TensorFlow Lite models that run **entirely on the device**. Images are never uploaded anywhere, and the app works with no network connection — built for fields and farms where connectivity can't be assumed.

<p align="center">
  <img src="docs/app-screenshot.jpg" width="320" alt="CropSense app screenshot" />
</p>

## ✨ Features

- **38 diseases across 14 crops** — trained on the [PlantVillage dataset](https://github.com/spMohanty/PlantVillage-Dataset)
- **Fully offline inference** — both TFLite models are packaged in the APK (~18 MB combined)
- **Leaf gate model** — a detector first verifies the photo is actually a plant leaf before classifying, so random photos don't produce nonsense results
- **Confidence-scored results** — crop, disease, and confidence with color-coded indicator (green ≥ 80%, amber 60–80%, red < 60%) and a "take a clearer photo" hint below 60%
- **Built with Jetpack Compose** — modern Material 3 UI, camera and gallery input
- **Reproducible ML pipeline** — one-click Colab notebook trains the ResNet-50 model end to end

## ⚙️ How it works

```
image
  -> scale to 224x224, normalize RGB to float32 in [0, 1]
  -> plant_detector.tflite    leaf / not leaf    (pipeline stops here if not a leaf)
  -> model.tflite             38-class output
  -> crop, disease, confidence
```

1. The user picks an image from the gallery or takes one with the system camera.
2. The bitmap is decoded, scaled to 224x224, and written into a float32 `ByteBuffer` with each RGB channel divided by 255.
3. `plant_detector.tflite` runs first. If the image is not a leaf, the pipeline stops and shows a message — nothing else runs.
4. `model.tflite` runs on the same buffer and returns a 38-class distribution. The highest class is split on `___` into crop and disease.
5. The result card shows crop, disease, and confidence, color-coded green / amber / red by confidence. If the disease is `healthy`, the card uses the green success style.

Inference runs on `Dispatchers.IO` from `MainViewModel`. Both models are memory-mapped from the APK assets rather than copied out, which is why `noCompress += "tflite"` is set in `app/build.gradle.kts`.

## 🧰 Tech stack

| Layer | Technology |
|-------|------------|
| Language | Kotlin 2.0 |
| UI | Jetpack Compose, Material 3 |
| Architecture | MVVM (`MainViewModel`), coroutines on `Dispatchers.IO` |
| ML inference | TensorFlow Lite 2.14 (memory-mapped assets) |
| Model architecture | ResNet-50 transfer learning |
| Dataset | PlantVillage — 38 classes, 14 crops |
| CI/CD | GitHub Actions — signed APK builds on every push, releases on `v*` tags |

## 🌱 Supported classes

The full list is defined in `ml/DiseaseClassifier.kt`.

| Crop | Conditions |
|------|-----------|
| Apple | Apple scab, Black rot, Cedar apple rust, healthy |
| Blueberry | healthy |
| Cherry (including sour) | Powdery mildew, healthy |
| Corn (maize) | Cercospora leaf spot / Gray leaf spot, Common rust, Northern Leaf Blight, healthy |
| Grape | Black rot, Esca (Black Measles), Leaf blight (Isariopsis Leaf Spot), healthy |
| Orange | Haunglongbing (Citrus greening) |
| Peach | Bacterial spot, healthy |
| Pepper, bell | Bacterial spot, healthy |
| Potato | Early blight, Late blight, healthy |
| Raspberry | healthy |
| Soybean | healthy |
| Squash | Powdery mildew |
| Strawberry | Leaf scorch, healthy |
| Tomato | Bacterial spot, Early blight, Late blight, Leaf Mold, Septoria leaf spot, Spider mites (two-spotted), Target Spot, Yellow Leaf Curl Virus, Mosaic virus, healthy |

## 🧪 Model training

[`research paper.ipynb`](research%20paper.ipynb) is a one-click Google Colab notebook that reproduces the full training pipeline from the paper *"Automated Plant Disease Detection and Diagnosis Using Deep Learning Architectures"*:

1. Downloads the public PlantVillage dataset and creates a reproducible stratified 70/15/15 train/val/test split
2. Trains ResNet-50 (with checkpointing) for up to 25 epochs
3. Produces the full results & analysis: accuracy, precision, recall, F1, normalized 38-class confusion matrix, training curves, Grad-CAM prediction examples, and measured inference latency

Open it in Colab, choose a GPU runtime, and select **Runtime → Run all**.

## 🚀 Build and run

Requires Android Studio, JDK 11, and Android SDK 36. `minSdk` is 28 (Android 9.0).

```bash
git clone https://github.com/sahilsingh2109/Plant-diseases-Detection.git
cd Plant-diseases-Detection
```

Open the folder in Android Studio, let Gradle sync, then run on a device or emulator with API 28 or higher.

Both model files ship in `app/src/main/assets/` (`plant_detector.tflite` 8.5 MB, `model.tflite` 9.1 MB), so no download or setup step is needed.

## 📦 Releases

Signed release APKs are attached to each tagged release. `.github/workflows/build.yml` runs `clean assembleRelease assembleDebug` on every push and pull request, and automatically publishes a release when a `v*` tag is pushed.

## 🗺️ Roadmap

- [ ] Clean up crop labels in the UI (`Corn_(maize)` → `Corn (Maize)`)
- [ ] Full-resolution camera capture (currently uses a preview bitmap; gallery images give better results)
- [ ] Remove the unused `INTERNET` permission
- [ ] Light theme that follows the system setting
- [ ] Custom `applicationId` (currently `com.example.cropsense`)
- [ ] In-app crop care tips for each detected disease

## 📄 License

This project is licensed under the [MIT License](LICENSE).
