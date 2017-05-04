# 安裝步驟
1. [Jenkins官方網站](https://jenkins.io/)下載符合OS的LTS版本。
![](https://raw.githubusercontent.com/wellchen1985/Setup-Jenkins-Windows./master/Jenkins_Download.jpg)

2. 將下載好的壓縮檔(.zip)進行解壓縮，然後執行安裝檔(.msi)，出現安裝畫面後，點選［Next］進行安裝設定作業。
![](https://raw.githubusercontent.com/wellchen1985/Setup-Jenkins-Windows./master/Jenkins_setup1.jpg)

3. 接下來進行Jenkins系統檢查與初始化設定。

# 初始化設定檢查
1. 檢查Jenkins服務是否啟動？
![](https://raw.githubusercontent.com/wellchen1985/Setup-Jenkins-Windows./master/Jenkins_service.jpg)

2. Jenkins服務安裝的預設Port Number為8080，若該連接埠被其他系統佔用，則Jenkins服務無法啟動。
http://localhost:8080/
![](https://raw.githubusercontent.com/wellchen1985/Setup-Jenkins-Windows./master/Jenkins_step2-2.jpg)

3. 系統解鎖
* 打開檔案總管路徑"C:\Program Files (x86)\Jenkins\secrets"，以文字編輯器打開檔案"initalAdminPassword"，檔案內容會顯示系統解鎖密碼。
![](https://raw.githubusercontent.com/wellchen1985/Setup-Jenkins-Windows./master/Jenkins_step2-3.jpg)

* 輸入上述的初始化解鎖密碼後，按下［Continue］。
![](https://raw.githubusercontent.com/wellchen1985/Setup-Jenkins-Windows./master/Jenkins_step2-4.jpg)

4. 安裝套件選擇
* 選擇［Install suggested plugins］來安裝較為常用的套件，日後可在管理介面中進行套件增刪。
![](https://raw.githubusercontent.com/wellchen1985/Setup-Jenkins-Windows./master/Jenkins_step4-1.jpg)

* 常用plugins安裝清單
![](https://raw.githubusercontent.com/wellchen1985/Setup-Jenkins-Windows./master/Jenkins_step4-2.jpg)

5. 設定系統管理員
![](https://raw.githubusercontent.com/wellchen1985/Setup-Jenkins-Windows./master/Jenkins_step5-1.jpg)

* 設定完成，開始使用Jenkins！
![](https://raw.githubusercontent.com/wellchen1985/Setup-Jenkins-Windows./master/Jenkins_step5-2.jpg)


