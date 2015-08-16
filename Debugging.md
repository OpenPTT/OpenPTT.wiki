# Android
## Windows
### 使用 Android Studio
* 到 [https://developer.android.com/sdk/index.html](https://developer.android.com/sdk/index.html) 下載安裝包，直接安裝

### 只使用 Android SDK
* 到 [https://developer.android.com/sdk/index.html#Other](https://developer.android.com/sdk/index.html#Other) 下載安裝installer_****-windows.exe  
* 打開SDK tool，安裝下列元件
* Android 5.1.1 (API 22) platform SDK
* Android SDK Build-tools version 19.1.0 or higher
* Android Support Repository (Extras)
* 設定模擬器

### 使用Genymotion
* 先安裝Android SDK 重複上述步驟
* 到 [https://www.genymotion.com/](https://www.genymotion.com/) 下載Genymotion模擬器，註冊帳號並安裝
* 開啟模擬器


## Mac (待補充)
### 查看 System Log
* 開啟iOS模擬器
* 在模擬器的主選單選 -> Debug -> Open System Log
* 可以用過濾器搜尋 OpenPTT 的訊息

### 使用 Xcode (參考[Cordova iOS Platform Guide](http://cordova.apache.org/docs/en/5.0.0/guide_platforms_ios_index.md.html#iOS%20Platform%20Guide))
* `$ cordova build ios`
* 從 Finder 開啟 `platforms/ios/OpenPTT.xcodeproj`
* 按下左上角的 Run (比較新版的 Xcode 只有一個箭頭 ▶) 即可部署到 iOS 模擬器上，並可在 Xcode 內右下方的視窗中看到 debug message，比如說 console.log() 或是 crash 時拋出的 Error message
* 專案有變動的時候，必須手動重跑 `$ cordova build ios` 再回到 Xcode 重啟模擬器 (有更有效率的做法嗎？)

## Linux
### 只使用 Android SDK
* 到 [https://developer.android.com/sdk/index.html#Other](https://developer.android.com/sdk/index.html#Other) 下載android-sdk_****-linux.tgz，並解壓執行android，安裝元件同windows

### 使用Genymotion
* 同windows

***

# 使用Google Chrome Debug
* 開啟Chrome, 到[Chrome://inspect](Chrome://inspect)，選擇device，檢視log

# 使用實體device
* 安裝driver，連接機器
* 開啟Chrome, 到[Chrome://inspect](Chrome://inspect)，找到機器序號(#號後面的字)，ex. #a1b2c3d4
* 在Console
`$ cordova run android --device --target a1b2c3d4`
