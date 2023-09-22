Before this steps, make sure that you done instructions from [Project setup](Home) page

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