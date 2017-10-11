### 安裝apache2  

    sudo apt-get install apache2

準備資料夾  

    sudo mkdir -p /var/www/網站名稱/public_html
    sudo mkdir -p /var/www/網站名稱/public_html/log
    sudo chown -R 使用者名稱:使用者名稱 /var/www/網站名稱/public_html
    sudo chmod -R 755 /var/www

準備測試網頁

    nano /var/www/網站名稱/public_html/index.html

裡面寫一個簡單的首頁：

    <html>
      <head>
        <title>Welcome to 網站名稱!</title>
      </head>
      <body>
        <h1>Success!  The 網站名稱 virtual host is working!</h1>
      </body>
    </html>

準備Virtual host設定

    sudo cp /etc/apache2/sites-available/000-default.conf /etc/apache2/sites-available/網站名稱.conf
    sudo nano /etc/apache2/sites-available/網站名稱.conf

修改*.conf裡面設定：

    ServerName example.com
    ServerAlias www.example.com
    DocumentRoot /var/www/example.com/public_html
    ErrorLog /var/www/test.com/log/error.log
    CustomLog /var/www/test.com/log/access.log combined

啟動剛剛設定的virtual host

    sudo a2ensite 網站名稱.conf
    sudo a2dissite 000-default.conf
    sudo service apache2 restart

然後用瀏覽器測試吧！
