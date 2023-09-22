> :zap: Before you start  
> Make sure you have correctly [setup the project](Home).
***

Advanced integration makes it possible to choose any variations of mediation networks.  
Feel free not to use ready-made (`Optimal` or `Families`) solutions.

You could enable necessary modules via passings ENV variables to pod install command, for example:
```bash
ENABLE_OPTIMAL=1 pod install
```
Available variables are: `ENABLE_OPTIMAL`, `ENABLE_FAMILIES`, `ENABLE_GOOGLE`, `ENABLE_UNITY`, `ENABLE_APPLOVIN`, `ENABLE_ADCOLONY`, `ENABLE_KIDOZ`, `ENABLE_SUPERAWESOME`, `ENABLE_VUNGLE`, `ENABLE_PANGLE`, `ENABLE_TAPJOY`, `ENABLE_MINTEGRAL`, `ENABLE_IRONSOURCE`, `ENABLE_MYTARGET`, `ENABLE_AUDIENCENETWORK`, `ENABLE_YANDEXADS`, `ENABLE_CHARTBOOST`, `ENABLE_DIGITALTURBINE`, `ENABLE_CROSSPROMO`.

Enable multiple networks with cross promotion:
```bash
ENABLE_GOOGLE=1 ENABLE_MINTEGRAL=1 ENABLE_AUDIENCENETWORK=1 ENABLE_CROSSPROMO=1 pod install
```

***
> 🔗 **Done! What’s Next?**  
>
> - Get started implementation with [Privacy Regulations](Privacy-Regulations)
> - Follow additional steps to integrate some ad networks if used:
  >   - [Google AdMob](Additional-Google-AdMob-steps)
  >   - [Meta AudienceNetwork](Additional-Meta-AudienceNetwork-steps)
> - Don’t forget to implement [app-ads.txt](https://github.com/cleveradssolutions/App-ads.txt#cleveradssolutions-app-adstxt)
> - Start your [Cross promotion](Cross-promotion) campaign with Clever Ads Solutions.