# GoldSpotMedia iOS SDK 導入ガイド

※対象OSバージョン：iOS6.0以上

事前作業：XcodeならびにiOSSDKのインストール

## 実装手順

##### 1. GSMSDKをプロジェクトに追加  

Xcodeメニューのファイルから、「ファイルを追加」でダウンロードしたSDKをフォルダ毎選択し、  
ファイルを追加してください。  
※最新のSDKはGitコマンドでダウンロードするか  
からダウンロードしてください。  

##### 2. 必要なframeworkをプロジェクトに追加  

以下のframeworkをプロジェクトに追加してください。  
* AdSupport.framework
* AVFoundation.framework
* CFNetwork.framework
* CoreGraphics.framework
* CoreMedia.framework
* CoreTelephony.framework
* Social.framework
* StoreKit.framework
* SystemConfiguration.framework

##### 3. 広告枠の設定  

**ヘッダーファイル**  

1. 広告を表示するViewやViewControllerクラスのヘッダーファイル内で`GSMMovieManager.h`をインポート
2. `GSMMovieDelegate`を追加

**クラスファイル**  

1. 広告枠の用意
2. 広告リクエスト
3. 広告の表示

（例文）

    //手順1  
    param_ = [NSMutableDictionary dictionary];
    NSMutableDictionary *setting = [NSMutableDictionary dictionary];
    setting[@"zone"] = @"1"; //Zone
    setting[@"defaultorientation"] = @(kGSM_Orientaion_Landscape); //フル画面時のデフォルト向き
    setting[@"defaultvolume"] = @(0); //動画のミュート(0:mute 1:unmute)
    setting[@"x"] = @"0"; //広告枠のx座標
    setting[@"y"] = @"0"; //広告枠のy座標
    setting[@"w"] = @"320"; //広告枠の幅
    setting[@"h"] = @"180"; //広告枠の高さ
    param_[@"ad"] = setting;
    GSMMovieManager.manager.delegate = self;

    //手順2
    [GSMMovieManager.manager request:param_];

    - (void)gsmPrepared:(NSString*)zone adtype:(GSM_AD_TYPE)adtype
    {
        //手順3
        [GSMMovieManager.manager showAd:@"1"];
    }

## 利用可能なMethod

* Dictionary形式で広告枠設定を渡してGSMサーバへ広告リクエスト

    `- (void) request:(NSDictionary*)adsSettings`

* JSON形式の広告データをNSDataで、Dictionary形式で広告枠設定を渡して広告View生成

    `- (void) createAdFromJSONData:(NSData*)jsonData adsSettings:(NSDictionary*)adsSettings`

* XML形式の広告データをNSDataで、Dictionary形式で広告枠設定を渡して広告View生成

    `- (UIView*) getZoneView:(NSString*)zoneId`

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
