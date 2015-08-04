WebIntent.js は、Android Browser (Android 4.x 〜 4.3 まで使われていた AOSP Stock Browser, いわゆる ブラウザ) で開いたページを、Chrome for Android で開き直したり、特定の App にリダイレクトする機能を提供します。


Google Play.app のトップページを開きます。

```js
// # Open the Google Play store.
var packageName = "com.android.vending";           // Google Play
var url         = "https://play.google.com/store"; // Google Play
var intentURL   = WebIntent.build(packageName, url);

WebIntent.redirect( intentURL );
```

Caniuse.com の WebGL のページを Chrome for Android で開き直します。

```js
// # Open the page of Caniuse.com in Chrome for Android.
var packageName = "com.android.chrome";               // Chrome for Android package name
var url         = "http://caniuse.com/#search=webgl"; // Caniuse.com
var intentURL   = WebIntent.build(packageName, url);

WebIntent.redirect( intentURL );
```


現在のページを Chrome for Android で開き直します。

```js
// # Repen the current page in Chrome for Android.
var intentURL = WebIntent.build("com.android.chrome", location.href);

WebIntent.redirect( intentURL );
```