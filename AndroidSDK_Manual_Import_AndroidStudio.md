## インポート手順（for AndroidStudio）

build.gradleに以下の記述を追加してください。

    repositories {
        maven { url 'http://goldspotmediajapan.github.io/gsm-sdk-android/repository' }
    }
    dependencies {
        compile 'com.gsm.movie:gsm:1.1.2'  
        compile 'com.google.android.gms:play-services-base:8.4.0'
    }