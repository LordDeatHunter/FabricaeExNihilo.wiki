# Setup
## Gradle
Add the following to your buildscript:
```gradle
repositories {
    maven { url = "https://jitpack.io" }
}

dependecies {
    modImplementation "com.github.LordDeatHunter:FabricaeExNihilo:VERSION"
}
```
Make sure to replace `VERSION` with the correct version and refresh gradle so that FEN is available.

## Entrypoint
Start by creating a class that implements `FENApiModule` and implement the method `void onInit(FENRegistries)`. This will be called during mod init **before** FEN is initialized. You can technically do anything you want here, but the main use case is registering content through the provided `FENRegistries` instance. Unless otherwise specified the method in `FENRegistries` will only register the blocks and item. It will **not** create assets for you.
