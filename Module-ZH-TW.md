## 專案模組
主要分成幾個部份：

### 1.主框架

目前是用 cordova，是和 device 有直接溝通的部份，plugin 有用到:

* https://github.com/blocshop/sockets-for-cordova (連線用的 socket )

* cordova-plugin-console (印 console，debug用)

* cordova-plugin-globalization (偵測裝置語言用)

### 2.底層協定的實作

這部份已大致完成，未來應該不會有太大改動，檔案有:

* [www/js/core/lib/telnet.js](https://github.com/OpenPTT/OpenPTT/blob/master/www/js/core/lib/telnet.js) (telnet 協定部份)

* [www/js/core/lib/paramiko.js](https://github.com/OpenPTT/OpenPTT/blob/master/www/js/core/lib/paramiko.js) (ssh 協定部份)

* [www/js/core/lib/ssh.js](https://github.com/OpenPTT/OpenPTT/blob/master/www/js/core/lib/ssh.js) (ssh 協定部份)

* [www/js/core/utils/ansiparser.js](https://github.com/OpenPTT/OpenPTT/blob/master/www/js/core/utils/ansiparser.js) (處理控制碼的模組) 

* [www/js/core/terms/*](https://github.com/OpenPTT/OpenPTT/blob/master/www/js/core/terms) (控制和存放所有資料的 buffer，中間層的 robot 從這邊取得資料)

### 3.中間層 Robot 的實作

這部份已作了一些雛型，還有很多改進空間，檔案有:

* [www/js/core/bbsCore.js](https://github.com/OpenPTT/OpenPTT/blob/master/www/js/core/bbsCore.js) (主要的 API 層，UI層只會接觸這個模組，不會接觸其他模組)

* [www/js/core/utils/prefsHandler.js](https://github.com/OpenPTT/OpenPTT/blob/master/www/js/core/utils/prefsHandler.js) (處理設定值的模組，所有儲存動作都在這裡處理)

* [www/js/core/sites/ptt/robot.js](https://github.com/OpenPTT/OpenPTT/blob/master/www/js/core/sites/ptt/robot.js) (針對不同站台的行為的機器人在這邊定義，接受 bbsCore 來的命令抓特定的資料，透過下層連線送出操作，然後從 termbuf 取出資料，返回給 bbsCore，再由 bbsCore 丟回給 UI 層作呈現)

* [www/js/core/sites/ptt/stringParser.js](https://github.com/OpenPTT/OpenPTT/blob/master/www/js/core/sites/ptt/stringParser.js) (針對不同站台定義一些字串分析和處理的函數)

* [www/js/core/sites/ptt/objets/*](https://github.com/OpenPTT/OpenPTT/blob/master/www/js/core/sites/ptt/objects) (定義了看版/文章/信件，這三種物件，可以透過物件上的方法去操作 robot 取得資料)

* [www/js/core/terms/termView.js](https://github.com/OpenPTT/OpenPTT/blob/master/www/js/core/terms/termView.js) (處理 termbuf 轉 html 的模組)

### 4.上層 UI 的實作

這部份已作了一些雛型，未來底層和中間層穩定後，只要修改這層就可以更換 UI 相關的 framework，檔案有:

* [www/js/index.js](https://github.com/OpenPTT/OpenPTT/blob/master/www/js/index.js) (和 cordova 框架連接的部份，從 cordova 來的事件在此處理，這邊偵測語系後跳轉到該語系的頁面)

* [www/js/main.js](https://github.com/OpenPTT/OpenPTT/blob/master/www/js/main.js) (和 cordova 框架連接的部份，從 cordova 來的事件在此處理、requireJS 的進入點)

* [www/js/frontend/appController.js](https://github.com/OpenPTT/OpenPTT/blob/master/www/js/frontend/appController.js) (angularJS 的 controller，所有 UI 操作都會經過這邊，再去操作 bbsCore 這層 API)

* [www/lib/angular/*](https://github.com/OpenPTT/OpenPTT/tree/master/www/lib/angular) (angularJS 的 lib)

* [www/lib/onsen/*](https://github.com/OpenPTT/OpenPTT/tree/master/www/lib/onsen) (目前使用的 UI framework lib)

* [www/lib/requirejs/*](https://github.com/OpenPTT/OpenPTT/tree/master/www/lib/requirejs) (Require.JS library)

* www/index.html (主 UI，目前是 angularJS 的 view，偵測語系後跳轉到該語系的頁面)

* [www/zh-tw.html](https://github.com/OpenPTT/OpenPTT/blob/master/www/zh-tw.html) (主 UI，中文版，目前是 angularJS 的 view)

* [www/en.html](https://github.com/OpenPTT/OpenPTT/blob/master/www/en.html) (主 UI，英文版，目前是 angularJS 的 view)

### 5.其他週邊模組:

* [www/js/core/utils/stringUtil.js](https://github.com/OpenPTT/OpenPTT/blob/master/www/js/core/utils/stringUtil.js) (一些其他的字串處理)

* www/js/core/utils/symbolTable.js (非等寬字元表，這個之後應該拿掉)

* [www/js/core/uao/uao_conv.js](https://github.com/OpenPTT/OpenPTT/blob/master/www/js/core/uao/uao_conv.js) (UAO 轉換的 library，如果要支援非 unicode 的站台就會用到)

* www/js/core/uao/uao_b2u_table.js (UAO 轉換表，big5 轉 unicode)

* www/js/core/uao/uao_u2b_table.js (UAO 轉換表，unicode 轉 big5)

## 模組關係簡圖:

BBS站台 ←→ Telnet/SSH ←→ termbuf ←→ robot ←→ bbsCore ←→ AppController ←→ UI/Html

### 繼續閱讀模組相關的文件：

模組 robot：https://github.com/OpenPTT/OpenPTT/wiki/Robot-ZH-TW

模組 objDefine：https://github.com/OpenPTT/OpenPTT/wiki/objDefine-ZH-TW

### 專案除錯相關的文件：
https://github.com/OpenPTT/OpenPTT/wiki/Debugging

## 有關的資源:

* https://cordova.apache.org/

* http://onsen.io/

* http://ionicons.com/

* http://requirejs.org/
