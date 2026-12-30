---
title: git 多人協作 dockerhub
date: 2026-12-17
tags: [學習筆記, GitHub, dockerhub]
---
1.回顧
git init 
.ignore 

git add 新增 
git commit -a 封裝

git remote 綁定 遠端
git push
本地推送至遠端 
測試
封裝
儲存
發佈

遠端儲存庫 自動化部屬main branch

多人開發
避免多人同時改同一個部分 新開分支個別開發
每個各自開發
完成後發起pull request

由核心管理員審查
通過merge to main branch

mainbranch 更新
每個地端都需要 git fench 對比遠端和地端

2.多人協作
每個人PULL main 到本地
各自開branch做修改

3.
測試 封裝 儲存 佈屬
測試test
	業務性質的除錯
封裝build(github)
	程式碼方面的除錯
儲存container (docker)

部屬deploy(github actions)

介紹 container 的生命週期

用container Image 啟動container
外部使用者連線進入container 操作

資料導出到儲存區

介紹docker
使用github code space (複製template)

docker run --name [名字] [映像檔] [執行指令]
docker exec -it [cantainer name or ID] bash 
-it 交互模式

看web的log
docker logs web

將資料夾映射
docker run ... -v [主機端資料夾位置]:[container 端資料夾位置]

叫docker 讀取這個資料夾內(.)的Dockerfile 檔 檔案夾內所有檔案打包做成image 檔
加上標籤(-t) 
docker build -t study-blog:v1 .

image的瘦身


編排檔
docker compose

action variable
加課
用docker 在git hub build 後新增功能 產出 image 並推送到docker hub 
原有部屬部分不變


可追蹤 .git
自動化 .github
打包容器 dockerfile
避免敏感資料 .gitignore .dockerignore


github和docker hub 的身分驗證  action variable