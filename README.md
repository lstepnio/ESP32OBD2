# eGauge

I put a 5.7L Hemi in my Jeep Wrangler and ended up with two diagnostic ports.
The engine computer talks through one, the transmission controller through the
other. I wanted to see RPM and gear on the same little round gauge.

That's how eGauge started. It's a standalone ESP32 OBD-II gauge. I use the
Android app to pick readings, lay out pages, and set alerts. After that, the
phone can stay in my pocket.

The free firmware supports one OBD-II adapter, which is all most vehicles
need. The two-adapter setup I built for the Jeep requires a private build.
[What each build supports](docs/architecture/platforms-and-releases.md#platform-feature-flags)

[Project website](https://egauge.majjix.com/) · [Website maintenance](website/README.md)

## Android App

| Gauge | Car | Settings |
| :---: | :---: | :---: |
| <img src="docs/assets/app/gauge.png" width="250" alt="Gauge screen"> | <img src="docs/assets/app/car.png" width="250" alt="Car screen"> | <img src="docs/assets/app/settings.png" width="250" alt="Settings screen"> |

## eGauge display

| Numeric | Arc | Dual | Dual + arc | Alerts |
| :---: | :---: | :---: | :---: | :---: |
| <img src="docs/assets/gauge/numeric.png" width="180" alt="Numeric reading"> | <img src="docs/assets/gauge/arc.png" width="180" alt="Arc reading"> | <img src="docs/assets/gauge/dual.png" width="180" alt="Dual readings"> | <img src="docs/assets/gauge/dual-arc.png" width="180" alt="Dual readings with arc scale"> | <img src="docs/assets/gauge/alerts.png" width="180" alt="Alert and engine warning indicators"> |

| App action setup | Air up preset | Running session | Connecting |
| :---: | :---: | :---: | :---: |
| <img src="docs/assets/app/actions.png" width="180" alt="App action configuration"> | <img src="docs/assets/gauge/action-ready.png" width="180" alt="Air up preset"> | <img src="docs/assets/gauge/action-active.png" width="180" alt="Air up countdown and Stop"> | <img src="docs/assets/gauge/action-recovery.png" width="180" alt="Action connection recovery"> |

Action interfaces are shown with example data. Vehicle controls remain limited to
explicit owner-supervised Jeep candidates; [availability and remaining qualification](docs/current-state.md#actions-and-retained-recovery).

[Current support and installed-device evidence](docs/current-state.md) ·
[Roadmap](docs/roadmap.md) · [Backlog](docs/backlog.md)

## Try the development hardware

Current board: [Waveshare ESP32-S3-Touch-LCD-1.28](https://www.waveshare.com/esp32-s3-touch-lcd-1.28.htm),
240 × 240 touch display, ESP32-S3, 16 MB flash and 2 MB PSRAM. Use the touch model;
similar non-touch boards are not interchangeable.

An **unsupported experimental DIY option** is available: buy the board, bootstrap
current development firmware using [browser USB recovery](https://egauge.majjix.com/recovery/),
then sideload the Android APK linked there. Vehicle readings also require a compatible
BLE OBD-II adapter. We develop and test with the
[Vgate iCar Pro Bluetooth 4.0 (BLE)](https://www.amazon.com/dp/B06XGB4873).
This is not a production product or a blanket compatibility claim.
Existing paired gauges normally update through App/Wi-Fi.
For historical downloads, see [older-release instructions](https://egauge.majjix.com/recovery/#older-releases).

The Android app pairs with the gauge over Bluetooth. Signed firmware updates
use a private Wi-Fi connection. Everyday use doesn't require an account.
The readings you can display depend on what your vehicle reports.
[Vehicle connections](docs/architecture/vehicle-connections.md)

Additional boards, displays and form factors are planned as hardware is evaluated.
Only the original board has free public firmware; additional hardware integrations
and releases default to private. See [platform and release policy](docs/architecture/platforms-and-releases.md).
[Contact us about custom needs](https://egauge.majjix.com/#custom-form).
The [Android virtual gauge](docs/architecture/virtual-gauge.md) is in development.
Android Auto remains under consideration. [Recovery maintenance and verification](web-recovery/README.md).

## Development

Clone this repository and enter its root. Prerequisites:

- Python 3.10+ with venv, Node.js/npm, a C11 compiler, CMake, Git and curl.
- JDK 17 and Android SDK: set `JAVA_HOME` and `ANDROID_HOME`, accept SDK licenses,
  then `sdkmanager "platform-tools" "platforms;android-36" "build-tools;36.0.0"`.
- [ESP-IDF 5.4.1](https://docs.espressif.com/projects/esp-idf/en/v5.4.1/esp32s3/get-started/):
  install its ESP32-S3 tools and source its `export.sh`. CI pins the same container digest.

```sh
python3 -m venv .venv
. .venv/bin/activate
python -m pip install -r tools/requirements-dev.txt
python tools/dev.py bootstrap                   # checksum-verified Kotlin formatter
python tools/dev.py lint
python tools/dev.py format --check
python tools/dev.py test
python tools/dev.py build
```

Lint, test and build support `--target host|firmware|android`; default is all. Use
`python tools/dev.py format` to apply formatting. Firmware checks require ESP-IDF
exported even while the repository venv is active; the launcher selects IDF's own Python. Android uses the checked-in wrapper,
resolved dependency locks and checksum verification. No command above accesses hardware.

Run isolated Android UI tests with `python tools/dev.py test --target android-ui`.
It downloads a disposable API 35 Pixel 2 image and needs hardware virtualization
(KVM on Linux, Apple Silicon or supported Intel acceleration on macOS). It never
installs on a connected phone. [More testing/capture details](docs/development/quality.md).

Build outputs: `android/app/build/outputs/apk/debug/app-debug.apk` and
`firmware/gauge/build/esp32-idf-project.bin`. An authorized debug APK installation uses
`adb -s SERIAL install -r PATH_TO_APK`. Firmware build output is not a signed release;
use the [release procedure](docs/development/firmware-release-runbook.md) for installation.

## Project guide

- [AGENTS.md](AGENTS.md): commands, conventions and do-not-touch boundaries.
- [Source map](docs/ai-context.md), [architecture](docs/architecture/system.md),
  [ADRs](docs/decisions/README.md), [protocols](docs/README.md#protocols).
- [Contributing](CONTRIBUTING.md), [setup details](docs/development/setup.md),
  [all documentation](docs/README.md).

| Folder | Responsibility |
| --- | --- |
| `firmware/gauge/` | Autonomous embedded runtime, display, adapters and protected updates |
| `android/` | Compose companion, local setup, presentation and serialized transport |
| `contracts/` | Versioned schemas, reading catalog and compatibility examples |
| `tools/` | Shared checks, generators and bounded capture/research utilities |
| `docs/`, `design/` | Maintained contracts/evidence and shared design tokens |
| `data/vehicle-definitions/` | Research archive; provenance/license review recorded separately |

## Licensing

Imported firmware retains its [MIT license](firmware/gauge/LICENSE); fonts retain
[SIL OFL](third_party/NotoSans-OFL.txt). See [third-party notices](THIRD_PARTY_NOTICES.md).
A project-wide license for new material has not been selected.
