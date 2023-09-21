> :zap: Before you start  
> Make sure you have correctly [Initialize SDK](Initialize-CAS). 

- [Enable the ad](#enable-the-ad)
- [Disable the ad](#disable-the-ad)
- [Skip next return](#skip-next-return)
***

The Return Ads which is displayed once the user returns to your application after a certain period of time.  
To minimize the intrusiveness, short time periods are ignored.  
Return ads are disabled by default.

### Enable the ad
If you want to enable the Return Ads, simply pass `AdCallback` as the parameter of the method.
```java
manager.enableAppReturnAds(new AdCallback() {  
    @Override  
    public void onShown(@NonNull AdStatusHandler ad) {  
        // Called when ad is shown.
    }  
  
    @Override  
    public void onShowFailed(@NonNull String message) {  
        // Called when ad fails to show. 
    }  
  
    @Override  
    public void onClicked() {  
        // Called when a click is recorded for an ad.  
    }  
  
    @Override  
    public void onComplete() {  
        // Called when ad is completed
    }  
  
    @Override  
    public void onClosed() {  
        // Called when ad is dismissed
    }  
})
```

### Disable the ad
When you no longer want to show ads to users after they return to the app, call the following method.
```java
manager.disableAppReturnAds()
```

### Skip next return
You can call this method when you intentionally redirect the user to another application (for example Google Play) and do not want them to see ads when they return to your application.
```java
manager.skipNextAppReturnAds()
```

***
> 🔗 **Done! What’s Next?**  
> 
> - Try another ad format:
>   - [Banner Ads](Banner-Ads)
>   - [Interstitial Ads](Interstitial-Ads)
>   - [Rewarded Ads](Rewarded-Ads)
>   - [App Open Ads](App-Open-Ads)