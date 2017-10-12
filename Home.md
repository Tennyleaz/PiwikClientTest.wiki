Welcome to the PiwikClientTest wiki!  
要從零開始安裝 Piwik server，可以參照這篇 wiki 的(1)~(4)步。第(5)步是安裝GeoIP插件用的，不一定每個人都需要用到。  
本篇 wiki 寫於 ubuntu server 16.04 版本，桌面版可能可以省略一些安裝包。  

### 環境
這篇文章將會在 ubuntu linux 環境下安裝：  
`apach2`和`PHP7`，用來執行 Piwik 的網頁伺服器，並接收 Client 端傳送過來的紀錄。  
`MySQL`，用來儲存每一筆紀錄。  
`GeoIP(PECL)`是 Piwik 伺服器裡面一個可選的插件，用來判斷 Client 端的IP所在的地理位置。
