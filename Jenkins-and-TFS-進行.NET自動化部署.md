# 使用Jenkins + TFS 進行.NET自動化部署
  - 安裝Jenkins請參考 
  - 使用Team Foundation Server 採用git模式

# 安裝Plugin
  - Team Foundation Server Plugin
![](https://raw.githubusercontent.com/wellchen1985/Setup-Jenkins-Windows./master/Jenkins_auto_step1-1.jpg)
  - MSBuild Plugin
![](https://raw.githubusercontent.com/wellchen1985/Setup-Jenkins-Windows./master/Jenkins_auto_step1-2.jpg)

  - 參考國外做法 [Team Foundation Server plugin for Jenkins](https://github.com/jenkinsci/tfs-plugin)

  - 設定新增作業

![](https://raw.githubusercontent.com/wellchen1985/Setup-Jenkins-Windows./master/Jenkins_auto_step2-2.jpg)
  
  - 選擇新增free style作業
![](https://raw.githubusercontent.com/wellchen1985/Setup-Jenkins-Windows./master/Jenkins_auto_step2-3.jpg)

  - 原始碼管理中輸入以下資訊
    - Repository URL為git 繫結位置
    - Credentials 為驗證方式
    - Name 為remote name
    - Refspec 輸入 +refs/heads/*:refs/remotes/origin/* +refs/pull/*:refs/remotes/origin-pull/*
    - Branch Specifier 輸入branch版本
![](https://raw.githubusercontent.com/wellchen1985/Setup-Jenkins-Windows./master/Jenkins_auto_step2-1.jpg)


# 從TFS設定與Jenkins整合 hooks
  -  [Visual Studio Team Services 的整合方式](http://blog.miniasp.com/post/2016/01/05/Jenkins-on-Windows-04-Inegrating-GitHub-Bitbucket-VSTS-build-trigger.aspx)



