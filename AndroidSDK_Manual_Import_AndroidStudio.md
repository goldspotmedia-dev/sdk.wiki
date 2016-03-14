## インポート手順（for AndroidStudio）

プロジェクト内libsディレクトリ `gsm.aar` ファイルをコピーし、build.gradleに以下の記述を追加してください。

    dependencies {
        compile(name:'gsm', ext:'aar')  
        compile 'com.google.android.gms:play-services-base:8.4.0'
    }
    repositories{
        flatDir{
            dirs 'libs'
        }
    }
