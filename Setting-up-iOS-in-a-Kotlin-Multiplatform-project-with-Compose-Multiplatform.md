This checklist covers the end-to-end setup for running a Compose Multiplatform application on iOS, including CocoaPods, Firebase, Room KMP, and Koin.

# I. Verify the initial project setup

## 1. Make sure **build.gradle(composeApp)** defines iOS targets:

```kotlin
kotlin {
    androidTarget()

    iosArm64()
    iosSimulatorArm64()
}
```

## 2. The project should contain an `iosApp` module, typically structured like this:

```text
iosApp/
├── iosApp.xcodeproj
├── iosApp/
│   ├── ContentView.swift
│   ├── iOSApp.swift
│   └── Info.plist
```

## 3. In `iosMain`, `MainViewController` looks something like this:

```kotlin
import androidx.compose.ui.window.ComposeUIViewController

fun MainViewController() = ComposeUIViewController {
    App()
}
```

## 4. Check in **swift**:

```swift
import SwiftUI
import ComposeApp

struct ComposeView: UIViewControllerRepresentable {
    func makeUIViewController(context: Context) -> UIViewController {
        MainViewControllerKt.MainViewController()
    }

    func updateUIViewController(
        _ uiViewController: UIViewController,
        context: Context
    ) {}
}

struct ContentView: View {
    var body: some View {
        ComposeView()
            .ignoresSafeArea()
    }
}
```

# II. CocoaPods

## 1. Setup CocoaPods
In **gradle.build(composeApp)** before sourceSets:

```kotlin
cocoapods {
    summary = "MyPantry shared module"
    homepage = "https://example.com"
    version = "1.0"
    ios.deploymentTarget = "18.2"

    framework {
        baseName = "ComposeApp"
        isStatic = true
    }
}
```

## 2. Create the Podfile

In a terminal:

```bash
cd iosApp/
touch Podfile
open -e Podfile
```

Then add this to Podfile and save:

```ruby
platform :ios, '18.2'

use_frameworks! :linkage => :static

target 'iosApp' do
  use_frameworks!

  pod 'composeApp', :path => '../composeApp'
end

post_install do |installer|
    installer.pods_project.targets.each do |target|
        target.build_configurations.each do |config|
            config.build_settings['IPHONEOS_DEPLOYMENT_TARGET'] = '18.2'
            config.build_settings['ONLY_ACTIVE_ARCH'] = 'YES'
        end
    end
end
```

## 3. Install CocoaPods dependencies

From the `iosApp` directory:

```bash
pod install
```

After that, open:

```text
iosApp.xcworkspace
```

instead of the `.xcodeproj`.

## 4. Add pods to .gitignore

```ruby
# Xcode
DerivedData/
*.xcuserstate
xcuserdata/

# CocoaPods generated files
iosApp/Pods/

# Kotlin/Native / CocoaPods generated framework
composeApp/build/

# Xcode generated CocoaPods workspace
iosApp/iosApp.xcworkspace/

/composeApp/composeApp.podspec
```

# III. Setup Koin

## 1. Add the start koin function in **Kotlin**

```kotlin
object KoinIos {
    fun start() {
        startKoin {
            modules(
                commonModule,
                // ...
            )
        }
    }
}

fun MainViewController() = ComposeUIViewController { App() }
```

## 2. Start it from **swift**

In iOSApp.swift:

```swift
import SwiftUI
import ComposeApp

@main
struct iOSApp: App {
    init() {
        FirebaseApp.configure()
        KoinIos.shared.start()
    }
    
    var body: some Scene {
        WindowGroup {
            ContentView()
        }
    }
}
```

Swift imports are per file, don't forget to add `import ComposeApp` to each file that needs access to the Kotlin framework.

# IV. Setup Firebase

## 1. Add Firebase to iOS if the project uses Firebase

Add the required pods, for example:

```ruby
pod 'FirebaseCore'
pod 'FirebaseAuth'
pod 'FirebaseFirestore'
```

Then run:

```bash
pod install
```

## 9. Add GoogleService-Info.plist

Download `GoogleService-Info.plist` from Firebase Console and add it to the `iosApp` target in Xcode.

Make sure:

```text
Target Membership → iosApp
```

is checked.

## 10. Initialize Firebase on iOS

In Swift:

```swift
import SwiftUI
import FirebaseCore

@main
struct iOSApp: App {

    init() {
        FirebaseApp.configure()
    }

    var body: some Scene {
        WindowGroup {
            ContentView()
        }
    }
}
```

## 11. Add Firebase CocoaPods to the KMP module if Kotlin code accesses Firebase directly

For example:

```kotlin
cocoapods {
    pod("FirebaseCore")
    pod("FirebaseAuth")
    pod("FirebaseFirestore")
}
```

