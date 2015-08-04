WebIntent.js は、Android Browser (Android 4.x 〜 4.3 まで使われていた AOSP Stock Browser, いわゆる ブラウザ) で開いたページを、Chrome for Android で開き直したり、特定の App にリダイレクトする機能を提供します。

WebIntent.js を使うと、Android Browser の不具合回避や、Android Browser では実現できない機能を提供するために、Chrome for Android や、特定の App を開くといった流れを実装できます。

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

## リダイレクト時の流れ

Chrome for Android にリダイレクトする場合においては、以下の分岐が考えられます。

0. Chrome が端末にインストールされており、有効な場合
  - Google Play 上の Chrome for Android のページが表示されます
  - `[開く]`をタップすると、リダイレクト処理が継続します(最初に指定したページを開く事ができます)
  - Chrome が古い場合は `[更新]` も表示されます

1. Chrome が端末にインストールされていない場合
  - Google Play 上の Chrome for Android のページが表示されます
  - `[インストール]`をタップし、その後に`[開く]`をタップすると、リダイレクト処理が継続します(最初に指定したページを開く事ができます)

2. Chrome が端末にインストールされているが、無効化されている場合
  - Google Play 上の Chrome for Android のページが表示されます
  - `[有効にする]`をタップし、その後に`[開く]`をタップすると、リダイレクト処理が継続します(最初に指定したページを開く事ができます)


![](https://camo.githubusercontent.com/8767921d870e87fdc3e85eb142b1888c5d6670ca/687474703a2f2f6779617a6f2e636f6d2f35393465373538616338623366323331356461316239633735643461373839312e706e67)


