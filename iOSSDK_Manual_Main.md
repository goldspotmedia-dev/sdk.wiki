# GoldSpotMedia iOS SDK 導入ガイド

※対象OSバージョン：iOS6.0以上

事前作業：XcodeならびにiOSSDKのインストール

## 実装手順

##### 1. GSMSDKをプロジェクトに追加  

Xcodeメニューのファイルから、「ファイルを追加」でダウンロードしたSDKをフォルダ毎選択し、  
ファイルを追加してください。  
※最新のSDKはGitコマンドでダウンロードするか  
https://github.com/goldspotmedia-dev/sdk/archive/master.zip
からダウンロードしてください。  

##### 2. 必要なframeworkをプロジェクトに追加  

以下のframeworkをプロジェクトに追加してください。  
* AdSupport.framework
* AVFoundation.framework
* CFNetwork.framework
* CoreGraphics.framework
* CoreMedia.framework
* CoreTelephony.framework
* MediaPlayer.framework
* Social.framework
* StoreKit.framework
* SystemConfiguration.framework


##### 3. OtherLinkerFlagの指定

プロジェクトのBuild SettingsにてOtherLinkerFlagに `-ObjC` を指定してください。


**広告の表示方法(Infeed型、Interstitial型、Overlay型)に限らず上記手順は共通となります。**


##### 4. 広告枠の設定  

* [Infeed型広告](iOSSDK_Manual_Infeed)
* [Interstitial型広告 / Overlay型広告](iOSSDK_Manual_Interstitial)


## 利用可能なMethod

* Dictionary形式で広告枠設定を渡してGSMサーバへ広告リクエスト

    `- (void) request:(NSDictionary*)adsSettings`

* JSON形式の広告データをNSDataで、Dictionary形式で広告枠設定を渡して広告View生成

    `- (void) createAdFromJSONData:(NSData*)jsonData adsSettings:(NSDictionary*)adsSettings`

* XML形式の広告データをNSDataで、Dictionary形式で広告枠設定を渡して広告View生成

    `- (void) createAdFromXmlData:(NSData*)xmlData  adsSettings:(NSDictionary*)adsSettings`

* 指定した広告Viewの取得

    `- (UIView*) getZoneView:(NSString*)zoneId`

* 指定した広告Viewの削除

    `- (void) removeZone:(NSString*)zoneId`

* 指定した広告Viewの表示

    `- (void) showAd:(NSString*)zoneId`

## 利用可能なDelegate

* エラー発生

    `- (void) gsmErrorOccured:(NSString*)zone adtype:(GSM_AD_TYPE)adtype error:(NSError*)error`

* 動画再生準備完了

    `- (void)gsmPrepared:(NSString*)zone adtype:(GSM_AD_TYPE)adtype`

* 動画の再正開始

    `- (void) gsmPlayStart:(NSString*)zone  adtype:(GSM_AD_TYPE)adtype`

* 動画の再正終了

    `- (void) gsmPlayEnd:(NSString*)zone  adtype:(GSM_AD_TYPE)adtype`

* 有効な広告がなかった

    `- (void) gsmNoAvailableAd:(NSString*)zone  adtype:(GSM_AD_TYPE)adtype`

* 動画画面起動(Interstitialの場合のみ)

    `- (void) gsmShowInterstitial:(NSString*)zone  adtype:(GSM_AD_TYPE)adtype`

* 動画画面終了(Interstitialの場合のみ)

    `- (void) gsmCloseInterstitial:(NSString*)zone  adtype:(GSM_AD_TYPE)adtype`