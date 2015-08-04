WebIntent.js は、**Android Browser** で開いたページを、他のアプリにリダイレクトする機能を提供します。

> Android Browser:
>
> Android 4.x 〜 4.3 まで使われていた AOSP Stock Browser
> Android 4.4 で廃止されるまで Android 端末にプリインストールされていた WebKit ベースのブラウザ

WebIntent.js を使うと、Android Browser にまつわる問題の多くを回避できるようになります

- Android Browser で開かれてしまったページを Chrome for Android にリダイレクトし、機能不足やレンダリングの不具合を回避する
- Android Browser では実現できない機能を提供するために、より適した App で開き直す

といった流れを実装できます。


# Use case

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

Action を指定します。

```js
// # Repen the current page in Chrome for Android.
var action = "android.intent.action.VIEW";
var intentURL = WebIntent.build("com.android.chrome", location.href, action);

WebIntent.redirect( intentURL );
```


# Redirect flow

## Chrome for Android 

Chrome for Android にリダイレクトする場合においては、以下の分岐が考えられます。  
アプリのインストールや更新/有効化処理が途中に入る場合もありますが、最終的には目的の URL を Chrome で開き直す事ができます。  
また、back キーで前の画面に戻る事もできます。

1. Chrome が端末にインストールされており、有効な場合
  - Google Play 上の Chrome for Android のページが表示されます
  - `[開く]`をタップすると、リダイレクト処理が継続します(最初に指定したページを開く事ができます)
  - Chrome の Version が古い場合は `[更新]` ボタンも表示されます

2. Chrome が端末にインストールされていない場合
  - Google Play 上の Chrome for Android のページが表示されます
  - `[インストール]`をタップし、その後に`[開く]`をタップすると、リダイレクト処理が継続します(最初に指定したページを開く事ができます)

3. Chrome が端末にインストールされているが、無効化されている場合
  - Google Play 上の Chrome for Android のページが表示されます
  - `[有効にする]`をタップし、その後に`[開く]`をタップすると、リダイレクト処理が継続します(最初に指定したページを開く事ができます)

![](https://camo.githubusercontent.com/8767921d870e87fdc3e85eb142b1888c5d6670ca/687474703a2f2f6779617a6f2e636f6d2f35393465373538616338623366323331356461316239633735643461373839312e706e67)


特定のアプリにリダイレクトする場合においては、以下の分岐が考えられます。  
アプリのインストールや更新/有効化処理が途中に入る場合もあります。Action を設定すると所定の動作を実現できます。  
また、back キーで前の画面に戻る事もできます。

1. 特定の App が端末にインストールされており、有効な場合
  - Google Play 上の App のページが表示されます
  - `[開く]`をタップすると、リダイレクト処理が継続します(アプリの実装状況によっては最初に指定したページを開く事ができるかもしれません)
  - App の Version が古い場合は `[更新]` ボタンも表示されます

2. App が端末にインストールされていない場合
  - Google Play 上の App のページが表示されます
  - `[インストール]`をタップし、その後に`[開く]`をタップすると、リダイレクト処理が継続します(アプリの実装状況によっては最初に指定したページを開く事ができるかもしれません)

3. App が端末にインストールされているが、無効化されている場合
  - Google Play 上の App のページが表示されます
  - `[有効にする]`をタップし、その後に`[開く]`をタップすると、リダイレクト処理が継続します(アプリの実装状況によっては最初に指定したページを開く事ができるかもしれません)