This generates the required Kotlin/Native cinterop bindings.

## 12. Set up Room for Kotlin Multiplatform

Add Room dependencies in `commonMain`:

```kotlin
commonMain.dependencies {
    implementation(libs.androidx.room.runtime)
    implementation(libs.sqlite.bundled)
}
```

The SQLite driver is important for iOS.

## 13. Use a common Room database definition

Example:

```kotlin
@Database(
    entities = [
        PantryItemEntity::class,
        StockEntryEntity::class,
    ],
    version = 1,
    exportSchema = false,
)
@TypeConverters(LocalDateConverter::class)
abstract class PantryDatabase : RoomDatabase() {
    abstract fun pantryItemDao(): PantryItemDao
    abstract fun stockEntryDao(): StockEntryDao
}
```

## 14. Create the platform-specific Room builder for iOS

In `iosMain`:

```kotlin
fun createIosDatabase(): PantryDatabase {
    val dbFilePath = ...

    return Room.databaseBuilder<PantryDatabase>(
        name = dbFilePath,
    )
        .setDriver(BundledSQLiteDriver())
        .build()
}
```

The critical part is:

```kotlin
.setDriver(BundledSQLiteDriver())
```

Otherwise Room crashes with:

```text
Cannot create a RoomDatabase without providing a SQLiteDriver via setDriver().
```

## 15. Use an iOS-safe database path

Do not rely on Android file APIs.

Use Foundation APIs from `iosMain`:

```kotlin
import platform.Foundation.NSDocumentDirectory
import platform.Foundation.NSFileManager
import platform.Foundation.NSUserDomainMask

val documentDirectory =
    NSFileManager.defaultManager
        .URLForDirectory(
            directory = NSDocumentDirectory,
            inDomain = NSUserDomainMask,
            appropriateForURL = null,
            create = true,
            error = null,
        )
        ?.path
        ?: error("Could not find documents directory")

val dbPath = "$documentDirectory/mypantry.db"
```

## 16. Separate common DI from platform DI

Keep common dependencies in shared modules:

```kotlin
val databaseModule = module {
    single {
        get<PantryDatabase>().pantryItemDao()
    }

    single {
        get<PantryDatabase>().stockEntryDao()
    }
}
```

## 17. Register the iOS Room database in Koin

In `iosMain`:

```kotlin
val iosModule = module {
    single<PantryDatabase> {
        createIosDatabase()
    }
}
```

Without this, Koin reports:

```text
No definition found for type 'PantryDatabase'
```

## 18. Load the platform Koin module

A clean pattern is:

```kotlin
fun initKoin(platformModule: Module) {
    startKoin {
        modules(
            platformModule,
            databaseModule,
            pantryModule,
        )
    }
}
```

And on iOS:

```kotlin
initKoin(iosModule)
```

## 19. Make sure dependency order is complete

The full dependency chain should resolve:

```text
PantryViewModel
    ↓
UseCases
    ↓
PantryRepository
    ↓
PantryRepositoryImpl
    ↓
DAOs
    ↓
PantryDatabase
    ↓
iOS Room implementation
```

## 20. Verify simulator architecture support

For Apple Silicon Macs, you need:

```kotlin
iosSimulatorArm64()
```

Without it, the iOS Simulator build will not work correctly on an M-series Mac.

## 21. Run the iOS build from Xcode

Open:

```text
iosApp.xcworkspace
```

Then select:

```text
iosApp
→ iPhone Simulator
→ Run
```

## 22. Expect some harmless Firebase/CocoaPods warnings

Warnings such as:

```text
SCNetworkReachabilityCreateWithName is deprecated
```

or:

```text
dummy.o has no symbols
```

are usually from Firebase, gRPC, or CocoaPods dependencies and are generally not build blockers.

## 23. Distinguish warnings from real failures

Always scroll to the deepest:

```text
Caused by:
```

A typical dependency failure chain may look like:

```text
PantryViewModel failed
↓
ObserveStockEntriesUseCase failed
↓
PantryRepositoryImpl failed
↓
StockEntryDao failed
↓
PantryDatabase failed
↓
actual root cause
```

## 24. Clean and rebuild after CocoaPods or native dependency changes

When native dependencies change, a reliable cleanup sequence is:

```bash
./gradlew clean
```

and, when necessary:

```bash
cd iosApp
pod install
```

Then in Xcode:

```text
Product → Clean Build Folder
```

## Key iOS-specific fixes that were important in MyPantry

1. Use a correct iOS database file path.
2. Configure the Room SQLite driver with:

```kotlin
.setDriver(BundledSQLiteDriver())
```

3. Register `PantryDatabase` in the iOS Koin module.

Once these are correctly configured, the shared dependency chain can work on iOS the same way it does on Android:

```text
Room → DAO → Repository → UseCase → ViewModel
```
