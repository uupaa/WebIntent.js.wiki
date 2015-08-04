## Namespace

WebIntent オブジェクトは、WebModule 名前空間以下に配置(`WebModule.WebIntent`)されています。  

WebIntent.js を読み込む前に [`WebModule.publish = true;`](https://github.com/uupaa/WebModule/wiki/WebModule.js) を行うと、
WebIntent オブジェクトを [GLOBAL 名前空間以下に直接配置](https://github.com/uupaa/WebModule/wiki/WebModule.js#publish-to-global) できます。


## API

### WebIntent.build

WebIntent.build(packageName:PackageNameString, url:URLString, action:ActionString = "android.intent.action.VIEW"):WebIntentURLString は、インテント用の URL を生成し返します。

### WebIntent.redirect

WebIntent.redirect(intentURL:WebIntentURLString):void は、intentURL でリダイレクトを行います。

```js
    // # Open the page of Caniuse.com in Chrome for Android.
    var packageName = "com.android.chrome";               // Chrome for Android package name
    var url         = "http://caniuse.com/#search=webgl"; // Caniuse.com
    var intentURL   = WebIntent.build(packageName, url);

    WebIntent.redirect( intentURL );
```
 