# GoldSpotMedia Android SDK メソッドとListener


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

* エラー発生（広告枠に関連しないエラー） 

    `void gsmMovieError(Exception e)`

* エラー発生（広告枠に関連したエラー） 

    `void gsmMovieError(String zoneId, Exception e)`

* 動画再生準備完了

    `void gsmMoviePrepared(String zoneId)`

* 動画を最後まで再生した

    `void gsmMoviePlayend(String zoneId)`

* ブラウザの起動
    
    `void gsmOpenBrowser(String zoneId)`

* 有効な広告がなかった

    `public void gsmMovieNoAvailableAd(String zoneId)`

* 動画Viewのクローズ（Infeed/Overlay）
    `void gsmMovieClosed(String zoneId)`

* 動画画面起動(Interstitial枠の場合のみ)

    `public void gsmMovieShowFullScreen(String zoneId)`

* 動画画面終了(Interstitial枠の場合のみ)

    `public void gsmMovieCloseFullScreen(String zoneId)`

* LPへの遷移　※SDK内で外部ブラウザを使用せず、アプリ側でLPへの遷移を制御する場合に使用。広告オプションに"urlCallback"が必要。

    `void gsmMovieOpenURL(String zoneId, String url);`