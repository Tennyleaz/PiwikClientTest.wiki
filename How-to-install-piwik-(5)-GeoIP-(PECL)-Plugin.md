### 安裝 GeoIP 插件 (Legacy)
我們安裝`geoip-1.1.1`，因為預設的 geoip 套件目前不相容於 PHP7。

    sudo apt-get install php7.0-dev php-geoip libgeoip-dev
    sudo pecl install geoip-1.1.1
    sudo nano /etc/php/7.0/apache2/php.ini

編輯`php.ini`，這個檔案的位置可以參考第三步 phpinfo 網頁印出來的 Configuration file path 這個欄位。
在 Dynamic Extensions 的區域尾端加上

    extension=geoip.so

在 [gd] 的區域尾端加上

    geoip.custom_directory=/var/www/網站名稱/public_html/misc

儲存設定之後，去下載圖資檔案  

    cd /var/www/網站名稱/public_html/misc
    sudo wget http://geolite.maxmind.com/download/geoip/database/GeoLiteCity.dat.gz
    sudo gunzip GeoLiteCity.dat.gz
    sudo mv GeoLiteCity.dat GeoIPCity.dat
    sudo service apache2 restart

最後記得去Piwik控制台選擇GeoIP(PECL)設定~