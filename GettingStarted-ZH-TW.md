# 開發環境
## 安裝 nodejs 和 npm
### Windows
* 到 [https://nodejs.org/](https://nodejs.org/) 下載安裝包，直接安裝

### Mac
* 到 [https://nodejs.org/](https://nodejs.org/) 下載安裝包，直接安裝
* 或使用homebrew安裝

`$ brew install npm`

`$ brew install nodejs`

### Linux-Ubuntu
`$ sudo apt-get install nodejs nodejs-legacy`

`$ sudo apt-get install npm`

## 安裝 cordova & ios simulator
### Windows
`c:\> npm install -g cordova`

`c:\> npm install -g grunt`

> twy30: 以 npm (nodejs v0.12.6) 安裝 cordova@5.1.1 時，有遇到此 warning
> `npm WARN installMany normalize-package-data was bundled with npm@1.3.4, but bundled package wasn't found in unpacked tree`
> 目前看起來是沒有重大影響，試著執行 HelloWorld 專案也沒問題

### Mac
`$ sudo npm install -g cordova`

`$ sudo npm install -g ios-sim`

`$ sudo npm install -g grunt`

`$ sudo npm install -g grunt-cli`

> 使用homebrew可以不需要sudo

### Linux-Ubuntu
`$ sudo npm install -g cordova`

`$ sudo npm install -g grunt`
***

## 下載本專案
### Windows & Mac ＆ Linux-Ubuntu
`$ git clone https://github.com/OpenPTT/OpenPTT.git openptt`

`$ cd openptt`

## 安裝必要的工具
`$ npm install`

>holybible:這邊安裝完後我發現自己的Win8的User Variable→PATH有錯。  
原本應該是分號，不知道為什麼是冒號?  
如果cordova執行不起來請檢查一下自己的User Variable->PATH  
錯的  
'C:\Users\YOGA2\AppData\Roaming\npm:C:\Users\YOGA2\AppData\Roaming\npm\node_modules\cordova'  
對的  
'C:\Users\YOGA2\AppData\Roaming\npm;C:\Users\YOGA2\AppData\Roaming\npm\node_modules\cordova'  



## 加入要開發的目標平台

### Windows Phone 8

`$ cordova platform add wp8`

### Windows 8, 8.1, 10, Phone 8.1

`$ cordova platform add windows`

> twy30: 看起來 `windows` 與 `windows8` 的 template 是一樣的

### Android
`$ cordova platform add android`
> Jackmoo: 如果以linux下遇到
> `Unable to fetch platform android: Error: EACCES, mkdir '/home/<username>/tmp/'`
> 根據 http://stackoverflow.com/questions/27211279/unable-to-fetch-platform-android-error-eacces
> 這是因為`sudo npm install`造成的tmp folder權限問題 記得去把/home/<username>的tmp folder owner改回來

### iOS
`$ cordova platform add ios`

## 安裝必要的 plugin
`$ cordova plugin add https://github.com/blocshop/sockets-for-cordova`

> twy30: `Windows 8.1` + `npm v0.12.6` + `cordova@5.1.1`, 我遇到這個錯誤 `Error: EXDEV, cross-device link not permitted`.
> 全知全能的 Internet 說，這是 `cordova@5.1.1` 的問題，用 `cordova@5.0.0` 可繞過這問題 ( `npm install -g cordova@5.0.0` 後再安裝此 plugin

> twy30: another workaround: `$ cordova plugin add cz.blocshop.socketsforcordova`

`$ cordova plugin add cordova-plugin-console`

`$ cordova plugin add cordova-plugin-globalization`

***
## 編譯語言包
`＄ grunt`

## 執行專案

### Windows Phone 8.1

VS2013 \ Solution Explorer \ CordovaApp.Phone \ Deploy

### Android
`＄ cordova build android`

`＄ cordova emulate android`

`＄ cordova run android`

### iOS
`＄ cd ./platforms`

`＄ cordova build ios`

`＄ cordova emulate ios`

`＄ cordova run ios`

code 若有修改, 就再執行一次 cordova run 即可.
若有新增翻譯. 請重新執行 grunt 編譯語言包.

### 繼續閱讀模組相關的文件：
https://github.com/OpenPTT/OpenPTT/wiki/Module-ZH-TW

### 專案除錯相關的文件：
https://github.com/OpenPTT/OpenPTT/wiki/Debugging

### 目前待解決的問題：

https://github.com/OpenPTT/OpenPTT/issues

看到還沒人認領的 issue 請不要客氣，馬上把 issue assign 給你自己吧!