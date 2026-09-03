This checklist covers the end-to-end setup for running a Compose Multiplatform application on iOS, including CocoaPods, Firebase, Room KMP, and Koin.

# I. Verify the initial project setup

## 1. Make sure build.gradle(composeApp) defines iOS targets:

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

## 4. Check in swift:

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

# III. Setup Firebase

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

## 1. Initialize Firebase on iOS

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

## 2. Add GoogleService-Info.plist

Download `GoogleService-Info.plist` from Firebase Console and add it to the `iosApp` target in Xcode.

Drag GoogleService-Info.plist into this group:

```text
MyPantry
└── iosApp
    ├── Assets
    ├── ContentView
    ├── iOSApp
    ├── Info
    └── GoogleService-Info.plist   ← here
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



# IV. Setup Koin

## 1. Load the platform Koin module

`MainViewController.kt`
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

## 2. Start it from iOS

In `iOSApp.swift`:

```swift
import SwiftUI
import FirebaseCore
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

# V. Setup Room for Kotlin Multiplatform

## 1. Remove room dependencies from `androidMain.dependencies` if they exist

In `build.gradle(:composeApp)`:

```kotlin
    implementation(libs.androidx.room.ktx)
    implementation(libs.androidx.room.runtime)
```

## 2. Add room dependencies to `commonMain.dependencies`

In `build.gradle(:composeApp)`:

```kotlin
    implementation(libs.androidx.room.runtime)
    implementation(libs.sqlite.bundled)
```

The SQLite driver is important for iOS.

## 3. Generate KSP for iOS

Add kspIos targets to `build.gradle(:composeApp)`

```kotlin
dependencies {
    debugImplementation(compose.uiTooling)

    add("kspAndroid", libs.androidx.room.compiler)
    add("kspIosArm64", libs.androidx.room.compiler)
    add("kspIosSimulatorArm64", libs.androidx.room.compiler)
}
```

## 4. Use a common Room database definition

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
@ConstructedBy(PantryDatabaseConstructor::class)
abstract class PantryDatabase : RoomDatabase() {
    abstract fun pantryItemDao(): PantryItemDao
    abstract fun stockEntryDao(): StockEntryDao
}
@Suppress("NO_ACTUAL_FOR_EXPECT")
expect object PantryDatabaseConstructor : RoomDatabaseConstructor<PantryDatabase> {
    override fun initialize(): PantryDatabase
}
```

ConstructedBy is important for iOS.

## 5. Create a common function in `commonMain`

DatabaseFactory.kt
```kotlin
fun buildDatabase(
    builder: RoomDatabase.Builder<PantryDatabase>,
): PantryDatabase =
    builder
        .setDriver(BundledSQLiteDriver())
        .setQueryCoroutineContext(Dispatchers.Default)
        .fallbackToDestructiveMigrationOnDowngrade(dropAllTables = true)
        .build()
```

## 6. Create the database in `iosMain`

Use an iOS-safe database path

Do not rely on Android file APIs.

DatabaseFactory.ios.kt
```kotlin
import platform.Foundation.NSDocumentDirectory
import platform.Foundation.NSFileManager
import platform.Foundation.NSUserDomainMask

@OptIn(ExperimentalForeignApi::class)
fun createIosDatabase(): PantryDatabase {
    val documentDirectory =
        NSFileManager.defaultManager.URLForDirectory(
            directory = NSDocumentDirectory,
            inDomain = NSUserDomainMask,
            appropriateForURL = null,
            create = true,
            error = null,
        )

    val dbFilePath =
        requireNotNull(documentDirectory)
            .URLByAppendingPathComponent("pantry.db")
            ?.path
            ?: error("Unable to create database path")

    val builder =
        Room.databaseBuilder<PantryDatabase>(
            name = dbFilePath,
        )

    return buildDatabase(builder)
}
```

## 7. Register the iOS Room database in Koin

In `iosMain`:

```kotlin
val iosModule = module {
    single<PantryDatabase> {
        createIosDatabase()
    }
}
```

## 8. Add the database module to Koin

A clean pattern is:

```kotlin
object KoinIos {
    fun start() {
        startKoin {
            modules(
                commonModule,
                iosModule,
                // ...
            )
        }
    }
}
```

## 9. Register the Android Room database in Koin

AndroidModule.kt
```kotlin
val androidModule = module {
    single {
        buildDatabase(
            Room.databaseBuilder(
                androidContext(),
                PantryDatabase::class.java,
                "pantry.db"
            )
        )
    }
}
```

# VI. Final recommendations

## Clean and rebuild after CocoaPods or native dependency changes

When native dependencies change, a reliable cleanup sequence is:

```bash
./gradlew clean
```

and, when necessary:

```bash
cd iosApp/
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
