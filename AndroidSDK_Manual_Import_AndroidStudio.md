## インポート手順（for AndroidStudio）

プロジェクト内libsディレクトリ `gsm.aar` ファイルをコピーし、build.gradleに以下の記述を追加してください。

`dependencies {
    compile(name:'gsm', ext:'aar')
}
repositories{
    flatDir{
        dirs 'libs'
    }
}`
