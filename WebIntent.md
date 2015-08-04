## Namespace

WebIntent オブジェクトは、WebModule 名前空間以下に配置(`WebModule.WebIntent`)されています。  

WebIntent.js を読み込む前に [`WebModule.publish = true;`](https://github.com/uupaa/WebModule/wiki/WebModule.js) を行うと、
WebIntent オブジェクトを [GLOBAL 名前空間以下に直接配置](https://github.com/uupaa/WebModule/wiki/WebModule.js#publish-to-global) できます。


## API

### WebIntent.build

WebIntent.build(**packageName**:PackageNameString, **url**:URLString, **action**:ActionString = "android.intent.action.VIEW"):WebIntentURLString は、インテント用の URL を生成し返します。

- **packageName** には、Google Play で利用できるパッケージ名を指定します
  - "com.example.app" のような形式になります
- **url** にはリダイレクト先のアプリで開きたい(開き直したい)ページの URL を指定します
  - 現在のページを Chrome で開き直すには url に `location.href` を指定します

詳細を知りたい方は、[Android Intents with Chrome](https://developer.chrome.com/multidevice/android/intents) を参照してください。


```js
    // # Open the page of Caniuse.com in Chrome for Android.
    var packageName = "com.android.chrome";               // Chrome for Android package name
    var url         = "http://caniuse.com/#search=webgl"; // Caniuse.com
    var intentURL   = WebIntent.build(packageName, url);

    WebIntent.redirect( intentURL );
```
 
### WebIntent.redirect

WebIntent.redirect(**intentURL**:WebIntentURLString):void は、**intentURL** でリダイレクトを行います。
