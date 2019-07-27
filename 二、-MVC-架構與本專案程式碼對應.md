## 參考文章:

![](http://winelovers.tw/images/mvc.PNG)
主題專注於前一章提到的下列三個部分做說明

1. Repository : 輔助 model，處理資料庫邏輯，然後注入到 service。
2. Service : 輔助 controller，處理商業邏輯，然後注入到 controller。
3. Controller : 接收 HTTP request，調用其他 service。

並搭配本專案程式碼 路徑為cham/app/Http/Controllers/AuthController.php

主要以 sendValidateSms (寄驗證簡訊) 方法做說明


