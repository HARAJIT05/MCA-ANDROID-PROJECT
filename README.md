# LedgerFlow

An offline-first Android spending tracker featuring on-device UPI payment screenshot OCR, INR budget tracking, custom Canvas analytics, and CSV export.

## Features

- **100% Offline Ledger:** Stores expenses, categories, and monthly budgets locally using AndroidX Room (`AppDatabase`, `SpendingDao`).
- **Share-to-Scan UPI Receipts:** Accepts shared payment screenshots via `ACTION_SEND` (`image/*`) or in-app receipt review (`ReceiptReviewBottomSheet`).
- **On-Device Mirage OCR Engine:** Uses `MirageOcrEngine` with a C++ JNI shim (`cactus_jni`) targeting Cactus Compute's `libcactus.so` and `assets/mirage.cact`, plus `UpiReceiptPostProcessor` for extracting amount, merchant, status, direction, timestamp, 12-digit UTR reference ID, and payment mode (`UPI`, `CARD`, `CASH`). Falls back to `FakeMirageRepository` when native binaries/model assets are not bundled.
- **Auto-Categorization & Budgets:** Classifies merchants (`CategoryClassifier`) and tracks monthly category limits with threshold alerts (`BudgetStatus`).
- **Custom Canvas Analytics:** Renders category spending breakdowns via `CategoryDonutChartView` alongside grouped transaction history (`GroupedTransactionAdapter`).
- **CSV Export & Appearance:** Exports transaction records via `CsvExporter` and supports System/Light/Dark theme preferences (`ThemePreferences`).

## Tech Stack

- **Language & Build:** Java 17 (with Kotlin/Compose build plugins configured), Android Gradle Plugin `9.1.1`, Gradle Version Catalog (`gradle/libs.versions.toml`)
- **SDK Targets:** `minSdk 26`, `targetSdk 35`, `compileSdk 36`, ABI `arm64-v8a`
- **AndroidX & UI:** AppCompat, Material Components, ConstraintLayout, RecyclerView, Navigation, Lifecycle (ViewModel & LiveData), Room, ExifInterface, ViewBinding
- **Native (Optional):** CMake (`C++17`) JNI bridge in `app/src/main/cpp/` (automatically wired when Android SDK `cmake` and `ndk` are installed)
- **Testing:** JUnit 4, `org.json`

## Project Structure

```text
.
├── app/
│   ├── build.gradle.kts
│   └── src/
│       ├── main/
│       │   ├── AndroidManifest.xml
│       │   ├── cpp/                 # CMakeLists.txt, cactus.h, cactus_jni.cpp
│       │   ├── java/com/example/
│       │   │   ├── data/            # Room entities, DAOs, database, repositories
│       │   │   ├── domain/          # BudgetStatus, CategoryClassifier, CsvExporter, MoneyFormatter
│       │   │   ├── ml/              # MirageOcrEngine, CactusNative, UpiReceiptPostProcessor
│       │   │   └── ui/              # Dashboard, History, Settings, Charts, BottomSheets
│       │   └── res/                 # Layouts, drawables, fonts, navigation, themes
│       └── test/java/com/example/   # Unit tests
├── gradle/
│   ├── libs.versions.toml
│   └── wrapper/
├── build.gradle.kts
├── gradle.properties
├── metadata.json
└── settings.gradle.kts
```

## Getting Started

1. Open the project in **Android Studio** (JDK 17 and Android SDK 36 recommended).
2. *(Optional)* To enable native on-device Mirage inference, ensure the Android SDK NDK and CMake are installed and place `mirage.cact` / `libcactus.so` in the expected app assets/jniLibs locations. Otherwise, `MirageOcrEngine` falls back to `FakeMirageRepository`.
3. Build or run unit tests using your local Gradle installation or Android Studio:
   ```bash
   gradle testDebugUnitTest
   ```

## Unit Tests

Unit tests are located under `app/src/test/java/com/example/`, covering:
- `CategoryClassifierTest`
- `CategoryDonutChartMathTest`
- `CsvExporterTest`
- `MoneyFormatterTest`
- `UpiReceiptPostProcessorTest`
