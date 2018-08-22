### 安裝 Matomo (Piwik) 主程式

切換到剛剛的 apache2 路徑

    cd /var/www/網站名稱
    sudo wget https://builds.piwik.org/piwik.zip
    sudo unzip piwik.zip
    sudo mv piwik/* public_html

然後用瀏覽器開啟  
[http://伺服器網址/index.php](http://伺服器網址/index.php)  
就開始 Piwik 的安裝精靈了。  
它會檢查檔案，首先登入[上一步(2)](https://github.com/Tennyleaz/PiwikClientTest/wiki/How-to-install-matomo-(piwik)-(2)-MySQL)建立的 MySOL user 帳號  
然後建立一個 Piwik 的管理員帳號/密碼。

如果有問題，可以試著 `chmod 777 -R` (或是775)
