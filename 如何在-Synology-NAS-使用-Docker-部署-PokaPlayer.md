# **PokaPlayer 在此文之後已更改部分架構，部分內容僅供參考，有空會補上**


***

***

***

***
<img width="631" alt="default" src="https://user-images.githubusercontent.com/16719720/44329884-3373a000-a498-11e8-89b1-aef8f44692c4.png">

請先到套件中心安裝 Docker 及 Audio Ststion 

*若您無法安裝 Docker 套件請洽詢 Synology 客服人員，這裡不處理此問題

<img width="775" alt="default" src="https://user-images.githubusercontent.com/16719720/44330027-9107ec80-a498-11e8-96d6-e7d880378797.png">

<img width="522" alt="default" src="https://user-images.githubusercontent.com/16719720/44330076-ada42480-a498-11e8-987c-bfb10cdd22ef.png">

在倉庫伺服器搜尋「PokaPlayer」，雙點兩下後選擇 latest

---
在下載的同時，我們先來撰寫設定檔案

首先請先下載 [config-simple.json](https://github.com/gnehs/PokaPlayer/raw/master/config-simple.json)，並使用您常用的編輯器開啟(記事本也可以)

填寫完後將這個檔案隨便取個名字丟到 NAS 上面就好

**注意，請不要動到雙引號(")或是逗號(,)等格式，避免讀取時發生錯誤**
```json
{
    "PokaPlayer": {
        "password": "這裡填寫你想設定的密碼",
        "passwordSwitch": true,
        "//":"請在 passwordSwitch 設定您是否要啟動密碼保護功能，是填 true，否填 false",
        "sessionSecret": "hello!!",
        "//":"請在 sessionSecret 隨便打點東西進去，注意別打到雙引號進去即可",
        "instantUpgradeProcess": false,
        "//":"請在 instantUpgradeProcess 設定您是否要啟動即時更新提示功能，是填 true，否填 false",
        "debug": false
    },
    "DSM": {
        "protocol": "http",
        "//":"protocol 填寫您的連接方式，有開啟 SSL 請填寫 https，沒有則保持預設",
        "host": "192.168.x.x",
        "//":"host 填寫您的 DSM IP 或是位置",
        "port": 5000,
        "//":"port 填寫您的 DSM 的連接端口",
        "account": "填寫您的 DSM 的帳號",
        "password": "填寫您的 DSM 的密碼"
    },
    "Meting": {
        "//":"如果您有架設 Meting 可以填寫這裡啟用歌詞功能",
        "enabled": false,
        "url": "METING_URL"
}
```

---

<img width="615" alt="default" src="https://user-images.githubusercontent.com/16719720/44330764-6f0f6980-a49a-11e8-92a7-62a4f4b4e6e1.png">

到映像檔這裡雙點剛剛下載的 PokaPlayer，開始部署吧

<img width="712" alt="default" src="https://user-images.githubusercontent.com/16719720/44330823-95350980-a49a-11e8-96d7-0c31df67bd21.png">

容器名稱隨便填就好，請別急著按下一步，先到進階設定掛載剛剛寫好的設定檔

<img width="678" alt="default" src="https://user-images.githubusercontent.com/16719720/44330858-a716ac80-a49a-11e8-8fda-806cf3cf593b.png">

到儲存空間新增你剛剛的設定檔，掛載路徑填寫「/app/config.json」

<img width="665" alt="default" src="https://user-images.githubusercontent.com/16719720/44330873-ae3dba80-a49a-11e8-9a41-ade1c24d0148.png">

在連接埠設定中填寫本機連接埠，如果你不知道你要填什麼，可以填 `1069`，好了之後按確定然後下一步一直按就好

<img width="537" alt="default" src="https://user-images.githubusercontent.com/16719720/44331158-594e7400-a49b-11e8-8f8e-0f654b7da366.png">

在容器頁面裡將你剛剛部署的 PokaPlayer 開關打開，沒意外的話應該會在 `http://<你的 NAS IP>:<本機連接埠>/` 看到 PokaPlayer

