### 安裝 GeoIP 插件

    sudo apt-get install php7.0-dev php-geoip libgeoip-dev
    sudo pecl install geoip-1.1.1
    sudo nano /etc/php/7.0/apache2/php.ini

在 Dynamic Extensions 的區域尾端加上

    extension=geoip.so

在 [gd] 的區域尾端加上

    geoip.custom_directory=/var/www/網站名稱/public_html/misc

最後下載檔案  

    cd /var/www/網站名稱/public_html/misc
    sudo wget http://geolite.maxmind.com/download/geoip/database/GeoLiteCity.dat.gz
    sudo gunzip GeoLiteCity.dat.gz
    sudo mv GeoLiteCity.dat GeoIPCity.dat
    sudo service apache2 restart

記得去Piwik控制台選擇GeoIP(PECL)設定~