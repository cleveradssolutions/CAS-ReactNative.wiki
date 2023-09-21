[Advanced integration]: Advanced-integration
[Google Families Ads Program]: Google-Plays-Families-Policy

[CAS Base]: https://cleveradssolutions.com
[casNotes]: https://github.com/cleveradssolutions/CAS-ReactNative/releases
[Google Ads]: https://admob.google.com/home
[amNotes]: https://developers.google.com/admob/android/rel-notes
[Unity Ads]: https://unity.com/solutions/unity-ads
[unNotes]: https://github.com/Unity-Technologies/unity-ads-android/releases
[IronSource]: https://www.ironsrc.com
[isNotes]: https://developers.ironsrc.com/ironsource-mobile/android/sdk-change-log
[AdColony]: https://www.adcolony.com
[acNotes]: https://github.com/AdColony/AdColony-Android-SDK/blob/master/CHANGELOG.md
[Kidoz]: https://kidoz.net
[kzNotes]: https://github.com/Kidoz-SDK/KIDOZ_Android_SDK_Example-Android-Studio/blob/master/CHANGELOG.md
[SuperAwesome]: https://www.superawesome.com
[saNotes]: https://github.com/SuperAwesomeLTD/sa-mobile-sdk-android/blob/master/CHANGELOG.md
[Vungle]: https://vungle.com
[vunNotes]: https://github.com/Vungle/Android-SDK/blob/master/CHANGELOG.md
[AppLovin]: https://www.applovin.com
[alNotes]: https://github.com/AppLovin/AppLovin-MAX-SDK-Android/releases
[InMobi]: https://www.inmobi.com
[imNotes]: https://github.com/InMobi/sdk-sample-code-android/blob/master/sdk/ChangeLog.md
[Meta AN]: https://www.facebook.com/business/marketing/audience-network
[metaNotes]: https://developers.facebook.com/docs/audience-network/changelog-android
[MyTarget]: https://target.my.com
[mtNotes]: https://target.my.com/help/partners/androidhistory/en
[Mintegral]: https://www.mintegral.com
[minNotes]: http://cdn-adn.rayjump.com/cdn-adn/v2/markdown_v2/index.html?file=sdk-m_sdk-android&lang=en
[Pangle]: https://www.pangleglobal.com
[Yandex Ads]: https://yandex.com/dev/mobile-ads
[yaNotes]: https://github.com/yandexmobile/yandex-ads-sdk-android/blob/master/SDK/mobileads/CHANGELOG.md
[Chartboost]: https://www.chartboost.com
[cbNotes]: https://answers.chartboost.com/en-us/child_article/android-amazon
[DigitalTurbine]: https://www.digitalturbine.com
[dtNotes]: https://developer.digitalturbine.com/hc/en-us/articles/360010834177-Marketplace-Android-Changelog

:zap: Android prerequisites:
- `minSdkVersion` 21 or higher
- `compileSdkVersion` 33
- Gradle 7.1 or higher

