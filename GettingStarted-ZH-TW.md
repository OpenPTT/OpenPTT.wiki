# 開發環境
## 安裝 nodejs 和 npm
### Windows & Mac
* 到 [https://nodejs.org/](https://nodejs.org/) 下載安裝包，直接安裝

### Linux-Ubuntu
`$ sudo apt-get install nodejs`

`$ sudo apt-get install npm`

## 安裝 cordova & ios simulator
### Windows
`c:\> npm install -g cordova`

### Mac
`$ sudo npm install -g cordova`

### Linux-Ubuntu
`$ sudo npm install -g cordova`

`$ sudo npm install -g ios-sim`

***

## 下載本專案
### Windows & Mac ＆ Linux-Ubuntu
`$ git clone https://github.com/OpenPTT/OpenPTT.git openptt`

`$ cd openptt`

## 加入要開發的目標平台
### Android
`$ cordova platform add android`

### iOS
`$ cordova platform add ios`

## 安裝必要的 plugin
`$ cordova plugin add https://github.com/blocshop/sockets-for-cordova`

`$ cordova plugin add cordova-plugin-console`

***

## 執行專案
### Android
`＄ cordova build android`

`＄ cordova emulate android`

`＄ cordova run android`

### iOS
`＄ cordova build ios`

`＄ cordova emulate ios`

`＄ cordova run ios`

code 若有修改, 就再執行一次 cordova run 即可.