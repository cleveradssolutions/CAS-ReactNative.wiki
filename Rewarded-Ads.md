> :zap: Before you start  
> Make sure you have correctly [Initialize CAS](Initialize-CAS). 

- [Load an ad](#load-an-ad)
- [Check the ad availability](#check-the-ad-availability)
- [Ad Callback](#ad-callback)
- [Show the ad](#show-the-ad)
- [Allow Interstitial ads](#allow-interstitial-ads)
- [Muted Ad sounds](#muted-ad-sounds)
***
 
This guide explains how to integrate rewarded video ads into an Android app.  

## Load an ad
> <img alt="Info" src="https://github.com/cleveradssolutions/.github/blob/main/badge/info.svg"><br>
> By default, the **auto-load ads mode is used** and a load method does not need to be called.
> Call manual load ad before each show if you use `LoadingManagerMode.Manual` only.

Manual load Rewarded ads.   
```typescript
manager.loadRewardedAd();
```

You can get a callback for the successful loading of the ads:
```typescript
manager.addListener(MediationManagerEvent.AdLoaded, (e) => {
    // e contains ad type
});

manager.addListener(MediationManagerEvent.AdFailedToLoad, (e) => {
    // e contains ad type and error
});
```

## Check the ad availability
You can ask for the ad availability directly by calling the following function:
```typescript
const adLoaded = await manager.isRewardedAdReady();
```

## Ad Callback
The `ShowAdCallbacks` handles events related to displaying your Rewarded ad.
```typescript
type ShowAdCallbacks = {
  onImpression?: (ad: AdImpression) => void;
  onShown?: () => void;
  onShowFailed?: (message: string) => void;
  onClicked?: () => void;
  onComplete?: () => void;
  onClosed?: () => void;
}
```

> <img alt="Warning" src="https://github.com/cleveradssolutions/.github/blob/main/badge/warning.svg"><br>
> When an error occurs during ad impression, executed the `onShowFailed()` only.  
`onClosed()` in this case will not be executed, since the impression is not considered successful.

> <img alt="Info" src="https://github.com/cleveradssolutions/.github/blob/main/badge/info.svg"><br>
> Read more about event `onShown` with [Impression level data](Impression-Level-Data).

## Show the ad
Before displaying a rewarded ad to users, you must present the user with an explicit choice to view rewarded ad content in exchange for a reward. Rewarded ads must always be an opt-in experience.  

The `showRewardedAd()` method requires `ShowAdCallbacks` instance as arguments. 
- `callbacks` The callbacks for Rewarded ad events.  
When you show a rewarded ad, you will use an `ShowAdCallbacks` object to handle reward events `onComplete()`.
```typescript
manager.showRewardedAd(callbacks);
```

## Allow Interstitial ads
Sometimes a situation occurs when filling Rewarded ads is not enough, in this case, you can allow the display of Interstitial ads to receiving a reward in any case. This option will compare ad cost and serve regular interstitial ads when rewarded video ads are expected to generate less revenue.  
Interstitial Ads does not require to watch the video to the end, but the `onComplete()` event will be invoked in any case.  
Disabled by default.  
```typescript
CAS.setSettings({
    allowInterstitialAdsWhenVideoCostAreLower: true,  
});
```

## Muted Ad sounds
Indicates if the application’s audio is muted. Affects initial mute state for all ads.  
Use this method only if your application has its own volume controls.  
```typescript
CAS.setSettings({
    mutedAdSounds: true,
});
```

***
>  🔗 **Done! What’s Next?**  
>  
> - Try another ad format:
>   - [Banner Ads](Banner-Ads)
>   - [Interstitial Ads](Interstitial-Ads)
>   - [App Open Ads](App-Open-Ads)
> - Read more about [Impression level data](Impression-Level-Data).