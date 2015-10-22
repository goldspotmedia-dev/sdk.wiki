# GoldSpotMedia Android SDK 導入ガイド

※対象OSバージョン：Android4.0以上　開発環境としてAndroidStudioないしeclipseを使用していることを前提としています。

## 実装手順

##### 1. SDKのインストール

* [AndroidStudioの場合](AndroidSDK_Manual_Import_AndroidStudio)
* [eclipseの場合](AndroidSDK_Manual_Import_eclipse)

※最新のSDKはGitコマンドでダウンロードするか  
https://github.com/goldspotmedia-dev/sdk/archive/master.zip
からダウンロードしてください。

##### 2. AndroidManifest.xmlの設定 

AndroidManifest.xmlに以下の記述を追加してください。


**permissionの設定**

`<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
<uses-permission android:name="android.permission.SYSTEM_ALERT_WINDOW" />`


**Activityの設定**

`<activity
    android:name="com.gsm.movie.activity.GSMInterstitialView"
    android:configChanges="orientation|keyboardHidden|screenSize" />
<activity
    android:name="com.gsm.movie.activity.GSMOverlayView"
    android:theme="@android:style/Theme.Translucent.NoTitleBar"
/>`

##### 3. Google Play services SDKの使用

本SDKではGoogle Play services SDKを使用します。
アプリへのGoogle Play services SDKの追加方法等は[公式ページ](http://developer.android.com/google/play-services/setup.html)にてご確認ください。


**広告の表示方法(Infeed型、Interstitial型、Overlay型)に限らず上記手順は共通となります。**


##### 4. 広告枠の設定  

* [Infeed型広告](AndroidSDK_Manual_Infeed)
* [Interstitial型広告](AndroidSDK_Manual_Interstitial)
* [Overlay型広告](AndroidSDK_Manual_Overlay)
* [使用可能なメソッド](AndroidSDK_Manual_Methods)
