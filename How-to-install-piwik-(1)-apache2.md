### 安裝 apache2  

    sudo apt-get install apache2

準備資料夾  

    sudo mkdir -p /var/www/網站名稱/public_html
    sudo mkdir -p /var/www/網站名稱/public_html/log
    sudo chown -R 使用者名稱:使用者名稱 /var/www/網站名稱/public_html
    sudo chmod -R 755 /var/www

準備一個測試網頁

    nano /var/www/網站名稱/public_html/index.html

`index.html`裡面寫一個簡單的首頁：

    <html>
      <head>
        <title>Welcome to 網站名稱!</title>
      </head>
      <body>
        <h1>Success!  The 網站名稱 virtual host is working!</h1>
      </body>
    </html>

儲存剛剛的網頁檔案，接下來準備 Virtual host 設定

    sudo cp /etc/apache2/sites-available/000-default.conf /etc/apache2/sites-available/網站名稱.conf
    sudo nano /etc/apache2/sites-available/網站名稱.conf

修改 *.conf 裡面設定：

    ServerName 網站名稱
    ServerAlias www.網站名稱
    DocumentRoot /var/www/網站名稱/public_html
    ErrorLog /var/www/網站名稱/public_html/log/error.log
    CustomLog /var/www/網站名稱/public_html/log/access.log combined

儲存之後，啟動剛剛設定的 virtual host

    sudo a2ensite 網站名稱.conf
    sudo a2dissite 000-default.conf
    sudo service apache2 restart

然後用瀏覽器測試吧！
網址連線到本機的`localhost`，或是用<http://伺服器網址/index.html>試試看。
