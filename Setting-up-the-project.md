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




### Code Style Settings

Please note that the project is using [Novoda's Code Styles](https://github.com/novoda/novoda/tree/master/ide-settings/intellij). If you are planning of making a PR in the repo, you should be using that guidelines in order to avoid such conflicts.