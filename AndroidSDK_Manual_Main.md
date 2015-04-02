# GoldSpotMedia Android SDK 導入ガイド

※対象OSバージョン：Android4.0以上　開発環境としてeclipseを使用していることを前提としています。

## 実装手順

##### 1. SDK（JARファイル）のインストール

1. プロジェクト内libsディレクトリに各種jarファイルをコピーし、プロジェクトのビルドパスに追加してください。
2. 同梱のpngファイルをプロジェクト内drawableディレクトリにコピーしてください。 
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
    android:name="com.gsm.movie.GSMInterstitialView"
    android:configChanges="orientation|keyboardHidden|screenSize" />
<activity
    android:name="com.gsm.movie.GSMOverlayView"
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


## 利用可能なMethod

* SDKの初期化

    `public static void initGSMManager(Context ct)`

* HashMap形式で広告枠設定を渡してGSMサーバへ広告リクエスト

    `public static void request(List<HashMap<String, String>> settings)`

* 指定した広告枠の表示

    `public static void showAd(String zoneId)`

* 指定した広告枠の削除

    `public static void removeZone(String zoneId)`

* 指定した広告枠のwidgetを取得（※ InFeed枠のみ有効）

    `public static FrameLayout getGSMView(String zoneId)`

* GSMSDKイベントリスナーのセット

    `public static void setListener(GSMMovieListener l)`


## 利用可能なListener

* エラー発生

    `public void gsmMovieError(String zoneId, Exception e)`

* 動画再生準備完了

    `public void gsmMoviePrepared(String zoneId)`

* 動画を最後まで再生した

    `public abstract void gsmMoviePlayend(String zoneId)`

* 動画画面起動(Interstitial枠の場合のみ)

    `public void gsmMovieShowFullScreen(String zoneId)`

* 動画画面終了(Interstitial枠の場合のみ)

    `public void gsmMovieCloseFullScreen(String zoneId)`

* 有効な広告がなかった

    `public void gsmMovieNoAvailableAd(String zoneId)`

* 広告取得失敗

    `public void gsmFailedToRecieve(String zoneId)`