1. [Install NPM dependency](#install-npm-dependency)
2. [Add Maven repositories](#add-maven-repositories-android)
3. [Add Ads Solution](#add-ads-solution)

:zap: iOS prerequisites:
- XCode 14.3 or higher
- iOS 12 or higher

1. [Install NPM dependency](#install-npm-dependency)
2. [Add Ads Solution](#add-ads-solution)
***
## Install NPM dependency
Use your package manager to install dependency from NPM:
```bash
npm install react-native-cas
```
***
## Add Maven repositories (Android)
Add the following lines of `repositories` block to the `android/build.gradle` file so that Gradle can download the artifacts of ad networks:
```gradle
allprojects {
  repositories {
    // Add this lines
    google()
    mavenCentral()
    maven { url = "https://android-sdk.is.com/" } // IronSource
    maven { url = "https://aa-sdk.s3-eu-west-1.amazonaws.com/android_repo" } // SuperAwesome
    maven { url = "https://dl-maven-android.mintegral.com/repository/mbridge_android_sdk_oversea" } // Mintegral
    maven { url = "https://artifact.bytedance.com/repository/pangle" } // Pangle
    maven { url = "https://sdk.tapjoy.com/" } // TapJoy
    maven { url = "https://cboost.jfrog.io/artifactory/chartboost-ads/" } // Chartboost
  }
}
```

## Add Ads Solution
Clever Ads Solutions provide ready-made solutions for you to choose from.  
Such solutions do not require you to add each network adapter separately in dependencies. 

### Android 
Add one of the following `dependencies` of the standard Clever Ads Solution to your `android/app/build.gradle` file.
- An **Optimal Ads Solutions** contains a number of stable partner networks that are recommended for use in most applications.  
```gradle
implementation 'com.cleveradssolutions:cas:3.2.5'
```
- A **Families Ads Solutions** designed for applications tagged at a children's audience.  
The solution is fully compatible with apps in the [Google Families Ads Program], read more below.
```gradle
implementation 'com.cleveradssolutions:cas-families:3.2.5' 
```
- A **Base SDK** of CleverAdsSolutions only without dependencies on third party adapters. Using only the base SDK, you can add any adapters separately.
```gradle
implementation 'com.cleveradssolutions:cas-sdk:3.2.5' 
```
### iOS
You could enable necessary modules via passings ENV variables to `pod install` command, for example:
```bash
ENABLE_OPTIMAL=1 pod install
```
- An **Optimal Ads Solutions** contains a number of stable partner networks that are recommended for use in most applications, install by passing `ENABLE_OPTIMAL=1`.
- A **Families Ads Solutions** designed for applications tagged at a children's audience, install by passing `ENABLE_FAMILIES=1`  
The solution is fully compatible with apps in the [Google Families Ads Program], read more below.
- A **Base SDK** of CleverAdsSolutions only without dependencies on third party adapters. Using only the base SDK, you can add any adapters separately. Already included into library.

#### Automatically configure project
Your project requires additional configurations that can be performed automatically by a special script. Just download the script and run the command.  Repeat the script before every update of the application to make sure you are using up-to-date configurations.
1. Download the [casconfig.rb](https://github.com/cleveradssolutions/CAS-iOS/releases/download/3.2.5/casconfig.rb) 
2. Place the script in the directory with the app `.xcodeproj` file
3. Open the terminal window and run command:
```
ruby casconfig.rb CASID
```

> <img alt="Info" src="https://github.com/cleveradssolutions/.github/blob/main/badge/info.svg"><br>
> In most cases, a CASID is the same as your app store ID.  
> You can find an app store ID in the URL of your app’s Apple App Store URL. For example, the URL is `apps.apple.com/us/app/id123456789` then app store ID is `123456789`.  
> 
> If you haven't created an CAS account and registered an app yet, now's a great time to do so at https://cleveradssolutions.com  
> If you just want to experiment or test the SDK, you can skip the configuration your project.

Check the additional features of the script by running the command:
```
ruby casconfig.rb --help
```
#### Manually configure project
Instead of using a script, you can manually complete [additional steps to configure your project (iOS SDK Wiki)](https://github.com/cleveradssolutions/CAS-iOS/wiki/Manually-configure-project).

### Available networks

In the following table, you can see all the ad networks supported by Clever Ads Solutions. And a list of partners that are included in the Optimal and Families Ads solutions.  

> <img alt="Info" src="https://github.com/cleveradssolutions/.github/blob/main/badge/info.svg"><br>
> To receive release updates [![Subscribe](https://img.shields.io/github/watchers/cleveradssolutions/CAS-Android?label=Subscribe&style=social)](https://github.com/cleveradssolutions/CAS-Android/subscription)   

| Network | Banner | Interstitial | Rewarded | Optimal | Families  | Notes |
|:-------:|:------:|:------------:|:--------:|:-------:|:---------:|:-----:|
| [CAS Base] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | [Notes][casNotes] |
| [Google Ads] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | [Notes][amNotes] |
| [Unity Ads] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | [Notes][unNotes] |
| [IronSource] | :heavy_minus_sign: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | [Notes][isNotes] |
| [AdColony] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | [Notes][acNotes] |
| [Kidoz] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :heavy_minus_sign: | :ballot_box_with_check: | [Notes][kzNotes] |
| [SuperAwesome] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :heavy_minus_sign: | :ballot_box_with_check: | [Notes][saNotes] |
| [Vungle] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | [Notes][vunNotes] |
| [InMobi] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | [Notes][imNotes] |
| [Chartboost] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | [Notes][cbNotes] |
| [DigitalTurbine] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | [Notes][dtNotes] |
| [AppLovin] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :heavy_minus_sign: | [Notes][alNotes] |
| [Meta AN] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :heavy_minus_sign: | [Notes][metaNotes] |
| [MyTarget] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :heavy_minus_sign: | [Notes][mtNotes] |
| [Mintegral] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :heavy_minus_sign: | [Notes][minNotes] |
| [Pangle] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :heavy_minus_sign: | :heavy_minus_sign: |
| [Yandex Ads] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :heavy_minus_sign: | [Notes][yaNotes] |

> <img alt="Warning" src="https://github.com/cleveradssolutions/.github/blob/main/badge/warning.svg"><br>
> Please note that some ad networks require you to do Additional integration steps: [Google AdMob](Additional-Google-AdMob-steps), [Meta AudienceNetwork](Additional-Meta-AudienceNetwork-steps), [Yandex Mobile Ads](Additional-Yandex-Mobile-Ads-steps). 

> <img alt="Info" src="https://github.com/cleveradssolutions/.github/blob/main/badge/info.svg"><br>
> Those ad networks that are not included in standard solutions can be added separately, read more about [Advanced integration].  

***
> 🔗 **Done! What’s Next?**  
> 
> - [Link the project](Link-the-project) with CAS service
> - Read about [Advanced integration](Advanced-integration) to add more ad networks.