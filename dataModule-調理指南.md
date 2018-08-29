## 回傳格式
### 基本定義
須先以一個 `{}` 包起所有項目，並每個項目以複數單字取名，將其子項目放至其中，如底下回傳範例
```
{
    songs: [
        {
            name:'',
            artist:'',
            album:'',
            cover:'',
            url:'',
            bitrate: 320000,
            lrc:'',
            source:'',
            id:'',
        },
        {}...
    ]
}
```
### song 
```
{
    name:'',
    artist:'',
    album:'',
    cover:'',
    url:'',
    bitrate: 320000,
    lrc:'',
    source:'',
    id:'',
}
```
### album 
```
{
    name:'',
    artist:'',
    year:'',
    cover:'',
    source:'',
    id:''
}
```
### artist
```
{
    name:'',
    source:'',
    cover:'',
    id:''
}
```
### composer 
```
{
    name:'',
    source:'',
    cover:'',
    id:''
}
```
### folder 
```
{
    name:'',
    source:'',
    id:''
}
```
### playlist 
```
{
    name: '',
    source:'',
    id: ''
}
```
### lyrics 
```
{
    name:''
    artist:''
    source:''
    id:'',
    lyric:''
}
```
## 可串接之 API
### 載入
#### `onLoaded()`
在模組載入時可執行寫好的程式碼(ex:登入)
### 首頁
#### `getHome()`
回傳釘選在首頁的項目，或是推薦的歌單啥的

支援的回傳格式：`albums`,`artists`,`composers`,`playlists`,`folders`,`songs`
### 釘選
#### `isPinned(type, id, name)`
確認項目是否釘選，API 會提供類型、ID 和名稱

回傳 `false` 或是 `項目 ID`
#### `addPin(type, id, name)`
加入釘選項目，API 會提供類型、ID 和名稱

回傳 `true` 或是 `錯誤原因`
#### `unPin(type, id, name)`
移除釘選項目，API 會提供類型、ID 和名稱

回傳 `true` 或是 `錯誤原因`
### 歌曲
#### `getSong(req, songRes, songId)`
取得並反代歌曲，API 會提供原始請求、歌曲音質和 ID，您必須處理來自原始請求的 [Range header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Range) 並提供相對應部分的音樂

songRes: `low`,`medium`,`high`,`original`

回傳一個 [`request`](https://github.com/request/request)，為避免雞掰 Chrome 無法跳時間，API 將以 HTTP 206 來 pipe 您回傳的 [`request`](https://github.com/request/request)
### 封面
#### `getCover(data)`
提供封面圖片，在上頭的回傳格式裡，您必須在 Cover 中回傳如以下格式的網址 `/pokaapi/cover/?moduleName=DSM&data=恐龍`，當圖片被讀取到時會將請求轉到這邊，您必須以拿到的 data 回傳圖片的 [`request`](https://github.com/request/request)

回傳一個 [`request`](https://github.com/request/request)