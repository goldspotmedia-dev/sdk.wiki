# iOS SDK Interstitial型広告 / Overlay型広告 実装手順

**ヘッダーファイル**  

1. 広告を表示するViewやViewControllerクラスのヘッダーファイル内で`GSMMovieManager.h`をインポート
2. `GSMMovieDelegate`を追加

**クラスファイル**  

1. 広告枠の用意
2. 広告リクエスト
3. 広告Viewの表示
4. 広告Viewの削除

（例文）

    //手順1  
    param_ = [NSMutableDictionary dictionary];
    NSMutableDictionary *setting = [NSMutableDictionary dictionary];
    setting[@"zone"] = @"1"; //Zone
    setting[@"adtype"] = @(kGSM_AdType_Interstitial);
    setting[@"defaultorientation"] = @(kGSM_Orientaion_Landscape); //フル画面時のデフォルト向き
    setting[@"x"] = @"0"; //広告枠のx座標
    setting[@"y"] = @"0"; //広告枠のy座標
    setting[@"w"] = @"320"; //広告枠の幅
    setting[@"h"] = @"416"; //広告枠の高さ
    param_[@"ad"] = setting;
    GSMMovieManager.manager.delegate = self;

    //手順2
    [GSMMovieManager.manager request:param_];

    - (void)gsmPrepared:(NSString*)zone adtype:(GSM_AD_TYPE)adtype
    {
        //手順3
        [GSMMovieManager.manager showAd:@"1"];
    }

    - (void)gsmCloseInterstitial:(NSString*)zone adtype:(GSM_AD_TYPE)adtype
    {
        //手順4
        [GSMMovieManager.manager removeZone:@"1"];
    }