<img width="631" alt="default" src="https://user-images.githubusercontent.com/16719720/44329884-3373a000-a498-11e8-89b1-aef8f44692c4.png">

1. 請先到套件中心安裝 Docker 及 Audio Ststion 

*若您無法安裝 Docker 套件請洽詢 Synology，這裡不處理此問題

<img width="775" alt="default" src="https://user-images.githubusercontent.com/16719720/44330027-9107ec80-a498-11e8-96d6-e7d880378797.png">

<img width="522" alt="default" src="https://user-images.githubusercontent.com/16719720/44330076-ada42480-a498-11e8-987c-bfb10cdd22ef.png">

2. 在倉庫伺服器搜尋「PokaPlayer」，雙點兩下後選擇 latest

<img width="615" alt="default" src="https://user-images.githubusercontent.com/16719720/44330764-6f0f6980-a49a-11e8-92a7-62a4f4b4e6e1.png">

3. 到映像檔這裡雙點剛剛下載的 PokaPlayer，開始部署吧

<img width="712" alt="default" src="https://user-images.githubusercontent.com/16719720/44330823-95350980-a49a-11e8-96d7-0c31df67bd21.png">

4. 容器名稱隨便填就好，先到進階設定設定本機連接埠

<img width="665" alt="default" src="https://user-images.githubusercontent.com/16719720/44330873-ae3dba80-a49a-11e8-9a41-ade1c24d0148.png">

5. 在連接埠設定中填寫本機連接埠，如果你不知道你要填什麼，可以填 `1069`，好了之後按確定然後下一步一直按就好

<img width="537" alt="default" src="https://user-images.githubusercontent.com/16719720/44331158-594e7400-a49b-11e8-8f8e-0f654b7da366.png">

6. 在容器頁面裡將你剛剛部署的 PokaPlayer 開關打開，沒意外的話應該會在 `http://<你的 NAS IP>:<本機連接埠>/` 看到 PokaPlayer

![default](https://user-images.githubusercontent.com/16719720/46280052-764b8c00-c59d-11e8-8f88-9c9f38c5bbb9.png)

7. ~~然後跟著安裝嚮導完成您的設定檔~~
請勿使用安裝嚮導，請填寫並掛載 config-example.json 
