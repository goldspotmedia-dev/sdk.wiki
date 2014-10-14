# iOS SDK Infeed型広告 実装手順

**ヘッダーファイル**  

1. 広告を表示するViewやViewControllerクラスのヘッダーファイル内で`GSMMovieManager.h`をインポート
2. `GSMMovieDelegate`を追加

**クラスファイル**  

1. 広告枠の用意
2. 広告リクエスト
3. 広告Viewを画面に配置
4. 広告Viewの表示

（例文）

    //手順1  
    param_ = [NSMutableDictionary dictionary];
    NSMutableDictionary *setting = [NSMutableDictionary dictionary];
    setting[@"zone"] = @"1"; //Zone
    setting[@"adtype"] = @(kGSM_AdType_Infeed);
    setting[@"defaultorientation"] = @(kGSM_Orientaion_Landscape); //フル画面時のデフォルト向き
    setting[@"defaultvolume"] = @(0); //動画のミュート(0:mute 1:unmute)
    setting[@"x"] = @"0"; //広告枠のx座標
    setting[@"y"] = @"0"; //広告枠のy座標
    setting[@"w"] = @"320"; //広告枠の幅
    setting[@"h"] = @"180"; //広告枠の高さ
    setting[@"playambient"] = @YES;
    param_[@"ad"] = setting;
    GSMMovieManager.manager.delegate = self;

    //手順2
    [GSMMovieManager.manager request:param_];

    - (void)gsmPrepared:(NSString*)zone adtype:(GSM_AD_TYPE)adtype
    {
        //手順3
        [self.view addSubview:[GSMMovieManager.manager getZoneView:@"1"]];
        //手順4
        [GSMMovieManager.manager showAd:@"1"];
    }