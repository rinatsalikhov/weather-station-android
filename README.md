**English** | [Русский](README.ru.md)

# Weather — Simple Android App with Kotlin + Jetpack Compose

![App in emulator](img/app_emulator.png)

The app polls an [ESP32](https://github.com/rinatsalikhov/weather-station-firmware) web service on the local network
(`http://192.168.1.133/data`) and displays **temperature, humidity, and atmospheric pressure**.
The UI mirrors the device's web page at `http://192.168.1.133/`; data refreshes every 5 seconds.

Data is fetched over HTTP from this device:

![Data source — ESP32 with sensors](img/weather_device.png)

> **Status:** `:app:assembleDebug` and `:app:testDebugUnitTest` pass successfully.

---

## 1. Stack and Versions

| Layer | Technology | Version |
|---|---|---|
| Build | Android Gradle Plugin | 9.4.1 |
| Build | Gradle | 9.6.0 |
| Build | JDK | 17+ |
| Build | Kotlin | 2.4.21 |
| UI | Jetpack Compose (BOM) | 2026.09.00 |
| UI | Material 3 | from BOM |
| Architecture | MVVM + `StateFlow` | — |
| DI | Manual container (no Hilt) | — |
| Network | Retrofit + OkHttp + kotlinx.serialization | 3.0.0 / 4.12.0 / 1.12.0 |
| Async | Coroutines | 1.11.0 |

> **Note on AGP 9:** Android Gradle Plugin 9.x includes *built-in* Kotlin support.
> The `org.jetbrains.kotlin.android` plugin is **not needed** — only
> `com.android.application` + `org.jetbrains.kotlin.plugin.compose`
> (+ `org.jetbrains.kotlin.plugin.serialization` for `@Serializable`).

---

## 2. Project Structure

```
weather/
├── gradle/
│   ├── libs.versions.toml            # Version Catalog: all versions in one place
│   └── wrapper/
│       ├── gradle-wrapper.jar
│       └── gradle-wrapper.properties
├── gradlew / gradlew.bat             # Gradle Wrapper
├── settings.gradle.kts               # Module includes + repositories
├── build.gradle.kts                  # Top-level plugins (apply false)
├── gradle.properties                 # JVM args, cache, configuration cache
├── .gitignore
│
└── app/                              # single application module
    ├── build.gradle.kts              # Module config + dependencies
    ├── proguard-rules.pro            # R8 rules for release
    └── src/
        ├── main/
        │   ├── AndroidManifest.xml   # Permissions, entry point, icon
        │   ├── java/com/example/weather/
        │   │   ├── MainActivity.kt              # Activity + setContent
        │   │   ├── WeatherApplication.kt        # Application, creates the container
        │   │   ├── di/
        │   │   │   └── AppContainer.kt           # Retrofit → API → Repository
        │   │   ├── data/
        │   │   │   ├── WeatherRepository.kt      # Single data access point
        │   │   │   └── remote/
        │   │   │       ├── WeatherApi.kt         # Web service interface (Retrofit)
        │   │   │       └── dto/
        │   │   │           ├── WeatherResponseDto.kt  # JSON response mirror
        │   │   │           └── WeatherDtoMapper.kt    # DTO → domain model
        │   │   ├── domain/
        │   │   │   └── model/Weather.kt          # Pure domain model
        │   │   └── ui/
        │   │       ├── WeatherScreen.kt          # Stateless screen (Compose)
        │   │       ├── WeatherViewModel.kt       # State + data loading
        │   │       ├── WifiSignalIndicator.kt    # Wi-Fi signal bars
        │   │       ├── state/WeatherUiState.kt   # Loading / Success(isStale) / Error
        │   │       └── theme/                    # Color, Theme, Type
        │   └── res/
        │       ├── values/strings.xml            # Strings (ru)
        │       ├── values/themes.xml             # Window theme
        │       ├── values-night/themes.xml
        │       ├── drawable/                     # Icon (vector)
        │       └── mipmap-anydpi*/               # Launcher icon
        └── test/
            └── java/com/example/weather/
                └── WeatherDtoMapperTest.kt       # Unit tests (no network)
```

### Layering

```
UI (Compose)  →  ViewModel  →  Repository  →  Retrofit API  →  web service
     ↑              ↑              ↑
  WeatherScreen  WeatherViewModel  AppContainer
```

* **UI** only knows about `WeatherUiState` — no network, no Retrofit.
* **ViewModel** only knows about `WeatherRepository`; polls the device every 5 seconds
  while the screen is in the foreground and keeps the last successful data.
* **Repository** knows about `WeatherApi` and DTOs.
* **DTO** is the raw JSON shape. The **domain model** `Weather` is what the UI works with.

---

## 3. Environment

### Current Machine (verified, build passes)

| Component | Version / path |
|---|---|
| JDK for running Gradle | **17.0.12** — `C:\Program Files\Java\jdk-17`, available in `PATH` via `C:\Program Files\Common Files\Oracle\Java\javapath` |
| Gradle daemon JVM | **25.0.3** — downloaded by Gradle into `~\.gradle\jdks` (see `gradle/gradle-daemon-jvm.properties`) |
| Android Studio | installed, bundled JBR 25.0.3 |
| Android SDK | `C:\Users\rinat\AppData\Local\Android\Sdk` |
| SDK Platform | `android-37.0` and `android-37.2` (37.2 is used) |
| Build Tools | 36.0.0 |
| Platform Tools | `adb` |
| Emulator | AVD `Medium_Phone` — android-37.0, google_apis_playstore, x86_64 |

Quick check:

```powershell
java -version                     # 17.0.12
.\gradlew -v                      # Gradle 9.6.0
.\gradlew :app:assembleDebug      # APK: app/build/outputs/apk/debug/app-debug.apk
```

`local.properties` (SDK path) is created by Android Studio and is not committed to git:

```properties
sdk.dir=C\:\\Users\\rinat\\AppData\\Local\\Android\\Sdk
```

### Is `JAVA_HOME` Required?

**No.** `gradlew.bat` picks the JVM as follows: `JAVA_HOME` if set, otherwise `java`
from `PATH`. JDK 17 is already on `PATH`, so builds work from a fresh terminal
without `JAVA_HOME`.

Set `JAVA_HOME` only if you want to pin a specific JDK regardless of `PATH` order
(also useful for `sdkmanager`):

```powershell
$env:JAVA_HOME = "C:\Program Files\Java\jdk-17"     # current terminal only
```

### Why the Daemon Runs on Java 25

`gradle/gradle-daemon-jvm.properties` (created by Android Studio when opening the project)
sets `toolchainVersion=25`, so Gradle runs the daemon on JDK 25 and downloads it into
`~\.gradle\jdks` if needed. JDK 17 is only used to launch Gradle and for the compiled
code's `jvmTarget` — it does not affect app behavior. If you don't want the extra JDK,
delete that file: the daemon will then run on the launcher JVM (JDK 17).

---

## 4. Build and Run

```powershell
# First build (downloads Gradle and all dependencies)
.\gradlew assembleDebug

# Run unit tests
.\gradlew test

# Start emulator (AVD Medium_Phone)
& "$env:LOCALAPPDATA\Android\Sdk\emulator\emulator.exe" -avd Medium_Phone

# Install on a connected device/emulator
.\gradlew installDebug
```

The APK is produced at `app/build/outputs/apk/debug/app-debug.apk`.

Or just open the folder in Android Studio and press Run.

---

## 5. ESP32 Web Service

The app fetches data from an ESP32 on the local network:

```
GET http://192.168.1.133/data
```

Example response:

```json
{"device":"esp32-meteo","ip":"192.168.1.133","uptime_s":40820,"rssi_dbm":-61,
 "temperature_c":8.80,"humidity_pct":100.0,"pressure_mmhg":766.04}
```

All response fields are used: `device`, `temperature_c`, `humidity_pct`,
`pressure_mmhg` — in cards; `ip`, `uptime_s`, `rssi_dbm` — in the footer line.
New/extra fields don't break parsing thanks to `ignoreUnknownKeys = true`
in `di/AppContainer.kt`.

The service address is defined in one place — `app/build.gradle.kts`:

```kotlin
val deviceIp = "192.168.1.133"
buildConfigField("String", "DEVICE_IP", "\"$deviceIp\"")
buildConfigField("String", "BASE_URL", "\"http://$deviceIp/\"")
```

The endpoint path is in `data/remote/WeatherApi.kt` (`@GET("data")`).

> The phone (or emulator) must be on the same network as the ESP32. The emulator
> reaches the local network via NAT, so `192.168.1.133` is reachable from it too.

### If the IP or Response Format Changes

1. **Address** — `BASE_URL` in `app/build.gradle.kts` (the trailing slash is required).
2. **Path and request params** — `data/remote/WeatherApi.kt`:

   ```kotlin
   @GET("data")
   suspend fun getCurrentWeather(): WeatherResponseDto
   ```

3. **JSON fields** — `data/remote/dto/WeatherResponseDto.kt` (use `@SerialName`
   for snake_case) and the `WeatherDtoMapper.kt` mapper.

### HTTP Instead of HTTPS

The service serves data over `http://`, so `AndroidManifest.xml` enables
`android:usesCleartextTraffic="true"`. Remove this flag once HTTPS is available.

> If you need an API key, it's convenient to put it in `gradle.properties` and read
> it via `providers.gradleProperty("API_KEY").get()`, then add an interceptor in
> `di/AppContainer.kt` — that keeps the key out of git.

### Local Network Access

On first launch, Android will ask for permission to access devices on the local network — this is required so the app can reach the ESP32 at `http://192.168.1.133/`.

![Local network access permission prompt](img/lan_permission.png)

---

## 6. Screen and Behavior

![App on Samsung](img/app_samsung.jpg)

The layout mirrors the device web page at `http://192.168.1.133/`:

* `#EEF1F6` background, centered "🌤️ Метеостанция" title;
* three white cards (18 dp corners, soft shadow): icon and label shifted toward
  the left edge (10 dp padding), large value on the right with deviation from the
  760 mmHg norm;
* values formatted with one decimal place, like on the page: `9.2 °C`,
  `100.0 %`, `766.0 mm`;
* after "mm" for pressure — deviation from the 760 norm: green `+7.5` when above
  norm, red `-3.7` when below;
* small footer line:
  `обновлено 12:39:46 · аптайм 685 мин 26 сек · esp32-meteo · IP 192.168.1.133`,
  below it — Wi-Fi indicator `WiFi ▂▄▆ -62 dBm`;
* "Refresh" button — manual refresh (data is polled automatically anyway).

The Wi-Fi indicator (`ui/WifiSignalIndicator.kt`) draws four bars of different heights,
like a cellular signal: filled bars use the text color, empty bars are 25% transparent.
The level is computed from RSSI (`wifiSignalLevel`):

| RSSI, dBm | Bars |
|---|---|
| ≥ −55 | 4 (excellent) |
| −56…−67 | 3 (good) |
| −68…−78 | 2 (fair) |
| −79…−88 | 1 (weak) |
| < −88 | 0 |

Thresholds are covered by `WifiSignalLevelTest`.

`WeatherViewModel` behavior:

* polls `/data` every **5 seconds**, like the web page;
* polling runs only while the screen is in the foreground: `collectAsStateWithLifecycle`
  unsubscribes in the background, `subscriptionCount` drops to 0, and the loop stops;
* if a poll fails, the last values stay on screen and the footer is replaced with
  "нет связи с устройством" (`Success(isStale = true)`);
* while no data has been loaded yet — spinner; if the initial load fails —
  error screen with a "Retry" button.

Theme colors (`ui/theme/Color.kt`) are taken from the device page; Dynamic Color
(Material You) is disabled so the system doesn't recolor the screen to match the wallpaper.
The dark theme has a separate muted palette; the light theme matches the web page.

---

## 7. Possible Next Steps

* **Hilt** — replace `AppContainer` with `@HiltViewModel` + `@Inject`
  (in AGP 9 kapt is replaced by `com.android.legacy-kapt` / KSP).
* **Cache** — Room or DataStore to show last data offline.
* **Scheduled refresh** — WorkManager.
* **Multiple screens** — Navigation Compose (`androidx.navigation:navigation-compose`).
* **Multi-module split** — `:app`, `:core:network`, `:core:domain`, `:feature:weather`.
