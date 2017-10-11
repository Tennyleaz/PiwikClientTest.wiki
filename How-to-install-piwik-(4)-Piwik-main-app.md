### 安裝 Piwik 主程式

切換到剛剛的apache2路徑

    cd /var/www/網站名稱
    sudo wget http://piwik.org/latest.zip
    sudo gunzip latest.zip
    sudo mv piwik/* public_html

然後用瀏覽器開啟  
[http://伺服器網址/index.php](http://伺服器網址/index.php)  
就開始Piwik的安裝精靈了。  
它會檢查檔案，首先登入上一步建立的MySOL root user帳號  
然後建立一個Piwik的管理員帳號/密碼。

如果有問題，可以試著 `chmod 777 -R` (或是775)
