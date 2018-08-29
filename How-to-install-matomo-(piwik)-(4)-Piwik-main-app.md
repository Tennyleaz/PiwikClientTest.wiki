### 安裝 Matomo (Piwik) 主程式

切換到在第一篇文內做好的 apache2 http server 路徑

    cd /var/www/網站名稱

下載並解壓縮 Matomo server 檔案：

    sudo wget https://builds.piwik.org/piwik.zip
    sudo unzip piwik.zip
    sudo mv piwik/* public_html

沒意外的話，index.php 會正確放在 `/var/www/網站名稱/public_html/` 路徑，然後用瀏覽器開啟  
[http://伺服器網址/index.php](http://伺服器網址/index.php)  
就開始 Piwik 的安裝精靈了。  
它會檢查檔案，首先登入[上一步(2)](https://github.com/Tennyleaz/PiwikClientTest/wiki/How-to-install-matomo-(piwik)-(2)-MySQL)建立的 MySOL user 帳號  
然後建立一個 Piwik 的管理員帳號/密碼。

如果有問題，可以試著對伺服器檔案的路徑切換讀寫權限 `chmod 777 -R` (或是775)
