## Setting up the project

1. Download or clone repo
2. In the projects top directory (same as the `README.md` file) create a `secret.gradle` file.
3. Inside that Gradle file, add your Crashlytics and Android vending API keys like so: 
```
ext {
    crashlyticsKey = "Your Crashlytics key here"
    androidVendingKey = "Your Android vending key here"
}
```
 Rebuild the project and you are good to go 👍 