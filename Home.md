Welcome to the trevor wiki!


## Release 

#### In General

    npm run setup
    npm run release
    ./scripts/plugins


#### Android

    cordova build --release android
    cd platforms/android/build/outputs/apk/

    jarsigner -verbose -sigalg SHA1withRSA -digestalg SHA1 -keystore my-release-key.keystore android-release-unsigned.apk alias_name
    zipalign -v 4 android-release-unsigned.apk trevor-release.apk
